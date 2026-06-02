# CephFS RWMany

CephFS RWMany uses an OpenNebula `FILE` datastore configured for the shared-filesystem path. Validation covered dynamic provisioning, simultaneous `ReadWriteMany` mounts, cross-pod shared writes, expansion, pod churn, remount persistence, reader writeback, CephFS subvolume creation, and cleanup.

## Datastore Attributes

Configure a CephFS `FILE` datastore with:

```text
NAME = "cephfs-rwmany"
TYPE = "FILE_DS"
DS_MAD = "fs"
TM_MAD = "local"
SPARKAI_CSI_SHARE_BACKEND="cephfs"
SPARKAI_CSI_CEPHFS_FS_NAME="cephfs"
SPARKAI_CSI_CEPHFS_ROOT_PATH="/kubernetes"
SPARKAI_CSI_CEPHFS_SUBVOLUME_GROUP="csi"
CEPH_HOST="<REACHABLE_CEPH_MONITOR_IP>"
```

`CEPH_HOST` must be a Ceph monitor IP or endpoint reachable from Kubernetes controller and node pods. Do not assume it is the same address as `ONE_XMLRPC`.

Confirm the resulting datastore before provisioning:

```shell
onedatastore show <CEPHFS_FILE_DS_ID>
```

Do not set:

```text
SPARKAI_CSI_CEPHFS_MOUNT_OPTIONS="defaults"
```

The `ceph-fuse` client rejects the `defaults` option.

## Ceph Client Caps

The CephFS provisioning identity needs caps for subvolume lifecycle operations:

```shell
ceph auth caps client.opennebula-cephfs \
  mon 'allow r' \
  mgr 'allow rw' \
  mds 'allow rw fsname=cephfs' \
  osd 'allow rw tag cephfs data=cephfs'
```

A temporary validation fallback may use broader manager caps while diagnosing permissions. Do not use broader caps as the default production recommendation.

## Kubernetes Secrets

Create separate secrets for controller provisioning and node staging:

```text
cephfs-provisioner
cephfs-node-stage
```

The provisioner secret contains `adminID` and `adminKey`. The node-stage secret contains `userID` and `userKey`.

Reference them from the StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: opennebula-cephfs-rwmany
provisioner: csi.opennebula.io
allowVolumeExpansion: true
parameters:
  datastoreIDs: "105"
  csi.storage.k8s.io/provisioner-secret-name: cephfs-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: kube-system
  csi.storage.k8s.io/controller-expand-secret-name: cephfs-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: kube-system
  csi.storage.k8s.io/node-stage-secret-name: cephfs-node-stage
  csi.storage.k8s.io/node-stage-secret-namespace: kube-system
```

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-data
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: opennebula-cephfs-rwmany
  resources:
    requests:
      storage: 2Gi
```

## Expansion Caveat

CephFS RWMany controller-side expansion was validated. Kubernetes may emit:

```text
NodeResizeError: CephFS shared filesystem expansion is not supported
```

Node-side expansion is not implemented for this shared-filesystem path. In validation, controller-side expansion succeeded, PVC/PV capacity became `4Gi`, and mounted CephFS clients observed `4.0G`.
