I understand you'd like a consolidated PDF of all the Kubernetes concepts. While I cannot directly generate PDF files, I can provide you with a **clean, print-ready Markdown document** that you can easily convert to PDF using free tools.

Below is the complete consolidated guide with proper formatting optimized for PDF conversion.

---

# 📘 Kubernetes Production Master Guide
## DevOps • SRE • MLOps • LLMOps Reference Manual

**Version:** 1.0  
**Last Updated:** March 2026  
**Audience:** Platform Engineers, SREs, ML Infrastructure Teams

---

## 📑 Table of Contents

```
SECTION 1: CORE ARCHITECTURE & STATE MANAGEMENT
├── 1. Kubernetes Architecture
├── 2. Pod Lifecycle
├── 3. etcd Setup
├── 4. etcd Locks

SECTION 2: POD TROUBLESHOOTING PLAYBOOKS
├── 5. CrashLoopBackOff
├── 6. OOMKilled
├── 7. ImagePullBackOff
├── 8. CreateContainerConfigError
├── 9. CreateContainerError
├── 10. RunContainerError

SECTION 3: NODE & CLUSTER RELIABILITY
├── 11. Node Disk Pressure
├── 12. Node Not Ready
├── 13. Pod Disruption Budget
├── 14. RBAC
├── 15. DNS Optimization

SECTION 4: CONTROLLERS & OPERATIONS
├── 16. Kubernetes Controller
├── 17. pod.yaml Breakdown
├── 18. Kubernetes Upgrades

SECTION 5: SCALING & DEPLOYMENT PATTERNS
├── 19. KEDA vs Karpenter
├── 20. Operator vs Helm
├── 21. Kubernetes Air Gap
├── 22. QoS Classes
├── 23. Kubernetes CI/CD
├── 24. Deployment Strategies
├── 25. Security Contexts

APPENDICES
├── A: Quick Reference Tables
├── B: Diagnostic Command Cheat Sheet
├── C: MLOps/LLMOps Checklist
├── D: Recommended Tooling Stack
```

---

# SECTION 1: CORE ARCHITECTURE & STATE MANAGEMENT

---

## 1️⃣ Kubernetes Architecture

### Core Components & Production Criticality

| Component | Role | Failure Impact | SRE Recovery SLA |
|-----------|------|---------------|-----------------|
| **kube-apiserver** | Single entry point for all cluster operations | CRITICAL: No deployments, no kubectl | < 5 min MTTR |
| **etcd** | Distributed key-value store for cluster state | CRITICAL: Cluster becomes read-only | < 10 min MTTR |
| **kube-scheduler** | Assigns pods to nodes based on constraints | HIGH: New pods stuck Pending | < 15 min MTTR |
| **controller-manager** | Reconciliation loops for desired state | HIGH: Self-healing stops | < 15 min MTTR |
| **cloud-controller-manager** | Integrates with cloud provider APIs | MEDIUM: LB/volumes not synced | < 30 min MTTR |

### Request Flow with Latency Budgets
```
User/CI → API Server (p99: <100ms)
         ↓
    [Authentication → Authorization → Admission Controllers]
         ↓
    etcd write/read (p99: <10ms for healthy cluster)
         ↓
    Controller/Scheduler watches (eventual consistency: 1-2s)
         ↓
    kubelet on node (pod startup: 5-30s depending on image size)
```

### Production Issues & Mitigations

#### API Server Overload During CI/CD Spike
```bash
# Symptoms: High API server queue depth, request timeouts
# Monitor: apiserver_request_duration_seconds{quantile="0.99"}

# Mitigation:
# 1. Enable request throttling
--max-requests-inflight=400
--max-mutating-requests-inflight=200

# 2. Implement client-side rate limiting in CI/CD pipelines
# 3. Scale API server horizontally (managed services)
```

#### etcd Performance Degradation
```bash
# Critical metrics to monitor:
etcd_disk_wal_fsync_duration_seconds{quantile="0.99"} > 0.01  # Alert if >10ms
etcd_network_peer_round_trip_time_seconds > 0.1                # Alert if >100ms
etcd_server_leader_changes_seen_total > 0                      # Alert on any change

# Production hardening:
# ✓ Use NVMe SSDs dedicated to etcd
# ✓ Place members across failure domains (AZs/racks)
# ✓ Set --quota-backend-bytes=8GB
# ✓ Enable auto-compaction: --auto-compaction-retention=1h
# ✓ Backup every 6 hours with verification
```

### MLOps/LLMOps Architecture Patterns
```yaml
# Multi-tenant ML platform namespace design
namespaces:
  ml-platform-infra:    # Shared services
    - model-registry
    - feature-store
    - experiment-tracker
  
  ml-team-alpha:        # Team isolation with quotas
    resourceQuota:
      hard:
        requests.cpu: "100"
        requests.memory: 200Gi
        nvidia.com/gpu: 8

# GPU scheduling with topology awareness
spec:
  nodeSelector:
    nvidia.com/gpu.present: "true"
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        training-job: distributed-llm
```

---

## 2️⃣ Pod Lifecycle

### Phase Transitions & Timing Expectations
```
[Pending] → (Scheduling: 0.1-5s) → [Running] → (App startup: 1-60s) → [Ready]
    ↑              ↑                    ↑              ↑
    |              |                    |              |
ImagePull    Resource          Container      Readiness
BackOff      Constraints       CreateError    Probe Fail
    |              |                    |              |
[Failed] ← (CrashLoop: exponential backoff 10s→5m) ← [Running]
```

### Exit Code Reference (Critical for Debugging)
| Exit Code | Meaning | Common Cause |
|-----------|---------|-------------|
| 0 | Success | Normal termination |
| 1 | Application error | Unhandled exception, config parse error |
| 126 | Command not executable | Permission issue, missing execute bit |
| 127 | Command not found | PATH issue, typo in entrypoint |
| 137 | OOMKilled (128+SIGKILL) | Memory limit exceeded |
| 139 | SIGSEGV | Segmentation fault, native code bug |
| 143 | SIGTERM received | Graceful shutdown (check terminationGracePeriod) |

### Diagnostic Playbook
```bash
# Quick triage
kubectl get pod <name> -o wide --show-labels
kubectl describe pod <name> | grep -A 20 "Events:"

# If stuck in Pending - diagnose scheduling
kubectl describe pod <name> | grep -i "failed\|warning"
kubectl get events --field-selector involvedObject.name=<pod-name>

# If CrashLoopBackOff - analyze crash pattern
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[*].lastState.terminated.exitCode}'
kubectl logs <pod> --previous --timestamps --tail=1000

# Resource analysis
kubectl top pod <name>  # Requires metrics-server
kubectl describe pod <name> | grep -A 5 "Limits\|Requests"
```

### MLOps Lifecycle Considerations
| ML Workload | Lifecycle Challenge | Production Solution |
|------------|-------------------|-------------------|
| LLM Inference | Model loading takes 30-120s | Use `startupProbe` with extended timeout |
| Training Jobs | Long-running, need checkpointing | Implement `preStop` hook to save checkpoint |
| Batch Inference | Memory spikes during preprocessing | Use `resources.limits` with headroom |
| Feature Store | Must stay available during deployments | Configure PDB with `minAvailable: 1` |

---

## 3️⃣ etcd Setup

### Production Cluster Topology
```
Recommended: 5-node etcd cluster across 3 failure domains

AZ-A: [etcd-0, etcd-1]
AZ-B: [etcd-2, etcd-3]  
AZ-C: [etcd-4]

Quorum: ⌊5/2⌋+1 = 3 nodes must be available
Failure tolerance: 2 nodes can fail simultaneously
```

### Critical Configuration Parameters
```yaml
# /etc/kubernetes/manifests/etcd.yaml essentials
spec:
  containers:
  - name: etcd
    command:
    - --name=etcd-0
    - --initial-advertise-peer-urls=https://10.0.1.10:2380
    - --listen-peer-urls=https://0.0.0.0:2380
    - --listen-client-urls=https://0.0.0.0:2379
    - --advertise-client-urls=https://10.0.1.10:2379
    - --initial-cluster=etcd-0=https://10.0.1.10:2380,...
    - --auto-compaction-mode=periodic
    - --auto-compaction-retention=1h
    - --quota-backend-bytes=8589934592  # 8GB limit
    - --heartbeat-interval=100
    - --election-timeout=1000
    # TLS (MANDATORY for production)
    - --cert-file=/etc/kubernetes/pki/etcd/server.crt
    - --key-file=/etc/kubernetes/pki/etcd/server.key
    - --client-cert-auth=true
    - --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
```

### Backup & Restore Runbook
```bash
# Automated backup script (run via cron every 6 hours)
BACKUP_DIR="/backup/etcd"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/etcd-snapshot-${TIMESTAMP}.db"

ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save ${BACKUP_FILE}

# Verify backup
ETCDCTL_API=3 etcdctl snapshot status ${BACKUP_FILE} --write-out=table

# Upload to off-cluster storage
aws s3 cp ${BACKUP_FILE} s3://k8s-backups/etcd/ --sse AES256

# DISASTER RECOVERY: Restore procedure (emergency only)
ETCDCTL_API=3 etcdctl snapshot restore ${BACKUP_FILE} \
  --data-dir=/var/lib/etcd-restored \
  --initial-cluster=etcd-0=https://10.0.1.10:2380,... \
  --initial-advertise-peer-urls=https://10.0.1.10:2380 \
  --name=etcd-0
```

---

## 4️⃣ etcd Locks

### Lock Acquisition Flow (Used by Scheduler, Controllers)
```go
1. Client requests lease: etcd.LeaseGrant(ttl=30s)
2. Client attempts atomic put: Txn().If(key not exists).Then(put(key, value, lease))
3. If successful: Client starts KeepAlive loop to refresh lease
4. If failed: Client watches key for deletion, retries with backoff
5. On client crash: Lease expires → key auto-deleted → new client can acquire
```

### Critical Components Using etcd Locks
| Component | Lock Key Pattern | Purpose | Failure Impact |
|-----------|-----------------|---------|---------------|
| kube-scheduler | `/registry/nodes/<node>/volumes/<volume>` | Prevent double volume attachment | PV mounted to multiple nodes → data corruption |
| controller-manager | `/registry/leases/kube-system/kube-controller-manager` | Leader election for HA | Multiple controllers → conflicting actions |
| CSI controllers | `/registry/csi/<driver>/volumes/<volume-id>` | Volume provisioning coordination | Race conditions in PV/PVC binding |

