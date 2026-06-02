# Validation Matrix

The patched OpenNebula CSI driver was validated across three storage paths:

| Path | Result |
|---|---|
| Local RWO ext4/XFS | PASS |
| Ceph RBD RWO ext4/XFS | PASS |
| CephFS RWMany | PASS |

## Local RWO Scenarios

* Dynamic provisioning on a local `IMAGE` datastore.
* ext4 and XFS filesystems.
* Expansion from `2Gi` to `4Gi`.
* Detach and reattach.
* CSI restart after expansion.
* Attach-time recovery when canonical OpenNebula image `SIZE` remained stale.
* Idempotent expansion.
* Shrink rejection.
* Cross-node RWO conflict handling.
* Probe-data persistence and cleanup.

## Ceph RBD RWO Scenarios

* Dynamic provisioning on a Ceph RBD `IMAGE` datastore.
* ext4 and XFS filesystems.
* Expansion from `2Gi` to `4Gi`.
* Detach and reattach.
* Probe-data persistence.
* CSI requested-size metadata.
* Canonical OpenNebula image `SIZE` update to `4096`.

## CephFS RWMany Scenarios

* Dynamic CephFS subvolume provisioning.
* Two writers with shared visibility.
* Expansion from `2Gi` to `4Gi`.
* Mounted-client visibility of the expanded capacity.
* Pod churn and replacement writer remount.
* Fresh reader remount after writers were deleted.
* Reader writeback after remount.
* PVC/PV and CephFS subvolume cleanup.

## Conclusion

```text
PASS: RWO expansion and reattach behavior validated.
PASS: Ceph RBD RWO compatibility validated.
PASS: CephFS RWMany dynamic provisioning, expansion, shared visibility, pod churn, remount persistence, and cleanup validated.
```

The reproducible setup, validation commands, expected outputs, operational notes, and cleanup steps live on the backend pages:

* [Local RWO](csi_local_rwo)
* [Ceph RBD RWO](csi_ceph_rbd_rwo)
* [CephFS RWMany](csi_cephfs_rwmany)
