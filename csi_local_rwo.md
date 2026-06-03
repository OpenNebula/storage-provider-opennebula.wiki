# Local IMAGE Datastore RWO

## 1. Overview and Validated Scope

This runbook validates local OpenNebula `IMAGE` datastore RWO volumes for ext4 and XFS:

```text
StorageClasses: opennebula-local-rwo-ext4, opennebula-local-rwo-xfs
Datastore ID:   100
Backend:        local IMAGE datastore
Image:          ghcr.io/javierpalomarestorrecilla/opennebula-csi:v0.5.15-expand-metadata-65281a3
```

The flow expands a PVC from `2Gi` to `4Gi`, captures CSI requested-size metadata, detaches the writer, attaches a reader, and verifies expanded capacity and probe-data persistence.

## 2. Prerequisites

Use environment-specific credentials. The validation namespace and CSI namespace were:

```shell
set -euo pipefail
export NAMESPACE=csi-validation
export CSI_NS=kube-system
export RELEASE=opennebula-csi
export IMAGE_REPOSITORY="ghcr.io/javierpalomarestorrecilla/opennebula-csi"
export IMAGE_TAG="v0.5.15-expand-metadata-65281a3"
export ONE_XMLRPC="http://192.168.150.1:2633/RPC2" # Validation-lab example only.

kubectl get ns "$NAMESPACE" || kubectl create namespace "$NAMESPACE"

kubectl -n "$CSI_NS" create secret generic opennebula-csi-auth \
  --from-literal=credentials='<OPENNEBULA_USER>:<OPENNEBULA_PASSWORD>' \
  --dry-run=client -o yaml | kubectl apply -f -
```

Replace the placeholder credential and the validation-lab XML-RPC address.

## 3. Datastore Verification

Create the local `IMAGE` datastore if it does not exist:

```shell
cat > /tmp/local-image-validation-ds.conf <<'EOF'
NAME = "local-image-validation"
TYPE = "IMAGE_DS"
DS_MAD = "fs"
TM_MAD = "local"
DISK_TYPE = "FILE"
SAFE_DIRS = "/var/tmp /tmp"
RESTRICTED_DIRS = "/"
PERSISTENT_SNAPSHOTS = "YES"
ALLOW_ORPHANS = "FORMAT"
EOF

onedatastore create /tmp/local-image-validation-ds.conf || true

export LOCAL_IMAGE_DS_ID="$(
  onedatastore list | awk '$2 == "local-image-validation" {print $1; exit}'
)"

echo "LOCAL_IMAGE_DS_ID=$LOCAL_IMAGE_DS_ID"
onedatastore show "$LOCAL_IMAGE_DS_ID"
```

Expected:

```text
LOCAL_IMAGE_DS_ID=100
TYPE: IMAGE
DS_MAD: fs
TM_MAD: local
DISK_TYPE: FILE
```

## CSI Runtime Requirement

The CSI runtime image needs `e2fsprogs-extra` for ext4 resize tooling. The patched image added:

```dockerfile
RUN apk add --no-cache ceph-common ceph-fuse e2fsprogs e2fsprogs-extra xfsprogs xfsprogs-extra util-linux udev
```

Keep this package when rebuilding the runtime image.

## 4. Helm Values

The chart repository includes a ready-to-adapt example values profile for this scenario:

```text
helm/opennebula-csi/examples/values-local-rwo-validation.yaml
```

Use it as a starting point and replace the OpenNebula XML-RPC endpoint, credentials secret, image tag, and local `IMAGE` datastore ID for the target environment.

The RWO profile includes local and Ceph RBD StorageClasses so the same flow can validate both paths:

```shell
cat > /tmp/values-csi-patched-rwo.yaml <<EOF
oneApiEndpoint: "${ONE_XMLRPC}"
credentials:
  existingSecret:
    name: "opennebula-csi-auth"
    key: "credentials"
image:
  repository: "${IMAGE_REPOSITORY}"
  tag: "${IMAGE_TAG}"
  pullPolicy: "Always"
driver:
  logLevel: 5
  defaultDatastores: ["100", "1"]
  datastoreSelectionPolicy: "ordered"
  allowedDatastoreTypes: ["local", "ceph"]
featureGates:
  compatibilityAwareSelection: true
  detachedDiskExpansion: true
  cephfsExpansion: true
  cephfsSnapshots: false
  cephfsClones: false
  cephfsSelfHealing: false
  cephfsPersistentRecovery: true
  cephfsKernelMounts: false
  localRWOStaleMountRecovery: false
  topologyAccessibility: false
snapshotter:
  enabled: false
storageClasses:
  - name: opennebula-local-rwo-ext4
    reclaimPolicy: Delete
    allowVolumeExpansion: true
    volumeBindingMode: WaitForFirstConsumer
    parameters: {datastoreIDs: "100", datastoreSelectionPolicy: ordered, fsType: ext4}
  - name: opennebula-local-rwo-xfs
    reclaimPolicy: Delete
    allowVolumeExpansion: true
    volumeBindingMode: WaitForFirstConsumer
    parameters: {datastoreIDs: "100", datastoreSelectionPolicy: ordered, fsType: xfs}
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
EOF

helm upgrade --install "$RELEASE" ./helm/opennebula-csi \
  --namespace "$CSI_NS" \
  --create-namespace \
  --values /tmp/values-csi-patched-rwo.yaml
```

Run the Helm command from the driver repository checkout.

