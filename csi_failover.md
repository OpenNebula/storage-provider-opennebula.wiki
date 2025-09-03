# Failover Test
This example demonstrates a Deployment with a single pod using a RWO PVC, which can be moved to another node if the original node fails. 
The PVC remains available and its data stays intact.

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
  storageClassName: opennebula-fs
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
Delete the VolumeAttachment and remove finalizers so the PVC can attach to a new node:
```shell
$ kubectl get volumeattachment -A
NAME       ATTACHER            PV         NODE                               ATTACHED
csi-<XX>   csi.opennebula.io   pvc-<ID>   capone-workload-md-0-dmlwv-mvdpm   true
```

```shell
$ kubectl delete volumeattachment csi-<XX>
$ kubectl patch volumeattachment csi-<XX> --type=merge -p '{"metadata":{"finalizers":null}}'
```
> This step is always required to allow the PVC to detach from the old node and attach to the new node.

### Step 6: Verify Pod Failover

Check that the pod has been rescheduled on a new node and is running:
```shell
$ kubectl get pods -l app=pvc-failover -o wide
NAME                           READY   STATUS   NODE
pvc-failover-deployment-<XX>   1/1     Running  capone-workload-md-0-dmlwv-t65nc
```