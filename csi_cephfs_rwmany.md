# CephFS FILE Datastore RWMany

## 1. Overview and Validated Scope

This runbook validates dynamic CephFS `FILE` datastore RWMany volumes:

```text
StorageClass: opennebula-cephfs-rwm
Datastore ID: 105
Backend:       CephFS FILE datastore
Mounter:       ceph-fuse
```

The validation profile uses `snapshotter.enabled=false`. `csi-snapshotter` is not needed for this scenario.

Validation covers dynamic provisioning, simultaneous shared mounts, cross-pod writes, expansion from `2Gi` to `4Gi`, pod churn, remount persistence, reader writeback, subvolume creation, and cleanup.

## 2. Prerequisites

Use target-environment credentials. The following IPs are validation-lab examples, not defaults:

```shell
set -euo pipefail
export NAMESPACE=csi-validation
export CSI_NS=kube-system
export RELEASE=opennebula-csi
export IMAGE_REPOSITORY="ghcr.io/javierpalomarestorrecilla/opennebula-csi"
export IMAGE_TAG="v0.5.15-expand-metadata-65281a3"
export ONE_XMLRPC="http://192.168.150.1:2633/RPC2" # Validation-lab example.
export CEPH_HOST="172.20.0.86"                    # Validation-lab example.
export CEPHFS_FILE_DS_ID=105
export CEPHFS_NAME=cephfs
export CEPHFS_SUBVOLUME_GROUP=csi
```

`ONE_XMLRPC` and `CEPH_HOST` may be different. `CEPH_HOST` must be reachable from Kubernetes controller and node pods.

Clean any previous smoke-test resources:

```shell
export PVC=cephfs-rwm-smoke
export OLD_PV=""

if kubectl -n "$NAMESPACE" get pvc "$PVC" >/dev/null 2>&1; then
  export OLD_PV="$(kubectl -n "$NAMESPACE" get pvc "$PVC" -o jsonpath='{.spec.volumeName}')"
fi

kubectl -n "$NAMESPACE" delete pod \
  cephfs-rwm-writer-a cephfs-rwm-writer-b cephfs-rwm-writer-c cephfs-rwm-reader \
  --ignore-not-found --wait=false
kubectl -n "$NAMESPACE" delete pvc "$PVC" --ignore-not-found --wait=false
```

## 3. CephFS Backend Verification

```shell
ceph fs ls
ceph fs status
ceph mds stat
ceph mon dump
ceph osd pool ls detail | grep -Ei 'cephfs|metadata|data' || true

ceph fs subvolumegroup create cephfs csi || true
ceph fs subvolumegroup ls cephfs
```

Expected:

```text
[
    {
        "name": "csi"
    }
]
```

## 4. CephFS Datastore Configuration

```shell
cat > /tmp/cephfs-rwm-validation-ds.conf <<EOF
NAME = "cephfs-rwm-validation"
TYPE = "FILE_DS"
DS_MAD = "fs"
TM_MAD = "local"
SPARKAI_CSI_SHARE_BACKEND = "cephfs"
SPARKAI_CSI_CEPHFS_FS_NAME = "cephfs"
SPARKAI_CSI_CEPHFS_ROOT_PATH = "/"
SPARKAI_CSI_CEPHFS_SUBVOLUME_GROUP = "csi"
CEPH_HOST = "${CEPH_HOST}"
EOF

onedatastore create /tmp/cephfs-rwm-validation-ds.conf || true
onedatastore show "$CEPHFS_FILE_DS_ID" | grep -E \
  'ID|NAME|TYPE|CEPH_HOST|SPARKAI_CSI_SHARE_BACKEND|SPARKAI_CSI_CEPHFS|STATE'

echo "Mount options line should be absent:"
onedatastore show "$CEPHFS_FILE_DS_ID" \
  | grep 'SPARKAI_CSI_CEPHFS_MOUNT_OPTIONS' || true
```

Expected:

