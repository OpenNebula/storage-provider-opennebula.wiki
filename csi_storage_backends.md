# Storage Backends

The OpenNebula CSI driver provisions volumes from explicitly configured OpenNebula datastores. Use a separate StorageClass for each backend path.

| Backend | Datastore type | Access mode | Use case |
|---|---|---:|---|
| Local disk | `IMAGE` | RWO | Node-sensitive attached persistent disk |
| Ceph RBD | `IMAGE` | RWO | Shared/remote storage. Volumes can be reattached across nodes through the CSI/OpenNebula attach flow |
| CephFS | `FILE` | RWMany | Shared filesystem mounted by multiple pods |

## Local IMAGE Datastore

A local RWO StorageClass points to an OpenNebula local `IMAGE` datastore:

```text
NAME = "local-image-validation"
TYPE = "IMAGE_DS"
DS_MAD = "fs"
TM_MAD = "local"
DISK_TYPE = "FILE"
```

Confirm the datastore with:

```shell
onedatastore show <LOCAL_IMAGE_DS_ID>
```

Then create a StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: opennebula-local-rwo
provisioner: csi.opennebula.io
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
parameters:
  datastoreIDs: "100"
  fsType: ext4
```

Use `xfs` instead of `ext4` when XFS is required. See [Local RWO Expansion](csi_local_rwo_expansion) for the validated resize and reattach behavior.

## Ceph RBD IMAGE Datastore

A Ceph RBD RWO StorageClass points to the Ceph `IMAGE` datastore, not to the `SYSTEM` datastore:

```text
TYPE = "IMAGE_DS"
DS_MAD = "ceph"
TM_MAD = "ceph"
DISK_TYPE = "RBD"
POOL_NAME = "one"
CEPH_HOST = "<REACHABLE_CEPH_MONITOR_IP>"
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: opennebula-ceph-rwo
provisioner: csi.opennebula.io
allowVolumeExpansion: true
parameters:
  datastoreIDs: "1"
  fsType: ext4
```

OpenNebula uses the corresponding system datastore for VM disk attachment internally. See [Ceph RBD RWO](csi_ceph_rbd_rwo).

## CephFS FILE Datastore

CephFS RWMany uses a CephFS-enabled OpenNebula `FILE` datastore and standard CSI secret references:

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

See [CephFS RWMany](csi_cephfs_rwmany) for datastore attributes, Ceph caps, secrets, and operational notes.
