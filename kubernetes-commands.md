# Kubernetes commands: basics to advanced

A general `kubectl` cheat sheet. Replace the placeholders: `<ns>` namespace, `<pod>` pod name, `<deploy>` deployment name, `<container>` container name, `<secret>` / `<cm>` Secret / ConfigMap name, `<node>` node name.

`-n <ns>` sets the namespace on any command. Without it, kubectl uses the current context's default namespace (usually `default`). `-A` means all namespaces.

---

## 1. Setup and context

```bash
kubectl version                                   # client and server versions
kubectl cluster-info                              # API server address
kubectl config get-contexts                       # list clusters/contexts in your kubeconfig
kubectl config current-context                    # context in use
kubectl config use-context <context>              # switch cluster
kubectl config set-context --current --namespace=<ns>   # set the default namespace, so -n can be skipped
export KUBECONFIG=~/.kube/config                  # choose which kubeconfig file to use
```

On k3s, the kubeconfig is `/etc/rancher/k3s/k3s.yaml`, readable only by root. Copy it to `~/.kube/config` and `chown` it to your user, so you don't need `sudo`.

---

## 2. Looking around (basics)

```bash
kubectl get nodes -o wide                         # cluster nodes, IPs, versions
kubectl get ns                                    # namespaces
kubectl get pods -n <ns>                          # pods in a namespace
kubectl get pods -A                               # pods in all namespaces
kubectl get pods -n <ns> -o wide                  # also shows pod IP and node
kubectl get pods -n <ns> -w                       # watch: print changes live (Ctrl+C to stop)
kubectl get deploy,svc,ingress -n <ns>            # several resource types at once
kubectl get all -n <ns>                           # common resource types (not Secrets/ConfigMaps)
kubectl get pods -n <ns> -l app=<label>           # filter by label
kubectl get pods -n <ns> --show-labels            # show each pod's labels
kubectl get pods -n <ns> --field-selector status.phase!=Running   # pods that aren't running
kubectl api-resources                             # every resource type and its short name
kubectl explain deployment.spec.template          # built-in docs for any field
```

Short names: `po` pods, `deploy` deployments, `svc` services, `ns` namespaces, `cm` configmaps, `ing` ingress, `sts` statefulsets, `ds` daemonsets, `pvc` persistentvolumeclaims.

### Pod status meanings