### Production Lock Issues
```bash
# Issue: Lock contention causing scheduler latency
# Diagnose:
ETCDCTL_API=3 etcdctl get /registry --prefix --keys-only | grep -c "scheduler"

# Fix: Tune scheduler parallelism
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
parallelism: 32  # Increase from default 16

# Issue: Lease expiration causing controller flapping
# Check lease status:
kubectl get leases -n kube-system -o yaml | grep -A 5 "kube-controller-manager"

# Harden: Increase lease duration for stable clusters
--leader-elect-lease-duration=30s    # Default: 15s
--leader-elect-renew-deadline=25s
--leader-elect-retry-period=5s
```

---

# SECTION 2: POD TROUBLESHOOTING PLAYBOOKS

---

## 5️⃣ CrashLoopBackOff

### State Machine with Timing
```
Container starts
     ↓
Exit code ≠ 0 or signal received
     ↓
Kubernetes waits: backoff = min(10s * 2^restart_count, 300s)
     ↓
Retry container start
     ↓
If fails 5+ times: Event "Back-off restarting failed container"
     ↓
Pod status: CrashLoopBackOff
```

### Diagnostic Framework
```bash
# STEP 1: Get exit code
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[*].lastState.terminated.exitCode}'

# STEP 2: Capture crash logs
kubectl logs <pod> --previous --timestamps --tail=1000

# STEP 3: Resource analysis
kubectl describe pod <name> | grep -A 10 "Limits\|Requests"
kubectl top pod <name> --containers

# STEP 4: Configuration validation
kubectl get configmap,secret,pvc -l app=<app-label> -n <namespace>

# STEP 5: Dependency readiness test
kubectl run debug --rm -it --image=curlimages/curl -- \
  curl -v http://database:5432
```

### Common Causes & Fixes
| Cause | Diagnostic Clue | Resolution |
|-------|----------------|-----------|
| Application bug | Stack trace in logs, exit code 1 | Fix code, add error handling |
| Missing ConfigMap/Secret | `CreateContainerConfigError` in events | Create missing resources |
| Wrong entrypoint | Container exits immediately | Review Dockerfile CMD/ENTRYPOINT |
| OOMKilled | Exit code 137, dmesg shows OOM | Increase memory limits, optimize app |
| Dependency unavailable | Connection refused in logs | Add init containers, circuit breakers |

### ML-Specific Patterns
```yaml
# LLM inference with crash resilience
spec:
  initContainers:
  - name: validate-model
    image: busybox:1.36
    command: ["/bin/sh", "-c", "test -r /models/model.safetensors || exit 1"]
    volumeMounts:
    - name: model-cache
      mountPath: /models
  containers:
  - name: inference
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8080
      failureThreshold: 120  # 20 minutes for large model load
      periodSeconds: 10
    resources:
      limits:
        memory: "48Gi"  # Headroom for KV cache growth
        nvidia.com/gpu: 1
```

---

## 6️⃣ OOMKilled

### What Happens
```
Container memory usage > limit 
→ Linux cgroup OOM killer evaluates processes 
→ Process with highest oom_score_adj receives SIGKILL 
→ Container exits with code 137 (128 + 9)
→ Kubernetes records: lastState.terminated.reason: OOMKilled
```

### Diagnosis Framework
```bash
# Confirm OOMKilled
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'
# Returns: OOMKilled

# Analyze memory usage
kubectl top pod <name> --containers

# Node-level analysis (requires SSH)
CONTAINER_ID=$(crictl ps --name <name> -o json | jq -r '.containers[0].id')
cat /sys/fs/cgroup/memory/kubepods/pod<pod-uid>/$CONTAINER_ID/memory.stat
dmesg -T | grep -i "killed process" | grep <container-id>

# Application profiling:
# Java: -XX:+HeapDumpOnOutOfMemoryError
# Python: tracemalloc, memory_profiler
# PyTorch: torch.cuda.memory_allocated()
```

### ML Workload Memory Patterns
| Workload | Memory Challenge | Production Strategy |
|----------|-----------------|-------------------|
| LLM Inference | KV cache grows with sequence length | Use vLLM with PagedAttention, set `max_num_seqs` |
| Training | Gradient accumulation spikes | Gradient checkpointing, mixed precision, CPU offloading |
| Feature Engineering | Large DataFrames in memory | Use Dask/Spark, stream processing |
| Embedding Generation | Batch size × embedding dimension | Tune batch size, use quantized embeddings |

### Resource Configuration Patterns
```yaml
# ✅ Recommended: Balanced limits with headroom
resources:
  requests:
    memory: "32Gi"
    cpu: "8"
  limits:
    memory: "48Gi"  # Headroom for burst
    cpu: "16"
    nvidia.com/gpu: 1

# JVM alignment example
env:
- name: JAVA_OPTS
  value: "-Xmx30g -Xms30g -XX:MaxRAMPercentage=75.0 -XX:+UseContainerSupport"

# vLLM memory controls
- name: VLLM_GPU_MEMORY_UTILIZATION
  value: "0.90"  # Leave 10% for OS/kernel
- name: VLLM_MAX_NUM_SEQS
  value: "256"   # Limit concurrent sequences
```

---

## 7️⃣ ImagePullBackOff

### Error Cycle
```
Pod scheduled → kubelet attempts image pull 
→ Authentication/network/manifest error 
→ Backoff delay (10s, 20s, 40s... max 5m) 
→ Retry → Repeat → Event: ImagePullBackOff
```

### Diagnostic Commands
```bash
# Get exact error message
kubectl describe pod <pod> | grep -A 10 "ImagePullBackOff\|Failed"

# Common error patterns:
# "pull access denied" → Authentication issue
# "manifest not found" → Tag doesn't exist
# "x509 certificate unknown" → Private registry TLS issue
# "context deadline exceeded" → Network timeout

# Test pull manually on node
crictl pull <image>  # containerd
docker pull <image>   # Docker

# Verify imagePullSecrets
kubectl get pod <pod> -o jsonpath='{.spec.imagePullSecrets}'
kubectl get secret <secret-name> -o yaml
```

### Common Causes & Solutions
| Cause | Error Message | Fix |
|-------|--------------|-----|
| Missing imagePullSecrets | `pull access denied` | Create secret with registry credentials |
| Wrong image tag | `manifest not found` | Verify tag exists in registry |
| Private registry TLS issue | `x509 certificate unknown` | Add registry CA to node or use insecure-registries (dev) |
| Network policy blocking | `timeout` or `connection refused` | Update NetworkPolicy to allow egress to registry |
| Registry rate limiting | `429 Too Many Requests` | Use image cache (Harbor), implement pull-through cache |

### ML-Specific Image Patterns
```yaml
# Large ML image optimization strategy
spec:
  initContainers:
  # Download large model at runtime (smaller base image)
  - name: model-downloader
    image: registry.internal.ml/ml-utils/s3-downloader:v1.2
    command: ["/download-model.sh"]
    volumeMounts:
    - name: model-cache
      mountPath: /models
  containers:
  - name: inference-server
    # Small base image with just runtime dependencies
    image: registry.internal.ml/ml-runtime/vllm-minimal:v3.2
    volumeMounts:
    - name: model-cache
      mountPath: /models
      readOnly: true
  volumes:
  - name: model-cache
    persistentVolumeClaim:
      claimName: ml-model-cache-pvc
```

---

## 8️⃣ CreateContainerConfigError

### Definition
```
Pod cannot start because referenced ConfigMap/Secret is:
• Missing entirely
• Missing required key
• Malformed data (invalid YAML/JSON)
• RBAC prevents access
• Immutable resource modified
```

### Diagnostic Framework
```bash
# Extract exact error
kubectl describe pod <pod> | grep -B 3 -A 10 "CreateContainerConfigError"

# Verify resource existence in correct namespace
kubectl get configmap model-config -n ml-prod 2>/dev/null || echo "❌ Missing"
kubectl get secret api-keys -n ml-prod 2>/dev/null || echo "❌ Missing"

# Validate resource content and keys
kubectl get configmap model-config -n ml-prod -o yaml
kubectl get secret api-keys -n ml-prod -o jsonpath='{.data}' | base64 -d

# Check namespace alignment
POD_NS=$(kubectl get pod <pod> -o jsonpath='{.metadata.namespace}')
CONFIG_NS=$(kubectl get configmap model-config -o jsonpath='{.metadata.namespace}' 2>/dev/null)

# Validate RBAC permissions
SA=$(kubectl get pod <pod> -o jsonpath='{.spec.serviceAccountName}')
kubectl auth can-i get configmap model-config --as=system:serviceaccount:$POD_NS:$SA
```

### Production Fixes
```yaml
# GitOps dependency ordering with sync waves
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform-configs
  annotations:
    argocd.argoproj.io/sync-wave: "-10"  # Deploy configs first
spec:
  source:
    path: configs/
  destination:
    namespace: ml-prod

# Pre-sync validation Job
apiVersion: batch/v1
kind: Job
metadata:
  name: validate-ml-configs
  annotations:
    argocd.argoproj.io/hook: PreSync
spec:
  template:
    spec:
      containers:
      - name: validator
        image: bitnami/kubectl:1.28
        command:
        - sh
        - -c
        - |
          kubectl get configmap model-config -n ml-prod || exit 1
          kubectl get secret api-keys -n ml-prod || exit 1
      restartPolicy: Never
```

---

## 9️⃣ CreateContainerError

### Definition
```
Container runtime fails to create container AFTER image pull succeeds.
Distinct from CreateContainerConfigError (config) and RunContainerError (runtime).

Common causes:
• Invalid command/entrypoint (executable not found)
• File permission issues on volume mounts
• SELinux/AppArmor blocking execution
• Missing device plugins (GPU/TPU)
• Resource limits below minimum
• Read-only root filesystem blocking writes
```

### Diagnostic Framework
```bash
# Extract detailed error
kubectl describe pod <pod> | grep -A 20 "CreateContainerError"

# Check kubelet logs on node (requires SSH)
NODE=$(kubectl get pod <pod> -o jsonpath='{.spec.nodeName}')
ssh $NODE "journalctl -u kubelet -n 100" | grep <pod-uid>

# Validate container runtime directly
crictl ps -a | grep <container-name>
crictl inspect <container-id> 2>/dev/null | jq '.info.runtimeSpec.process'

# Test command/entrypoint manually
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].command}'
crictl run --rm --command /app/start.sh my-image:v1

# Check security context
kubectl get pod <pod> -o jsonpath='{.spec.securityContext}'
```