```text
ID: 105
TYPE: FILE
DS_MAD: fs
TM_MAD: local
SPARKAI_CSI_SHARE_BACKEND="cephfs"
SPARKAI_CSI_CEPHFS_FS_NAME="cephfs"
SPARKAI_CSI_CEPHFS_ROOT_PATH="/"
SPARKAI_CSI_CEPHFS_SUBVOLUME_GROUP="csi"
CEPH_HOST="172.20.0.86"
SPARKAI_CSI_CEPHFS_MOUNT_OPTIONS absent
```

The `172.20.0.86` value is a validation-lab example, not a default. Set `CEPH_HOST` to a Ceph monitor address reachable from the Kubernetes controller and node pods.

The validated mounter was `ceph-fuse`. Do not set:

```text
SPARKAI_CSI_CEPHFS_MOUNT_OPTIONS="defaults"
```

`ceph-fuse` rejects that value. See [Troubleshooting](csi_troubleshooting).

## 5. Ceph Auth and Kubernetes Secrets

Dynamic CephFS subvolume provisioning requires manager caps:

```shell
ceph auth caps client.opennebula-cephfs \
  mon 'allow r' \
  mgr 'allow rw' \
  mds 'allow rw fsname=cephfs' \
  osd 'allow rw tag cephfs data=cephfs'

ceph auth get client.opennebula-cephfs
```

Expected:

```text
caps mon = "allow r"
caps mgr = "allow rw"
caps mds = "allow rw fsname=cephfs"
caps osd = "allow rw tag cephfs data=cephfs"
```

Only as a temporary validation fallback while diagnosing manager permissions:

```shell
ceph auth caps client.opennebula-cephfs \
  mon 'allow r' \
  mgr 'allow *' \
  mds 'allow rw fsname=cephfs' \
  osd 'allow rw tag cephfs data=cephfs'
```

Create secrets without writing key values into documentation:

```shell
export CEPHFS_USER_ID="opennebula-cephfs"
export CEPHFS_USER_KEY="$(ceph auth get-key client.opennebula-cephfs)"

kubectl -n "$CSI_NS" create secret generic cephfs-provisioner \
  --from-literal=adminID="$CEPHFS_USER_ID" \
  --from-literal=adminKey="$CEPHFS_USER_KEY" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n "$CSI_NS" create secret generic cephfs-node-stage \
  --from-literal=userID="$CEPHFS_USER_ID" \
  --from-literal=userKey="$CEPHFS_USER_KEY" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n "$CSI_NS" get secret cephfs-provisioner \
  -o jsonpath='{.data.adminID}' | base64 -d | awk '{print "adminID="$0}'
kubectl -n "$CSI_NS" get secret cephfs-provisioner \
  -o jsonpath='{.data.adminKey}' | base64 -d | awk '{print "adminKey_present="($0!="" ? "yes" : "no")}'
kubectl -n "$CSI_NS" get secret cephfs-node-stage \
  -o jsonpath='{.data.userID}' | base64 -d | awk '{print "userID="$0}'
kubectl -n "$CSI_NS" get secret cephfs-node-stage \
  -o jsonpath='{.data.userKey}' | base64 -d | awk '{print "userKey_present="($0!="" ? "yes" : "no")}'
```

## 6. Helm Values

The chart repository includes a ready-to-adapt example values profile for this scenario:

```text
helm/opennebula-csi/examples/values-cephfs-rwmany-validation.yaml
```

Use it as a starting point and replace the OpenNebula XML-RPC endpoint, credentials secret, image tag, CephFS `FILE` datastore ID, CephFS subvolume group, and secret namespace if they differ in the target environment.

