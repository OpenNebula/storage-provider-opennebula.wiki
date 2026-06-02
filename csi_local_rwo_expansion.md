# Local RWO Expansion

Local OpenNebula `IMAGE` datastore RWO volumes were validated with ext4 and XFS filesystems. The validation covered expansion from `2Gi` to `4Gi`, detach and reattach, mounted filesystem capacity, and probe-data persistence.

## Stale Canonical SIZE

For local `IMAGE` datastore RWO volumes, a successful expansion can leave the canonical OpenNebula image XML size stale:

```xml
<SIZE>2048</SIZE>
```

Kubernetes PVC capacity, the attached VM disk, and the mounted filesystem can all report the expanded `4Gi` size while the canonical OpenNebula image still reports `2048` MiB. Without a durable requested-size record, a later detach and reattach can regress the attached disk to the stale canonical size.

## CSI Requested-Size Metadata

The driver persists expansion metadata in the OpenNebula image template:

```text
CSI_REQUESTED_SIZE_BYTES
CSI_REQUESTED_SIZE_MB
CSI_EXPANDED_BY
CSI_EXPANDED_AT
```

Example:

```text
CSI_EXPANDED_BY="csi.opennebula.io"
CSI_REQUESTED_SIZE_BYTES="4294967296"
CSI_REQUESTED_SIZE_MB="4096"
```

The driver resolves:

```text
effective_size = max(OpenNebula canonical image size, CSI requested size)
```

Attach-time restore uses that effective size when OpenNebula attaches the volume with a stale canonical `SIZE`. Detach and hotplug sizing also use the effective expanded size.

## Safety Constraint

Detached local persistent disk expansion is intentionally rejected because it is unsafe. Expand the local persistent disk while it is attached.

## Implementation Notes

The patched driver includes:

* `e2fsprogs-extra` in the CSI runtime image for ext4 resize tooling.
* Filesystem-aware tolerance for ext4 node expansion overhead while preserving strict block-device convergence checks.
* Metadata parsing that ignores invalid or partial CSI requested-size records safely.
* Unit coverage for ext4 filesystem overhead, metadata parsing, effective-size resolution, attach restore planning, and detached local expansion rejection.

## Validation Summary

The local RWO path was validated for:

* ext4 and XFS filesystems.
* Expansion from `2Gi` to `4Gi`.
* CSI requested-size metadata persistence.
* Detach and reattach.
* Attach-time restoration when canonical image `SIZE` remained stale.
* Expanded filesystem capacity and probe-data persistence after reattach.
