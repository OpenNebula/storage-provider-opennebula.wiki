# Detailed Validation Runbooks

These runbooks record reproducible procedures for the validated OpenNebula CSI storage paths. They are validation procedures, not general installation documentation.

The commands assume an OpenNebula, Kubernetes, and Ceph environment similar to the validation lab. Adapt datastore IDs, network addresses, image tags, namespaces, and credentials for the target environment. Never reuse example lab credentials in production.

## Validation Scope

| Path | StorageClasses | Datastore | Backend |
|---|---|---:|---|
| Local RWO | `opennebula-local-rwo-ext4`, `opennebula-local-rwo-xfs` | `100` | Local `IMAGE` datastore |
| Ceph RBD RWO | `opennebula-ceph-rwo-ext4`, `opennebula-ceph-rwo-xfs` | `1` | Ceph `IMAGE` datastore plus Ceph `SYSTEM` datastore |
| CephFS RWMany | `opennebula-cephfs-rwm` | `105` | CephFS `FILE` datastore |

Validated image:

```text
ghcr.io/javierpalomarestorrecilla/opennebula-csi:v0.5.15-expand-metadata-65281a3
```

Namespaces:

```text
Validation namespace: csi-validation
CSI namespace:        kube-system
```

The runbooks use the validation-lab XML-RPC and Ceph monitor addresses as clearly marked examples:

```text
Validation-lab example only:
ONE_XMLRPC = http://192.168.150.1:2633/RPC2
CEPH_HOST  = 172.20.0.86
```

These addresses are intentionally different. Use endpoints reachable from the Kubernetes cluster in the target environment.

## Runbooks

* [Local RWO Validation](csi_validation_local_rwo)
* [Ceph RBD RWO Validation](csi_validation_ceph_rbd_rwo)
* [CephFS RWMany Validation](csi_validation_cephfs_rwmany)

The validation profiles explicitly use:

```yaml
snapshotter:
  enabled: false
```

The `csi-snapshotter` sidecar is not needed for these provisioning, mount, expansion, detach, reattach, churn, and cleanup scenarios.

For known errors, see [Troubleshooting](csi_troubleshooting).
