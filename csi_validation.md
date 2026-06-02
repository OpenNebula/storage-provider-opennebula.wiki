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

For the backend-specific validation notes behind these results, see [Local RWO Expansion](csi_local_rwo_expansion), [Ceph RBD RWO](csi_ceph_rbd_rwo), and [CephFS RWMany](csi_cephfs_rwmany).

## Detailed Validation Runbooks

The reproducible command sequences and expected outputs are maintained in dedicated runbooks:

* [Validation Runbooks](csi_validation_runbooks)
* [Local RWO Validation](csi_validation_local_rwo)
* [Ceph RBD RWO Validation](csi_validation_ceph_rbd_rwo)
* [CephFS RWMany Validation](csi_validation_cephfs_rwmany)
