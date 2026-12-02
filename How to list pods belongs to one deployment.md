
# How to list pods belongs to one deployment

Use `kubectl get pods` with a **label selector** to list only the Pods belonging to a specific Deployment.

### **1. First, check the Deployment labels**

```
kubectl get deployment onestop-video-generation -n onestop --show-labels
```

### **2. List its Pods using the selector**

Most commonly, Kubernetes Deployments use the label `app`:

```
kubectl get pods -n onestop -l app=onestop-video-generation
```

However, don't assume the label. Check the actual selector:

```
kubectl get deployment onestop-video-generation -n onestop -o jsonpath='{.spec.selector.matchLabels}'
```

Use the returned labels with `-l`.

### **3. Alternative: See Pods through ReplicaSets**

```
kubectl get rs -n onestop
```

Then list the Pods belonging to a particular ReplicaSet:

```
kubectl get pods -n onestop -l pod-template-hash=7b5d6b64f9
```

### **4. Useful shortcut**

To see all Pods with their labels:

```
kubectl get pods -n onestop --show-labels
```

**My recommendation:** Use the Deployment's `.spec.selector.matchLabels` to identify its Pods. This is more reliable than guessing label names or matching Pod name prefixes.