### GPU Workload Fix Example
```yaml
# Deploy NVIDIA GPU Operator for automatic device plugin setup
# gpu-operator-values.yaml
operator:
  defaultRuntime: containerd
nfd:
  enabled: true  # Node Feature Discovery for labeling
devicePlugin:
  enabled: true

# Install
helm install gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator --create-namespace -f values.yaml

# Verify
kubectl describe node <node> | grep -i nvidia
# Should show: nvidia.com/gpu: <count>
```

---

## 🔟 RunContainerError

### Definition
```
Container process starts but fails during initialization BEFORE passing readiness probes.

Common patterns:
• Application panic on startup (unhandled exception)
• Dependency connection timeout (database, feature store)
• Port binding conflict
• License validation failure
• TLS/certificate validation errors
• Configuration parse errors
```

### Diagnostic Framework
```bash
# Capture startup logs (critical time window)
kubectl logs <pod> --timestamps --since=1m --tail=1000
kubectl logs <pod> --previous --timestamps

# Look for patterns:
# "panic: runtime error" → Application bug
# "connection refused" → Dependency not ready
# "address already in use" → Port conflict
# "certificate verify failed" → TLS issue
# "invalid character" → Config parse error

# Validate dependencies from within cluster
kubectl run debug-db --rm -it --image=postgres:15 -- \
  psql -h database.ml-prod.svc -U ml_user -c "SELECT 1"

# Check for port conflicts on node
NODE=$(kubectl get pod <pod> -o jsonpath='{.spec.nodeName}')
ssh $NODE "ss -tlnp | grep <container-port>"
```

### ML Startup Resilience Pattern
```yaml
spec:
  initContainers:
  # 1. Validate model files exist
  - name: validate-model-files
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      for file in model.safetensors tokenizer.json config.json; do
        test -r "/models/$file" || exit 1
      done
    volumeMounts:
    - name: model-cache
      mountPath: /models
  
  # 2. Wait for feature store readiness
  - name: wait-for-feature-store
    image: alpine:3.19
    command:
    - sh
    - -c
    - |
      for i in $(seq 1 30); do
        nc -z feature-store.ml-prod.svc 6379 && exit 0
        sleep 5
      done
      exit 1
  
  containers:
  - name: inference
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8000
      failureThreshold: 120  # 20 minutes for large models
      periodSeconds: 10
```

---

# SECTION 3: NODE & CLUSTER RELIABILITY

---

## 1️⃣1️⃣ Node Disk Pressure

### Eviction Thresholds (Default kubelet config)
```yaml
evictionHard:
  imagefs.available: "15%"    # Hard eviction when <15% free
  nodefs.available: "10%"     # Hard eviction when <10% free
  nodefs.inodesFree: "5%"
evictionSoft:
  imagefs.available: "20%"    # Soft threshold for graceful eviction
  nodefs.available: "15%"
gracePeriod: 2m0s             # Time before hard eviction triggers
```

### Diagnostic Framework
```bash
# Confirm disk pressure condition
kubectl describe node <node> | grep -A 5 "DiskPressure"

# Analyze disk usage on node (requires SSH)
ssh $NODE << 'EOF'
df -h / /var/lib/containerd /var/lib/kubelet
du -h /var/lib/kubelet/pods/* 2>/dev/null | sort -rh | head -10
find /var/log/pods -name "*.log" -size +100M -exec ls -lh {} \;
crictl images | awk 'NR>1 {sum += $7} END {print "Images: " sum/1024/1024 " MB"}'
EOF

# Check for orphaned volumes
ssh $NODE "ls -la /var/lib/kubelet/pods/ | grep -v $(kubectl get pods -A -o jsonpath='{.items[*].metadata.uid}')"
```

### Common Causes & Fixes
| Cause | Impact | Resolution |
|-------|--------|-----------|
| Container log growth | /var/log/pods fills up | Configure log rotation: `--log-opt max-size=100m --log-opt max-file=3` |
| Image cache bloat | Unused images consume space | Enable image GC: `--image-gc-high-threshold=85 --image-gc-low-threshold=80` |
| EmptyDir volume abuse | Pods writing to ephemeral storage | Set `emptyDir.sizeLimit`, monitor with `ephemeral-storage` limits |
| ML model cache growth | Large models fill node disk | Use dedicated PVC with ReadWriteMany, implement LRU eviction |

### ML Workload Disk Configuration
```yaml
spec:
  containers:
  - name: llm-inference
    resources:
      requests:
        ephemeral-storage: "20Gi"
      limits:
        ephemeral-storage: "50Gi"  # Hard limit to contain growth
    volumeMounts:
    - name: model-cache
      mountPath: /models
    - name: tmp-cache
      mountPath: /tmp
  volumes:
  - name: model-cache
    persistentVolumeClaim:
      claimName: ml-models-pvc
  - name: tmp-cache
    emptyDir:
      medium: Memory  # Use tmpfs for speed
      sizeLimit: 10Gi  # CRITICAL: Prevent unbounded growth
```

---

## 1️⃣2️⃣ Node Not Ready

### Condition States
```yaml
conditions:
- type: Ready
  status: "False"  # or "Unknown"
  reason: "KubeletNotReady"
  message: "runtime network not ready: NetworkReady=false..."
```

### Common Causes Matrix
| Category | Specific Cause | Diagnostic Command | Fix |
|----------|---------------|-------------------|-----|
| Kubelet issues | Kubelet crashed, misconfigured | `systemctl status kubelet` | Restart kubelet, validate config |
| Network plugin | CNI not initialized, IPAM exhausted | `kubectl get pods -n kube-system -l k8s-app=calico` | Restart CNI pods, check IP pool |
| Container runtime | containerd/docker not running | `crictl info` or `docker info` | Restart runtime, check socket |
| Resource exhaustion | PID limit, memory pressure | `cat /proc/sys/kernel/pid_max` | Increase limits, scale cluster |
| Clock skew | Node time drift >5min | `timedatectl status` | Enable chronyd/ntpd, sync with NTP |
| Certificate expiry | kubelet cert expired | `openssl x509 -in ... -text -noout` | Rotate certificates with kubeadm |

### Recovery Workflow
```bash
# 1. Check node status details
kubectl describe node <node> | grep -A 10 "Conditions:"

# 2. SSH to node and check critical services
sudo systemctl status kubelet containerd
sudo journalctl -u kubelet -n 50 --no-pager

# 3. Verify network connectivity
ping <api-server-endpoint>
curl -k https://<api-server>:6443/healthz

# 4. Check CNI plugin status
kubectl get pods -n kube-system -l k8s-app=calico
kubectl logs -n kube-system <cni-pod> | grep -i error

# 5. Force node re-registration (last resort)
sudo systemctl restart kubelet
# If still failing:
sudo kubeadm reset -f && sudo kubeadm join <token>
```

### ML Workload Impact & Mitigation
| Scenario | Consequence | Mitigation |
|----------|------------|-----------|
| GPU node NotReady | Inference pods evicted, latency spike | Multi-AZ GPU node pools, PDB with `minAvailable: 50%` |
| Training job interruption | Lost compute hours | Checkpoint to S3/GCS, use Job with `backoffLimit` |
| Feature store node failure | Stale features served | Deploy in HA across 3+ nodes, external cache fallback |

---

## 1️⃣3️⃣ Pod Disruption Budget (PDB)

### Purpose & Scope
```
Applies ONLY to voluntary disruptions:
✅ Node drains (kubectl drain)
✅ Cluster upgrades
✅ Cluster autoscaler scale-down
✅ Manual pod deletions

Does NOT apply to involuntary disruptions:
❌ Node crashes, OOMKilled, hardware failures, network partitions
```

### Configuration Patterns
```yaml
# Minimum available (absolute)
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-app-pdb
spec:
  minAvailable: 3  # At least 3 pods must remain running
  selector:
    matchLabels:
      app: web-app

# Maximum unavailable (percentage)
spec:
  maxUnavailable: 25%  # Allow up to 25% pods to be disrupted
  selector:
    matchLabels:
      app: web-app

# For stateful workloads (critical for ML)
spec:
  minAvailable: 1  # Never allow all pods to be down simultaneously
  selector:
    matchLabels:
      app: feature-store
```

### Operational Commands
```bash
# Check PDB status
kubectl get pdb
kubectl describe pdb <name>

# See which pods are protected
kubectl get pods -l app=web-app --show-labels

# Test disruption (dry-run)
kubectl drain <node> --dry-run=client --ignore-daemonsets --delete-emptydir-data

# Force disruption (use with caution!)
kubectl drain <node> --force --ignore-daemonsets --delete-emptydir-data
```

### ML Workload PDB Strategies
| Workload Type | PDB Configuration | Rationale |
|--------------|------------------|-----------|
| LLM Inference (HTTP API) | `minAvailable: 75%` or `maxUnavailable: 25%` | Maintain SLA during deployments |
| gRPC Streaming Inference | `minAvailable: 2` | Prevent connection drops during drain |
| Training Jobs | `maxUnavailable: 100%` | Jobs can be rescheduled, prioritize efficiency |
| Feature Store (Redis/DB) | `minAvailable: 1` per shard | Prevent complete data unavailability |
| Model Registry | `minAvailable: 2` | Ensure CI/CD pipelines can always push/pull |

---

## 1️⃣4️⃣ RBAC (Role-Based Access Control)

### Core Resources
```
ClusterRole/Role          → Defines permissions (verbs + resources)
ClusterRoleBinding/RoleBinding → Grants permissions to subjects
```

### Least-Privilege Pattern Example
```yaml
# ✅ Good: Namespace-scoped role for ML deployment
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ml-deployer
  namespace: ml-prod
rules:
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
  resourceNames: ["llm-inference-*"]  # Restrict by naming pattern
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch", "update"]
  resourceNames: ["model-config-*"]
# Explicitly omit "secrets" - use external secret manager

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ml-deployer-binding
  namespace: ml-prod
subjects:
- kind: ServiceAccount
  name: ml-cicd-bot
  namespace: ci-cd
roleRef:
  kind: Role
  name: ml-deployer
  apiGroup: rbac.authorization.k8s.io
```

