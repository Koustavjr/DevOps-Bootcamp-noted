# Kubernetes Pods Deep Dive: Lecture Notes

Dec 13, 2026 · @Koustav

## Overview

This session finishes the Pod chapter of the Kubernetes bootcamp. After it, you should know every Pod-level concept that matters in production.

| Topic | Where it matters |
| --- | --- |
| Init containers | Setup work that must finish before the app starts |
| Sidecar containers | Helper processes that run beside the app for the Pod's whole life |
| Downward API | Letting a Pod read facts about itself (name, namespace, node, IP) |
| Pause container | Why a Pod's IP survives container restarts |
| User namespaces | Isolating container root from host root |
| Pod disruptions and PDB | Keeping enough replicas up during drains and upgrades |
| Requests and limits | Scheduling, CPU throttling, OOM kills, cost |
| LimitRange and ResourceQuota | Namespace-wide defaults and caps |
| QoS classes | Which Pods get evicted first under node pressure |

Ephemeral containers are deferred to the troubleshooting section. Scheduling (affinity, taints, tolerations) is next week.

## Init containers

Init containers run to completion, one after another, before any app container in the Pod starts. If one fails, the Pod does not move on.

**How they behave**

- Declared under `spec.initContainers`, separate from `spec.containers`.
- Run strictly in order: init 1 must exit with code 0 before init 2 starts.
- If an init container fails, the kubelet restarts it according to the Pod's `restartPolicy`. With `restartPolicy: Never`, the whole Pod is marked Failed.
- They share the Pod's volumes and network, so they can prepare files or check dependencies for the app.
- Regular init containers do not support liveness, readiness or startup probes, because they are meant to finish.
- Pod status while they run: `Init:0/2`, `Init:1/2`, then `PodInitializing`, then `Running`. You saw this sequence in the demo with `kubectl get pods -w`.

**Typical use cases**

- Wait for a dependency: loop until a database or Service DNS name resolves.
- Prepare config or data: clone a repo, download assets, render a config file into a shared `emptyDir` volume.
- Run migrations or permission fixes before the app starts.
- Keep setup tools (git, curl, migration CLIs) out of the main app image.

**Example**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-init
spec:
  volumes:
    - name: workdir
      emptyDir: {}
  initContainers:
    - name: wait-for-db
      image: busybox
      command: ["sh", "-c", "until nslookup db-service; do echo waiting; sleep 2; done"]
    - name: write-page
      image: busybox
      command: ["sh", "-c", "echo 'hello from init' > /work/index.html"]
      volumeMounts:
        - name: workdir
          mountPath: /work
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: workdir
          mountPath: /usr/share/nginx/html
```

Debug a stuck init container with `kubectl logs <pod> -c <init-container-name>` and `kubectl describe pod <pod>`.

## Sidecar containers

A native sidecar is an init container with `restartPolicy: Always`. It starts before the app containers and keeps running beside them for the Pod's whole life.

**Native sidecars vs the old pattern**

|  | Old pattern (extra entry in `containers`) | Native sidecar (`initContainers` + `restartPolicy: Always`) |
| --- | --- | --- |
| Start order | No guarantee; may start after the app | Guaranteed to start (and pass its startup probe) before app containers |
| Shutdown order | Random | Stopped after the app containers, in reverse order |
| Jobs | Sidecar keeps the Job from ever completing | Job completes when the main container exits |
| Probes | Supported | Supported (unlike regular init containers) |
| Restarts | Follows Pod restartPolicy | Always restarted if it exits |

The feature arrived as alpha in Kubernetes 1.28 (feature gate `SidecarContainers`), was on by default from 1.29, and is stable in 1.33.

**Common sidecar use cases**

- Log shipping (Fluent Bit tailing the app's log files)
- Service mesh proxies (Envoy in Istio)
- Config reloaders, secret fetchers, certificate rotation
- Fetching extra Pod or node info that the Downward API cannot give

**Minimal example**

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: busybox
      restartPolicy: Always   # this line makes it a sidecar
      command: ["sh", "-c", "tail -F /var/log/app/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
```

### Demo: the kubectl sidecar (Tim Hockin's example)

The demo used an example project by Tim Hockin, one of Kubernetes' original creators, known for writing much of its networking. The sidecar ships a `kubectl` binary and fetches the Pod's own and its node's details from the API server, which is more than the Downward API offers.

