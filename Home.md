[//]: # ( vim: set wrap : )

# OpenNebula Kubernetes Container Storage Interface (CSI) Documentation

The OpenNebula Kubernetes CSI driver provides persistent storage integration for Kubernetes clusters running on OpenNebula. The driver supports Helm-based deployment, dynamic provisioning, attached-disk storage through OpenNebula `IMAGE` datastores, and shared filesystem storage through CephFS `FILE` datastores.

## Validated Backends

| Backend | Access mode | Validation status |
|---|---:|---|
| Local `IMAGE` datastore | RWO | ext4/XFS expansion and detach/reattach validated |
| Ceph RBD `IMAGE` datastore | RWO | ext4/XFS expansion and detach/reattach validated |
| CephFS `FILE` datastore | RWMany | Dynamic provisioning, shared writes, expansion, remount persistence, and cleanup validated |

## Contents

* [Overview](csi_intro)
* [Installation and Requirements](csi_install)
* [Storage Backends](csi_storage_backends)
  * [Local RWO Expansion](csi_local_rwo_expansion)
  * [Ceph RBD RWO](csi_ceph_rbd_rwo)
  * [CephFS RWMany](csi_cephfs_rwmany)
* [Validation Matrix](csi_validation)
  * [Detailed Validation Runbooks](csi_validation_runbooks)
  * [Local RWO Validation](csi_validation_local_rwo)
  * [Ceph RBD RWO Validation](csi_validation_ceph_rbd_rwo)
  * [CephFS RWMany Validation](csi_validation_cephfs_rwmany)
* [Troubleshooting](csi_troubleshooting)
* Testing PersistentVolumeClaims
  * [Shared PVC Test](csi_test)
  * [Cordon and Drain Test](csi_cordon_drain)
  * [Failover Test](csi_failover)
* Developer Information
  * [Development environment](csi_dev)