### Debugging Commands
```bash
# Check what a service account can do
kubectl auth can-i create deployments \
  --as=system:serviceaccount:ml-prod:inference-sa -n ml-prod

# List all bindings for a role
kubectl get rolebindings,clusterrolebindings -o yaml | grep -A 5 "name: ml-deployer"

# Visualize RBAC with plugins
kubectl rbac-view  # Requires kubectl plugin installation
```

### ML Platform RBAC Patterns
| Component | Required Permissions | Least-Privilege Implementation |
|-----------|---------------------|-------------------------------|
| Model Deployer CI/CD | `patch` deployments, `get`/`update` configmaps | Role with `resourceNames` restriction, no `delete` verb |
| Inference Runtime Pod | Read config, expose metrics | `get`/`watch` configmaps, `metrics.k8s.io` read only |
| Training Job | Read datasets, write checkpoints | Cloud IAM integration, namespace-scoped PVC access |
| Feature Store Admin | Schema updates, cache eviction | Dedicated SA, Kyverno policies for schema validation |

### Multi-Tenant Isolation Example
```yaml
# Resource quota to prevent runaway training
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-alpha-quota
  namespace: ml-team-alpha
spec:
  hard:
    requests.cpu: "100"
    requests.memory: 200Gi
    nvidia.com/gpu: "8"
    persistentvolumeclaims: "20"
    count/jobs.batch: "50"  # Prevent fork bomb via jobs

# Limit range to enforce defaults
apiVersion: v1
kind: LimitRange
metadata:
  name: ml-default-limits
  namespace: ml-team-alpha
spec:
  limits:
  - default:
      memory: 4Gi
      cpu: "2"
    defaultRequest:
      memory: 1Gi
      cpu: "500m"
    max:
      memory: 64Gi  # Cap for single container
      cpu: "16"
    type: Container
```

---

## 1️⃣5️⃣ DNS Optimization

### Kubernetes DNS Architecture
```
Pod DNS Query Flow:
1. /etc/resolv.conf → nameserver 10.96.0.10 (CoreDNS)
2. CoreDNS checks local cache → if miss, forwards to upstream
3. Response returned to pod

Default Bottlenecks:
• ndots: 5 → 6 DNS queries per unqualified name
• CoreDNS pod count limited → single point of failure under load
• No node-level caching → every pod query hits CoreDNS pods
```

### Optimization Strategies

#### 1. NodeLocal DNSCache (Mandatory for Production)
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-local-dns
  namespace: kube-system
spec:
  template:
    spec:
      priorityClassName: system-node-critical
      containers:
      - name: node-cache
        image: registry.k8s.io/dns/k8s-dns-node-cache:1.22.28
        args: ["-localip", "169.254.20.10", "-conf", "/etc/Corefile", "-upstreamsvc", "kube-dns"]
        securityContext:
          privileged: true  # Required for iptables manipulation
```

#### 2. CoreDNS Tuning
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        ready
        kubernetes cluster.local {
            pods insecure
            ttl 10  # Reduce for faster service IP updates
        }
        prometheus :9153
        forward . /etc/resolv.conf {
            max_concurrent 2000  # Increase from default
            prefer_udp
        }
        cache 30
        prefetch 8 20s  # Prefetch popular queries
        loop
        reload
        loadbalance
    }
```

#### 3. Pod DNS Configuration (Critical for ML)
```yaml
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
    - name: ndots
      value: "1"  # Critical: Reduce from default 5 to 1 for ML workloads
    - name: timeout
      value: "2"  # Faster failover
    - name: attempts
      value: "2"  # Reduce retry storms
    - name: single-request-reopen
```

### ML-Specific DNS Patterns
| Scenario | DNS Challenge | Production Solution |
|----------|--------------|-------------------|
| Feature Store Lookups | 100s of queries/sec per pod | `ndots: 1`, NodeLocal cache, FQDN usage |
| Multi-Region Model Serving | Cross-region DNS latency | Geo-aware DNS, regional endpoints, connection pooling |
| Distributed Training | All-reduce requires low-latency resolution | Headless services, short TTL, DNS-aware load balancing |

---

# SECTION 4: CONTROLLERS & OPERATIONS (Concepts 16-18)

---

## 1️⃣6️⃣ Kubernetes Controller

### Controller Pattern Overview
```
Reconciliation Loop:
1. Watch desired state (from API server)
2. Observe actual state (from cluster)
3. Compute difference
4. Take action to converge actual → desired
5. Repeat forever
```

### Built-in Controllers & Responsibilities
| Controller | Manages | Key Reconciliation Logic |
|-----------|---------|-------------------------|
| ReplicaSet | Pod replicas | Ensure N pods matching selector are running |
| Deployment | ReplicaSets + rollout strategy | Manage rolling updates, rollbacks |
| StatefulSet | Ordered pods with stable identity | Maintain ordinal naming, persistent storage |
| DaemonSet | One pod per node | Schedule pod on eligible nodes only |
| Job/CronJob | Batch workloads | Track completion, handle retries |
| Node Controller | Node lifecycle | Mark NotReady, trigger pod eviction |
| Endpoint/EndpointSlice Controller | Service → Pod mapping | Update endpoints when pods change |

### Custom Controller Development Pattern (Go)
```go
// Simplified controller skeleton
type MyReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}

func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // 1. Fetch the custom resource
    obj := &myv1.MyResource{}
    if err := r.Get(ctx, req.NamespacedName, obj); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    
    // 2. Observe actual state
    pods := &corev1.PodList{}
    r.List(ctx, pods, client.MatchingLabels(obj.Spec.Selector))
    
    // 3. Compute difference & take action
    if len(pods.Items) < obj.Spec.Replicas {
        // Create missing pods
        for i := len(pods.Items); i < obj.Spec.Replicas; i++ {
            pod := createPodSpec(obj, i)
            r.Create(ctx, pod)
        }
    }
    
    // 4. Update status
    obj.Status.ReadyReplicas = countReady(pods.Items)
    r.Status().Update(ctx, obj)
    
    return ctrl.Result{RequeueAfter: 30 * time.Second}, nil
}
```

### ML Platform Controller Use Cases
| Use Case | Controller Pattern | Benefit |
|----------|-------------------|---------|
| Model Training Job | Custom CRD + controller | Unified API for training, automatic checkpointing, resource cleanup |
| Feature Pipeline | Reconcile data freshness | Ensure features are computed before inference starts |
| Model Deployment | GitOps-style reconciliation | Automatic rollout when model registry updates |
| GPU Pool Manager | Node-level resource controller | Dynamic GPU allocation across teams, fair scheduling |

---

## 1️⃣7️⃣ pod.yaml Breakdown

### Complete Production Pod Template
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: llm-inference-prod
  namespace: ml-prod
  labels:
    app: llm-inference
    version: v2.3.1
    ml-team: platform
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8001"
    # For ML: Model metadata for observability
    ml.model.name: "llama3-70b"
    ml.model.version: "v2.3.1"
    ml.model.quantization: "int4"

spec:
  # === Scheduling ===
  nodeSelector:
    nvidia.com/gpu.present: "true"
    ml-workload: "true"
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: llm-inference
          topologyKey: kubernetes.io/hostname
  
  # === Security ===
  serviceAccountName: llm-inference-sa
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    fsGroupChangePolicy: "OnRootMismatch"
    seccompProfile:
      type: RuntimeDefault
  
  # === DNS ===
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
    - name: ndots
      value: "1"
    - name: timeout
      value: "2"
    - name: attempts
      value: "2"
  
  # === Init Containers ===
  initContainers:
  - name: validate-model
    image: busybox:1.36
    command: ["/bin/sh", "-c", "test -r /models/model.safetensors || exit 1"]
    volumeMounts:
    - name: model-cache
      mountPath: /models
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
  
  # === Main Container ===
  containers:
  - name: vllm-server
    image: vllm/vllm-openai:v0.4.2
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 8000
      name: http
      protocol: TCP
    - containerPort: 8001
      name: metrics
      protocol: TCP
    env:
    - name: MODEL_PATH
      value: "/models"
    - name: VLLM_GPU_MEMORY_UTILIZATION
      value: "0.90"
    - name: TRANSFORMERS_CACHE
      value: "/var/cache/app/transformers"
    envFrom:
    - configMapRef:
        name: model-config-v2.3.1
        optional: false
    - secretRef:
        name: api-keys
        optional: true
    resources:
      requests:
        memory: "32Gi"
        cpu: "8"
        nvidia.com/gpu: "1"
        ephemeral-storage: "20Gi"
      limits:
        memory: "48Gi"
        cpu: "16"
        nvidia.com/gpu: "1"
        ephemeral-storage: "50Gi"
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: model-cache
      mountPath: /models
      readOnly: true
    - name: tmp-cache
      mountPath: /tmp
    - name: app-cache
      mountPath: /var/cache/app
    # === Probes ===
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8000
      failureThreshold: 120
      periodSeconds: 10
      timeoutSeconds: 5
    readinessProbe:
      httpGet:
        path: /ready
        port: 8000
      initialDelaySeconds: 10
      periodSeconds: 10
      successThreshold: 1
      failureThreshold: 3
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8000
      initialDelaySeconds: 30
      periodSeconds: 20
      timeoutSeconds: 5
      failureThreshold: 3
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "/drain-requests.sh && sleep 5"]
    terminationGracePeriodSeconds: 30
  
  # === Volumes ===
  volumes:
  - name: model-cache
    persistentVolumeClaim:
      claimName: ml-models-pvc
  - name: tmp-cache
    emptyDir:
      medium: Memory
      sizeLimit: 2Gi
  - name: app-cache
    emptyDir:
      sizeLimit: 10Gi
  
  # === Priority ===
  priorityClassName: ml-high-priority
