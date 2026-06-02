# Ceph RBD RWO

Ceph RBD-backed RWO volumes use an OpenNebula Ceph `IMAGE` datastore. The StorageClass points to the `IMAGE` datastore, not the Ceph `SYSTEM` datastore.

Example StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: opennebula-ceph-rwo
provisioner: csi.opennebula.io
allowVolumeExpansion: true
parameters:
  datastoreIDs: "1"
  fsType: xfs
```

Use `ext4` instead of `xfs` when ext4 is required.

## Validated Behavior

For Ceph RBD-backed RWO volumes, expansion from `2Gi` to `4Gi` was validated for ext4 and XFS. Detach and reattach preserved probe data and the expanded filesystem size. CSI requested-size metadata was present.

In this path, OpenNebula canonical image `SIZE` updated to `4096`, so the path validates Ceph RBD compatibility rather than the local stale-size failure mode.

## Datastore Checks

Inspect the `IMAGE` and `SYSTEM` datastores before provisioning:

```shell
onedatastore show <CEPH_IMAGE_DS_ID>
onedatastore show <CEPH_SYSTEM_DS_ID>
```

The Ceph `IMAGE` datastore should expose the expected RBD configuration, including `DS_MAD`, `TM_MAD`, `DISK_TYPE`, `POOL_NAME`, and reachable `CEPH_HOST` values.
