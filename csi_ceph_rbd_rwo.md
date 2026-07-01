# Ceph RBD IMAGE Datastore RWO

## 1. Overview and Validated Scope

This runbook validates Ceph RBD-backed OpenNebula `IMAGE` datastore RWO volumes:

```text
StorageClasses: opennebula-ceph-rwo-ext4, opennebula-ceph-rwo-xfs
Datastore ID:   1
Backend:        Ceph IMAGE datastore plus Ceph SYSTEM datastore
```

Ceph RBD-backed RWO volumes use an OpenNebula Ceph `IMAGE` datastore and the corresponding Ceph `SYSTEM` datastore used internally for VM disk attachment. The StorageClass points to the `IMAGE` datastore.

## 2. Prerequisites

Install the shared RWO Helm values from [Local RWO](csi_local_rwo#4-helm-values). They include both Ceph RBD StorageClasses and explicitly disable `csi-snapshotter`:

```yaml
snapshotter:
  enabled: false
```

Use the namespace variables from the shared RWO profile:

```shell
kubectl get ns csi-validation || kubectl create namespace csi-validation
```

## 3. Datastore Verification

The StorageClass points to the Ceph `IMAGE` datastore, not to the `SYSTEM` datastore:

```shell
echo "=== Ceph IMAGE datastore ==="
onedatastore show 1 | grep -E \
  'ID|NAME|TYPE|DS_MAD|TM_MAD|DISK_TYPE|POOL_NAME|CEPH_HOST|CEPH_USER|CEPH_SECRET|BRIDGE_LIST|STATE|TOTAL|FREE|USED'

echo
echo "=== Ceph SYSTEM datastore ==="
onedatastore show 0 | grep -E \
  'ID|NAME|TYPE|DS_MAD|TM_MAD|DISK_TYPE|POOL_NAME|CEPH_HOST|CEPH_USER|CEPH_SECRET|BRIDGE_LIST|STATE|TOTAL|FREE|USED'
```

Expected:

```text
Ceph IMAGE datastore:
  ID=1
  TYPE=IMAGE
  DS_MAD=ceph
  TM_MAD=ceph
  DISK_TYPE=RBD
  POOL_NAME=one

Ceph SYSTEM datastore:
  ID=0
  TYPE=SYSTEM
  TM_MAD=ceph
  DISK_TYPE=RBD
  POOL_NAME=one
```

## 4. Helm Values

The chart repository includes a ready-to-adapt example values profile for this scenario:

```text
helm/opennebula-csi/examples/values-ceph-rbd-rwo-validation.yaml
```

Use it as a starting point and replace the OpenNebula XML-RPC endpoint, credentials secret, image tag, and Ceph `IMAGE` datastore ID. Do not use the Ceph `SYSTEM` datastore ID in the StorageClass.

Use the RWO profile from [Local RWO](csi_local_rwo#4-helm-values). The Ceph RBD entries are:

```yaml
storageClasses:
  - name: opennebula-ceph-rwo-ext4
    reclaimPolicy: Delete
    allowVolumeExpansion: true
    volumeBindingMode: WaitForFirstConsumer
    parameters: {datastoreIDs: "1", datastoreSelectionPolicy: ordered, fsType: ext4}
  - name: opennebula-ceph-rwo-xfs
    reclaimPolicy: Delete
    allowVolumeExpansion: true
    volumeBindingMode: WaitForFirstConsumer
    parameters: {datastoreIDs: "1", datastoreSelectionPolicy: ordered, fsType: xfs}
```

## 5. PVC and Writer Pod

```shell
export SC=opennebula-ceph-rwo-ext4
export PVC=patched-ceph-ext4
export POD=patched-ceph-ext4-writer
export TEST_ID=patched-ceph-rwo-ext4
```

For XFS:

```shell
export SC=opennebula-ceph-rwo-xfs
export PVC=patched-ceph-xfs
export POD=patched-ceph-xfs-writer
export TEST_ID=patched-ceph-rwo-xfs
```

Create the PVC and writer:

```shell
export VALIDATION_DIR="$HOME/csi-validation-artifacts/${TEST_ID}"
mkdir -p "$VALIDATION_DIR"

cat > "$VALIDATION_DIR/rwo-test.yaml" <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: ${PVC}, namespace: csi-validation}
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: ${SC}
  resources: {requests: {storage: 2Gi}}
---
apiVersion: v1
kind: Pod
metadata: {name: ${POD}, namespace: csi-validation}
spec:
  restartPolicy: Never
  containers:
    - name: writer
      image: busybox:1.36
      command: [sh, -c, 'set -eux; mount | grep /data; df -h /data; echo "${PVC}-probe-\$(date -Iseconds)" > /data/probe.txt; cat /data/probe.txt; sleep 3600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
EOF

kubectl apply -f "$VALIDATION_DIR/rwo-test.yaml"
kubectl -n csi-validation wait pod/"$POD" --for=condition=Ready --timeout=10m

export PV="$(kubectl -n csi-validation get pvc "$PVC" -o jsonpath='{.spec.volumeName}')"
export IMG="$(oneimage list | awk -v pv="$PV" '$0 ~ pv {print $1; exit}')"

kubectl -n csi-validation logs "$POD"
kubectl -n csi-validation describe pvc "$PVC"
kubectl get pv "$PV" -o yaml
oneimage show -x "$IMG"
```

## 6. Expansion

```shell
kubectl -n csi-validation patch pvc "$PVC" \
  --type merge \
  -p '{"spec":{"resources":{"requests":{"storage":"4Gi"}}}}'

for i in $(seq 1 30); do
  echo "=== expansion check $i ==="
  kubectl -n csi-validation get pvc "$PVC" -o wide || true
  kubectl -n csi-validation exec "$POD" -- \
    sh -c 'mount | grep /data; df -h /data; cat /data/probe.txt' || true
  sleep 10
done

oneimage show -x "$IMG" | grep -E \
  'CSI_REQUESTED_SIZE_BYTES|CSI_REQUESTED_SIZE_MB|CSI_EXPANDED_BY|CSI_EXPANDED_AT|<SIZE>'
```

Expected:

```text
PVC expands from 2Gi to 4Gi
Mounted filesystem remains expanded
Probe data persists
CSI requested-size metadata exists
```

## 7. Detach and Reattach

```shell
kubectl -n csi-validation delete pod "$POD" --wait=true

for i in $(seq 1 90); do
  echo "=== detach check $i ==="
  kubectl get volumeattachment -o wide || true
  if ! kubectl get volumeattachment 2>/dev/null | grep -q "$PV"; then
    echo "Detached."
    break
  fi
  sleep 10
done

cat > "$VALIDATION_DIR/rwo-reader.yaml" <<EOF
apiVersion: v1
kind: Pod
metadata: {name: ${PVC}-reader, namespace: csi-validation}
spec:
  restartPolicy: Never
  containers:
    - name: reader
      image: busybox:1.36
      command: [sh, -c, 'set -eux; mount | grep /data; df -h /data; cat /data/probe.txt; sleep 600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
EOF

kubectl apply -f "$VALIDATION_DIR/rwo-reader.yaml"
kubectl -n csi-validation wait pod/"${PVC}-reader" --for=condition=Ready --timeout=10m
kubectl -n csi-validation exec "${PVC}-reader" -- \
  sh -c 'mount | grep /data; df -h /data; cat /data/probe.txt'
```

Capture the canonical size:

```shell
oneimage show -x "$IMG" | grep -E \
  'CSI_REQUESTED_SIZE_BYTES|CSI_REQUESTED_SIZE_MB|CSI_EXPANDED_BY|CSI_EXPANDED_AT|<SIZE>'
```

Expected:

```text
Mounted filesystem remains expanded after reattach
Probe data persists
CSI requested-size metadata is present
OpenNebula canonical <SIZE> updated to 4096
```

## 8. Expected Result

```text
PVC expanded from 2Gi to 4Gi
Mounted filesystem remained expanded after reattach
Probe data persisted
CSI requested-size metadata was present
OpenNebula canonical <SIZE> updated to 4096
```

Ceph RBD validates backend compatibility but does not reproduce the local `IMAGE` datastore stale-size issue.

Ceph RBD is backed by shared or remote storage. Volumes can be reattached across nodes through the CSI/OpenNebula detach and attach flow, subject to attachment state, node health, controller reconciliation, and backend availability. This is not unconditional or instantaneous Kubernetes failover.

## 9. Cleanup

```shell
kubectl -n csi-validation delete pod --all --ignore-not-found
kubectl -n csi-validation delete pvc "$PVC" --ignore-not-found --wait=false
kubectl -n csi-validation get pvc "$PVC" || true
kubectl get pv "$PV" || true
oneimage show "$IMG" || true
```

Expected:

```text
PVC removed
PV removed
OpenNebula image removed
```

For known errors, see [Troubleshooting](csi_troubleshooting).