1. **Image.** A Debian base stage installs utilities. A second stage takes the official kubectl image. The final `scratch` image copies the utilities and the `kubectl` binary.
2. **Command.** The sidecar runs roughly `kubectl -n $MY_NAMESPACE get pod $MY_POD -o json | jq ...` and the same for `get node $MY_NODE`.
3. **RBAC.** A ServiceAccount is created. A Role allows `get` and `watch` on pods in the `default` namespace, bound with a RoleBinding. A ClusterRole allows `get` and `watch` on nodes, bound with a ClusterRoleBinding. RBAC is covered properly later.
4. **Deployment.** `serviceAccountName` points to that ServiceAccount. The env vars `MY_POD`, `MY_NAMESPACE` and `MY_NODE` come from the Downward API (`fieldRef`).
5. **Containers.** An nginx app container plus the kubectl container declared as an init container with `restartPolicy: Always`.
6. **Run it.** `kubectl apply -f <file>`, watch `Init` → `PodInitializing` → `Running`, then `kubectl port-forward` and `curl` the Pod to see the Pod and node status JSON.

The point: the Pod gets exactly the information it was granted through RBAC, with no direct calls to the kubelet and no broad permissions.

## Downward API

The Downward API lets a container read facts about its own Pod, as environment variables or files, without calling the API server.

| Source | Field | What you get |
| --- | --- | --- |
| `fieldRef` | `metadata.name` | Pod name |
| `fieldRef` | `metadata.namespace` | Pod namespace (`default` if none was set) |
| `fieldRef` | `metadata.uid` | Pod UID |
| `fieldRef` | `metadata.labels['<key>']`, `metadata.annotations['<key>']` | One label or annotation |
| `fieldRef` | `spec.nodeName` | Node name, filled in once the scheduler places the Pod |
| `fieldRef` | `spec.serviceAccountName` | ServiceAccount name |
| `fieldRef` | `status.podIP`, `status.hostIP` | Pod IP and node IP |
| `resourceFieldRef` | `requests.cpu`, `limits.memory`, etc. | The container's own requests and limits |

```yaml
containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "printenv; sleep 3600"]
    env:
      - name: MY_POD_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.name
      - name: MY_NAMESPACE
        valueFrom:
          fieldRef:
            fieldPath: metadata.namespace
      - name: MY_NODE_NAME
        valueFrom:
          fieldRef:
            fieldPath: spec.nodeName
      - name: MY_POD_IP
        valueFrom:
          fieldRef:
            fieldPath: status.podIP
```

Check it with `kubectl exec -it <pod> -- printenv`. For a shell inside the Pod, use `kubectl exec -it <pod> -- sh` (or `/bin/bash`).

