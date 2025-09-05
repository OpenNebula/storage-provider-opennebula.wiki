# Requirements
Since the driver is intended to run on a CAPONE cluster, the same [requirements](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install) defined in the CAPONE wiki have to be followed.


# Installation
The CSI plugin is deployed to Kubernetes using a Helm chart which provides all required manifests for running the plugin.

The chart deploys two core components:

- **Controller Server**: Deployed as a StatefulSet with a single replica. It watches for `PersistentVolumeClaim` and `VolumeAttachment` objects.
- **Node Server**: Deployed as a DaemonSet. It enables volume operations such as mount and unmount

Besides node and controller servers, the chart deploys StorageClasses, CSI driver object and RBAC Configuration.

### Add the Helm repository
```shell
helm repo add opennebula-csi https://opennebula.github.io/storage-provider-opennebula/charts/
helm repo update opennebula-csi
```

### Deploy the chart
> Make sure to update `oneApiEndpoint` and `oneAuth` parameters when deploying the chart
```shell
helm upgrade --install opennebula-csi opennebula-csi/opennebula-csi \
             --set oneApiEndpoint=http://<OpenNebula Endpoint>:2633/RPC2 \
             --set oneAuth=oneadmin:<password>
```

To verify that the controller and node servers have been deployed correctly, check that both the StatefulSet and DaemonSet have all their corresponding pods running.

```shell
kubectl get ds opennebula-csi-node -n kube-system
kubectl get sts opennebula-csi-controller -n kube-system
```