```

### Key Fields Explained for ML Workloads
| Field | Purpose | ML-Specific Consideration |
|-------|---------|-------------------------|
| `resources.limits.nvidia.com/gpu` | Request GPU resources | Must match node labels; use GPU Operator for auto-labeling |
| `startupProbe` | Allow slow model loading | Set `failureThreshold` high enough for 70B+ model loads |
| `volumeMounts.model-cache` | Mount pre-downloaded model | Use PVC with ReadWriteMany for multi-pod caching |
| `env.TRANSFORMERS_CACHE` | Redirect library cache paths | Point to writable emptyDir when using readOnlyRootFilesystem |
| `securityContext.readOnlyRootFilesystem` | Security hardening | Must mount explicit writable volumes for /tmp, /var/cache |
| `dnsConfig.options.ndots: "1"` | Reduce DNS query overhead | Critical for high-frequency feature store lookups |

---

## 1️⃣8️⃣ Kubernetes Upgrades

### Upgrade Strategy Matrix
| Component | Upgrade Approach | Downtime Risk | ML Workload Impact |
|-----------|-----------------|--------------|-------------------|
| Control Plane | Managed service auto-upgrade or kubeadm upgrade | Low (HA control plane) | None if API compatible |
| kubelet/kube-proxy | Rolling node upgrade with drain | Medium (pods reschedule) | Inference latency spike during pod migration |
| CNI Plugin | DaemonSet rolling update | Low | Brief network interruption per node |
| CSI Driver | Rolling update + volume attachment coordination | Low-Medium | Training jobs may pause during volume reattach |
| GPU Driver/CUDA | Node drain + reboot + validation | High | GPU workloads must be rescheduled; checkpoint training |

### Production Upgrade Runbook
```bash
# PRE-UPGRADE CHECKLIST
# 1. Backup etcd
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-pre-upgrade.db

# 2. Verify PDBs allow disruptions
kubectl get pdb -A
# Ensure minAvailable < replicas for critical workloads

# 3. Check for deprecated API usage
kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n 1 kubectl get --show-kind --ignore-not-found -A -o name \
  | grep -E "v1beta1|v1alpha1"  # Find deprecated resources

# 4. Test upgrade in staging first
# 5. Schedule maintenance window for GPU nodes

# CONTROL PLANE UPGRADE (kubeadm example)
# Upgrade kubeadm first
apt-get update && apt-get install -y kubeadm=1.29.0-00
kubeadm upgrade plan  # Check available versions
kubeadm upgrade apply v1.29.0

# NODE UPGRADE (one at a time)
for NODE in $(kubectl get nodes -l ml-workload=true -o name); do
  # 1. Cordon node
  kubectl cordon $NODE
  
  # 2. Drain workloads (respecting PDBs)
  kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=30m
  
  # 3. Upgrade kubelet/kubectl
  apt-get update && apt-get install -y kubelet=1.29.0-00 kubectl=1.29.0-00
  systemctl daemon-reload && systemctl restart kubelet
  
  # 4. Verify node ready
  kubectl wait --for=condition=Ready node/$NODE --timeout=300s
  
  # 5. Uncordon
  kubectl uncordon $NODE
  
  # 6. Wait for workloads to stabilize before next node
  sleep 300
done

# POST-UPGRADE VALIDATION
# 1. Verify all nodes Ready
kubectl get nodes

# 2. Check critical workloads
kubectl get pods -n ml-prod -l app=llm-inference

# 3. Test inference endpoint
curl -X POST https://inference.ml-prod.example.com/v1/completions \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"prompt": "test", "max_tokens": 10}'

# 4. Monitor for 24h: error rates, latency, resource usage
```

### ML-Specific Upgrade Considerations
```yaml
# Use PodDisruptionBudget to protect inference during upgrades
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: llm-inference-pdb
spec:
  minAvailable: 50%  # Allow rolling updates but maintain capacity
  selector:
    matchLabels:
      app: llm-inference

# For training jobs: implement checkpointing to survive node drains
spec:
  template:
    spec:
      containers:
      - name: trainer
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "/save-checkpoint.sh"]
        terminationGracePeriodSeconds: 300  # Allow time for checkpoint save

# For GPU nodes: validate driver/CUDA compatibility post-upgrade
# Run validation job after node upgrade
apiVersion: batch/v1
kind: Job
metadata:
  name: gpu-validation-$(NODE)
spec:
  template:
    spec:
      nodeSelector:
        kubernetes.io/hostname: $(NODE)
      containers:
      - name: validate
        image: nvidia/cuda:12.1.0-base-ubuntu22.04
        command: ["nvidia-smi", "--query-gpu=name,memory.total", "--format=csv"]
        resources:
          limits:
            nvidia.com/gpu: 1
      restartPolicy: Never
```

---

# SECTION 5: SCALING & DEPLOYMENT PATTERNS (Concepts 19-25)

---

## 1️⃣9️⃣ KEDA vs Karpenter

### Comparison Matrix
| Feature | KEDA (Kubernetes Event-driven Autoscaling) | Karpenter (Cluster Autoscaler Alternative) |
|---------|-------------------------------------------|-------------------------------------------|
| **Purpose** | Scale workloads based on external events/metrics | Scale nodes based on pod scheduling needs |
| **Scale Target** | Pods/Deployments/Jobs | Nodes (EC2/GCE/Azure VMs) |
| **Triggers** | Prometheus, Kafka, SQS, Cron, HTTP, Custom | Pending pods, resource requests, constraints |
| **ML Use Case** | Scale inference pods based on request queue depth | Provision GPU nodes when training jobs are queued |
| **Latency** | Seconds to minutes (depends on trigger) | 2-5 minutes (node provisioning time) |
| **Cost Model** | Pay for running pods | Pay for running nodes + potential waste |

### KEDA for ML Inference Scaling
```yaml
# Scale inference deployment based on Prometheus metric (request queue depth)
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: llm-inference-scaler
  namespace: ml-prod
spec:
  scaleTargetRef:
    name: llm-inference
  minReplicaCount: 2
  maxReplicaCount: 20
  pollingInterval: 15  # Check every 15 seconds
  cooldownPeriod: 120  # Wait 2 minutes before scaling down
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus:9090
      metricName: inference_request_queue_depth
      query: sum(rate(http_requests_total{job="llm-inference",status="queued"}[2m]))
      threshold: '10'  # Scale up when queue > 10
      activationThreshold: '5'  # Start scaling when queue > 5
```

### Karpenter for GPU Node Provisioning
```yaml
# NodePool for ML training workloads
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: ml-training-gpu
spec:
  template:
    spec:
      requirements:
      - key: karpenter.k8s.aws/instance-category
        operator: In
        values: ["p4", "p5"]  # NVIDIA GPU instances
      - key: karpenter.k8s.aws/instance-gpu-count
        operator: Exists
      - key: kubernetes.io/arch
        operator: In
        values: ["amd64"]
      nodeClassRef:
        name: ml-gpu-class
  limits:
    resources:
      nvidia.com/gpu: 100  # Cap total GPU allocation
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 10m  # Remove idle nodes after 10 minutes

---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: ml-gpu-class
spec:
  amiFamily: AL2  # Amazon Linux 2
  role: karpenter-ml-node-role
  subnetSelectorTerms:
  - tags:
      karpenter.sh/discovery: ml-prod
  securityGroupSelectorTerms:
  - tags:
      karpenter.sh/discovery: ml-prod
  blockDeviceMappings:
  - deviceName: /dev/xvda
    ebs:
      volumeSize: 100Gi
      volumeType: gp3
      iops: 3000
  userData: |
    #!/bin/bash
    # Install NVIDIA drivers and container toolkit
    yum install -y nvidia-driver-535 nvidia-container-toolkit
    systemctl restart docker
```

### Combined Pattern: KEDA + Karpenter for ML Platform
```
Event Flow:
1. Request queue depth increases → KEDA scales inference pods
2. Pods pending due to no GPU nodes → Karpenter provisions new GPU node
3. Node ready → Pods scheduled → Requests processed
4. Queue drains → KEDA scales pods down → Karpenter removes idle node

Benefits:
✓ Cost-efficient: Only pay for resources when needed
✓ Low latency: KEDA reacts in seconds, Karpenter in minutes
✓ ML-optimized: GPU nodes provisioned with correct drivers/runtime
```

---

## 2️⃣0️⃣ Operator vs Helm

### Decision Framework
| Criteria | Choose Operator | Choose Helm |
|----------|----------------|-------------|
| **Complex state management** | ✅ Multi-step provisioning, custom CRDs | ❌ Limited to templated resources |
| **Day-2 operations** | ✅ Backup, restore, upgrade, scaling logic | ❌ Manual or external scripts needed |
| **ML-specific workflows** | ✅ Model training lifecycle, checkpoint management | ❌ Generic deployment only |
| **Team expertise** | Requires Go/SDK knowledge | YAML + Helm templating (lower barrier) |
| **Time to implement** | Weeks to months | Hours to days |
| **Maintenance burden** | Higher (custom code) | Lower (community charts) |

### When to Use Operator for ML
```yaml
# Example: ModelTraining Operator CRD
apiVersion: ml.platform.io/v1alpha1
kind: ModelTraining
metadata:
  name: llama3-finetune-v1
spec:
  model:
    base: "meta-llama/Llama-3-70b"
    quantization: "int4"
  dataset:
    s3Path: "s3://ml-data/finetune/corpora-v2"
    format: "jsonl"
  training:
    framework: "pytorch"
    strategy: "fsdp"
    hyperparameters:
      learning_rate: 2e-5
      batch_size: 4
      epochs: 3
    resources:
      gpu: 8
      memory: "64Gi"
  checkpoint:
    s3Path: "s3://ml-checkpoints/llama3-ft/"
    interval: "1h"
  output:
    modelRegistry: "mlflow-prod"
    version: "v1.0.0"

# Operator handles:
# ✓ Provisioning distributed training infrastructure
# ✓ Managing checkpoint saves/restores
# ✓ Handling node failures with automatic recovery
# ✓ Uploading final model to registry
# ✓ Cleaning up resources post-completion
```

### When Helm is Sufficient
```yaml
# Helm chart for ML inference service (values.yaml)
replicaCount: 3
image:
  repository: my-registry/llm-inference
  tag: v2.3.1
resources:
  limits:
    memory: 48Gi
    nvidia.com/gpu: 1
model:
  s3Path: s3://ml-models/llama3-70b-int4/
  localCacheSize: 50Gi
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 20
  targetQueueDepth: 10
monitoring:
  prometheusScrape: true
  metricsPort: 8001

# Deploy with:
helm upgrade --install llm-inference ./charts/ml-inference \
  -f values-prod.yaml \
  --namespace ml-prod \
  --wait --timeout 10m
