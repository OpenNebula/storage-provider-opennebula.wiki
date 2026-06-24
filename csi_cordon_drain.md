# Cordon and Drain Test
This example shows a test of a Deployment with one pod using a RWO PVC backed by storage that is attachable from another node. The pod moves when the original node is cordoned and drained, while the PVC data remains intact.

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
  name: pvc-cordon-drain-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pvc-cordon-drain
  template:
    metadata:
      labels:
        app: pvc-cordon-drain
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
$ kubectl get pods -l app=pvc-cordon-drain -o wide
NAME                               READY   STATUS   NODE
pvc-cordon-drain-deployment-<XX>   1/1     Running  capone-workload-md-0-gt8rh-tn866
```

### Step 4: Cordon the Node

Mark the node as unschedulable so no new pods are scheduled there:
```shell
kubectl cordon capone-workload-md-0-gt8rh-tn866
```

### Step 5: Drain the Node

Evict the pod safely so it moves to another node:
```shell
kubectl drain capone-workload-md-0-gt8rh-tn866 --ignore-daemonsets --delete-emptydir-data
```

### Step 6: Verify Pod Rescheduling

Check that the pod has been rescheduled on a new node and is running:
```shell
$ kubectl get pods -l app=pvc-cordon-drain -o wide
NAME                               READY   STATUS   NODE
pvc-cordon-drain-deployment-<XX>   1/1     Running  capone-workload-md-0-gt8rh-7snfw
```
