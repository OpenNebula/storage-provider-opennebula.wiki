# Storage Backends

The OpenNebula CSI driver provisions volumes from explicitly configured OpenNebula datastores. Use a separate StorageClass for each backend path.

| Backend | Datastore type | Access mode | Use case | Setup and validation |
|---|---|---:|---|---|
| Local disk | `IMAGE` | RWO | Placement-sensitive attached persistent disk | [Local RWO](csi_local_rwo) |
| Ceph RBD | `IMAGE` | RWO | Shared or remote block storage attached through the CSI/OpenNebula flow | [Ceph RBD RWO](csi_ceph_rbd_rwo) |
| CephFS | `FILE` | RWMany | Shared filesystem mounted by multiple pods | [CephFS RWMany](csi_cephfs_rwmany) |

Each backend page includes system preparation, datastore creation or verification, Helm values, StorageClass configuration, validation commands, expected outputs, operational notes, cleanup, and troubleshooting links.