```

### Hybrid Approach: Helm + Operator
```
Use Helm for:
✓ Infrastructure bootstrap (monitoring, networking, RBAC)
✓ Deploying the Operator itself
✓ Deploying stateless services (API gateways, web UIs)

Use Operator for:
✓ Managing stateful ML workloads (training, feature pipelines)
✓ Complex lifecycle operations (model promotion, A/B testing)
✓ Domain-specific automation (data validation, drift detection)
```

---

## 2️⃣1️⃣ Kubernetes Air Gap

### Air-Gap Architecture for ML Platforms
```
Internet Zone (Build/CI)          Air-Gapped Zone (Production)
┌─────────────────┐              ┌─────────────────┐
│ • Git repos     │              │ • Kubernetes    │
│ • Container reg │              │ • Private reg   │
│ • Model registry│              │ • Model storage │
│ • Package repos │              │ • Feature store │
└────────┬────────┘              └────────┬────────┘
         │                                │
         ▼                                ▼
┌─────────────────────────────────────────┐
│          Secure Transfer Layer           │
│ • skopeo copy (images)                  │
│ • aws s3 sync / rclone (models/data)    │
│ • Helm chart export/import              │
│ • SBOM/signing verification             │
└─────────────────────────────────────────┘
```

### Image Mirroring Workflow
```bash
# 1. Inventory all images used in ML platform
kubectl get pods -A -o jsonpath='{.items[*].spec.containers[*].image}' \
  | tr ' ' '\n' | sort -u > images-list.txt

# 2. Mirror to private registry with skopeo
#!/bin/bash
# mirror-images.sh
REGISTRY_FROM="docker.io"
REGISTRY_TO="registry.internal.ml"

while IFS= read -r image; do
  echo "Mirroring $image..."
  skopeo copy \
    --src-tls-verify=true \
    --dest-tls-verify=true \
    --multi-arch all \
    docker://$image \
    docker://$REGISTRY_TO/${image#*/} \
    --dest-creds $REGISTRY_USER:$REGISTRY_PASS
done < images-list.txt

# 3. Rewrite manifests with Kustomize
# kustomization.yaml
images:
- name: nvcr.io/nvidia/pytorch
  newName: registry.internal.ml/nvidia/pytorch
  newTag: "23.10-py3"
- name: huggingface/transformers
  newName: registry.internal.ml/huggingface/transformers

# 4. Validate all images available
for image in $(cat images-list.txt); do
  crane digest "registry.internal.ml/${image#*/}" || echo "MISSING: $image"
done
```

### Model & Dependency Mirroring
```bash
# Mirror Hugging Face models to internal S3
#!/bin/bash
# sync-models.sh
MODELS=(
  "meta-llama/Llama-3-70b"
  "mistralai/Mixtral-8x7B"
  "sentence-transformers/all-MiniLM-L6-v2"
)

for model in "${MODELS[@]}"; do
  echo "Syncing $model..."
  # Download with huggingface-cli (internet zone)
  huggingface-cli download $model --local-dir /tmp/$model
  
  # Upload to internal S3 (air-gapped zone)
  aws s3 sync /tmp/$model s3://ml-models/internal/$model \
    --endpoint-url http://minio.internal:9000
  
  # Generate checksum manifest
  find /tmp/$model -type f -exec sha256sum {} \; > /tmp/$model.sha256
  aws s3 cp /tmp/$model.sha256 s3://ml-models/internal/$model/
done
```

### Air-Gap Validation Checklist
```bash
# Pre-deployment validation script
#!/bin/bash
set -euo pipefail

echo "=== Air-Gap Deployment Validation ==="

