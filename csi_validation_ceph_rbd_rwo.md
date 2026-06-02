# Ceph RBD RWO Validation Runbook

## 1. Scope

This runbook validates Ceph RBD-backed OpenNebula `IMAGE` datastore RWO volumes:

```text
StorageClasses: opennebula-ceph-rwo-ext4, opennebula-ceph-rwo-xfs
Datastore ID:   1
Backend:        Ceph IMAGE datastore plus Ceph SYSTEM datastore
```

It reuses the PVC, writer, expansion, detach, reader, and cleanup commands from [Local RWO Validation](csi_validation_local_rwo). Only the StorageClass variables and expected OpenNebula canonical-size behavior differ.

## 2. Prerequisites

Install the shared RWO Helm values from [Local RWO Validation](csi_validation_local_rwo#4-helm-values). They include both Ceph RBD StorageClasses and explicitly disable `csi-snapshotter`:

```yaml
snapshotter:
  enabled: false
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

Use the RWO profile from [Local RWO Validation](csi_validation_local_rwo#4-helm-values).

## 5. PVC and Writer Pod

Run the commands from [Local RWO Validation](csi_validation_local_rwo#5-pvc-and-writer-pod) with:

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

## 6. Expansion

Run the expansion and metadata-capture commands from [Local RWO Validation](csi_validation_local_rwo#6-expansion).

Expected:

```text
PVC expands from 2Gi to 4Gi
Mounted filesystem remains expanded
Probe data persists
CSI requested-size metadata exists
```

## 7. Detach and Reattach

Run the reader detach and reattach commands from [Local RWO Validation](csi_validation_local_rwo#8-detach-and-reattach).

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

## 9. Cleanup

Run the cleanup commands from [Local RWO Validation](csi_validation_local_rwo#10-cleanup).
