# Troubleshooting

## PVC Pending with XML-RPC Hostname Lookup Failure

Symptom:

```text
lookup <hostname> on 10.43.0.10:53: no such host
```

Cause: the CSI controller cannot resolve the OpenNebula XML-RPC hostname from inside Kubernetes.

Fix: configure an OpenNebula XML-RPC endpoint that is reachable and resolvable from inside the cluster.

## Ceph Command Fails with Server Name Not Found

Symptom:

```text
ceph command failed: server name not found
unable to parse addrs
```

Cause: `CEPH_HOST` points to an unresolvable hostname or the wrong IP.

Fix: set `CEPH_HOST` to a Ceph monitor IP reachable from Kubernetes controller and node pods.

## CephFS Provisioning Fails with Missing Manager Caps

Symptom:

```text
Error EACCES: access denied: does your client key have mgr caps?
```

Fix: apply the appropriate manager caps:

```shell
ceph auth caps client.opennebula-cephfs \
  mon 'allow r' \
  mgr 'allow rw' \
  mds 'allow rw fsname=cephfs' \
  osd 'allow rw tag cephfs data=cephfs'
```

Broader manager caps may be useful as a temporary validation fallback, but they are not the recommended production default.

## Pod Mount Fails with ceph-fuse Unknown Option defaults

Symptom:

```text
fuse: unknown option `defaults'
ceph-fuse fuse failed to start
```

Fix: remove `SPARKAI_CSI_CEPHFS_MOUNT_OPTIONS="defaults"` from the datastore template.

## CephFS Expansion Emits NodeResizeError

Symptom:

```text
NodeResizeError: CephFS shared filesystem expansion is not supported
```

Impact: controller-side expansion can still succeed. In validation, PVC/PV capacity became `4Gi`, and mounted CephFS clients observed `4.0G`.

## Local RWO Reattach Uses a Stale Canonical SIZE

Symptom: a local `IMAGE` datastore volume was expanded from `2Gi` to `4Gi`, but OpenNebula image XML still reports:

```xml
<SIZE>2048</SIZE>
```

Impact: the driver persists `CSI_REQUESTED_SIZE_BYTES` and `CSI_REQUESTED_SIZE_MB`, resolves the effective size as the maximum of canonical and requested size, and restores that effective size during attach.

Detached local persistent disk expansion is rejected intentionally. Attach the local persistent disk before expanding it.
