# Requirements

The OpenNebula XML-RPC endpoint must be reachable from the CSI controller pods. For CAPONE clusters, follow the relevant [CAPONE requirements](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install).

Prepare the OpenNebula datastores for the storage paths you intend to use:

* Local `IMAGE` datastore for local RWO volumes.
* Ceph RBD `IMAGE` datastore for Ceph RBD RWO volumes.
* CephFS `FILE` datastore and Kubernetes secrets for CephFS RWMany volumes.

See [Storage Backends](csi_storage_backends) before creating StorageClasses.

# Installation

The CSI plugin is deployed to Kubernetes using a Helm chart. The chart deploys:

* A controller StatefulSet.
* A node DaemonSet.
* Service accounts and RBAC.
* CSI driver and optional StorageClass objects.

The controller normally includes:

```text
opennebula-csi
csi-provisioner
csi-attacher
csi-resizer
liveness-probe
```

The `csi-snapshotter` sidecar is optional and depends on Helm configuration:

```yaml
snapshotter:
  enabled: false
```

## Add the Helm Repository

```shell
helm repo add opennebula-csi https://opennebula.github.io/storage-provider-opennebula/charts/
helm repo update opennebula-csi
```

## Deploy the Chart

Set an OpenNebula XML-RPC endpoint that is reachable from inside the Kubernetes cluster.

```shell
helm upgrade --install opennebula-csi opennebula-csi/opennebula-csi \
  --namespace kube-system \
  --create-namespace \
  --set oneApiEndpoint=http://<OPENNEBULA_ENDPOINT>:2633/RPC2 \
  --set credentials.inlineAuth=oneadmin:<PASSWORD> \
  --set snapshotter.enabled=false
```

Inline credentials are convenient for initial validation. Prefer an existing Kubernetes Secret for production deployments:

```shell
kubectl -n kube-system create secret generic opennebula-csi-auth \
  --from-literal=credentials='oneadmin:<PASSWORD>'

helm upgrade --install opennebula-csi opennebula-csi/opennebula-csi \
  --namespace kube-system \
  --create-namespace \
  --set oneApiEndpoint=http://<OPENNEBULA_ENDPOINT>:2633/RPC2 \
  --set credentials.existingSecret.name=opennebula-csi-auth \
  --set snapshotter.enabled=false
```

## Verify the Deployment

```shell
kubectl get ds opennebula-csi-node -n kube-system
kubectl get sts opennebula-csi-controller -n kube-system
kubectl get pods -n kube-system -l app.kubernetes.io/name=opennebula-csi
```

The precise controller container count depends on optional chart features. Do not treat `csi-snapshotter` as mandatory when `snapshotter.enabled=false`.
