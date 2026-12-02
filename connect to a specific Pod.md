$ kubectl get deployment -n onestop
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
onestop-core                      1/1     1            1           61d
onestop-face-swapper              1/1     1            1           61d
onestop-video-generation          1/1     1            1           61d
onestop-video-generation-worker   1/1     1            1           7d5h
onestop-virtual-try-on            1/1     1            1           61d

$ kubectl get deployment onestop-video-generation -n onestop --show-labels
NAME                       READY   UP-TO-DATE   AVAILABLE   AGE   LABELS
onestop-video-generation   1/1     1            1           61d   app=onestop-video-generation

$ kubectl get pods -n onestop
NAME                                               READY   STATUS                  RESTARTS         AGE
onestop-core-dbdc5cd6f-mzzvn                       0/1     Error                   0                5d4h
onestop-core-dbdc5cd6f-nsdsh                       1/1     Running                 0                5d3h
onestop-face-swapper-fb468795b-qnh26               1/1     Running                 0                5d4h
onestop-redis-0                                    1/1     Running                 0                23d
onestop-video-generation-589b5dc698-n9g4l          0/1     Init:CrashLoopBackOff   25 (2m35s ago)   166m
onestop-video-generation-7b5d6b64f9-lfjkz          1/1     Running                 0                3h30m
onestop-video-generation-worker-7f6cd4bc87-jnwr9   0/1     Error                   0                5d4h
onestop-video-generation-worker-8448ddd55b-684kt   1/1     Running                 0                3h30m
onestop-virtual-try-on-d849b59f4-9khdp             1/1     Running                 0                5h7m

---


# To connect to a specific Pod in Kubernetes, use `kubectl exec`.

For example, you have this running Pod:

`onestop-video-generation-7b5d6b64f9-lfjkz`

### **1. Open an interactive shell inside the Pod**

```
kubectl exec -it -n onestop onestop-video-generation-7b5d6b64f9-lfjkz -- /bin/bash
```

If Bash is not installed, try:

```
kubectl exec -it -n onestop onestop-video-generation-7b5d6b64f9-lfjkz -- /bin/sh
```

### **2. Execute a command without entering the Pod**

For example, check environment variables:

```
kubectl exec -n onestop onestop-video-generation-7b5d6b64f9-lfjkz -- printenv
```

Check files:

```
kubectl exec -it -n onestop onestop-video-generation-7b5d6b64f9-lfjkz -- ls -la
```

### **3. If a Pod has multiple containers**

First list the containers:

```
kubectl get pod -n onestop onestop-video-generation-7b5d6b64f9-lfjkz -o jsonpath='{.spec.containers[*].name}'
```

Then specify the container:

```
kubectl exec -it -n onestop POD_NAME -c CONTAINER_NAME -- /bin/sh
```

### **4. Exit the Pod**

```
exit
```

**Remember:**

- `kubectl exec` → Execute commands inside a running container.
- `kubectl logs` → Read container logs.
- `kubectl describe pod` → Inspect Pod details and events.



Recommended

&#x20;For your current setup, use `kubectl exec -it -n onestop POD_NAME -- /bin/sh` to connect to a specific Pod.
