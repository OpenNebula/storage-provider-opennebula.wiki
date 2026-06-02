# Overview

This repository contains an implementation of a [Container Storage Interface](https://kubernetes-csi.github.io/docs/) (CSI) driver for Kubernetes on OpenNebula environments, adding persistent storage integration for Kubernetes clusters running on OpenNebula.

Kubernetes communicates with the driver through gRPC endpoints that provide three CSI services:

* **Controller Service**: provisions, attaches, expands, and deletes volumes.
* **Node Service**: publishes volumes on the node where they are consumed.
* **Identity Service**: reports plugin capabilities, health, and metadata.

A [Headless Plugin](https://github.com/container-storage-interface/spec/blob/v1.11.0/spec.md#architecture) deployment is used. Controller and node pods run the CSI service binary with the sidecars appropriate for each role.

## Storage Paths

The validated storage paths are:

| Backend | OpenNebula datastore | Primary access mode | Notes |
|---|---|---:|---|
| Local disk | `IMAGE` | RWO | Attached persistent disk with ext4 or XFS |
| Ceph RBD | `IMAGE` | RWO | Attached persistent RBD-backed disk with ext4 or XFS |
| CephFS | `FILE` | RWMany | Dynamically provisioned shared filesystem subvolume |

See [Storage Backends](csi_storage_backends) for configuration details.

## Access and Volume Modes

Disk-backed OpenNebula `IMAGE` datastore volumes support `ReadWriteOnce` and `ReadOnlyMany`. Filesystem and raw `Block` volume modes are available on the disk path.

CephFS `FILE` datastore volumes use the shared-filesystem path. The validated CephFS workflow uses filesystem volumes with `ReadWriteMany` access for simultaneous mounts and shared writes across pods.

## Volume Expansion

Expansion has been validated from `2Gi` to `4Gi` for local RWO, Ceph RBD RWO, and CephFS RWMany paths.

Local `IMAGE` datastore expansion needs special handling because OpenNebula canonical image `SIZE` may remain stale after a successful resize. The driver persists CSI requested-size metadata and restores the effective expanded size during attach. See [Local RWO Expansion](csi_local_rwo_expansion).