```shell
cat > /tmp/values-csi-patched-rwm-cephfs.yaml <<EOF
oneApiEndpoint: "${ONE_XMLRPC}"
credentials:
  existingSecret: {name: "opennebula-csi-auth", key: "credentials"}
image:
  repository: "${IMAGE_REPOSITORY}"
  tag: "${IMAGE_TAG}"
  pullPolicy: "Always"
driver:
  logLevel: 5
  defaultDatastores: ["${CEPHFS_FILE_DS_ID}"]
  datastoreSelectionPolicy: "ordered"
  allowedDatastoreTypes: ["cephfs"]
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
snapshotter: {enabled: false}
storageClasses:
  - name: opennebula-cephfs-rwm
    reclaimPolicy: Delete
    allowVolumeExpansion: true
    volumeBindingMode: Immediate
    parameters:
      datastoreIDs: "${CEPHFS_FILE_DS_ID}"
      datastoreSelectionPolicy: ordered
      sharedFilesystemSubvolumeGroup: "${CEPHFS_SUBVOLUME_GROUP}"
      cephfsMounter: "fuse"
      csi.storage.k8s.io/provisioner-secret-name: cephfs-provisioner
      csi.storage.k8s.io/provisioner-secret-namespace: ${CSI_NS}
      csi.storage.k8s.io/controller-expand-secret-name: cephfs-provisioner
      csi.storage.k8s.io/controller-expand-secret-namespace: ${CSI_NS}
      csi.storage.k8s.io/node-stage-secret-name: cephfs-node-stage
      csi.storage.k8s.io/node-stage-secret-namespace: ${CSI_NS}
EOF

helm upgrade --install "$RELEASE" ./helm/opennebula-csi \
  --namespace "$CSI_NS" \
  --create-namespace \
  --values /tmp/values-csi-patched-rwm-cephfs.yaml

kubectl -n "$CSI_NS" rollout status statefulset/opennebula-csi-controller --timeout=10m
kubectl -n "$CSI_NS" rollout status daemonset/opennebula-csi-node --timeout=10m

kubectl -n "$CSI_NS" get pod opennebula-csi-controller-0 \
  -o jsonpath='{range .spec.containers[?(@.name=="opennebula-csi")].env[*]}{.name}={"value="}{.value}{" valueFrom="}{.valueFrom.secretKeyRef.name}{"/"}{.valueFrom.secretKeyRef.key}{"\n"}{end}' \
  | grep -E 'ONE_XMLRPC|ONE_AUTH|ONE_CSI_DEFAULT_DATASTORES|ONE_CSI_ALLOWED_DATASTORE_TYPES|ONE_CSI_FEATURE_GATES'
```

Expected:

```text
ONE_XMLRPC=http://192.168.150.1:2633/RPC2
ONE_CSI_DEFAULT_DATASTORES=105
ONE_CSI_ALLOWED_DATASTORE_TYPES=cephfs
5 controller containers are expected because snapshotter.enabled=false
```

## 7. PVC and Writer Pods

```shell
export PVC=cephfs-rwm-smoke
export SC=opennebula-cephfs-rwm
export VALIDATION_DIR="$HOME/csi-validation-artifacts/cephfs-rwm-clean-retest"
mkdir -p "$VALIDATION_DIR"

cat > "$VALIDATION_DIR/cephfs-rwm.yaml" <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: ${PVC}, namespace: ${NAMESPACE}}
spec:
  accessModes: [ReadWriteMany]
  storageClassName: ${SC}
  resources: {requests: {storage: 2Gi}}
---
apiVersion: v1
kind: Pod
metadata: {name: cephfs-rwm-writer-a, namespace: ${NAMESPACE}}
spec:
  containers:
    - name: writer-a
      image: busybox:1.36
      command: [sh, -c, 'echo "writer-a pod=\$(hostname)" | tee /data/from-a.txt; echo "writer-a initial append" >> /data/shared-log.txt; mount | grep /data; df -h /data; sleep 3600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
---
apiVersion: v1
kind: Pod
metadata: {name: cephfs-rwm-writer-b, namespace: ${NAMESPACE}}
spec:
  containers:
    - name: writer-b
      image: busybox:1.36
      command: [sh, -c, 'echo "writer-b pod=\$(hostname)" | tee /data/from-b.txt; echo "writer-b initial append" >> /data/shared-log.txt; mount | grep /data; df -h /data; sleep 3600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
EOF

kubectl apply -f "$VALIDATION_DIR/cephfs-rwm.yaml"
kubectl -n "$NAMESPACE" wait pvc/"$PVC" --for=jsonpath='{.status.phase}'=Bound --timeout=10m
kubectl -n "$NAMESPACE" wait pod/cephfs-rwm-writer-a --for=condition=Ready --timeout=10m
kubectl -n "$NAMESPACE" wait pod/cephfs-rwm-writer-b --for=condition=Ready --timeout=10m

export PV="$(kubectl -n "$NAMESPACE" get pvc "$PVC" -o jsonpath='{.spec.volumeName}')"

kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-a -- \
  sh -c 'mount | grep /data; df -h /data; cat /data/from-a.txt /data/from-b.txt /data/shared-log.txt'
kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-b -- \
  sh -c 'mount | grep /data; df -h /data; cat /data/from-a.txt /data/from-b.txt /data/shared-log.txt'
```

