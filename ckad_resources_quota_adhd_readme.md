# 🧠 CKAD ADHD-Friendly Revision: `resources.requests`, `resources.limits` & `ResourceQuota`

> **Goal:** understand quickly how Kubernetes reserves resources, limits containers, and enforces a namespace budget.

---

## 🚀 30-second memory version

```text
requests = what the container asks/reserves for scheduling
limits   = the maximum the container is allowed to use
quota    = the total budget of the namespace
```

```text
Container resources → Pod total → Namespace ResourceQuota
```

---

## 🗺️ Visual map

```mermaid
flowchart TD
    A[Container] --> B[resources.requests]
    A --> C[resources.limits]
    B --> D[Scheduler places Pod on a Node]
    C --> E[CPU throttled / Memory OOMKilled if exceeded]
    A --> F[Pod total = sum of all containers]
    F --> G[Namespace ResourceQuota]
    G --> H{Within quota?}
    H -->|Yes| I[Pod accepted]
    H -->|No| J[Forbidden: exceeded quota]
```

---

## 1️⃣ `resources.requests`

**Meaning:** the minimum resources the container asks Kubernetes to reserve.

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
```

### Read it like this

```text
This container asks for:
- 100m CPU
- 256Mi memory
```

### CKAD exam idea

Kubernetes Scheduler uses `requests` to decide where to place the Pod.

```text
Node has enough free requested CPU/memory → Pod can be scheduled
Node does not have enough → Pod stays Pending
```

<details>
<summary>🧪 Quick self-test: what happens if no node has enough requested CPU?</summary>

The Pod stays in `Pending`.

Useful command:

```bash
kubectl describe pod <pod-name>
```

Look in the `Events` section for messages like:

```text
FailedScheduling
Insufficient cpu
Insufficient memory
```
</details>

---

## 2️⃣ `resources.limits`

**Meaning:** the maximum amount the container is allowed to use.

```yaml
resources:
  limits:
    cpu: "200m"
    memory: "512Mi"
```

### Read it like this

```text
This container can use at maximum:
- 200m CPU
- 512Mi memory
```

### CPU vs Memory behavior

| Resource | If the container exceeds the limit |
|---|---|
| CPU | It is slowed down / throttled |
| Memory | It may be killed with `OOMKilled` |

<details>
<summary>🧪 Quick self-test: what usually happens when memory limit is exceeded?</summary>

The container can be killed with:

```text
OOMKilled
```

Useful command:

```bash
kubectl describe pod <pod-name> | grep -A 10 "Last State"
```
</details>

---

## 3️⃣ Complete Pod example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
      limits:
        cpu: "200m"
        memory: "512Mi"
```

### Human translation

```text
I reserve 100m CPU and 256Mi RAM.
I can use up to 200m CPU and 512Mi RAM.
```

---

## 4️⃣ CPU units

```text
1 CPU  = 1000m
500m   = 0.5 CPU
250m   = 0.25 CPU
100m   = 0.1 CPU
```

Common CKAD values:

```yaml
cpu: "100m"
cpu: "250m"
cpu: "500m"
cpu: "1"
```

<details>
<summary>🧪 Quick self-test: 500m CPU equals how much CPU?</summary>

```text
500m = 0.5 CPU
```
</details>

---

## 5️⃣ Memory units

Common CKAD values:

```yaml
memory: "128Mi"
memory: "256Mi"
memory: "512Mi"
memory: "1Gi"
memory: "2Gi"
```

Memory is usually written with `Mi` or `Gi`.

---

## 6️⃣ Pod resources = sum of containers

If one Pod has two containers:

```text
app container:
  requests.cpu: 100m
  requests.memory: 256Mi

sidecar container:
  requests.cpu: 50m
  requests.memory: 128Mi
```

Then the Pod requests:

```text
CPU    = 150m
Memory = 384Mi
```

<details>
<summary>🧪 Quick self-test: why does this matter?</summary>

Because the Scheduler places the whole Pod on one Node.

It checks the total request of all containers inside the Pod.
</details>

---

## 7️⃣ `ResourceQuota` in a namespace

**Meaning:** total resource budget for a namespace.

A `ResourceQuota` does not limit one container only. It limits the total usage of the namespace.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-rq
  namespace: one
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```

### Read it like this

```text
In namespace one, all Pods together cannot exceed:

Total requests.cpu    <= 1 CPU
Total requests.memory <= 1Gi
Total limits.cpu      <= 2 CPU
Total limits.memory   <= 2Gi
```

---

## 8️⃣ Accepted vs rejected example

Namespace quota:

```text
requests.cpu: 1
requests.memory: 1Gi
limits.cpu: 2
limits.memory: 2Gi
```

### ✅ Accepted Pod

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

Why accepted?

```text
500m  <= 1 CPU
512Mi <= 1Gi
1 CPU <= 2 CPU
1Gi   <= 2Gi
```

### ❌ Rejected Pod

```yaml
resources:
  requests:
    cpu: "2"
    memory: "3Gi"
  limits:
    cpu: "3"
    memory: "4Gi"
```

Why rejected?

```text
requests.cpu 2   > 1
requests.memory 3Gi > 1Gi
limits.cpu 3     > 2
limits.memory 4Gi > 2Gi
```

Typical error:

```text
Error from server (Forbidden): exceeded quota
```

---

## 9️⃣ Imperative ResourceQuota command

```bash
kubectl create namespace one
```

```bash
kubectl create quota my-rq \
  --namespace=one \
  --hard=requests.cpu=1,requests.memory=1Gi,limits.cpu=2,limits.memory=2Gi
```

Verify:

```bash
kubectl get resourcequota -n one
kubectl describe resourcequota my-rq -n one
```

Example output idea:

```text
Resource            Used    Hard
requests.cpu        500m    1
requests.memory     512Mi   1Gi
limits.cpu          1       2
limits.memory       1Gi     2Gi
```

---

## 🔟 `LimitRange` vs `ResourceQuota`

| Object | Level | Role |
|---|---|---|
| `resources.requests` | Container | What the container asks for |
| `resources.limits` | Container | Maximum allowed for the container |
| `LimitRange` | Namespace | Min/max/default per Pod or container |
| `ResourceQuota` | Namespace | Total maximum for the namespace |

### ADHD memory trick

```text
LimitRange    = rules for each individual Pod/container
ResourceQuota = total budget of the namespace
```

---

## ✅ CKAD verification commands

### Check Pod requests and limits

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Requests:
Limits:
```

### Check quota

```bash
kubectl get quota -n <namespace>
kubectl describe quota -n <namespace>
```

### Check why a Pod was rejected or is Pending

```bash
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
kubectl describe pod <pod-name> -n <namespace>
```

---

## 🧩 Mini lab: create and verify

### Step 1 — Create namespace

```bash
kubectl create ns one
```

### Step 2 — Create ResourceQuota

```bash
kubectl create quota my-rq \
  -n one \
  --hard=requests.cpu=1,requests.memory=1Gi,limits.cpu=2,limits.memory=2Gi
```

### Step 3 — Create a valid Pod YAML

```bash
kubectl run nginx --image=nginx -n one --dry-run=client -o yaml > pod.yaml
```

Edit `pod.yaml` and add:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

Correct location:

```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "1"
        memory: "1Gi"
```

### Step 4 — Apply and verify

```bash
kubectl apply -f pod.yaml
kubectl get pod nginx -n one
kubectl describe quota -n one
kubectl describe pod nginx -n one
```

---

## 🧠 Final memory card

```text
requests = reservation for scheduling
limits   = max allowed usage
quota    = namespace total budget
```

```text
CPU over limit    → throttled
Memory over limit → OOMKilled
Quota exceeded    → Forbidden / exceeded quota
```

```text
kubectl describe pod <pod>      → check requests/limits
kubectl describe quota -n <ns>  → check namespace budget
kubectl get events -n <ns>      → check rejection messages
```

---

## 📚 Official docs

- Kubernetes Resource Management for Pods and Containers: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Kubernetes Resource Quotas: https://kubernetes.io/docs/concepts/policy/resource-quotas/
- Kubernetes Limit Ranges: https://kubernetes.io/docs/concepts/policy/limit-range/

---

## ✅ Study checklist

- [ ] I know the difference between `requests` and `limits`.
- [ ] I know that CPU over limit is throttled.
- [ ] I know that memory over limit can cause `OOMKilled`.
- [ ] I know `ResourceQuota` limits the namespace total.
- [ ] I know `LimitRange` sets min/max/default rules.
- [ ] I can create a quota with `kubectl create quota`.
- [ ] I can verify resources with `kubectl describe pod`.
- [ ] I can verify quota usage with `kubectl describe quota`.