## 5. PVC and Writer Pod

For ext4:

```shell
export SC=opennebula-local-rwo-ext4
export PVC=patched-local-ext4
export POD=patched-local-ext4-writer
export TEST_ID=patched-local-rwo-ext4
```

For XFS, use:

```shell
export SC=opennebula-local-rwo-xfs
export PVC=patched-local-xfs
export POD=patched-local-xfs-writer
export TEST_ID=patched-local-rwo-xfs
```

Create the PVC and writer:

```shell
export VALIDATION_DIR="$HOME/csi-validation-artifacts/${TEST_ID}"
mkdir -p "$VALIDATION_DIR"

cat > "$VALIDATION_DIR/rwo-test.yaml" <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: ${PVC}, namespace: ${NAMESPACE}}
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: ${SC}
  resources: {requests: {storage: 2Gi}}
---
apiVersion: v1
kind: Pod
metadata: {name: ${POD}, namespace: ${NAMESPACE}}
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
kubectl -n "$NAMESPACE" wait pod/"$POD" --for=condition=Ready --timeout=10m

export PV="$(kubectl -n "$NAMESPACE" get pvc "$PVC" -o jsonpath='{.spec.volumeName}')"
export IMG="$(oneimage list | awk -v pv="$PV" '$0 ~ pv {print $1; exit}')"
export NODE="$(kubectl -n "$NAMESPACE" get pod "$POD" -o jsonpath='{.spec.nodeName}')"
export VM_ID="$(onevm list | awk -v n="$NODE" '$0 ~ n {print $1; exit}')"

kubectl -n "$NAMESPACE" logs "$POD"
kubectl -n "$NAMESPACE" describe pvc "$PVC"
kubectl get pv "$PV" -o yaml
oneimage show -x "$IMG"
onevm show "$VM_ID"
```

Expected initial state:

```text
PVC Bound at 2Gi
Writer pod Ready
/data mounted
probe.txt contains the writer probe value
```

## 6. Expansion

```shell
kubectl -n "$NAMESPACE" patch pvc "$PVC" \
  --type merge \
  -p '{"spec":{"resources":{"requests":{"storage":"4Gi"}}}}'

for i in $(seq 1 30); do
  echo "=== expansion check $i ==="
  kubectl -n "$NAMESPACE" get pvc "$PVC" -o wide || true
  kubectl -n "$NAMESPACE" exec "$POD" -- \
    sh -c 'mount | grep /data; df -h /data; cat /data/probe.txt' || true
  sleep 10
done
```

Expected:

```text
PVC capacity: 4Gi
Mounted filesystem: approximately 3.9G / 4.0G
Probe data remains readable
```

## 7. Metadata and Stale-Size Verification

```shell
oneimage show -x "$IMG" > "$VALIDATION_DIR/oneimage-after-expand.xml"

grep -E \
  'CSI_REQUESTED_SIZE_BYTES|CSI_REQUESTED_SIZE_MB|CSI_EXPANDED_BY|CSI_EXPANDED_AT|<SIZE>' \
  "$VALIDATION_DIR/oneimage-after-expand.xml"
```

Observed during validation:

```text
<SIZE>2048</SIZE>
CSI_EXPANDED_BY="csi.opennebula.io"
CSI_REQUESTED_SIZE_BYTES="4294967296"
CSI_REQUESTED_SIZE_MB="4096"
CSI_EXPANDED_AT="<timestamp>"
```

The canonical OpenNebula image `<SIZE>` may remain stale after local expansion. It did remain stale at `2048` MiB in this validation. See [Troubleshooting](csi_troubleshooting).

## 8. Detach and Reattach

```shell
kubectl -n "$NAMESPACE" delete pod "$POD" --wait=true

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
metadata: {name: ${PVC}-reader, namespace: ${NAMESPACE}}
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
kubectl -n "$NAMESPACE" wait pod/"${PVC}-reader" --for=condition=Ready --timeout=10m
kubectl -n "$NAMESPACE" exec "${PVC}-reader" -- \
  sh -c 'mount | grep /data; df -h /data; cat /data/probe.txt'
```

## 9. Expected Result

```text
PVC capacity: 4Gi
Mounted filesystem: approximately 3.9G / 4.0G
OpenNebula image canonical size: <SIZE>2048</SIZE>
CSI requested-size metadata: 4096 MiB
After detach and reattach, the reader pod still observed the expanded filesystem and preserved data.
```

This validates the attach-time restore path. The driver resolves:

```text
effective_size = max(OpenNebula canonical image size, CSI requested size)
```

Detached local persistent-disk expansion is intentionally rejected. Expand local persistent disks while attached.

## Important Notes

The canonical OpenNebula image `<SIZE>` may remain stale after expansion. It remained at `2048` MiB during this validation, but this is not an unconditional outcome for every local expansion.

The volume is placement-sensitive because the datastore is local. Do not describe local `IMAGE` datastore volumes as generally portable across nodes.

For known errors, see [Troubleshooting](csi_troubleshooting).

## 10. Cleanup

```shell
kubectl -n "$NAMESPACE" delete pod --all --ignore-not-found
kubectl -n "$NAMESPACE" delete pvc "$PVC" --ignore-not-found --wait=false
kubectl -n "$NAMESPACE" get pvc "$PVC" || true
kubectl get pv "$PV" || true
oneimage show "$IMG" || true
```

Expected:

```text
PVC removed
PV removed
OpenNebula image removed
```
