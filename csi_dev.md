# Overview

This section walks through the process of deploying the CSI driver on a CAPONE cluster. The deployment consists of three main steps:

1. **Deploy the Management Cluster**: Create a local management cluster to orchestrate workload clusters.
2. **Deploy the Workload Cluster**: Spin up a Kubeadm workload cluster with Flannel installed.
3. **Build and Deploy CSI Driver**: Use [Tilt](https://github.com/tilt-dev/tilt) to build the CSI container image and deploy the CSI Helm chart in the workload cluster.

These steps are automated with several Makefile targets for your convenience.

### Requirements
* **Kubectl**: Required for interacting with both the management and workload clusters.
* **Docker**: Must be installed on the machine.
  * When using a local insecure container registry, the container runtime must be configured to trust it.
  For Docker, add the registry to the list of insecure registries in `/etc/docker/daemon.json` (for reference, the value of `<REGISTRY_IP>` is defined in the section below):
    ```json
    {
      "insecure-registries": ["<REGISTRY_IP>:5005"]
    }
    ```
 * **Virtual Networks (VNETs)** required by [CAPONE chart](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install#networking), with the following network names:
   * PUBLIC NETWORK NAME: service
   * PRIVATE NETWORK NAME: private
   > To use different network names, the chart installation in the Makefile can be edited.

### Step 0: Env Definition File
Before proceeding, gather the following information:

* **Registry IP**: The IP address where the container registry will be exposed. It must be reachable from the workload cluster. In this example, we use the bridge IP `172.20.0.1`.
* **OpenNebula API endpoint**: The IP or hostname of the OpenNebula XML-RPC endpoint, reachable from the workload cluster (e.g, bridge IP `172.20.0.1`).
* **OpenNebula credentials**: A user account and password with access to the necessary resources.


Create a file named .env in your working directory with the following information, and ensure it is included in the user’s environment variables:

> [!IMPORTANT]
> Replace the placeholder values (`<>`) with your specific installation details.


```dosini
LOCAL_REGISTRY=<REGISTRY_IP>:5005
LOCAL_TAG=latest
ONE_XMLRPC=http://<OPENNEBULA_ENDPOINT>:2633/RPC2
ONE_AUTH=<USERNAME>:<PASSWORD>
DEBUG_PORT=5000
WORKLOAD_CLUSTER_NAME=capone-workload
WORKER_NODES=2
```

Below is a complete description of all the variables:

| Variable Name                 | Description                                                      |
|-------------------------------|------------------------------------------------------------------|
| `LOCAL_REGISTRY`              | Local container registry to push CSI driver image.               |
| `LOCAL_TAG`                   | Tag to use for the CSI Driver image.                             |
| `ONE_XMLRPC`                  | OpenNebula XML-RPC endpoint URL.                                 |
| `ONE_AUTH`                    | Authentication credentials for OpenNebula (`user:password`).     |
| `DEBUG_PORT`                  | Port for tilt debugging.                                         |
| `WORKLOAD_CLUSTER_NAME`       | Name of the workload cluster to create.                          |
| `WORKER_NODES`                | Number of worker nodes in the workload cluster.                  |


### Step 1: Create the Local Management Cluster

Run the following command in the root directory of the repository:

```shell
make mgmt-cluster-create
```

Before proceeding with the workload cluster deployment, ensure the management cluster has been initialized by running.
```shell
kubectl get pods -A
```

### Step 2: Deploy the Workload Cluster

Next, deploy the Kubeadm workload cluster with Flannel:

```shell
make workload-cluster-deploy
```

Retrieve the workload cluster kubeconfig to access it. This command generates a file named `kubeconfig-workload.yaml` in the root directory:
```shell
make workload-cluster-kubeconfig
```

Finally, confirm that the cluster is up and running before proceeding with the CSI driver installation:
```shell
$ kubectl get nodes --kubeconfig kubeconfig-workload.yaml
NAME                               STATUS   ROLES           AGE    VERSION
capone-workload-584br              Ready    control-plane   3m3s   v1.31.4
capone-workload-md-0-nsjcr-7j4mm   Ready    <none>          104s   v1.31.4
capone-workload-md-0-nsjcr-t4fcb   Ready    <none>          89s    v1.31.4
```

### Step 3: Build and Deploy the CSI Driver

Use Tilt to build the CSI container image and deploy the CSI Helm chart:
```shell
make tilt-up
```

After running the command, press the Space bar or open `http://localhost:10350/` in a browser to monitor the deployment. The CSI driver will be ready once all resources reach a healthy state.

# Verify the CSI Deployment

Check that the CSI DaemonSet is running on all nodes:
```shell
$ kubectl get ds opennebula-csi-node -n kube-system --kubeconfig kubeconfig-workload.yaml
NAME                  DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
opennebula-csi-node   3         3         3       3            3           <none>          82s
```

Then, verify that the CSI controller StatefulSet is healthy:
```shell
$ kubectl get sts opennebula-csi-controller -n kube-system --kubeconfig kubeconfig-workload.yaml
NAME                        READY   AGE
opennebula-csi-controller   1/1     5m56s
```