Env vars are one of several sources for `env`: you can also pull values from ConfigMaps, Secrets and volumes. When the Downward API is not enough (for example, the node's full status), use the kubectl sidecar pattern above.

## Pause container

Every Pod runs a hidden pause container that holds the Pod's namespaces, which is why a Pod's IP stays the same when its app containers restart.

**The Docker comparison.** In the demo, a plain Docker container (`docker run ubuntu sleep 1000`) was inspected for its IP, removed and run again. The new container got a different IP. With plain containers, a restart can mean a new IP.

**In Kubernetes the unit is the Pod, and the Pod owns the IP** (`kubectl get pods -o wide` shows it). If a container inside the Pod crashes and restarts, the Pod IP does not change, because the pause container keeps running.

**What the pause container does**

- Holds the network namespace (and IPC namespace) that all containers in the Pod join, so they share one IP and can talk over `localhost`.
- Preserves the Pod IP across app container restarts.
- Acts as the Pod's parent: as long as it runs, the Pod is alive, even if an app container has died.
- Handles signals (`SIGINT`, `SIGTERM`, `SIGCHLD`) and reaps zombie processes when the Pod shares a PID namespace.

The code is tiny: a C program in the Kubernetes repo (`build/pause`), and Podman has its own pause in Go. On a node you can see many pause containers running, one per Pod (for example `crictl ps` or `ps aux | grep pause`).

## User namespaces

User namespaces map root (UID 0) inside a Pod to an unprivileged UID on the host, so a container breakout gives the attacker very little.

- Inside the Pod, the process sees UID 0 and GID 0 (root).
- On the host, the same process runs as a high, unprivileged UID/GID from a range assigned to that Pod (for example 6187...).
- Each Pod gets its own non-overlapping range, so one Pod's processes cannot touch another Pod's files.
- Enable per Pod with `hostUsers: false` in the Pod spec.
- The feature is beta from Kubernetes 1.30. The container runtime must support it; check your runtime's docs for the minimum version.

This is a plain Linux concept, not a Kubernetes invention: Linux users and groups with limited permissions, applied per Pod. The benefit is security. If an attacker escapes the container, they land as a user with almost no rights on the host.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: userns-demo
spec:
  hostUsers: false
  containers:
    - name: shell
      image: debian
      command: ["sleep", "infinity"]
```

To try it, build a 1.30+ cluster with kind (covered in the separate Kubernetes 1.30 video on the English channel).

## Pod disruptions and PodDisruptionBudget

A PodDisruptionBudget (PDB) limits how many Pods of an app can be down at once during voluntary disruptions such as node drains. It is a production high-availability tool, stable since Kubernetes 1.21.

**Two kinds of disruption**

| Voluntary (PDB applies) | Involuntary (PDB cannot help) |
| --- | --- |
| Draining a node for upgrade or maintenance (`kubectl drain`) | Hardware failure, power loss, data-centre fire, natural disaster |
| Deleting a Pod or Deployment (direct deletes bypass the PDB) | Cloud VM deleted by mistake |
| Cluster autoscaler removing a node | Kernel panic |
| Evictions through the Eviction API | Node out of resources |

**Protecting against involuntary disruptions**

- Set resource requests so Pods land on nodes that can run them.
- Run several replicas (for example 4 or 5).
- Add pod anti-affinity so replicas spread across nodes. With 4 nodes and 4 replicas, one replica per node; if 3 nodes die, one still serves traffic. Anti-affinity is covered in Scheduling.

The goal is that users (say, people streaming a cricket match) never see the outage.

**PDB fields**: set exactly one of `minAvailable` or `maxUnavailable` (a number or a percentage). The PDB finds its Pods through a label selector, the same labels-and-selectors mechanism Services use.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx
```

**Worked example.** A Deployment has 3 replicas on nodes A, B and C, and the PDB says `minAvailable: 2`, so 1 disruption is allowed.

1. `kubectl drain A`: one Pod is evicted, which is within budget. The Deployment recreates it on B or C.
2. `kubectl drain B`: one Pod can go. The next eviction would drop below 2, and there is no free node to reschedule onto, so the drain waits.
3. The node upgrade is blocked until enough Pods are running again.

### Demo

1. Apply a 3-replica nginx Deployment (`app: nginx` label) and the PDB above. `kubectl get pdb` shows MIN AVAILABLE 2, ALLOWED DISRUPTIONS 1.
2. Change the PDB to `minAvailable: 3`. Now ALLOWED DISRUPTIONS is 0.
3. `kubectl get pods -o wide` shows all Pods on one node. Run `kubectl drain <node> --ignore-daemonsets` (DaemonSet Pods cannot be drained, so they must be ignored).
4. The drain keeps retrying with: *Cannot evict pod as it would violate the pod's disruption budget.* Press Ctrl+C.

Without the PDB, the drain would evict every Pod at once. Starting new Pods takes time, so under heavy traffic the service would degrade.

**Note on rolling updates.** In the demo, `kubectl set image deployment/<name> nginx=nginx:1.16.1` replaced Pods one at a time. That pacing comes from the Deployment's rolling update strategy (`maxUnavailable` and `maxSurge`, both 25% by default), not from the PDB. A PDB only governs evictions (drains, autoscaler), so a rollout still proceeds even when the PDB allows 0 disruptions. Both protect availability and work side by side.

CKA tip: `kubectl set image` on an existing Deployment is a common exam task.

## Resource requests and limits

Requests decide where a Pod can be scheduled; limits cap what a container may use. Memory over its limit gets the container OOM-killed, while CPU over its limit is only throttled.

- **Request**: the amount reserved for the container. The scheduler adds up the requests of all Pods on each node, subtracts from the node's capacity, and only places the Pod where it fits.
- **Limit**: the maximum the container may use at runtime.
- Both can be set for `cpu` and `memory`, per container.

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"
  limits:
    cpu: "1"
    memory: "256Mi"
```

**Memory vs CPU behaviour**

|  | Memory | CPU |
| --- | --- | --- |
| Over the limit | Container is OOMKilled | Container is throttled, not killed |
| Kind of resource | Incompressible | Compressible |
| Spare capacity on the node | Not shared beyond the limit | Shared among Pods in proportion to their requests (Linux CFS) |

**CPU throttling and CFS.** The Linux Completely Fair Scheduler (CFS) splits spare CPU by request. If Pod A requests 600m and Pod B requests 300m with no limits, spare CPU is split 2:1. With a limit, CFS lets the container burst only briefly, then holds it back, so you see it rise, drop, rise again. CPU always comes from the node the Pod runs on; it can never borrow from another node.

**Over- vs under-utilisation**

- Request too low (100 MiB requested, always using 80–90% or more) → over-utilisation, risk of OOM and noisy behaviour.
- Request too high (1 GiB requested, using 100 MiB) → under-utilisation. The scheduler reserves capacity nobody uses, you add nodes, and cloud costs rise. Multiply by every replica.

**Recommended approach (the instructor's opinion; teams differ)**

- Memory: always set a request, and set limit = request.
- CPU: always set a request. A CPU limit is often unnecessary because CPU is compressible.
- Exception: the *noisy neighbour* problem, where a Pod without a CPU limit grows until it hogs the node's CPU. A limit prevents that.
- Another reason people set CPU limits too: it is required for the Guaranteed QoS class (below).

If you set nothing, the Pod is still created; it simply gets no guarantees (BestEffort).

## LimitRange, ResourceQuota and reserved CPU

A LimitRange gives every Pod in a namespace default requests and limits, plus min/max bounds, so developers who forget `resources` still get sane values.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: default
spec:
  limits:
    - type: Pod
      max:
        cpu: "2"
        memory: 1Gi
      min:
        cpu: 100m
        memory: 64Mi
    - type: Container
      max:
        cpu: "1"
        memory: 512Mi
      min:
        cpu: 50m
        memory: 32Mi
      default:          # limit applied when none is set
        cpu: 500m
        memory: 256Mi
      defaultRequest:   # request applied when none is set
        cpu: 250m
        memory: 128Mi
```

**Demo**

1. `kubectl run nginx --image=nginx`, then `kubectl get pod nginx -o yaml`: `resources: {}` is empty.
2. Delete the Pod, `kubectl apply -f limitrange.yaml`, check `kubectl get limitrange`.
3. Create the same Pod and `kubectl describe pod nginx`: the resources section is now filled from the LimitRange defaults.

**Related objects**

| Object | Scope | What it controls |
| --- | --- | --- |
| LimitRange | Namespace, per Pod/container | Defaults and min/max for each Pod or container |
| ResourceQuota | Namespace, total | Aggregate caps for the whole namespace (total CPU, memory, number of Pods, etc.) |
| Reserved CPU/memory | Node (kubelet flags) | Capacity kept back for the kubelet and system daemons (`--kube-reserved`, `--system-reserved`) |

## QoS classes

Kubernetes assigns every Pod a QoS class from its requests and limits. Under node resource pressure, BestEffort Pods are evicted first and Guaranteed Pods last.

| QoS class | Rule | Eviction order under node pressure |
| --- | --- | --- |
| Guaranteed | Every container sets CPU and memory requests and limits, and requests equal limits | Last |
| Burstable | At least one request or limit set, but not Guaranteed (for example only memory set) | Second |
| BestEffort | No requests or limits on any container | First |

This eviction is done by the kubelet when a node runs low on memory or disk. That is why some people insist on CPU limits too: without them a Pod can never be Guaranteed.

Check the class with `kubectl get pod <name> -o yaml` and look for `status.qosClass`.

**Demo**

1. Applied `best-effort.yaml` with no resources. It showed **Burstable**, because the LimitRange was still filling in defaults.
2. Deleted the LimitRange and re-applied: now **BestEffort**.
3. A Pod with only memory set: **Burstable**.
4. A Pod with CPU and memory requests equal to limits: **Guaranteed**.

In production: always set requests, or enforce them with a LimitRange.

## Homework, commands and what's next

**Homework**

- [ ] Read about reserved CPU (`--kube-reserved`, `--system-reserved`) on the kubelet, and explain it to others (tweet it).
- [ ] Apply the LimitRange, remove min/max and keep only `default`. Then try: CPU only, no CPU, different CPU values, different memory values. Check the resulting resources and QoS class each time.
- [ ] Re-run the PDB demo and the kubectl sidecar demo yourself.
- [ ] Build a 1.30+ cluster with kind and try user namespaces.

**Command cheat sheet**

| Task | Command |
| --- | --- |
| Watch Pods change state | `kubectl get pods -w` |
| See Pod IPs and nodes | `kubectl get pods -o wide` |
| Full Pod spec and status | `kubectl get pod <name> -o yaml` |
| Logs of one container | `kubectl logs <pod> -c <container>` |
| Shell into a Pod | `kubectl exec -it <pod> -- sh` |
| Forward a port | `kubectl port-forward <pod> 8080:80` |
| Update a Deployment image | `kubectl set image deployment/<name> <container>=<image:tag>` |
| List PDBs | `kubectl get pdb` |
| Drain a node | `kubectl drain <node> --ignore-daemonsets` |
| List LimitRanges | `kubectl get limitrange` |

**Next session**: Scheduling in depth, including node and pod affinity, anti-affinity, taints and tolerations.