| Status | Meaning |
|---|---|
| `Pending` | Not scheduled yet (no node fits, or a volume isn't ready). |
| `ContainerCreating` | Pulling the image and starting. |
| `Init:0/1` | An init container is still running. |
| `Running` with `0/1` ready | Started but failing its readiness probe. |
| `CrashLoopBackOff` | Keeps crashing; Kubernetes waits longer before each retry. |
| `ImagePullBackOff` / `ErrImagePull` | Can't pull the image (wrong name or tag, or missing pull secret). |
| `OOMKilled` | Ran out of memory (exit code 137). |
| `Error` / `Completed` | The container exited with a failure or success code. |
| `Terminating` | Shutting down within its grace period. |

---

## 3. Inspecting resources

```bash
kubectl describe pod <pod> -n <ns>                # full detail plus Events (the first place to look)
kubectl describe deploy <deploy> -n <ns>
kubectl describe node <node>                      # capacity, allocated resources, taints, conditions
kubectl get pod <pod> -n <ns> -o yaml             # full live object as YAML
kubectl get deploy <deploy> -n <ns> -o jsonpath='{.spec.template.spec.containers[*].image}'   # one field
kubectl get pods -n <ns> -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,STATUS:.status.phase
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -30    # latest events
kubectl top nodes                                 # CPU/memory per node (needs metrics-server)
kubectl top pods -n <ns> --containers             # CPU/memory per container
```

---

## 4. Logs

```bash
kubectl logs <pod> -n <ns>                        # logs from the pod's only container
kubectl logs <pod> -n <ns> -c <container>         # a specific container (needed for multi-container pods)
kubectl logs <pod> -n <ns> -f                     # follow live
kubectl logs <pod> -n <ns> --tail=100             # last 100 lines
kubectl logs <pod> -n <ns> --since=15m            # last 15 minutes
kubectl logs <pod> -n <ns> --previous             # the previous (crashed) container's logs
kubectl logs deploy/<deploy> -n <ns>              # logs from one pod of a deployment
kubectl logs -l app=<label> -n <ns> --all-containers --prefix   # every matching pod, each line tagged
kubectl logs <pod> -n <ns> -c <init-container>    # an init container's logs
```

---

## 5. Getting inside pods

```bash
kubectl exec -it <pod> -n <ns> -- sh              # interactive shell (use bash if the image has it)
kubectl exec <pod> -n <ns> -c <container> -- env  # run one command in a specific container
kubectl exec deploy/<deploy> -n <ns> -- ls /app   # run in any pod of the deployment
kubectl cp <ns>/<pod>:/path/file ./file           # copy a file out of a pod
kubectl cp ./file <ns>/<pod>:/path/file           # copy a file into a pod
kubectl port-forward -n <ns> svc/<svc> 8080:80    # reach a service at localhost:8080
kubectl port-forward -n <ns> <pod> 5432:5432      # reach a pod port directly, e.g. a database
```

---

## 6. Creating and changing resources

```bash
kubectl apply -f file.yaml                        # create or update from a file (declarative)
kubectl apply -f k8s/                             # every manifest in a folder
kubectl diff -f file.yaml                         # preview what apply would change
kubectl delete -f file.yaml                       # delete what the file defines
kubectl create deployment <deploy> --image=nginx -n <ns>   # quick imperative create
kubectl create ... --dry-run=client -o yaml > file.yaml    # generate YAML without creating anything
kubectl edit deploy <deploy> -n <ns>              # edit the live object in your editor
kubectl patch deploy <deploy> -n <ns> -p '{"spec":{"replicas":2}}'   # change one field
kubectl label pod <pod> -n <ns> env=staging       # add or change a label
kubectl annotate deploy <deploy> -n <ns> note="why"   # add an annotation
kubectl delete pod <pod> -n <ns>                  # delete a pod (its Deployment creates a new one)
kubectl delete pod <pod> -n <ns> --grace-period=0 --force   # force-delete a stuck pod (last resort)
```

Use `apply` for objects you manage from files. Changes made with `edit` or `patch` are lost the next time someone applies the file.

---

## 7. Deployments, scaling, rollouts

```bash
kubectl scale deploy <deploy> -n <ns> --replicas=3          # change the pod count
kubectl scale deploy <deploy> -n <ns> --replicas=0          # stop the app, keep its config
kubectl set image deploy/<deploy> <container>=repo/img:tag -n <ns>   # roll out a new image
kubectl rollout restart deploy/<deploy> -n <ns>             # replace every pod (e.g. to reload Secrets)
kubectl rollout status deploy/<deploy> -n <ns> --timeout=5m # wait for the rollout to finish
kubectl rollout history deploy/<deploy> -n <ns>             # past revisions
kubectl rollout undo deploy/<deploy> -n <ns>                # back to the previous revision
kubectl rollout undo deploy/<deploy> -n <ns> --to-revision=3
kubectl rollout pause deploy/<deploy> -n <ns>               # batch several changes into one rollout...
kubectl rollout resume deploy/<deploy> -n <ns>              # ...then roll them out together
kubectl autoscale deploy <deploy> -n <ns> --min=1 --max=5 --cpu-percent=70   # HorizontalPodAutoscaler
kubectl get hpa -n <ns>
```

---

## 8. ConfigMaps and Secrets

```bash
kubectl create configmap <cm> -n <ns> --from-literal=KEY=value
kubectl create configmap <cm> -n <ns> --from-file=app.conf
kubectl create secret generic <secret> -n <ns> --from-env-file=app.env    # one key per line in the file
kubectl create secret generic <secret> -n <ns> --from-literal=PASSWORD='s3cret'
kubectl create secret docker-registry <secret> -n <ns> \
  --docker-server=docker.io --docker-username=<user> --docker-password=<token>   # image pull secret

# Make an existing Secret exactly match a file (also removes keys deleted from the file)
kubectl create secret generic <secret> -n <ns> --from-env-file=app.env --dry-run=client -o yaml | kubectl replace -f -

kubectl get secret <secret> -n <ns> -o jsonpath='{.data}' | tr ',' '\n' | cut -d: -f1   # key names only
kubectl get secret <secret> -n <ns> -o jsonpath='{.data.KEY}' | base64 -d; echo        # read one value
kubectl patch secret <secret> -n <ns> --type=json -p='[{"op":"remove","path":"/data/KEY"}]'   # remove one key
kubectl set env deploy/<deploy> -n <ns> KEY=value           # set an env var on a deployment
kubectl set env deploy/<deploy> -n <ns> KEY-                # remove it (trailing -)
kubectl set env deploy/<deploy> -n <ns> --list              # list the deployment's env vars
```

- Secret values are only base64-encoded, not encrypted. Anyone who can read the Secret can decode it.
- Pods read env values from Secrets and ConfigMaps only at startup. After you change one, run `rollout restart`.
- `apply` merges into the existing object and does not remove keys it didn't add. To sync with a file, use `replace`.

---

## 9. Networking

```bash
kubectl get svc -n <ns>                           # services and their cluster IPs and ports
kubectl get endpoints <svc> -n <ns>               # pod IPs behind a service (empty means no ready pods match)
kubectl get ingress -n <ns>                       # external hostnames and paths
kubectl describe ingress <ing> -n <ns>
kubectl expose deploy <deploy> -n <ns> --port=80 --target-port=8000   # create a Service

# Throwaway debug pod for DNS and connectivity tests (deleted on exit)
kubectl run net-debug -n <ns> --rm -it --restart=Never --image=busybox -- sh
#   nslookup <svc>.<ns>.svc.cluster.local
#   wget -qO- http://<svc>.<ns>:80/health
#   nc -zv <host> <port>
```

In-cluster DNS name: `<service>.<namespace>.svc.cluster.local`. From inside the same namespace, `<service>` alone works.

---

## 10. Storage

```bash
kubectl get pvc -n <ns>                           # volume claims and whether they're Bound
kubectl get pv                                    # persistent volumes (cluster-wide)
kubectl get storageclass                          # available storage classes
kubectl describe pvc <pvc> -n <ns>                # why a claim is stuck Pending
```

---

## 11. Jobs and CronJobs

```bash
kubectl get jobs,cronjobs -n <ns>
kubectl create job <job> -n <ns> --image=busybox -- echo hello            # run a one-off job
kubectl create job <job>-manual -n <ns> --from=cronjob/<cronjob>          # trigger a CronJob now
kubectl logs job/<job> -n <ns>
kubectl delete job <job> -n <ns>
```

---

## 12. Nodes and scheduling (advanced)

```bash
kubectl get nodes --show-labels                   # node labels used for nodeSelector and affinity
kubectl label node <node> zone=on-prem            # label a node
kubectl taint node <node> key=value:NoSchedule    # keep pods off unless they tolerate the taint
kubectl taint node <node> key=value:NoSchedule-   # remove the taint
kubectl cordon <node>                             # stop new pods from scheduling on the node
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # evict pods (for maintenance)
kubectl uncordon <node>                           # allow scheduling again
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>  # everything running on one node
```

---

## 13. Access control (RBAC)

```bash
kubectl auth can-i create pods -n <ns>                        # can I do this?
kubectl auth can-i get secrets -n <ns> --as=system:serviceaccount:<ns>:<sa>   # can a service account?
kubectl auth can-i --list -n <ns>                             # everything I'm allowed to do
kubectl get sa,roles,rolebindings -n <ns>
kubectl get clusterroles,clusterrolebindings
kubectl create token <sa> -n <ns>                             # short-lived token for a service account
```

---

## 14. Advanced querying and output

```bash
kubectl get pods -n <ns> -o json | jq '.items[].metadata.name'          # filter output with jq
kubectl get pods -n <ns> --sort-by=.status.startTime                    # sort by start time
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'  # pods with the most restarts last
kubectl get pods -n <ns> -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
kubectl get deploy -n <ns> -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.template.spec.containers[0].image}{"\n"}{end}'   # image per deployment
kubectl wait --for=condition=ready pod -l app=<label> -n <ns> --timeout=120s   # block until pods are ready
kubectl wait --for=delete pod/<pod> -n <ns> --timeout=60s                     # block until a pod is gone
```

---

## 15. Debugging (advanced)

```bash
kubectl debug -it <pod> -n <ns> --image=busybox --target=<container>   # attach a debug container to a running pod
kubectl debug <pod> -n <ns> -it --copy-to=<pod>-debug --container=<container> -- sh   # debug a copy of the pod
kubectl debug node/<node> -it --image=busybox                         # shell on a node (host at /host)
kubectl get --raw /readyz?verbose                                     # API server health checks
kubectl get pods -A | grep -v -E 'Running|Completed'                  # everything unhealthy, cluster-wide
```

### Troubleshooting order for a broken pod

1. `kubectl get pods -n <ns> -o wide`: what state, and on which node?
2. `kubectl describe pod <pod> -n <ns>`: read `Events` and each container's `Last State` and exit code.
3. `kubectl logs <pod> -n <ns> [-c <container>] [--previous]`: the application's error.
4. For an init container stuck in `Init:*`, read that init container's logs with `-c`.
5. `kubectl get events -n <ns> --sort-by=.lastTimestamp`: cluster-level causes (scheduling, image pulls, volumes).
6. `kubectl exec` into a working pod, or start a debug pod, to test DNS, the network and env values.

---

## 16. Cleanup

```bash
kubectl delete pod -n <ns> --field-selector=status.phase==Failed      # remove failed pods
kubectl delete pod -n <ns> --field-selector=status.phase==Succeeded   # remove completed pods
kubectl delete all -l app=<label> -n <ns>                             # delete everything with a label
kubectl delete ns <ns>                                                # delete a namespace and everything in it (irreversible)
```

> Be careful with `delete ns`, `drain`, `--force` and `replace` on shared clusters. Check the namespace and context first: `kubectl config current-context`.