Expected:

```text
PVC Bound at 2Gi
Both pods Running
Both pods mount /data as fuse.ceph-fuse
Both pods can read writer-a and writer-b files
```

## 8. Expansion

```shell
kubectl -n "$NAMESPACE" patch pvc "$PVC" \
  --type merge \
  -p '{"spec":{"resources":{"requests":{"storage":"4Gi"}}}}'

for i in $(seq 1 40); do
  echo "=== expansion check $i ==="
  kubectl -n "$NAMESPACE" get pvc "$PVC" -o wide || true
  kubectl -n "$NAMESPACE" describe pvc "$PVC" \
    | grep -E 'ExternalExpanding|Resizing|VolumeResizeSuccessful|NodeResizeError|FileSystemResize|Warning|Error|Failed|capacity|storage' || true
  kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-a -- sh -c 'df -h /data; cat /data/shared-log.txt' || true
  kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-b -- sh -c 'df -h /data; cat /data/shared-log.txt' || true
  if kubectl -n "$NAMESPACE" get pvc "$PVC" -o jsonpath='{.status.capacity.storage}' | grep -q '^4Gi$'; then
    echo "PVC status capacity is 4Gi."
    break
  fi
  sleep 10
done
```

Expected:

```text
PVC/PV capacity becomes 4Gi
Both mounted pods observe ceph-fuse 4.0G
Both pods still share data
```

Known limitation:

```text
Kubernetes may emit NodeResizeError because CephFS shared filesystem node expansion is not implemented in the node expansion path. Controller-side expansion still succeeds, PVC/PV capacity becomes 4Gi, and mounted CephFS clients observe 4.0G.
```

See [Troubleshooting](csi_troubleshooting).

## 9. Pod Churn and Remount Persistence

```shell
kubectl -n "$NAMESPACE" delete pod cephfs-rwm-writer-a --wait=true

kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-b -- \
  sh -c 'echo "writer-b after writer-a delete" >> /data/shared-log.txt; df -h /data; cat /data/from-a.txt /data/from-b.txt /data/shared-log.txt'

cat > "$VALIDATION_DIR/writer-c.yaml" <<EOF
apiVersion: v1
kind: Pod
metadata: {name: cephfs-rwm-writer-c, namespace: ${NAMESPACE}}
spec:
  restartPolicy: Never
  containers:
    - name: writer-c
      image: busybox:1.36
      command: [sh, -c, 'echo "writer-c pod=\$(hostname)" | tee /data/from-c.txt; echo "writer-c append" >> /data/shared-log.txt; mount | grep /data; df -h /data; sleep 3600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
EOF

kubectl apply -f "$VALIDATION_DIR/writer-c.yaml"
kubectl -n "$NAMESPACE" wait pod/cephfs-rwm-writer-c --for=condition=Ready --timeout=10m
kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-b -- \
  sh -c 'df -h /data; cat /data/from-a.txt /data/from-b.txt /data/from-c.txt /data/shared-log.txt'
kubectl -n "$NAMESPACE" exec cephfs-rwm-writer-c -- \
  sh -c 'df -h /data; cat /data/from-a.txt /data/from-b.txt /data/from-c.txt /data/shared-log.txt'
```

