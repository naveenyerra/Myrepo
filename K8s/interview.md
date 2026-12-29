# 🚀 Kubernetes Senior Engineer — Complete Interview Preparation Guide
> kubeadm-based | Bare-metal & Cloud | kubectl-first | Real-world answers

---

## 📑 TABLE OF CONTENTS

1. [Interview Set 1 — Day-to-Day & Troubleshooting](#set-1)
2. [Interview Set 2 — Architecture, Upgrades & Advanced Topics](#set-2)
3. [Interview Set 3 — Deep Dive & Concepts](#set-3)
4. [Error Cheat Sheet — Common Errors & Fixes](#error-cheat-sheet)
5. [Quick Reference Commands](#quick-reference)

---

<a name="set-1"></a>
# 📋 INTERVIEW SET 1 — Day-to-Day & Troubleshooting

---

### Q1. Tell me about your day-to-day tasks.

- Morning starts with checking cluster health — `kubectl get nodes`, `kubectl get pods -A | grep -v Running`, alert triage from Prometheus/Grafana
- Review any overnight PagerDuty/AlertManager incidents
- Handle developer requests — namespace provisioning, RBAC, resource quota adjustments
- Cluster maintenance — certificate rotation checks, etcd backup verification, node drain/cordon for patching
- GitOps hygiene — reviewing ArgoCD sync status, fixing drift between Git and cluster state
- Capacity planning — checking node resource utilization via `kubectl top nodes`
- Participate in change management for upgrades, networking changes
- Runbook updates, post-mortems on any production incidents

---

### Q2. 15 worker nodes — schedule pods only on 5 specific nodes. How?

**Option A — Node Labels + nodeAffinity (preferred)**
```bash
# Label the 5 target nodes
kubectl label node <node-name> workload=app-team
```
```yaml
# In deployment spec
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: workload
          operator: In
          values: ["app-team"]
```

**Option B — Taints + Tolerations**
```bash
# Taint the 10 nodes you DON'T want pods on
kubectl taint node <node> dedicated=restricted:NoSchedule
```
- Only pods with a matching toleration will schedule on tainted nodes
- The 5 untainted nodes accept pods normally

**Best practice:** Combine both — labels for attraction, taints for strict exclusion on the other 10.

---

### Q3. Node showing DiskPressure — how do you check and access it?

**Step 1 — Confirm the condition:**
```bash
kubectl describe node <node-name> | grep -A5 Conditions
# Look for: DiskPressure: True
```

**Step 2 — Access the node:**
```bash
ssh -i <key> <user>@<node-ip>
# Or through bastion: ssh -J bastion-host <user>@<node-ip>
```

**Step 3 — Find disk hogs:**
```bash
df -hT                          # overall disk per filesystem
du -sh /var/lib/kubelet/*       # kubelet data
du -sh /var/lib/containerd/*    # container images and layers
du -sh /var/log/*               # log accumulation
```

**Common culprits & fixes:**
| Culprit | Fix |
|---------|-----|
| `/var/log` — runaway logs | Configure log rotation, `journalctl --vacuum-size=500M` |
| `/var/lib/containerd` — dangling images | `crictl rmi --prune` |
| Orphaned pod volumes | Check `/var/lib/kubelet/pods`, clean up manually |

**Before cleaning:** Cordon the node first — `kubectl cordon <node>`

---

### Q4. Two pods in separate namespaces can't communicate — what do you check?

**Step 1 — Get pod IPs:**
```bash
kubectl get pod <pod> -n <ns> -o wide
```

**Step 2 — Test connectivity:**
```bash
# By IP
kubectl exec -n ns1 <pod1> -- curl http://<pod2-ip>:<port>
# By DNS (correct format)
kubectl exec -n ns1 <pod1> -- curl http://<svc-name>.ns2.svc.cluster.local:<port>
```

**Step 3 — Check NetworkPolicy (most common cause):**
```bash
kubectl get networkpolicy -n ns1
kubectl get networkpolicy -n ns2
kubectl describe networkpolicy <policy> -n ns2
```

**Fix — allow cross-namespace ingress:**
```yaml
ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ns1
```

**Step 4 — Check Service and Endpoints:**
```bash
kubectl get svc -n ns2
kubectl get endpoints -n ns2
# Empty endpoints = label selector mismatch
```

**Step 5 — Verify CNI is healthy:**
```bash
kubectl get pods -n kube-system | grep -E "calico|cilium|flannel"
```

---

### Q5. Application exhausting resources — enforce limits so developers can't override?

Use **LimitRange** + **ResourceQuota** at the namespace level. These are enforced by the API server — developers cannot bypass them from their Deployment spec.

**LimitRange — sets default and maximum per container:**
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: resource-limits
  namespace: dev-team
spec:
  limits:
  - type: Container
    default:
      cpu: "500m"
      memory: "256Mi"
    max:
      cpu: "1"
      memory: "512Mi"
```

**ResourceQuota — caps total namespace consumption:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: dev-team
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "8"
    limits.memory: 8Gi
```

**Effect:** If a developer sets no limits → LimitRange injects defaults. If they exceed `max` → API server rejects the pod. Namespace-wide budget enforced by ResourceQuota.

---

### Q6. How to expose an application? How does a Service know which pods to target?

**Exposure options:**

| Method | Use Case |
|--------|----------|
| `ClusterIP` | Internal only — pod-to-pod (default) |
| `NodePort` | External via node IP + port (dev/test) |
| `LoadBalancer` | Cloud LB or on-prem with MetalLB |
| `Ingress` | HTTP/HTTPS with host/path routing (production) |

**Production flow:**
```
User → DNS → LoadBalancer/MetalLB VIP → Ingress Controller → Service (ClusterIP) → Pods
```

**How a Service finds its pods — Label Selectors:**
```yaml
# Service spec
selector:
  app: my-app
  env: production
```
- Service watches the API server for pods matching those labels
- **Endpoints** object is auto-populated with matching pod IPs
- Verify: `kubectl get endpoints <svc-name>`

---

### Q7. Kubelet not coming up on a node — what do you check?

**Step 1:**
```bash
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
```

**Step 2 — Common root causes:**

| Cause | Check | Fix |
|-------|-------|-----|
| Expired client certificate | `ls -la /var/lib/kubelet/pki/` | `kubeadm certs renew all` |
| Bad kubelet config | `cat /var/lib/kubelet/config.yaml` | Fix YAML syntax |
| Container runtime not running | `systemctl status containerd` | `systemctl restart containerd` |
| Swap enabled | `swapon --show` | `swapoff -a` |
| Disk full / inode exhaustion | `df -h && df -ih` | Clean disk |

**Step 3 — After fix:**
```bash
systemctl daemon-reload
systemctl restart kubelet
```

---

### Q8. Application not accessible — full troubleshooting flow.

Work **outside → in:**

```
DNS → LB/Ingress → Service → Endpoints → Pod → App
```

1. **DNS:** `nslookup app.example.com` — resolves to correct IP?
2. **Ingress:** `kubectl get ingress -n <ns>` — correct host/path/backend?
3. **Ingress Controller pods:** `kubectl get pods -n ingress-nginx`
4. **Service:** `kubectl get svc -n <ns>` — correct port?
5. **Endpoints:** `kubectl get endpoints <svc> -n <ns>` — empty = label mismatch
6. **Pods:** `kubectl get pods -n <ns>` — CrashLoopBackOff? Pending?
7. **Logs:** `kubectl logs <pod> -n <ns> --previous`
8. **Describe:** `kubectl describe pod <pod>` — OOMKilled? Probe failing?
9. **NetworkPolicy:** `kubectl get networkpolicy -n <ns>`
10. **Resources:** `kubectl top pod <pod>` — CPU throttling?

---

### Q9. Upgrade issues faced and how resolved.

**Real issues from production:**

| Issue | Detection | Resolution |
|-------|-----------|------------|
| Deprecated API versions (extensions/v1beta1) | `kubent`, `pluto` pre-upgrade | Update manifests to new API versions before upgrade |
| CNI incompatibility | Post-upgrade pod networking broken | Check CNI compatibility matrix, upgrade CNI first |
| PDB blocking node drain | `kubectl drain` hangs | `kubectl get pdb -A`, coordinate with app teams to adjust |
| etcd version mismatch | kubeadm upgrade fails | Backup etcd, follow kubeadm upgrade sequence |
| Helm charts using old APIs | Apps fail after upgrade | Use `helm-mapkubeapis` plugin |
| Node not rejoining after upgrade | Node stays NotReady | Run `kubeadm upgrade node` on worker, restart kubelet |

**Pre-upgrade checklist:**
```bash
kubent                                    # deprecated API scan
pluto detect-helm -o wide                 # Helm chart API scan
kubeadm upgrade plan                      # version compatibility check
etcdctl snapshot save /backup/etcd.db     # backup etcd
```

---

### Q10. During upgrade, some operators are Degraded — how to resolve?

> ⚠️ In kubeadm Kubernetes, "operators" are Helm-deployed components. There are no ClusterOperators like in OpenShift.

**Step 1 — Identify degraded components:**
```bash
kubectl get pods -A | grep -v Running
kubectl get deployments -A | grep -v "1/1\|2/2\|3/3"
```

**Step 2 — Check logs:**
```bash
kubectl logs -n <operator-ns> <operator-pod> --previous
kubectl describe pod <operator-pod> -n <operator-ns>
```

**Step 3 — Common post-upgrade causes:**
- **Deprecated API** — operator using removed API group
- **RBAC gap** — new Kubernetes version added APIs, operator's ClusterRole needs updating
- **Image incompatibility** — operator image built for older kube version
- **Webhook cert expired** — admission webhook from operator failing

**Step 4 — Fix:**
```bash
# Upgrade operator via Helm
helm upgrade <operator> <chart> --version <compatible-version> -n <ns>

# Check cert-manager webhook if cert issue
kubectl get certificate -n <operator-ns>
```

---

### Q11. How many operators in your project?

Typical production cluster:
- **cert-manager** — TLS certificate automation
- **external-dns** — DNS record management
- **ArgoCD** — GitOps delivery
- **Prometheus Operator** — monitoring stack
- **Velero** — backup and restore
- **MetalLB** — bare-metal load balancing
- **NGINX Ingress Controller**
- **Cluster Autoscaler** (cloud environments)

Total: roughly **8–12** depending on project requirements.

---

### Q12. From which user are you accessing the cluster?

- Day-to-day: dedicated **service account** or personal user bound to a ClusterRole via RBAC — never raw `cluster-admin`
- CI/CD (ArgoCD, Terraform): dedicated SAs with least-privilege RBAC
- Break-glass/emergency: `cluster-admin` kubeconfig stored in HashiCorp Vault — access is audited and time-limited
- We never use the default `kubernetes-admin` kubeconfig for daily work — separation of duties

```bash
kubectl config get-contexts          # list available contexts
kubectl config current-context       # show active context
kubectl auth can-i "*" "*"           # check your own permissions
```

---

<a name="set-2"></a>
# 📋 INTERVIEW SET 2 — Architecture, Upgrades & Advanced Topics

---

### Q1. Explain Kubernetes architecture.

**Control Plane:**
| Component | Role |
|-----------|------|
| `kube-apiserver` | Front door — all communication goes through it; validates and stores objects |
| `etcd` | Distributed key-value store — single source of truth for all cluster state |
| `kube-scheduler` | Watches unscheduled pods, assigns them to nodes based on resources/affinity/taints |
| `kube-controller-manager` | Runs all controllers: Node, Deployment, ReplicaSet, Endpoint, etc. |
| `cloud-controller-manager` | Integrates with cloud provider APIs (AWS, GCP, Azure) |

**Worker Node:**
| Component | Role |
|-----------|------|
| `kubelet` | Agent on every node — ensures pods described in PodSpecs are running |
| `kube-proxy` | Manages iptables/ipvs rules for Service networking |
| Container Runtime | containerd or CRI-O — actually runs containers |

**Supporting components:**
- **CoreDNS** — cluster DNS resolution
- **CNI plugin** — pod networking (Calico, Cilium, Flannel)
- **Ingress Controller** — external HTTP/HTTPS routing

**Key flow:** User → kubectl → kube-apiserver → etcd (stored) → controllers act → scheduler places pods → kubelet runs containers

---

### Q2. Check cluster version.

```bash
kubectl version --short
kubectl get nodes                    # shows node kubelet versions
kubeadm version                      # kubeadm tool version
kubectl version -o yaml              # full version details
```

---

### Q3. Steps to install Kubernetes using kubeadm (equivalent of UPI).

1. **Provision infrastructure** — VMs/bare-metal, static IPs, disable swap, set hostnames
2. **Install prerequisites on ALL nodes:**
   ```bash
   # Kernel modules
   modprobe overlay && modprobe br_netfilter
   # sysctl settings
   echo "net.bridge.bridge-nf-call-iptables=1" >> /etc/sysctl.conf
   echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
   sysctl --system
   # Install containerd, kubeadm, kubelet, kubectl
   apt-get install -y containerd kubeadm kubelet kubectl
   ```
3. **Initialize control plane:**
   ```bash
   kubeadm init \
     --control-plane-endpoint=<VIP-or-LB>:6443 \
     --upload-certs \
     --pod-network-cidr=192.168.0.0/16
   ```
4. **Configure kubeconfig:**
   ```bash
   mkdir -p ~/.kube
   cp /etc/kubernetes/admin.conf ~/.kube/config
   ```
5. **Install CNI plugin:**
   ```bash
   kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
   ```
6. **Join worker nodes:**
   ```bash
   kubeadm join <control-plane>:6443 \
     --token <token> \
     --discovery-token-ca-cert-hash sha256:<hash>
   ```
7. **Install add-ons:** Ingress Controller, MetalLB, cert-manager, Prometheus stack

---

### Q4. Steps to upgrade a kubeadm cluster.

> Never skip minor versions. Always upgrade one at a time: 1.27 → 1.28 → 1.29

**Pre-upgrade:**
```bash
kubent                                    # check deprecated APIs
pluto detect-helm -o wide                 # check Helm chart APIs
etcdctl snapshot save /backup/pre-upgrade-etcd.db   # backup etcd
```

**On Control Plane node:**
```bash
apt-get update
apt-get install kubeadm=1.XX.X-00
kubeadm upgrade plan                       # shows what will change
kubeadm upgrade apply v1.XX.X
apt-get install kubelet=1.XX.X-00 kubectl=1.XX.X-00
systemctl daemon-reload && systemctl restart kubelet
```

**On each Worker node (from control plane first):**
```bash
kubectl drain <worker-node> --ignore-daemonsets --delete-emptydir-data
# SSH into worker
apt-get install kubeadm=1.XX.X-00
kubeadm upgrade node
apt-get install kubelet=1.XX.X-00
systemctl daemon-reload && systemctl restart kubelet
# Back on control plane
kubectl uncordon <worker-node>
```

---

### Q5. What does CVO do? (Kubernetes equivalent)

> ⚠️ CVO (Cluster Version Operator) is OpenShift-specific. Kubernetes equivalent is `kubeadm upgrade` + component controllers.

- `kubeadm upgrade plan` — checks available versions, validates compatibility
- `kubeadm upgrade apply` — upgrades kube-apiserver, controller-manager, scheduler, kube-proxy, CoreDNS, etcd
- No single auto-operator manages this — it's deliberate and manual
- **Cluster API (CAPI)** is the Kubernetes-native equivalent for automated cluster lifecycle management

---

### Q6. Certificate renewal — wildcard and API certs.

**Check expiry:**
```bash
kubeadm certs check-expiration
```

**Renew control plane certs:**
```bash
kubeadm certs renew all
# Restart static pod components
kubectl delete pod -n kube-system kube-apiserver-<node>
kubectl delete pod -n kube-system kube-controller-manager-<node>
cp /etc/kubernetes/admin.conf ~/.kube/config   # refresh kubeconfig
```

**Wildcard certs via cert-manager + Let's Encrypt (DNS-01):**
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-cert
spec:
  secretName: wildcard-tls
  dnsNames:
  - "*.example.com"
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```
- DNS-01 challenge required for wildcard — integrates with Route53, Cloudflare
- cert-manager auto-renews 30 days before expiry

---

### Q7. Process to onboard a new user to the cluster.

**Step 1 — Create user credentials:**
```bash
openssl genrsa -out john.key 2048
openssl req -new -key john.key -out john.csr -subj "/CN=john/O=dev-team"
# Submit CSR to Kubernetes
kubectl apply -f - <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: john
spec:
  request: $(base64 < john.csr | tr -d "\n")
  signerName: kubernetes.io/kube-apiserver-client
  usages: ["client auth"]
EOF
kubectl certificate approve john
```

**Step 2 — Create kubeconfig for user**

**Step 3 — Assign RBAC:**
```yaml
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: john-dev-access
  namespace: dev
subjects:
- kind: User
  name: john
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

**For enterprise:** Use OIDC (Okta, Azure AD) — groups map to ClusterRoles, no manual cert management.

---

### Q8. Application not accessible — troubleshooting flow.

```
DNS → LoadBalancer → Ingress → Service → Endpoints → Pod → Container Port → App
```

At each layer, ask:
- **DNS:** `nslookup app.example.com` → correct IP?
- **LB reachable?** `curl -v http://<lb-ip>` → TCP connect?
- **Ingress correct?** `kubectl describe ingress -n <ns>` → host/path/backend right?
- **Service selector?** `kubectl get svc -n <ns> -o yaml`
- **Endpoints populated?** `kubectl get endpoints <svc> -n <ns>`
- **Pod healthy?** `kubectl get pods -n <ns>` → Running? Restart count?
- **Pod logs?** `kubectl logs <pod> --previous`
- **NetworkPolicy?** `kubectl get networkpolicy -n <ns>`
- **Resources?** `kubectl top pod` → CPU throttled?

---

### Q9. Taints and Tolerations — use cases.

**Taint a node:**
```bash
kubectl taint node gpu-node gpu=true:NoSchedule
```

**Pod toleration:**
```yaml
tolerations:
- key: "gpu"
  operator: "Equal"
  value: "true"
  effect: "NoSchedule"
```

**Three taint effects:**
| Effect | Behavior |
|--------|----------|
| `NoSchedule` | Don't schedule new pods without toleration |
| `PreferNoSchedule` | Soft — try to avoid, not mandatory |
| `NoExecute` | Evict existing pods + don't schedule new ones |

**Real-world use cases:**
- GPU nodes — only ML workloads tolerate them
- Infra nodes — only monitoring/ingress pods go there
- Spot/preemptible nodes — fault-tolerant batch workloads only
- Maintenance — `NoExecute` immediately evicts all pods from node

---

### Q10. What is PodDisruptionBudget (PDB)?

**Definition:** PDB limits how many pods of an application can be simultaneously unavailable during **voluntary disruptions** (node drain, cluster upgrade).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2        # OR: maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```

**How it works:**
- During `kubectl drain`, Kubernetes checks PDB before evicting each pod
- If eviction would violate PDB → drain waits until another pod comes up first
- Protects quorum for databases — never lose more than 1 Kafka/Cassandra pod at once

**Important:** PDB only protects against **voluntary** disruptions. Node crashes bypass PDB.

---

### Q11. Cluster backup — how to take and restore.

**Key components to back up:**

| Component | Tool | Method |
|-----------|------|--------|
| etcd | etcdctl | `etcdctl snapshot save` |
| Kubernetes resources | Velero | `velero backup create` |
| Persistent Volumes | Velero + Restic/CSI | Filesystem-consistent snapshot |
| PKI certificates | Manual | Copy `/etc/kubernetes/pki/` |

**etcd backup (most critical):**
```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

**Velero backup:**
```bash
velero backup create full-cluster-backup --include-namespaces "*"
velero restore create --from-backup full-cluster-backup
```

**etcd restore:**
```bash
etcdctl snapshot restore /backup/etcd.db --data-dir=/var/lib/etcd-restore
# Update etcd static pod manifest to use new data dir
```

---

### Q12. StatefulSet vs Deployment — stateful vs stateless.

| Aspect | Deployment (Stateless) | StatefulSet (Stateful) |
|--------|----------------------|----------------------|
| Pod identity | Random (app-xyz123) | Stable, ordered (app-0, app-1, app-2) |
| Storage | Shared or ephemeral | Each pod gets dedicated PVC |
| Scaling order | Any order | Sequential (0→1→2 up, 2→1→0 down) |
| DNS | Service DNS only | Each pod: `pod-0.svc.ns.svc.cluster.local` |
| Pod replacement | New name each time | Same name + same PVC |
| Use case | Web servers, APIs, microservices | Databases, Kafka, ZooKeeper, Elasticsearch |

**Key insight:** StatefulSets guarantee **pod identity persists** — critical for clustered databases that use hostname for cluster membership.

---

### Q13. Application database backup.

**PostgreSQL:**
```bash
kubectl exec -n db postgres-0 -- pg_dump -U postgres mydb > backup-$(date +%Y%m%d).sql
# Physical backup:
kubectl exec -n db postgres-0 -- pg_basebackup -D /backup -Ft -z
```

**MySQL/MariaDB:**
```bash
kubectl exec -n db mysql-0 -- mysqldump -u root -p mydb > backup.sql
```

**Automated via Kubernetes CronJob:**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"     # 2 AM daily
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: postgres:15
            command: ["pg_dump", "-h", "postgres-svc", "-U", "postgres", "mydb"]
```

**Production grade:** Use database operators (Postgres Operator, Percona Operator) — they have native backup CRDs with S3 integration.

---

### Q14. Key monitoring components.

**My standard production monitoring stack:**

| Tool | Purpose |
|------|---------|
| **Prometheus** | Metrics collection + alerting engine |
| **Grafana** | Dashboards — cluster, node, app metrics |
| **Alertmanager** | Routes alerts → Slack, PagerDuty, email |
| **kube-state-metrics** | Exposes K8s object state as metrics |
| **node-exporter** | Hardware and OS metrics per node |
| **Loki + Promtail** | Log aggregation |
| **Jaeger/Tempo** | Distributed tracing |

**Key alerts maintained:**
- Node CPU/memory/disk thresholds
- Pod CrashLoopBackOff, OOMKilled
- PVC usage > 80%
- etcd latency and DB size
- Certificate expiry (cert-manager exposes metrics)
- API server error rate and latency

---

### Q15. OLM (Operator Lifecycle Manager) — Kubernetes equivalent.

> ⚠️ OLM is OpenShift-specific. In Kubernetes, use Helm + operator-sdk.

| OpenShift OLM | Kubernetes Equivalent |
|---------------|----------------------|
| OLM CatalogSource | Helm repository / ArtifactHub |
| Subscription | `helm install` / `helm upgrade` |
| CSV (ClusterServiceVersion) | Helm Chart |
| InstallPlan | `helm upgrade --install` |

**OLM can also be installed standalone on Kubernetes** for environments that want operator lifecycle management without OpenShift.

---

### Q16. Have you created cluster deployment setup?

Full IaC cluster provisioning pipeline:
- **Terraform** — provision VMs, networking, security groups
- **Ansible** — node preparation (packages, kernel settings, containerd)
- **kubeadm** — cluster bootstrap (init + join)
- **ArgoCD** — post-install GitOps bootstrap (cert-manager, ingress, monitoring)
- **Helm** — package management for cluster add-ons

For cloud-native: **Cluster API (CAPI)** for declarative cluster lifecycle.

---

### Q17. Bootstrap node having issues during upgrade — correction + troubleshoot.

> ⚠️ Correction: In kubeadm Kubernetes, there is **no bootstrap node during upgrades**. A bootstrap node is used only during initial cluster installation to generate ignition/config files. During upgrades, you work with **control plane nodes** and **worker nodes** only.

**If the first control plane node has issues during upgrade:**
```bash
# Check what failed
kubeadm upgrade apply v1.XX.X      # look at error output carefully
journalctl -u kubelet -f
kubectl get pods -n kube-system

# Check etcd health before retrying
ETCDCTL_API=3 etcdctl endpoint health [--cert flags]

# Check cert expiry
kubeadm certs check-expiration
```

**Common issues:**
- etcd not healthy → fix etcd before proceeding
- Image pull failure → check containerd, network access to registry
- Partial upgrade state → restore etcd from pre-upgrade snapshot, re-run

---

### Q18. Authentication operator down during upgrade — Kubernetes equivalent.

> ⚠️ In kubeadm Kubernetes, there is no separate "authentication operator". Authentication is handled by **kube-apiserver** flags (OIDC, webhook, cert-based).

**Troubleshoot kube-apiserver auth issues:**
```bash
kubectl get pods -n kube-system | grep kube-apiserver
kubectl logs -n kube-system kube-apiserver-<node>
kubectl describe pod kube-apiserver-<node> -n kube-system
```

**Common post-upgrade auth failures:**
- OIDC provider URL changed → check `--oidc-issuer-url` in apiserver manifest
- Webhook auth config file missing/malformed
- OIDC endpoint certificate expired

**Fix — edit static pod manifest:**
```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Kubelet auto-restarts the pod when manifest changes
```

---

### Q19. Cordon vs Uncordon vs Drain.

| Command | Effect | When to Use |
|---------|--------|-------------|
| `kubectl cordon <node>` | Marks `SchedulingDisabled` — no new pods, existing untouched | Node needs investigation, stop new pods landing |
| `kubectl uncordon <node>` | Removes `SchedulingDisabled` — accepts new pods again | After maintenance is done |
| `kubectl drain <node>` | Cordon + evict ALL existing pods (respects PDB) | Before node patching, replacement, shutdown |

```bash
kubectl cordon node-1
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data
# Do maintenance...
kubectl uncordon node-1
```

---

### Q20. Node Affinity and Pod Anti-Affinity.

**Node Affinity — attract pods to specific nodes:**
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:   # hard rule
      nodeSelectorTerms:
      - matchExpressions:
        - key: disk-type
          operator: In
          values: ["ssd"]
    preferredDuringSchedulingIgnoredDuringExecution:  # soft rule
    - weight: 1
      preference:
        matchExpressions:
        - key: zone
          operator: In
          values: ["us-east-1a"]
```

**Pod Anti-Affinity — spread pods across nodes/zones:**
```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: my-app
      topologyKey: kubernetes.io/hostname   # one pod per node
```

**Real use cases:**
- Node affinity: GPU jobs → GPU nodes, hot-path services → SSD nodes
- Pod anti-affinity: 3 replicas → 3 different nodes (HA), DB pods → different failure domains

---

### Q21. What happens when you run `kubectl apply -f deploy.yaml`?

Full chain of events:

```
kubectl → kube-apiserver → etcd → controllers → scheduler → kubelet → containerd → CNI → Running pod
```

1. **kubectl** serializes YAML to JSON, sends HTTP PATCH/POST to kube-apiserver
2. **kube-apiserver:**
   - **Authentication** — validates identity (cert, token, OIDC)
   - **Authorization** — RBAC check: can this user apply Deployment in this namespace?
   - **Admission Controllers** — MutatingWebhook (inject sidecars, set defaults) → ValidatingWebhook (enforce policies)
   - Schema validation against OpenAPI spec
3. **Object written to etcd** — persisted, response returned to kubectl
4. **Deployment Controller** detects change via watch, creates/updates ReplicaSet
5. **ReplicaSet Controller** detects desired vs actual pod count, creates Pod objects
6. **kube-scheduler** picks best node for unscheduled pods, writes node name to pod spec
7. **kubelet** on assigned node detects pod via watch, calls containerd via CRI
8. **containerd** pulls image, creates container
9. **CNI plugin** assigns pod IP, sets up network interfaces
10. Pod → `ContainerCreating` → `Running`

---

### Q22. Add a second Ingress Controller to distribute load — is it possible?

**Yes — standard production pattern.**

**Step 1 — Deploy second controller with different IngressClass:**
```bash
helm install ingress-nginx-internal ingress-nginx/ingress-nginx \
  --set controller.ingressClassResource.name=nginx-internal \
  --set controller.ingressClassResource.controllerValue="k8s.io/ingress-nginx-internal" \
  --set controller.service.loadBalancerIP=<dedicated-ip>
```

**Step 2 — Ingress resources specify which class:**
```yaml
metadata:
  annotations:
    kubernetes.io/ingress.class: "nginx-internal"    # routes to 2nd controller
```

**Split strategies:**
- By team/namespace — public-facing vs internal
- By criticality — critical apps on controller-1, batch on controller-2
- By traffic type — external internet vs internal service mesh

**Benefits:**
- Blast radius reduction — controller crash affects only its apps
- Independent scaling and configuration
- Different SSL policies, timeouts, buffer sizes per controller

---

### Q23. ACM (Advanced Cluster Manager) — Kubernetes equivalent.

> ACM is built on **Open Cluster Management (OCM)** — open source and usable standalone on Kubernetes.

**Kubernetes equivalents:**
- **Cluster API (CAPI)** — declarative cluster lifecycle (create, upgrade, delete via CRDs)
- **Open Cluster Management (OCM)** — multi-cluster policy and workload distribution
- **ArgoCD ApplicationSets** — deploy workloads across multiple clusters from one instance

**For GitOps-driven teams:** ArgoCD + ApplicationSets covers 80% of ACM's value without the full ACM stack.

---

### Q24. MetalLB — purpose and when to use.

**Problem:** On bare-metal Kubernetes, `Service type: LoadBalancer` stays in `<pending>` forever — no cloud provider to provision an LB.

**MetalLB** implements LoadBalancer services for bare-metal clusters.

**Two modes:**
| Mode | How it works | Use case |
|------|-------------|----------|
| Layer 2 | One node responds to ARP for the VIP | Simple setup, no BGP router needed |
| BGP | Advertises VIP routes via BGP to physical routers | True load balancing, production-grade |

**Config:**
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.1.100-192.168.1.120
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advert
  namespace: metallb-system
```

**When to use:** Any on-prem or bare-metal Kubernetes cluster needing real external IPs for Services.

---

### Q25. ArgoCD managing 10 clusters from one instance.

**Yes — this is exactly what ArgoCD is designed for.**

**Register clusters:**
```bash
argocd cluster add <kubeconfig-context-name>
# Creates a Secret in argocd namespace with cluster credentials
```

**Deploy to all 10 clusters using ApplicationSet:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: deploy-all-clusters
  namespace: argocd
spec:
  generators:
  - clusters: {}             # auto-discovers ALL registered clusters
  template:
    metadata:
      name: "{{name}}-myapp"
    spec:
      source:
        repoURL: https://github.com/org/repo
        path: apps/myapp
        targetRevision: main
      destination:
        server: "{{server}}"
        namespace: myapp
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

**Available generators:**
- `clusters` — auto-discovers all registered clusters
- `list` — explicit list of clusters
- `git` — generate apps from Git directory structure
- `matrix` — combine multiple generators

**Result:** Add new cluster → register → ApplicationSet auto-creates the Application. Single Git repo drives all 10 clusters.

---

### Q26. Supplemental Groups — what are they and use case.

**Supplemental groups** are additional Linux Group IDs (GIDs) assigned to a container process, beyond its primary GID.

```yaml
spec:
  securityContext:
    fsGroup: 2000              # volume files chowned to this GID
    supplementalGroups: [1000, 2000, 3000]
```

**Use cases:**

| Scenario | How supplementalGroups helps |
|----------|------------------------------|
| NFS shared storage | Files owned by GID 1001 on NFS. Pod needs GID 1001 to read/write without running as root |
| Multi-tenant NAS | Different teams share storage. Each team's pods get appropriate GID |
| fsGroup | Kubernetes chowns mounted volume to this GID so containers can write to it |

**Key distinction:**
- `supplementalGroups` — additional GIDs for process permissions
- `fsGroup` — Kubernetes uses this to recursively chown mounted volumes

---

### Q27. `kubectl apply` vs `kubectl create`.

| Aspect | `kubectl create` | `kubectl apply` |
|--------|-----------------|-----------------|
| Type | Imperative | Declarative |
| If resource exists | Error: `AlreadyExists` | Merges/patches changes |
| State tracking | None | Stores last-applied config in annotation |
| Idempotent | ❌ No | ✅ Yes |
| CI/CD safe | ❌ No | ✅ Yes |
| Best for | Quick one-offs, generating YAML | GitOps, automation, production |

```bash
# Imperative — fails if already exists
kubectl create deployment nginx --image=nginx

# Generate YAML without applying
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml

# Declarative — create or update
kubectl apply -f deployment.yaml

# Force replace (destructive — deletes and recreates)
kubectl replace --force -f deployment.yaml
```

---

<a name="set-3"></a>
# 📋 INTERVIEW SET 3 — Deep Dive & Concepts

---

### Q1. What is a Static Pod? Why is it called static? What's the major thing?

**Definition:** A static pod is managed **directly by kubelet** on a specific node — bypassing the API server, scheduler, and controllers entirely.

**Why "static":** The pod spec lives as a YAML file in a local directory (default: `/etc/kubernetes/manifests/`). kubelet watches this directory and directly creates/manages the pod.

**The major thing — this is how control plane runs:**
- **kube-apiserver, etcd, kube-controller-manager, kube-scheduler** — all run as static pods
- They survive even if the API server is down — kubelet manages them independently
- Cannot be deleted via `kubectl delete pod` — kubelet immediately recreates them
- To truly remove: delete the file from `/etc/kubernetes/manifests/`
- They appear in `kubectl get pods -n kube-system` with node-name suffix: `kube-apiserver-control-plane-1`

```bash
ls /etc/kubernetes/manifests/
# etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
```

---

### Q2. Liveness vs Readiness vs Startup Probes.

| Probe | Question | Failure Action | Use Case |
|-------|----------|---------------|----------|
| **Liveness** | Is the container alive? | Restart container | Detect deadlock, hung process |
| **Readiness** | Is container ready for traffic? | Remove from Service Endpoints | App starting, DB connection not ready |
| **Startup** | Has app finished starting? | Restart if threshold exceeded | Slow-starting apps — Java, legacy |

**Key rules:**
- Liveness failure = container **restart** → can cause CrashLoopBackOff if misconfigured
- Readiness failure = pod stays alive but **removed from Service endpoint list** — no traffic
- Startup probe **disables** liveness and readiness until it succeeds

**Example — startup probe for slow app:**
```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10       # 30 x 10s = 5 minutes to start before liveness kicks in

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 15

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
```

**Pro tip:** Always use startup probe for apps with startup time > 30 seconds. Without it, liveness kills a healthy container that's just initializing.

---

### Q3. Single cluster upgrade — how to check application compatibility first?

**Pre-upgrade compatibility check process:**

**Step 1 — Scan for deprecated/removed APIs:**
```bash
# kubent — scans live cluster objects
kubent

# pluto — scans Helm releases and local manifests
pluto detect-helm -o wide
pluto detect-files -d ./manifests
```

**Step 2 — Check Helm chart compatibility:**
```bash
helm list -A
# Cross-reference each chart version with target Kubernetes version support matrix
```

**Step 3 — Review Kubernetes changelog** for target version:
- Removed APIs (e.g., PodSecurityPolicy removed in 1.25, Ingress `extensions/v1beta1` in 1.22)
- Scheduler behavior changes
- kubelet config changes

**Step 4 — Validate in non-production:**
- Spin up a cluster at target version
- Deploy your workloads, run smoke tests

**Step 5 — Check add-on compatibility:**
- CNI plugin, CSI driver, Ingress Controller — each has its own Kubernetes version support matrix
- Check cert-manager, Prometheus Operator, etc.

**Step 6 — PodSecurity check (1.25+):**
```bash
# PSP removed in 1.25 — ensure pods comply with PodSecurity Admission standards
kubectl label --dry-run=server --overwrite ns <namespace> \
  pod-security.kubernetes.io/enforce=restricted
```

---

### Q4. Terraform — importing colleague's resources into your state file.

**The command:**
```bash
terraform import <resource_type>.<resource_name> <cloud-resource-id>

# Example — import existing EC2 instance
terraform import aws_instance.web_server i-0abc1234def56789
```

**Full process:**
1. **Write the resource block** in your `.tf` file matching the existing resource
2. **Run `terraform import`** — pulls real resource state into `.tfstate`
3. **Run `terraform plan`** — verify zero unintended changes (drift check)
4. **Adjust `.tf` code** until `plan` shows no changes
5. Repeat for each resource

**For merging state files (colleague has a separate `.tfstate`):**
```bash
# Move resources between states
terraform state mv -state-out=other.tfstate <resource> <resource>

# Or use state pull/push
terraform state pull > merged-state.json
# Edit JSON manually (risky)
terraform state push merged-state.json
```

**Best practice:** Use **remote state with locking from day one** (S3 + DynamoDB, Terraform Cloud) so the whole team shares one state file and avoids merge conflicts entirely.

---

### Q5. Application Load Balancer (ALB) vs Network Load Balancer (NLB).

| Aspect | ALB (Layer 7) | NLB (Layer 4) |
|--------|--------------|--------------|
| OSI Layer | Layer 7 — HTTP/HTTPS | Layer 4 — TCP/UDP |
| Routing logic | Host headers, URL paths, cookies, query strings | IP address + port only |
| TLS termination | Yes — offloads SSL at LB | Pass-through or terminate at LB |
| Latency | Slightly higher (deep packet inspection) | Ultra-low latency (no packet inspection) |
| Protocols | HTTP, HTTPS, gRPC, WebSocket | TCP, UDP, TLS |
| Health checks | HTTP status codes (200, 301, etc.) | TCP connect, ICMP ping |
| Sticky sessions | Cookie-based (app-level) | Source IP-based |
| Kubernetes mapping | Ingress + Ingress Controller | `Service type: LoadBalancer` |
| Use case | Web apps, APIs, microservices | Databases, gaming, real-time, IoT, high throughput |

**Key interview distinction:**
- ALB understands **application content** — can route `/api` to one service, `/web` to another
- NLB is **transparent** — just forwards TCP/UDP packets, doesn't inspect content
- NLB handles millions of requests/sec with < 1ms latency — ALB cannot match this

---

### Q6. Site-to-Site VPN — steps and main requirements.

**Main requirements:**
- Static public IPs on both VPN endpoints (or dynamic DNS)
- **Non-overlapping** IP address ranges on both sides — this is the most common mistake
- Compatible IPsec/IKEv2 on both sides
- Firewall allowing: UDP 500 (IKE), UDP 4500 (NAT-T), Protocol 50 (ESP)

**Steps:**

1. **Plan IP addressing:**
   - Site A: `10.0.0.0/16`
   - Site B: `192.168.0.0/16`
   - Must not overlap

2. **Configure VPN gateway on Site A (strongSwan on Linux):**
   - Define IKE Phase 1: encryption (AES-256), integrity (SHA-256), DH group (14+)
   - Define pre-shared key or certificate auth
   - Define peer IP (Site B public IP)
   - Define traffic selectors (which subnets go through tunnel)

3. **Mirror config on Site B** with reversed peer IPs, same proposals

4. **Establish tunnel:**
   - Phase 1 (IKE SA) → identity verification, key exchange
   - Phase 2 (IPsec SA) → data encryption tunnel established

5. **Add routes** on both sides to forward traffic for remote subnet through VPN interface

6. **Adjust MTU** — VPN adds overhead, set tunnel interface MTU to ~1400

7. **Test:**
   ```bash
   ping <remote-subnet-IP>
   traceroute <remote-IP>    # should show VPN tunnel path
   ```

8. **Monitor:** Check tunnel renegotiation (Phase 1: ~8h, Phase 2: ~1h), set up alerts for tunnel down

**In Kubernetes context:** strongSwan can run as a pod/DaemonSet on specific nodes to terminate site-to-site IPsec tunnels into the cluster.

---

<a name="error-cheat-sheet"></a>
# ⚙️ ERROR CHEAT SHEET — Common Kubernetes Errors

---

## 📦 POD ERRORS

---

### E1. `CrashLoopBackOff`
**What it means:** Container starts → crashes → Kubernetes restarts → repeat.

| Cause | How to Check | Fix |
|-------|-------------|-----|
| App crashing on startup | `kubectl logs <pod> --previous` | Fix application bug |
| Wrong command/entrypoint | `kubectl describe pod <pod>` | Correct `command`/`args` in spec |
| Missing env var / config | `kubectl describe pod` → env section | Add missing ConfigMap/Secret ref |
| Liveness probe too aggressive | `kubectl describe pod` → probe config | Increase `initialDelaySeconds` |
| OOMKilled (memory limit too low) | `kubectl describe pod` → Last State | Increase memory limit |

```bash
kubectl logs <pod> -n <ns> --previous
kubectl describe pod <pod> -n <ns>
```

---

### E2. `OOMKilled` (Exit Code 137)
**What it means:** Container exceeded memory limit — kernel killed it.

```bash
kubectl describe pod <pod> | grep -A5 "Last State"
# Reason: OOMKilled
```

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"    # increase this
```

---

### E3. `ImagePullBackOff` / `ErrImagePull`
**What it means:** Kubernetes can't pull the container image.

| Cause | Fix |
|-------|-----|
| Wrong image name/tag | Fix image name in spec |
| Private registry, no pull secret | Create `imagePullSecret` |
| Registry unreachable | Fix network/firewall on node |
| Tag doesn't exist | Push correct image |

```bash
kubectl create secret docker-registry regcred \
  --docker-server=<registry> --docker-username=<user> --docker-password=<pass> \
  -n <namespace>
```

---

### E4. `Pending` Pod (Never Schedules)

| Cause | Fix |
|-------|-----|
| Insufficient CPU/Memory | Scale nodes or reduce requests |
| No nodes match nodeSelector | Fix label or add label to node |
| Taint not tolerated | Add toleration to pod spec |
| PVC not bound | Fix StorageClass or PVC spec |
| All nodes cordoned | Uncordon a node |

```bash
kubectl describe pod <pod> -n <ns>
# Read the "Events" section — explains exactly why
```

---

### E5. `CreateContainerConfigError`
**What it means:** Pod references a ConfigMap or Secret that doesn't exist.

```bash
kubectl describe pod <pod>   # shows: secret "my-secret" not found
kubectl create secret generic my-secret --from-literal=key=value -n <ns>
```

---

### E6. `Terminating` Pod Stuck

```bash
# Force delete
kubectl delete pod <pod> -n <ns> --force --grace-period=0

# Remove stuck finalizer
kubectl patch pod <pod> -n <ns> -p '{"metadata":{"finalizers":[]}}' --type=merge
```

---

## 🖥️ NODE ERRORS

---

### E7. `NotReady` Node

```bash
kubectl describe node <node> | grep -A10 Conditions
ssh <node>
systemctl status kubelet
journalctl -u kubelet -n 50
```

| Cause | Fix |
|-------|-----|
| kubelet crashed | `systemctl restart kubelet` |
| Network partition | Fix connectivity |
| Disk/Memory pressure | Clean disk, free memory |

---

### E8. `DiskPressure`

```bash
df -hT
du -sh /var/lib/containerd/*
crictl rmi --prune
journalctl --vacuum-size=500M
```

---

### E9. `MemoryPressure`

```bash
kubectl describe node <node> | grep MemoryPressure
free -h
top
```

---

## 🌐 NETWORKING ERRORS

---

### E10. Service Empty Endpoints (No Traffic)
**Cause:** Label selector mismatch between Service and pods.

```bash
kubectl get endpoints <svc> -n <ns>          # shows <none>
kubectl get svc <svc> -n <ns> -o yaml | grep -A5 selector
kubectl get pod <pod> -n <ns> --show-labels   # labels must match exactly
```

---

### E11. DNS Resolution Failing Inside Pod

```bash
kubectl exec -n <ns> <pod> -- nslookup kubernetes.default
kubectl exec -n <ns> <pod> -- cat /etc/resolv.conf
kubectl get pods -n kube-system | grep coredns
kubectl logs -n kube-system <coredns-pod>
```

---

### E12. Cross-Namespace Communication Blocked
**Cause:** NetworkPolicy missing cross-namespace ingress rule.

```yaml
# Fix — allow traffic from ns1 into ns2
ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ns1
```

---

### E13. Ingress Not Working

| HTTP Code | Likely Cause |
|-----------|-------------|
| 404 | Wrong host/path in Ingress spec |
| 502 | Backend pod crashing or wrong port |
| 503 | Empty Endpoints — label mismatch |
| 504 | Backend pod timeout |

```bash
kubectl describe ingress <name> -n <ns>
kubectl get endpoints <svc> -n <ns>
kubectl logs -n ingress-nginx <controller-pod> | tail -50
```

---

## 💾 STORAGE ERRORS

---

### E14. PVC Stuck in `Pending`

```bash
kubectl describe pvc <pvc-name> -n <ns>
```

| Cause | Fix |
|-------|-----|
| No matching StorageClass | Check `storageClassName` spelling |
| No available PVs | Create PV or check dynamic provisioner |
| Provisioner pod not running | `kubectl get pods -A | grep provisioner` |

---

### E15. `Multi-Attach Error` on PVC
**Cause:** `ReadWriteOnce` PVC claimed by pods on two different nodes.

- Use `ReadWriteMany` if CSI supports it (NFS, Longhorn)
- Use `Recreate` deployment strategy (terminate old before new starts)

---

## 🔐 RBAC ERRORS

---

### E16. `Forbidden` / `403`

```bash
kubectl auth can-i get pods --as=<username> -n <ns>
kubectl auth can-i "*" "*" --as=<username>
```

---

## ⚙️ CONTROL PLANE ERRORS

---

### E17. `etcd` Unhealthy

```bash
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Defrag if DB too large
etcdctl defrag --endpoints=https://127.0.0.1:2379 [--cert flags]
```

---

### E18. Certificate Expired (`x509: certificate has expired`)

```bash
kubeadm certs check-expiration
kubeadm certs renew all
kubectl delete pod -n kube-system kube-apiserver-<node>
cp /etc/kubernetes/admin.conf ~/.kube/config
```

---

## 🔄 DEPLOYMENT ERRORS

---

### E19. Deployment Rollout Stuck

```bash
kubectl rollout status deployment/<name> -n <ns>
kubectl rollout undo deployment/<name> -n <ns>     # rollback
kubectl rollout history deployment/<name> -n <ns>  # view versions
```

**Common causes:** New pods crashing, readiness probe failing, PDB blocking eviction.

---

### E20. HPA Not Scaling

```bash
kubectl describe hpa <name> -n <ns>
# Look for: "unable to fetch metrics"
```

| Cause | Fix |
|-------|-----|
| metrics-server not installed | Install metrics-server |
| No resource `requests` on pod | Set `resources.requests` in spec |

---

<a name="quick-reference"></a>
# 🧰 QUICK REFERENCE COMMANDS

---

## Pod Debugging
```bash
kubectl get pods -A | grep -v Running              # find unhealthy pods
kubectl describe pod <pod> -n <ns>                 # full detail + events
kubectl logs <pod> -n <ns> --previous              # crashed container logs
kubectl logs <pod> -n <ns> -c <container>          # specific container logs
kubectl exec -it <pod> -n <ns> -- /bin/sh          # shell into pod
kubectl top pod <pod> -n <ns>                      # CPU/memory usage
kubectl get events -n <ns> --sort-by='.lastTimestamp'  # events timeline
```

## Node Debugging
```bash
kubectl get nodes                                  # node status overview
kubectl describe node <node>                       # conditions, capacity, events
kubectl top nodes                                  # resource utilization
kubectl cordon <node>                              # stop new scheduling
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>                            # re-enable scheduling
```

## Networking
```bash
kubectl get endpoints <svc> -n <ns>               # backing pod IPs
kubectl get networkpolicy -n <ns>                 # list policies
kubectl exec <pod> -- nslookup <svc>.<ns>         # DNS test
kubectl exec <pod> -- curl http://<svc>:<port>    # connectivity test
```

## RBAC
```bash
kubectl auth can-i <verb> <resource> -n <ns> --as=<user>
kubectl get rolebindings,clusterrolebindings -A   # list all bindings
```

## Cluster Health
```bash
kubectl get componentstatuses                      # control plane health
kubeadm certs check-expiration                     # cert expiry
etcdctl endpoint health [--cert flags]             # etcd health
kubectl get pods -n kube-system                    # system pod health
```

## Deployments & Rollouts
```bash
kubectl rollout status deployment/<name> -n <ns>
kubectl rollout history deployment/<name> -n <ns>
kubectl rollout undo deployment/<name> -n <ns>
kubectl scale deployment/<name> --replicas=5 -n <ns>
```

---

## 🗂️ ERROR → FIRST COMMAND MAP

| Symptom | First Command |
|---------|--------------|
| Pod not starting | `kubectl describe pod <pod>` |
| Pod crashing repeatedly | `kubectl logs <pod> --previous` |
| Pod never schedules | `kubectl describe pod <pod>` → Events |
| Service unreachable | `kubectl get endpoints <svc>` |
| DNS broken in pod | `kubectl exec <pod> -- nslookup kubernetes.default` |
| Node NotReady | `kubectl describe node <node>` → Conditions |
| Permission denied (403) | `kubectl auth can-i <verb> <resource> --as=<user>` |
| PVC stuck Pending | `kubectl describe pvc <pvc>` |
| Deployment stuck | `kubectl rollout status deployment/<name>` |
| Certificate errors | `kubeadm certs check-expiration` |
| etcd issues | `etcdctl endpoint health` |
| HPA not scaling | `kubectl describe hpa <name>` |
| Ingress 502/503/404 | `kubectl describe ingress <name>` + `kubectl get endpoints` |
| Cross-namespace blocked | `kubectl get networkpolicy -n <ns>` |

---

*Guide covers: 3 full interview sets (27 + 27 + 6 questions) · 20 error scenarios · Real-world commands · Production-grade answers*
*Tools referenced: kubent · pluto · Velero · cert-manager · MetalLB · ArgoCD · Helm · Prometheus Operator · Cluster API*