# 1. Verify all images in private registry
echo "Checking image availability..."
for image in $(yq eval '.spec.containers[].image' manifests/*.yaml | sort -u); do
  if ! crane digest "$image" &>/dev/null; then
    echo "❌ Missing: $image"
    exit 1
  fi
done
echo "✅ All images available"

# 2. Verify ConfigMaps/Secrets for internal endpoints
echo "Checking configuration..."
kubectl get configmap ml-config -o jsonpath='{.data}' | grep -q "registry.internal.ml" || echo "⚠️ External registry reference found"
kubectl get configmap ml-config -o jsonpath='{.data}' | grep -q "s3.internal.ml" || echo "⚠️ External storage reference found"

# 3. Test network policies allow required internal traffic
echo "Validating network policies..."
kubectl run network-test --rm -it --image=curlimages/curl --restart=Never -- \
  sh -c "curl -I http://registry.internal.ml:5000/v2/_catalog && \
         curl -I http://minio.internal:9000 && \
         curl -I http://feature-store.ml-prod.svc:8080/health"

# 4. Verify no external DNS dependencies
echo "Checking for external DNS..."
kubectl get pods -A -o jsonpath='{.items[*].spec.containers[*].env[?(@.value=~"http.*com")].value}' | grep -v "internal" && echo "⚠️ External URLs found"

echo "✅ Air-gap validation complete"
```

---

## 2️⃣2️⃣ QoS Classes

### Kubernetes QoS Classes Explained
| Class | Criteria | Eviction Priority | Use Case |
|-------|----------|------------------|----------|
| **Guaranteed** | requests == limits for CPU & memory | Lowest (evicted last) | Critical inference services, stateful databases |
| **Burstable** | requests < limits for CPU or memory | Medium | Development workloads, batch jobs with headroom |
| **BestEffort** | No requests or limits specified | Highest (evicted first) | Non-critical experiments, debugging pods |

### QoS Configuration Examples
```yaml
# ✅ Guaranteed: Critical LLM inference service
spec:
  containers:
  - name: vllm-server
    resources:
      requests:
        memory: "32Gi"
        cpu: "8"
        nvidia.com/gpu: "1"
      limits:
        memory: "32Gi"  # Must equal requests
        cpu: "8"
        nvidia.com/gpu: "1"

# ✅ Burstable: Training job with burst allowance
spec:
  containers:
  - name: trainer
    resources:
      requests:
        memory: "16Gi"
        cpu: "4"
      limits:
        memory: "64Gi"  # Allow burst for gradient accumulation
        cpu: "16"

# ❌ BestEffort: Avoid for production ML workloads
spec:
  containers:
  - name: experiment
    # No resources specified → BestEffort → Evicted first under pressure
```

### ML Workload QoS Strategy
| Workload Type | Recommended QoS | Rationale |
|--------------|----------------|-----------|
| Real-time LLM Inference | Guaranteed | Predictable latency, avoid eviction during node pressure |
| Batch Inference | Burstable | Can tolerate some delay, benefit from burst capacity |
| Training Jobs | Burstable | Need burst for gradient steps, can checkpoint on eviction |
| Feature Store (Redis) | Guaranteed | Data consistency critical, avoid eviction-induced data loss |
| Experiment Pods | BestEffort | Non-critical, can be evicted to protect production |

### Monitoring QoS Impact
```bash
# Track pod QoS class distribution
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{" "}{.metadata.name}{" "}{.status.qosClass}{"\n"}{end}' | sort | uniq -c

# Alert on Guaranteed pods being evicted (indicates severe cluster pressure)
# Prometheus rule:
- alert: GuaranteedPodEviction
  expr: kube_pod_status_reason{reason="Evicted", qos_class="Guaranteed"} == 1
  for: 0m
  labels:
    severity: critical
  annotations:
    summary: "Guaranteed pod {{ $labels.pod }} was evicted"
    description: "Cluster under severe pressure. Investigate resource constraints."

# Analyze memory pressure by QoS class
# Query: sum by (qos_class) (kube_pod_status_phase{phase="Running"})
```

---

## 2️⃣3️⃣ Kubernetes CI/CD

### ML Platform CI/CD Pipeline Architecture
```
Code Commit → CI Build → Security Scan → Staging Deploy → Validation → Prod Promote
     │            │           │              │              │            │
     ▼            ▼           ▼              ▼              ▼            ▼
  Git Webhook  Build Image  Trivy/Grype   ArgoCD Sync   E2E Tests   Manual Approval
               Run Tests    SBOM Generate  + Health     Load Test   + Canary
                                          Checks       + Drift Detect
```

### GitOps Workflow with ArgoCD for ML
```yaml
# Application definition for ML inference service
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: llm-inference-prod
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io  # Enable cascade delete
spec:
  project: ml-platform
  source:
    repoURL: https://git.internal/ml-platform
    path: environments/prod/llm-inference
    targetRevision: HEAD
    # Pre-sync hook: Validate model config exists
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: ml-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    - RespectIgnoreDifferences=true
  # Pre-sync validation hooks
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas  # Allow HPA to manage replicas
```

### Pre-Sync Validation for ML Deployments
```yaml
# Validate model availability before deployment
apiVersion: batch/v1
kind: Job
metadata:
  name: validate-model-{{ .Values.model.version }}
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      serviceAccountName: argocd-application-controller
      containers:
      - name: validator
        image: aws-cli:latest
        command:
        - sh
        - -c
        - |
          # Verify model exists in S3 with correct checksum
          MODEL_PATH="{{ .Values.model.s3Path }}"
          EXPECTED_SHA="{{ .Values.model.checksum }}"
          
          ACTUAL_SHA=$(aws s3 cp $MODEL_PATH/manifest.json - | jq -r '.sha256')
          if [ "$EXPECTED_SHA" != "$ACTUAL_SHA" ]; then
            echo "❌ Model checksum mismatch"
            echo "Expected: $EXPECTED_SHA"
            echo "Actual: $ACTUAL_SHA"
            exit 1
          fi
          
          # Verify model files are accessible
          aws s3 ls $MODEL_PATH/ | grep -q "model.safetensors" || exit 1
          aws s3 ls $MODEL_PATH/ | grep -q "tokenizer.json" || exit 1
          
          echo "✅ Model validation passed for {{ .Values.model.version }}"
      restartPolicy: Never
  backoffLimit: 1
  ttlSecondsAfterFinished: 300
```

### Post-Sync Validation & Rollback Strategy
```yaml
# Post-sync health check with automatic rollback
apiVersion: batch/v1
kind: Job
metadata:
  name: post-deploy-validation
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: validator
        image: curlimages/curl:latest
        command:
        - sh
        - -c
        - |
          # Health check
          for i in {1..30}; do
            if curl -sf http://llm-inference.ml-prod.svc:8000/health; then
              echo "✅ Service healthy"
              break
            fi
            sleep 10
          done
          
          # Functional test
          RESPONSE=$(curl -sf -X POST http://llm-inference.ml-prod.svc:8000/v1/completions \
            -H "Content-Type: application/json" \
            -d '{"prompt": "test", "max_tokens": 10}')
          
          if echo "$RESPONSE" | jq -e '.choices' >/dev/null; then
            echo "✅ Functional test passed"
            exit 0
          else
            echo "❌ Functional test failed: $RESPONSE"
            exit 1
          fi
      restartPolicy: Never
  backoffLimit: 1

# Rollback strategy: ArgoCD automatic rollback on failure
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    retry:
      limit: 2
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### ML-Specific CI/CD Considerations
| Stage | ML-Specific Check | Tool/Implementation |
|-------|------------------|-------------------|
| Build | Model file integrity (checksum) | SHA256 validation in Dockerfile |
| Test | Model inference quality (not just code) | Golden dataset tests, accuracy thresholds |
| Security | Model poisoning detection, dependency scan | Trivy for containers, custom model scanner |
| Staging | A/B test with shadow traffic | Istio traffic splitting, metrics comparison |
| Production | Drift detection, latency monitoring | Prometheus alerts, Evidently AI for drift |

---

## 2️⃣4️⃣ Deployment Strategies

### Strategy Comparison for ML Workloads
| Strategy | How It Works | ML Use Case | Pros | Cons |
|----------|-------------|-------------|------|------|
| **Recreate** | Delete old pods, create new ones | One-off model updates | Simple, clean state | Downtime during transition |
| **Rolling Update** | Gradual replacement (default) | Most inference services | Zero downtime, gradual rollout | Mixed model versions during rollout |
| **Blue/Green** | Deploy new version alongside old, switch traffic | Critical model releases | Instant rollback, full validation | 2x resource usage during transition |
| **Canary** | Route small % of traffic to new version | Risky model changes | Low-risk validation, metrics-driven | Complex traffic management |
| **A/B Testing** | Route based on user attributes | Model experimentation | Business metric comparison | Requires feature flagging infrastructure |

### Rolling Update Configuration for LLM Inference
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-inference
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%        # Allow 25% extra pods during rollout
      maxUnavailable: 0    # Zero downtime: never reduce below desired count
  minReadySeconds: 30      # Wait 30s after pod ready before considering it healthy
  progressDeadlineSeconds: 600  # Fail rollout if not complete in 10 minutes
  
  # Critical: Ensure readiness probe validates full model load
  template:
    spec:
      containers:
      - name: vllm-server
        readinessProbe:
          httpGet:
            path: /ready  # Must check: model loaded + GPU available + deps healthy
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 10
          successThreshold: 1
          failureThreshold: 3
```

### Canary Deployment with Istio for ML Models
```yaml
# Step 1: Deploy new model version with different label
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-inference-v2.4.0
spec:
  selector:
    matchLabels:
      app: llm-inference
      version: v2.4.0  # New version label
  template:
    metadata:
      labels:
        app: llm-inference
        version: v2.4.0
    spec:
      # ... same as v2.3.1 but with new image/model

# Step 2: Istio VirtualService for traffic splitting
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: llm-inference
spec:
  hosts:
  - llm-inference.ml-prod.svc.cluster.local
  http:
  - route:
    - destination:
        host: llm-inference
        subset: v2.3.1  # Stable version
      weight: 95        # 95% of traffic
    - destination:
        host: llm-inference
        subset: v2.4.0  # Canary version
      weight: 5         # 5% of traffic

# Step 3: DestinationRule for subsets
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: llm-inference
spec:
  host: llm-inference
  subsets:
  - name: v2.3.1
    labels:
      version: v2.3.1
  - name: v2.4.0
    labels:
      version: v2.4.0

# Step 4: Automated promotion based on metrics
# Prometheus alert for canary validation:
- alert: CanaryModelDegradation
  expr: |
    (
      sum(rate(http_requests_total{job="llm-inference",version="v2.4.0",status="5xx"}[5m]))
      /
      sum(rate(http_requests_total{job="llm-inference",version="v2.4.0"}[5m]))
    ) > 0.01  # Error rate > 1%
  for: 2m
  labels:
    severity: warning
  annotations:
    summary: "Canary model v2.4.0 showing elevated errors"
    action: "Rollback: kubectl patch virtualservice llm-inference -p '{\"spec\":{\"http\":[{\"route\":[{\"destination\":{\"subset\":\"v2.3.1\"},\"weight\":100}]}]}}'"
```

### Blue/Green for Critical Model Releases
```yaml
# Blue/Green infrastructure with separate services
# Service for blue (current)
apiVersion: v1
kind: Service
metadata:
  name: llm-inference-blue
spec:
  selector:
    app: llm-inference
    deployment: blue
  ports:
  - port: 80
    targetPort: 8000

# Service for green (new)
apiVersion: v1
kind: Service
metadata:
  name: llm-inference-green
spec:
  selector:
    app: llm-inference
    deployment: green
  ports:
  - port: 80
    targetPort: 8000

# Main service (points to active deployment)
apiVersion: v1
kind: Service
metadata:
  name: llm-inference
spec:
  selector:
    app: llm-inference
    # This selector is updated during cutover:
    # deployment: blue  →  deployment: green
  ports:
  - port: 80
    targetPort: 8000

# Cutover script (automated with approval gate)
#!/bin/bash
# cutover.sh
set -euo pipefail

CURRENT=$(kubectl get svc llm-inference -o jsonpath='{.spec.selector.deployment}')
TARGET=$([ "$CURRENT" = "blue" ] && echo "green" || echo "blue")

echo "Cutover: $CURRENT → $TARGET"

# Pre-cutover validation
echo "Validating $TARGET deployment..."
kubectl wait --for=condition=Ready pod -l app=llm-inference,deployment=$TARGET --timeout=300s

# Run smoke tests against green service
curl -sf http://llm-inference-$TARGET.ml-prod.svc/health || exit 1
curl -sf -X POST http://llm-inference-$TARGET.ml-prod.svc/v1/completions -d '{"prompt":"test"}' | jq -e '.choices' || exit 1

# Cutover: Update main service selector
kubectl patch svc llm-inference -p "{\"spec\":{\"selector\":{\"deployment\":\"$TARGET\"}}}"

echo "✅ Cutover complete. Monitoring for 5 minutes..."
sleep 300

# Optional: Auto-rollback if errors spike
ERRORS=$(kubectl logs -l app=llm-inference,deployment=$TARGET --since=5m | grep -c "ERROR" || true)
if [ "$ERRORS" -gt 100 ]; then
  echo "❌ High error count detected. Rolling back..."
  kubectl patch svc llm-inference -p "{\"spec\":{\"selector\":{\"deployment\":\"$CURRENT\"}}}"
  exit 1
fi

echo "✅ Cutover validated. Decommissioning $CURRENT..."
kubectl scale deployment llm-inference-$CURRENT --replicas=0
```

---

## 2️⃣5️⃣ Security Contexts

### Security Context Fields Explained
```yaml
spec:
  # Pod-level security context (applies to all containers)
  securityContext:
    runAsNonRoot: true              # Prevent running as root (UID 0)
    runAsUser: 1000                 # UID for all processes
    runAsGroup: 1000                # GID for all processes
    fsGroup: 1000                   # GID for volume mounts
    fsGroupChangePolicy: "OnRootMismatch"  # Only chmod if needed
    seccompProfile:
      type: RuntimeDefault          # Use container runtime's default seccomp
    supplementalGroups: [2000]      # Additional GIDs for volume access
  
  # Container-level overrides (more specific)
  containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false  # Prevent setuid binaries
      readOnlyRootFilesystem: true     # Prevent writes to container filesystem
      capabilities:
        drop: ["ALL"]                  # Drop all Linux capabilities
        # add: ["NET_BIND_SERVICE"]    # Only add if absolutely required
      procMount: Default               # Use default /proc masking
```

### ML Workload Security Context Patterns
```yaml
# Production LLM inference with hardened security
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    fsGroupChangePolicy: "OnRootMismatch"
    seccompProfile:
      type: RuntimeDefault
  
  initContainers:
  - name: fix-permissions
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      # Fix permissions for model cache (requires root)
      chown -R 1000:1000 /models /tmp /var/cache/app
      chmod -R 755 /models /tmp /var/cache/app
    securityContext:
      runAsUser: 0  # Temporarily run as root for chown
    volumeMounts:
    - name: model-cache
      mountPath: /models
    - name: tmp-cache
      mountPath: /tmp
    - name: app-cache
      mountPath: /var/cache/app
  
  containers:
  - name: vllm-server
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: model-cache
      mountPath: /models
      readOnly: true
    - name: tmp-cache
      mountPath: /tmp
    - name: app-cache
      mountPath: /var/cache/app
    env:
    # Redirect all writable paths to mounted volumes
    - name: TMPDIR
      value: "/tmp"
    - name: TRANSFORMERS_CACHE
      value: "/var/cache/app/transformers"
```

### Common Security Context Pitfalls & Fixes
| Pitfall | Symptom | Fix |
|---------|---------|-----|
| `readOnlyRootFilesystem: true` without writable volumes | "Read-only file system" errors on /tmp writes | Mount emptyDir for /tmp, /var/cache, etc. |
| Missing `fsGroup` for PVCs | "Permission denied" on volume access | Set `fsGroup` matching app's GID, use `fsGroupChangePolicy` |
| Overly permissive capabilities | Security scan failures, privilege escalation risk | Drop ALL capabilities, only add specific ones if required |
| Running as root | Compliance violations, increased blast radius | Set `runAsNonRoot: true`, `runAsUser: 1000+` |
| Missing seccomp profile | Container can use dangerous syscalls | Set `seccompProfile.type: RuntimeDefault` or custom profile |

### Security Validation in CI/CD
```yaml
# OPA/Gatekeeper policy to enforce security contexts
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredSecurityContext
metadata:
  name: require-hardened-security-context
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
    namespaces: ["ml-prod", "ml-staging"]
  parameters:
    message: "Pods in production must use hardened security context"
    runAsNonRoot: true
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    dropCapabilities: ["ALL"]
    seccompProfile: "RuntimeDefault"

# Trivy scan in CI pipeline
# .github/workflows/security-scan.yaml
- name: Run Trivy security scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ env.IMAGE_NAME }}
    format: 'sarif'
    output: 'trivy-results.sarif'
    exit-code: '1'  # Fail pipeline on HIGH/CRITICAL findings
    ignore-unfixed: true
    severity: 'CRITICAL,HIGH'

# Upload results to GitHub Security tab
- name: Upload Trivy scan results
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

---

# 📎 APPENDICES

---

## Appendix A: Quick Reference Tables

### Pod Status Troubleshooting Matrix
| Status | Common Causes | First Diagnostic Command |
|--------|--------------|-------------------------|
| Pending | Resource quota, affinity, taints | `kubectl describe pod <name> \| grep -i "failed\|warning"` |
| ImagePullBackOff | Auth, tag, network, registry | `kubectl describe pod \| grep -A 5 "ImagePull"` |
| CreateContainerConfigError | Missing ConfigMap/Secret | `kubectl get configmap,secret -l app=<label>` |
| CreateContainerError | Runtime, permissions, devices | `journalctl -u kubelet \| grep <pod-uid>` |
| RunContainerError | App crash, dependency, config | `kubectl logs <pod> --previous --tail=100` |
| CrashLoopBackOff | App bug, OOM, config error | `kubectl logs <pod> --previous \| grep -i error` |
| OOMKilled | Memory limit too low | `kubectl top pod`, check `dmesg` on node |
| Node Not Ready | Kubelet, CNI, runtime, cert | `kubectl describe node`, SSH to node |

### Exit Code Reference
| Code | Signal | Meaning | ML Context |
|------|--------|---------|-----------|
| 0 | - | Success | Normal termination |
| 1 | - | Application error | Unhandled exception, config parse error |
| 126 | - | Command not executable | Permission issue, missing execute bit |
| 127 | - | Command not found | PATH issue, typo in entrypoint |
| 137 | SIGKILL (9) | OOMKilled | Memory limit exceeded (most common ML issue) |
| 139 | SIGSEGV (11) | Segmentation fault | Native code bug (CUDA, PyTorch C++ extensions) |
| 143 | SIGTERM (15) | Graceful termination | Pod deleted, node drain (check terminationGracePeriod) |
| 152 | SIGXCPU (24) | CPU limit exceeded | CPU throttling (rare, usually manifests as slowness) |

### Resource Request/Limit Guidelines for ML Workloads
| Workload | CPU Request | CPU Limit | Memory Request | Memory Limit | GPU |
|----------|------------|-----------|---------------|--------------|-----|
| LLM Inference (7B) | 2 | 4 | 8Gi | 16Gi | 1x A10G |
| LLM Inference (70B) | 8 | 16 | 32Gi | 48Gi | 1x A100 80GB |
| Training (small) | 4 | 8 | 16Gi | 32Gi | 1-4x GPUs |
| Training (large) | 16 | 32 | 64Gi | 128Gi | 8x GPUs + NVLink |
| Feature Store (Redis) | 1 | 2 | 4Gi | 8Gi | None |
| Model Registry | 1 | 2 | 2Gi | 4Gi | None |
| Batch Inference | 2 | 8 | 8Gi | 32Gi | 0-1 GPU |

---

## Appendix B: Diagnostic Command Cheat Sheet

```bash
# ===== POD DIAGNOSTICS =====
kubectl get pod <name> -o wide --show-labels
kubectl describe pod <name>
kubectl logs <name> --previous --timestamps --tail=1000
kubectl logs <name> -c <container> --previous
kubectl top pod <name> --containers
kubectl get events --field-selector involvedObject.name=<pod-name> --sort-by='.lastTimestamp'

# ===== NODE DIAGNOSTICS =====
kubectl describe node <node>
kubectl top node
kubectl get nodes -o jsonpath='{.items[*].status.conditions[?(@.type=="Ready")].status}'

# SSH to node for deeper diagnostics:
ssh <node> "journalctl -u kubelet -n 100"
ssh <node> "crictl ps -a | grep <container-name>"
ssh <node> "df -h / /var/lib/containerd"
ssh <node> "dmesg -T | grep -i 'killed process'"

# ===== CONFIGURATION VALIDATION =====
kubectl get configmap,secret -l app=<label> -n <namespace>
kubectl get pvc,pv -n <namespace>
kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa>

# ===== RESOURCE ANALYSIS =====
kubectl describe pod <name> | grep -A 5 "Limits\|Requests"
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
kubectl get pod <name> -o jsonpath='{.status.qosClass}'

# ===== NETWORKING & DNS =====
kubectl run debug --rm -it --image=curlimages/curl --restart=Never -- \
  sh -c "curl -v http://service:port; nslookup service.namespace.svc.cluster.local"
kubectl get networkpolicy -n <namespace>
kubectl exec <pod> -- cat /etc/resolv.conf

# ===== ETCD OPERATIONS =====
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint status --write-out=table

ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db
```

---

## Appendix C: MLOps/LLMOps Production Checklist

### Pre-Deployment Validation
- [ ] Model checksum verified against registry
- [ ] ConfigMap/Secret references validated
- [ ] Resource requests/limits aligned with model requirements
- [ ] Security context hardened (non-root, readOnlyRootFilesystem)
- [ ] Probes configured for model load time (startupProbe)
- [ ] PDB configured to maintain availability during rollouts
- [ ] DNS optimized (`ndots: 1`, NodeLocal DNSCache)

### Runtime Monitoring
- [ ] Model load time tracked (alert if > threshold)
- [ ] KV cache memory growth monitored (for LLMs)
- [ ] Inference latency p50/p95/p99 dashboards
- [ ] Error rates by model version (canary detection)
- [ ] GPU utilization/memory metrics exposed
- [ ] Feature freshness/drift metrics tracked

### Incident Response Playbook
```
1. Identify scope: Single pod? Node? Namespace? Cluster?
2. Check recent changes: Deployments, config updates, node events
3. Gather diagnostics: logs, events, metrics, node status
4. Mitigate: Scale up, rollback, drain node, restart component
5. Root cause: Analyze logs, metrics, reproduce in staging
6. Prevent: Add monitoring, fix config, update runbook
```

### Cost Optimization Opportunities
- [ ] Right-size resource requests using VPA recommendations
- [ ] Use spot instances for fault-tolerant training jobs
- [ ] Implement KEDA for event-driven inference scaling
- [ ] Enable cluster autoscaler with Karpenter for GPU nodes
- [ ] Schedule batch jobs during off-peak hours
- [ ] Use model quantization to reduce GPU memory requirements

---

## Appendix D: Recommended Tooling Stack

### Infrastructure & Platform
```
Kubernetes: EKS/GKE/AKS (managed) or kubeadm (self-managed)
Node Autoscaling: Karpenter (preferred) or Cluster Autoscaler
Service Mesh: Istio (advanced) or Linkerd (simpler)
GitOps: ArgoCD (preferred) or Flux
Policy Engine: OPA/Gatekeeper or Kyverno
Secrets Management: External Secrets Operator + AWS Secrets Manager/HashiCorp Vault
```

### Observability
```
Metrics: Prometheus + VictoriaMetrics (long-term storage)
Logging: Loki + Grafana or Elasticsearch + Kibana
Tracing: Jaeger or Tempo
Dashboards: Grafana with ML-specific panels
Alerting: Alertmanager + PagerDuty/Opsgenie
ML Monitoring: Evidently AI, WhyLabs, or custom Prometheus metrics
```

### ML Runtime & Tooling
```
Inference Serving: vLLM, TGI, Triton Inference Server
Model Registry: MLflow, Weights & Biases, or custom S3-based
Feature Store: Feast, Tecton, or Redis-based custom
Training Framework: PyTorch Lightning, Hugging Face Accelerate, DeepSpeed
GPU Management: NVIDIA GPU Operator
Distributed Training: Ray, Kubeflow Training Operator
```

### Security & Compliance
```
Image Scanning: Trivy, Grype, or Snyk
Runtime Security: Falco, Tetragon, or Aqua
Network Policy: Calico NetworkPolicy or Cilium
Pod Security: Pod Security Admission (PSA) or OPA/Gatekeeper
Audit Logging: Kubernetes audit logs + Fluent Bit to SIEM
```

---

# 🔄 How to Convert This Guide to PDF

## Option 1: VS Code + Markdown PDF Extension (Recommended)
1. Install VS Code: https://code.visualstudio.com/
2. Install extension: "Markdown PDF" by yzane
3. Save this document as `kubernetes-ml-guide.md`
4. Right-click in editor → "Markdown PDF: Export (pdf)"
5. Output: `kubernetes-ml-guide.pdf`

## Option 2: Pandoc (Command Line)
```bash
# Install pandoc: https://pandoc.org/installing.html
# Convert markdown to PDF (requires LaTeX)
pandoc kubernetes-ml-guide.md -o kubernetes-ml-guide.pdf \
  --pdf-engine=xelatex \
  --variable geometry:margin=1in \
  --variable fontsize=10pt \
  --toc --toc-depth=3

# Or convert to HTML first, then print to PDF:
pandoc kubernetes-ml-guide.md -o kubernetes-ml-guide.html --toc
# Open in browser → Print → Save as PDF
```

## Option 3: Online Converters
- https://www.markdowntopdf.com/
- https://www.cloudconvert.com/markdown-to-pdf
- https://www.sejda.com/markdown-to-pdf

## Option 4: Browser Print (Quickest)
1. Copy this entire document into a new text file
2. Save with `.md` extension
3. Open in GitHub/GitLab markdown viewer or https://markdownlivepreview.com/
4. Use browser Print (Ctrl+P / Cmd+P) → Destination: "Save as PDF"
5. Adjust margins to "Minimum" for best formatting

---

> **Document Metadata**  
> Title: Kubernetes Production Master Guide for ML/AI Workloads  
> Version: 1.0  
> Last Updated: March 2026  
> License: CC BY-SA 4.0 (Share & adapt with attribution)  
> Feedback: Report issues or contribute improvements via your platform team  

---

✅ **This consolidated guide is now ready for PDF conversion.**  
✅ **All 25 concepts covered with production examples, troubleshooting steps, and MLOps/LLMOps patterns.**  
✅ **Appendices provide quick reference for daily operations.**

Let me know if you'd like me to:
1. Export this as a downloadable file via another method
2. Break it into smaller sections for easier conversion
3. Add additional concepts or expand any section further