Expected:

```text
Writer B remains mounted after writer A is deleted
Replacement writer C mounts successfully
Writers B and C read the shared A, B, and C files
Mounted filesystem remains 4.0G
```

## 10. Reader Writeback

```shell
kubectl -n "$NAMESPACE" delete pod cephfs-rwm-writer-b cephfs-rwm-writer-c \
  --wait=true --ignore-not-found

cat > "$VALIDATION_DIR/reader.yaml" <<EOF
apiVersion: v1
kind: Pod
metadata: {name: cephfs-rwm-reader, namespace: ${NAMESPACE}}
spec:
  restartPolicy: Never
  containers:
    - name: reader
      image: busybox:1.36
      command: [sh, -c, 'mount | grep /data; df -h /data; cat /data/from-a.txt /data/from-b.txt /data/from-c.txt /data/shared-log.txt; echo "reader verified remount" >> /data/shared-log.txt; sleep 600']
      volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, persistentVolumeClaim: {claimName: ${PVC}}}]
EOF

kubectl apply -f "$VALIDATION_DIR/reader.yaml"
kubectl -n "$NAMESPACE" wait pod/cephfs-rwm-reader --for=condition=Ready --timeout=10m
kubectl -n "$NAMESPACE" exec cephfs-rwm-reader -- \
  sh -c 'df -h /data; cat /data/from-a.txt /data/from-b.txt /data/from-c.txt /data/shared-log.txt; echo "reader verified remount" >> /data/shared-log.txt'
```

Expected:

```text
Fresh reader mounts after both writers are deleted
Reader sees writer-a, writer-b, and writer-c files
Reader sees the 4.0G filesystem
Reader writeback succeeds
```

## 11. Final Verdict

Capture the PVC, PV backend hints, and CephFS subvolumes:

```shell
echo "=== PVC ==="
kubectl -n "$NAMESPACE" get pvc "$PVC" -o wide

echo "=== PV backend hints ==="
kubectl get pv "$PV" -o yaml | grep -Ei \
  'volumeHandle|cephfs|subvolume|datastore|backend|share|path|volumeAttributes|nodeStageSecretRef|controllerExpandSecretRef' || true

echo "=== CephFS subvolumes ==="
ceph fs subvolume ls "$CEPHFS_NAME" --group_name "$CEPHFS_SUBVOLUME_GROUP" || true
```

Expected verdict:

```text
Dynamic provisioning: PASS
RWX shared mounting: PASS
Cross-pod shared writes: PASS
Expansion 2Gi -> 4Gi: PASS
Mounted pods observe 4.0G after expansion: PASS
Pod churn with one writer deleted: PASS
Replacement writer remount/read/write: PASS
Fresh reader remount after all writers deleted: PASS
Reader writeback after remount: PASS
PV/PVC backend metadata: PASS
CephFS subvolume creation: PASS
Cleanup: PASS
```

## 12. Cleanup

```shell
kubectl -n "$NAMESPACE" delete pod \
  cephfs-rwm-writer-a cephfs-rwm-writer-b cephfs-rwm-writer-c cephfs-rwm-reader \
  --ignore-not-found --wait=true

kubectl -n "$NAMESPACE" delete pvc "$PVC" --ignore-not-found --wait=false

for i in $(seq 1 90); do
  kubectl -n "$NAMESPACE" get pvc "$PVC" || true
  kubectl get pv "$PV" || true
  ceph fs subvolume ls "$CEPHFS_NAME" --group_name "$CEPHFS_SUBVOLUME_GROUP" || true
  if ! kubectl -n "$NAMESPACE" get pvc "$PVC" >/dev/null 2>&1 \
     && ! kubectl get pv "$PV" >/dev/null 2>&1; then
    echo "PASS: Kubernetes PVC/PV cleaned up."
    break
  fi
  sleep 10
done
```
