# Failover Test
This example demonstrates a Deployment with a single pod using a RWO PVC backed by storage that is attachable from another node. The pod can move to another node after the original node fails and the attachment state has been reconciled.
The PVC data remains intact.

> This cross-node scenario depends on attachment state, node health, controller reconciliation, and backend availability. Local `IMAGE` datastore volumes are placement-sensitive and not generally portable across nodes. Ceph RBD-backed RWO volumes use shared/remote storage and can be reattached across nodes through the CSI/OpenNebula detach and attach flow. See [Storage Backends](csi_storage_backends).

### Step 1: Create a PVC

Define a PersistentVolumeClaim requesting 1Gi of storage:
```shell
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc-opennebula
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: opennebula-local-rwo-ext4
```

Apply the PVC:
```shell
kubectl apply -f pvc.yaml
```

### Step 2: Create a deployment

Create a Deployment with a single replica that mounts the PVC:
```shell
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pvc-failover-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pvc-failover
  template:
    metadata:
      labels:
        app: pvc-failover
    spec:
      containers:
        - name: app
          image: busybox
          command: ["sh", "-c", "echo $HOSTNAME >> /data/example && sleep infinity"]
          volumeMounts:
            - mountPath: /data
              name: pvc-storage
      volumes:
        - name: pvc-storage
          persistentVolumeClaim:
            claimName: test-pvc-opennebula
```

Apply the Deployment:
```shell
kubectl apply -f deployment.yaml
```

### Step 3: Verify Pod and Node

Check that the pod is running and see which node it is on:
```shell
$ kubectl get pods -l app=pvc-failover -o wide
NAME                           READY   STATUS   NODE
pvc-failover-deployment-<XX>   1/1     Running  capone-workload-md-0-dmlwv-mvdpm
```

Check all nodes in the cluster:
```shell
$ kubectl get nodes
NAME                               STATUS   ROLES           AGE     VERSION
capone-workload-g4rrh              Ready    control-plane   10m     v1.31.4
capone-workload-md-0-dmlwv-mvdpm   Ready    <none>          8m5s    v1.31.4
capone-workload-md-0-dmlwv-t65nc   Ready    <none>          8m22s   v1.31.4
```

### Step 4: Simulate Node Failure

Terminate the node where the pod is running:
```shell
onevm terminate capone-workload-md-0-dmlwv-mvdpm --hard
```

Verify the node is removed:
```shell
$ kubectl get nodes
NAME                               STATUS   ROLES           AGE     VERSION
capone-workload-g4rrh              Ready    control-plane   10m     v1.31.4
capone-workload-md-0-dmlwv-t65nc   Ready    <none>          8m54s   v1.31.4
```

### Step 5: Handle VolumeAttachment

When a node fails, Kubernetes keeps the `VolumeAttachment` object, assuming the volume is still attached to that node.
The Attach/Detach controller automatically takes care of this:

* According to the cluster controller timing, it detects that the node is not recovering.
* It triggers the detach function in the CSI driver.
* The VolumeAttachment is deleted, and the PVC becomes available to attach to a new node.

The timing depends on Kubernetes controller configuration and the environment.

### Step 6: Verify Pod Failover

Check that the pod has been rescheduled on a new node and is running:
```shell
$ kubectl get pods -l app=pvc-failover -o wide
NAME                           READY   STATUS   NODE
pvc-failover-deployment-<XX>   1/1     Running  capone-workload-md-0-dmlwv-t65nc
```
