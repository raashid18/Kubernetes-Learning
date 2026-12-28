# Kubernetes Practical & Troubleshooting — Complete Hands-on Guide

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?style=flat-square)
![macOS M1](https://img.shields.io/badge/macOS-Apple_Silicon_M1-000000?style=flat-square&logo=apple&logoColor=white)

A structured, hands-on curriculum for learning Kubernetes from foundational concepts to production-grade troubleshooting using a local **KIND** cluster and **AWS EKS** concepts.

---

## Objective

Learn Kubernetes from basic to advanced level through practical exercises and real-world troubleshooting.

### Environment

- MacBook Air M1
- Docker Desktop
- Kubernetes CLI (`kubectl`)
- KIND (Kubernetes in Docker)
- YAML manifests
- Helm
- Local Kubernetes cluster
- AWS EKS for production-level concepts

### Learning Approach for Every Topic

1. Understand the concept.
2. Execute practical commands.
3. Deploy an application.
4. Intentionally introduce a failure.
5. Investigate the issue.
6. Fix the issue.
7. Understand the production scenario.
8. Prepare an interview-ready explanation.

> [!IMPORTANT]
> Perform destructive exercises **only** in the local lab, never on production clusters.

---

## Table of Contents

- [Objective](#objective)
- [Phase 0: Environment Setup](#phase-0-environment-setup)
- [Phase 1: Kubernetes Fundamentals](#phase-1-kubernetes-fundamentals)
- [Phase 2: Pods and First Deployment](#phase-2-pods-and-first-deployment)
- [Phase 3: ReplicaSets and Deployments](#phase-3-replicasets-and-deployments)
- [Phase 4: Kubernetes Services and Networking](#phase-4-kubernetes-services-and-networking)
- [Phase 5: ConfigMaps and Secrets](#phase-5-configmaps-and-secrets)
- [Phase 6: Health Checks and Probes](#phase-6-health-checks-and-probes)
- [Phase 7: Resource Management](#phase-7-resource-management)
- [Phase 8: Scheduling, Taints, and Tolerations](#phase-8-scheduling-taints-and-tolerations)
- [Phase 9: Storage (Volumes, PV, and PVC)](#phase-9-storage-volumes-pv-and-pvc)
- [Phase 10: Advanced Kubernetes Workloads](#phase-10-advanced-kubernetes-workloads)
- [Phase 11: Ingress and External Access](#phase-11-ingress-and-external-access)
- [Phase 12: RBAC and Kubernetes Security](#phase-12-rbac-and-kubernetes-security)
- [Phase 13: Helm](#phase-13-helm)
- [Phase 14: Autoscaling](#phase-14-autoscaling)
- [Phase 15: Advanced Kubernetes Networking](#phase-15-advanced-kubernetes-networking)
- [Phase 16: Observability and Monitoring](#phase-16-observability-and-monitoring)
- [Phase 17: Production-Level Kubernetes Troubleshooting](#phase-17-production-level-kubernetes-troubleshooting)
- [Phase 18: Common Production Troubleshooting Scenarios](#phase-18-common-production-troubleshooting-scenarios)
- [Phase 19: Kubernetes Production Simulation Labs](#phase-19-kubernetes-production-simulation-labs)
- [Phase 20: AWS EKS Production-Level Practice](#phase-20-aws-eks-production-level-practice)
- [Daily Kubernetes Command Cheatsheet](#daily-kubernetes-command-cheatsheet)
- [Final Learning Checklist](#final-learning-checklist)
- [Final Goal](#final-goal)

---

## Phase 0: Environment Setup

### Step 1: Verify Prerequisites

Check Docker:

```bash
docker version
docker ps
```

Check `kubectl`:

```bash
kubectl version --client
```

Check KIND:

```bash
kind version
```

Check Helm:

```bash
helm version
```

If Helm is not installed on macOS:

```bash
brew install helm
```

### Step 2: Check Existing Kubernetes Clusters

```bash
kind get clusters
```

Check available contexts:

```bash
kubectl config get-contexts
```

Check the current context:

```bash
kubectl config current-context
```

### Step 3: Create a Dedicated Kubernetes Lab

> [!WARNING]
> Do not delete your existing `dev`, `stage`, `prod`, or `preprod` clusters. Create a separate cluster named `k8s-lab`.

Create a configuration file:

```bash
cat <<'EOF' > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

Create the cluster:

```bash
kind create cluster --name k8s-lab --config kind-config.yaml
```

Set the context:

```bash
kubectl config use-context kind-k8s-lab
```

Verify:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespaces
```

Expected architecture:

```text
Kubernetes Cluster: k8s-lab

Control Plane
     |
     |---- Worker Node 1
     |
     |---- Worker Node 2
```

### Step 4: Create Namespaces

```bash
kubectl create namespace dev
kubectl create namespace stage
kubectl create namespace testing
```

Verify:

```bash
kubectl get namespaces
```

---

## Phase 1: Kubernetes Fundamentals

### Concepts to Learn

- What is Kubernetes?
- What is a Kubernetes cluster?
- Control Plane vs Worker Node
- API Server
- Scheduler
- Controller Manager
- etcd
- Kubelet
- Kube-proxy
- Container Runtime
- Pods
- Namespaces
- Labels and Selectors
- Annotations

### Practical Commands

```bash
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get namespaces
kubectl get pods -A
kubectl get services -A
kubectl get deployments -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl api-resources
```

### Practice

1. Identify the control-plane node.
2. Identify worker nodes.
3. Understand node roles and labels.
4. Inspect Kubernetes namespaces.
5. Inspect system pods in `kube-system`.
6. Understand which components run on the control plane.
7. Inspect cluster events.

### Troubleshooting

- Node `NotReady`
- Node `SchedulingDisabled`
- Kubernetes API unavailable
- System pods failing
- Namespace stuck in `Terminating`

---

## Phase 2: Pods and First Deployment

### Concepts to Learn

- What is a Pod?
- Pod lifecycle
- Pod phases
- Containers inside Pods
- Init containers
- Sidecar containers
- Pod networking
- Restart policies
- Pod YAML structure

### Practical 1: Create Your First Pod

Create a YAML file:

```bash
cat <<'EOF' > nginx-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: dev
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
EOF
```

Deploy:

```bash
kubectl apply -f nginx-pod.yaml
```

Verify:

```bash
kubectl get pods -n dev
kubectl get pods -n dev -o wide
kubectl describe pod nginx-pod -n dev
kubectl get pod nginx-pod -n dev -o yaml
```

### Practical 2: Access Container Logs

```bash
kubectl logs nginx-pod -n dev
```

Follow logs:

```bash
kubectl logs -f nginx-pod -n dev
```

Execute commands inside the container:

```bash
kubectl exec -it nginx-pod -n dev -- /bin/bash
```

Inspect processes:

```bash
kubectl exec nginx-pod -n dev -- ps aux
```

Inspect filesystem:

```bash
kubectl exec nginx-pod -n dev -- ls /
```

### Practical 3: Access the Application

Terminal 1:

```bash
kubectl port-forward pod/nginx-pod 8080:80 -n dev
```

Terminal 2:

```bash
curl http://localhost:8080
```

### Troubleshooting Exercises

1. Create a Pod with an invalid image.
2. Create a Pod with an invalid container command.
3. Create a Pod with an invalid port configuration.
4. Create a Pod that exits immediately.
5. Create a Pod with multiple containers and inspect each container's logs.

Understand these Pod states and errors:

- `Pending`
- `ContainerCreating`
- `ImagePullBackOff`
- `ErrImagePull`
- `CrashLoopBackOff`
- `CreateContainerConfigError`
- `OOMKilled`
- `Completed`

Useful commands:

```bash
kubectl describe pod <pod-name> -n dev
kubectl logs <pod-name> -n dev
kubectl logs <pod-name> -n dev --previous
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
kubectl get pods -n dev -o wide
```

---

## Phase 3: ReplicaSets and Deployments

### Concepts to Learn

- What is a Deployment?
- What is a ReplicaSet?
- Deployment vs ReplicaSet
- Desired state and actual state
- Replica management
- Rolling updates
- Rollbacks
- Deployment strategies
- Revision history

### Practical 1: Create Deployment

```bash
cat <<'EOF' > nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: dev
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
EOF
```

Deploy:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify:

```bash
kubectl get deployments -n dev
kubectl get replicasets -n dev
kubectl get pods -n dev
kubectl describe deployment nginx-deployment -n dev
```

### Practical 2: Scale Deployment

```bash
kubectl scale deployment nginx-deployment --replicas=5 -n dev
```

Verify:

```bash
kubectl get pods -n dev
```

Scale down:

```bash
kubectl scale deployment nginx-deployment --replicas=2 -n dev
```

### Practical 3: Rolling Update

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28 -n dev
```

Monitor:

```bash
kubectl rollout status deployment/nginx-deployment -n dev
```

Check history:

```bash
kubectl rollout history deployment/nginx-deployment -n dev
```

Rollback:

```bash
kubectl rollout undo deployment/nginx-deployment -n dev
```

### Troubleshooting Exercises

1. Deploy an invalid image.
2. Deploy an application with the wrong container port.
3. Break the Deployment selector.
4. Scale the application and observe replica creation.
5. Simulate a failed rollout.
6. Perform a rollback.

### Production Scenarios

- Deployment stuck during rollout.
- New pods fail while old pods are running.
- Deployment has fewer available replicas.
- Application downtime during deployment.
- Rolling update creates excessive unavailable pods.

---

## Phase 4: Kubernetes Services and Networking

### Concepts to Learn

- ClusterIP
- NodePort
- LoadBalancer
- Headless Service
- Service selectors
- Endpoints and EndpointSlices
- Service discovery
- Internal DNS
- Pod-to-Pod communication
- Pod-to-Service communication

### Practical 1: Create ClusterIP Service

```bash
cat <<'EOF' > nginx-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: dev
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
EOF
```

Deploy:

```bash
kubectl apply -f nginx-service.yaml
```

Check:

```bash
kubectl get services -n dev
kubectl describe service nginx-service -n dev
kubectl get endpointslices -n dev
kubectl get endpoints nginx-service -n dev
```

### Practical 2: Test Internal Connectivity

```bash
kubectl run network-test \
  -n dev \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- wget -qO- http://nginx-service
```

### Practical 3: Test DNS Resolution

```bash
kubectl run dns-test \
  -n dev \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup nginx-service
```

Test complete DNS name:

```bash
kubectl run dns-test \
  -n dev \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup nginx-service.dev.svc.cluster.local
```

### Troubleshooting Exercises

1. Create a Service with an incorrect selector.
2. Change `targetPort` to an incorrect value.
3. Delete the Service.
4. Make a Pod unready and observe its endpoints.
5. Test connectivity between different namespaces.
6. Investigate a DNS resolution failure.

### Production Scenarios

- Service is not accessible.
- Service has no endpoints.
- Pod IP is reachable but Service IP is not.
- Application works internally but not externally.
- Intermittent connectivity between microservices.
- CoreDNS failures.

---

## Phase 5: ConfigMaps and Secrets

### Concepts to Learn

- ConfigMap
- Kubernetes Secret
- Environment variables
- Volume-mounted configuration
- Configuration updates
- Secret management best practices

### Practical 1: Create ConfigMap

```bash
kubectl create configmap app-config \
  --namespace=dev \
  --from-literal=APP_ENV=development \
  --from-literal=LOG_LEVEL=info
```

Verify:

```bash
kubectl get configmaps -n dev
kubectl describe configmap app-config -n dev
kubectl get configmap app-config -n dev -o yaml
```

### Practical 2: Create Secret

Use only dummy values in this local lab:

```bash
kubectl create secret generic app-secret \
  --namespace=dev \
  --from-literal=API_TOKEN=local-demo-only
```

Verify:

```bash
kubectl get secrets -n dev
kubectl describe secret app-secret -n dev
```

### Troubleshooting Exercises

1. Reference a ConfigMap that does not exist.
2. Reference a Secret that does not exist.
3. Use an incorrect key name.
4. Change a ConfigMap and inspect application behavior.
5. Investigate why environment variables do not automatically update in an already running container.

### Production Scenarios

- Application cannot load configuration.
- Secret is missing.
- Pods fail during container creation.
- Application uses old configuration after an update.
- Secret rotation without application downtime.

> [!CAUTION]
> Never commit real credentials or plaintext production Secrets to Git. Kubernetes Secret values are **base64-encoded**, not automatically encrypted by that encoding.

---

## Phase 6: Health Checks and Probes

### Concepts to Learn

- Liveness Probe
- Readiness Probe
- Startup Probe
- Initial delay
- Periodic checks
- Failure thresholds
- HTTP, TCP, and command-based probes

### Practical

Create a Pod with health checks:

```bash
cat <<'EOF' > nginx-probes.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-probes
  namespace: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      startupProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
        failureThreshold: 12
      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
EOF
```

Deploy:

```bash
kubectl apply -f nginx-probes.yaml
```

Verify:

```bash
kubectl describe pod nginx-probes -n dev
```

### Troubleshooting Exercises

1. Configure an incorrect health-check endpoint.
2. Configure an incorrect probe port.
3. Reduce probe timeout values.
4. Observe readiness failures.
5. Observe container restarts caused by liveness failures.

### Production Scenarios

- Pod running but not receiving traffic.
- Application repeatedly restarting.
- Pod becomes ready before application initialization.
- Slow application startup.
- Health endpoint returns errors.

---

## Phase 7: Resource Management

### Concepts to Learn

- CPU requests
- Memory requests
- CPU limits
- Memory limits
- `ResourceQuota`
- `LimitRange`
- QoS classes
- `OOMKilled`
- CPU throttling
- Node pressure

### Practical 1: Configure Resources

```bash
cat <<'EOF' > nginx-resources.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-resources
  namespace: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "500m"
          memory: "128Mi"
EOF
```

Deploy:

```bash
kubectl apply -f nginx-resources.yaml
```

### Practical 2: Inspect Resource Usage

```bash
kubectl top nodes
kubectl top pods -n dev
kubectl top pods -A
```

> [!NOTE]
> These commands require a working Metrics Server.

### Practical 3: Simulate OOMKilled

Create a test Pod:

```bash
cat <<'EOF' > oom-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-test
  namespace: dev
spec:
  containers:
    - name: memory-test
      image: python:3.12-alpine
      command:
        - python
        - -c
        - "x=bytearray(100*1024*1024); import time; time.sleep(300)"
      resources:
        requests:
          memory: 16Mi
        limits:
          memory: 32Mi
EOF
```

Deploy:

```bash
kubectl apply -f oom-test.yaml
```

Investigate:

```bash
kubectl get pod oom-test -n dev
kubectl describe pod oom-test -n dev
kubectl get pod oom-test -n dev -o yaml
kubectl logs oom-test -n dev --previous
```

Compare:

- Container memory limit
- Node memory availability
- Container last termination reason
- Pod events

### Troubleshooting Exercises

1. Trigger `OOMKilled`.
2. Create CPU-intensive workloads.
3. Observe CPU throttling.
4. Configure extremely high memory requests.
5. Observe scheduling failures due to insufficient resources.

### Production Scenarios

- Pod `OOMKilled`.
- Node `MemoryPressure`.
- Insufficient CPU.
- Container CPU throttling.
- Memory usage continuously increasing.
- Pods stuck in `Pending`.

---

## Phase 8: Scheduling, Taints, and Tolerations

### Concepts to Learn

- Kubernetes Scheduler
- `nodeSelector`
- Node Affinity
- Pod Affinity
- Pod Anti-Affinity
- Taints
- Tolerations
- Topology Spread Constraints

### Practical 1: Inspect Node Labels

```bash
kubectl get nodes --show-labels
```

Add a label to a worker:

```bash
kubectl label node <worker-node-name> disktype=ssd --overwrite
```

Create a Pod using `nodeSelector`:

```bash
cat <<'EOF' > node-selector.yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-selector-pod
  namespace: dev
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: nginx
      image: nginx:1.27
EOF
```

Deploy:

```bash
kubectl apply -f node-selector.yaml
```

Check placement:

```bash
kubectl get pod node-selector-pod -n dev -o wide
```

### Practical 2: Taints

Apply a test taint:

```bash
kubectl taint nodes <worker-node-name> dedicated=lab:NoSchedule
```

Observe scheduling behavior:

```bash
kubectl get pods -n dev -o wide
kubectl describe pod <pod-name> -n dev
```

Remove the taint:

```bash
kubectl taint nodes <worker-node-name> dedicated=lab:NoSchedule-
```

### Troubleshooting Exercises

1. Schedule a Pod on a particular node.
2. Use an invalid `nodeSelector`.
3. Apply `NoSchedule` taint.
4. Configure tolerations.
5. Investigate Pod affinity problems.

### Production Scenarios

- Pod remains `Pending` because of taints.
- Workload cannot fit on available nodes.
- Pods scheduled on the wrong node.
- Workloads need to be distributed across availability zones.

---

## Phase 9: Storage (Volumes, PV, and PVC)

### Concepts to Learn

- `emptyDir`
- `hostPath`
- PersistentVolume (`PV`)
- PersistentVolumeClaim (`PVC`)
- `StorageClass`
- Dynamic provisioning
- Access modes
- Reclaim policies
- Stateful storage

### Practical 1: Inspect Storage

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclass
```

### Practical 2: Understand `emptyDir`

Create a Pod with a shared temporary volume between containers:

```bash
cat <<'EOF' > emptydir-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-pod
  namespace: dev
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date >> /data/output.txt; sleep 5; done"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
    - name: reader
      image: busybox:1.36
      command: ["sh", "-c", "while true; do cat /data/output.txt; sleep 10; done"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
  volumes:
    - name: shared-data
      emptyDir: {}
EOF
```

Deploy:

```bash
kubectl apply -f emptydir-pod.yaml
```

Inspect:

```bash
kubectl logs emptydir-pod -n dev -c writer
kubectl logs emptydir-pod -n dev -c reader
```

### Practical 3: PersistentVolume and PersistentVolumeClaim

First inspect available `StorageClass` resources.

> [!NOTE]
> For the local KIND cluster, you can create a static `hostPath` PV for learning purposes. `hostPath` storage is for this lab only — not for production.

Assuming your cluster is named `k8s-lab`:

```bash
cat <<'EOF' > local-pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - k8s-lab-control-plane
EOF
```

Create it:

```bash
kubectl apply -f local-pv.yaml
```

Create PVC:

```bash
cat <<'EOF' > local-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
  namespace: dev
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 500Mi
EOF
```

Apply:

```bash
kubectl apply -f local-pvc.yaml
```

Verify:

```bash
kubectl get pv
kubectl get pvc -n dev
```

### Troubleshooting Exercises

1. Create a PVC requesting more storage than the PV provides.
2. Use a mismatched `StorageClass`.
3. Use an unsupported access mode.
4. Investigate a PVC stuck in `Pending`.
5. Delete a PVC and observe the reclaim policy.

### Production Scenarios

- PVC `Pending`.
- VolumeMount failure.
- Application cannot write to mounted volume.
- Disk full.
- Stateful application loses persistent data.

---

## Phase 10: Advanced Kubernetes Workloads

### 1. DaemonSet

Run one Pod on every eligible node.

Practice:

- Deploy a DaemonSet.
- Inspect Pod placement.
- Add a new worker node.
- Observe DaemonSet scheduling.

```bash
kubectl get daemonsets -A
kubectl describe daemonset <name> -n <namespace>
```

### 2. StatefulSet

Practice:

- Stable Pod identities.
- Ordered deployment.
- Persistent volume claims.
- Scaling StatefulSets.
- Stateful application troubleshooting.

```bash
kubectl get statefulsets -A
kubectl describe statefulset <name> -n <namespace>
```

### 3. Jobs

Practice:

- Run one-time workloads.
- Configure completion count.
- Configure parallelism.
- Investigate failed Jobs.

```bash
kubectl get jobs -A
```

### 4. CronJobs

Practice:

- Schedule recurring jobs.
- Configure execution schedules.
- Inspect completed and failed jobs.
- Handle missed schedules.

```bash
kubectl get cronjobs -A
kubectl get jobs -A
```

### 5. Init Containers and Sidecars

Practice:

- Wait for database availability.
- Initialize application data.
- Run log-processing sidecars.
- Investigate failed init containers.

---

## Phase 11: Ingress and External Access

### Concepts to Learn

- Ingress
- Ingress Controller
- `IngressClass`
- Host-based routing
- Path-based routing
- TLS termination
- Reverse proxy
- Load balancing

### Inspect

```bash
kubectl get ingress -A
kubectl get ingressclass
kubectl describe ingress <ingress-name> -n dev
```

### Practical

1. Install an Ingress Controller compatible with your KIND version.
2. Deploy two applications.
3. Create two Services.
4. Configure host-based routing.
5. Configure path-based routing.
6. Test requests using `curl`.
7. Configure TLS using a local test certificate.

> [!NOTE]
> Creating an Ingress resource alone does not make it work. A compatible Ingress Controller must be installed and running.

### Troubleshooting

- Ingress returns `404`.
- Ingress returns `502`.
- Backend service has no endpoints.
- Incorrect `IngressClass`.
- TLS certificate errors.
- Host or path routing failure.

---

## Phase 12: RBAC and Kubernetes Security

### Concepts to Learn

- `ServiceAccount`
- `Role`
- `ClusterRole`
- `RoleBinding`
- `ClusterRoleBinding`
- Authentication
- Authorization
- `securityContext`
- Pod Security Admission
- Least privilege

### Practical 1: Create ServiceAccount

```bash
kubectl create serviceaccount pod-reader -n dev
```

### Practical 2: Create Role

```bash
cat <<'EOF' > pod-reader-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
EOF
```

Apply:

```bash
kubectl apply -f pod-reader-role.yaml
```

### Practical 3: Bind Role to ServiceAccount

```bash
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=dev:pod-reader \
  -n dev
```

Test allowed access:

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:dev:pod-reader \
  -n dev
```

Test restricted action:

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:dev:pod-reader \
  -n dev
```

### Troubleshooting

- `Forbidden` error.
- Insufficient RBAC permission.
- Incorrect `ServiceAccount`.
- Missing `RoleBinding`.
- Workload unable to access Kubernetes API.

### Security Practicals

- Run containers as non-root.
- Configure read-only root filesystem.
- Drop unnecessary Linux capabilities.
- Configure seccomp.
- Use image scanning.
- Avoid privileged containers.
- Apply least-privilege RBAC.

---

## Phase 13: Helm

### Concepts to Learn

- Helm architecture
- Charts
- `values.yaml`
- Templates
- Releases
- Repositories
- Upgrade
- Rollback
- Dependencies

### Practical Commands

Add a repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Update:

```bash
helm repo update
```

Search:

```bash
helm search repo nginx
```

List releases:

```bash
helm list -A
```

Inspect chart:

```bash
helm show values bitnami/nginx
```

Install a chart after checking its requirements and chart version:

```bash
helm install my-release bitnami/nginx -n dev
```

Check release:

```bash
helm status my-release -n dev
```

Upgrade:

```bash
helm upgrade my-release bitnami/nginx -n dev
```

Rollback:

```bash
helm history my-release -n dev
helm rollback my-release 1 -n dev
```

Uninstall:

```bash
helm uninstall my-release -n dev
```

### Practice

1. Install an application using Helm.
2. Override default chart values.
3. Upgrade the application.
4. Roll back a failed release.
5. Create your own Helm chart.
6. Deploy the same chart into `dev` and `stage` using separate values files.

### Troubleshooting

- Helm release stuck.
- Chart installation failure.
- Invalid `values.yaml`.
- Template rendering errors.
- Failed Helm upgrade.
- Resources left behind after release removal.

---

## Phase 14: Autoscaling

### Concepts to Learn

- Horizontal Pod Autoscaler (HPA)
- Vertical Pod Autoscaler (VPA)
- Cluster Autoscaler
- Karpenter
- Metrics Server
- CPU-based autoscaling
- Memory-based autoscaling

### Practical 1: Inspect Metrics

```bash
kubectl top nodes
kubectl top pods -A
```

> [!NOTE]
> These commands require Metrics Server.

### Practical 2: Create HPA

HPA requires Metrics Server and appropriate CPU resource requests:

```bash
kubectl autoscale deployment nginx-deployment \
  --cpu-percent=50 \
  --min=2 \
  --max=10 \
  -n dev
```

Inspect:

```bash
kubectl get hpa -n dev
kubectl describe hpa nginx-deployment -n dev
```

### Troubleshooting

- HPA shows unknown metrics.
- HPA cannot scale.
- Metrics Server unavailable.
- Pods exceed available node capacity.
- CPU utilization does not match expectations.

### Advanced EKS Exercises

1. Configure HPA.
2. Configure VPA in a dedicated test environment.
3. Configure Cluster Autoscaler.
4. Understand Karpenter `NodePool`s and `NodeClass`es.
5. Simulate increased workload demand.
6. Observe new node provisioning.
7. Observe consolidation and termination.

> [!NOTE]
> Karpenter and managed node provisioning are EKS/cloud-oriented exercises. They are not equivalent to simply scaling a local KIND cluster.

---

## Phase 15: Advanced Kubernetes Networking

### Concepts to Learn

- Container Network Interface (CNI)
- Pod IP
- Service IP
- Cluster DNS
- CoreDNS
- `NetworkPolicy`
- `kube-proxy`
- `iptables`
- IPVS
- Network routing
- Ingress networking

### Practical Inspection

```bash
kubectl get pods -n kube-system -o wide
kubectl get daemonsets -n kube-system
kubectl get configmap coredns -n kube-system -o yaml
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get services -n kube-system
```

### Practice

1. Test Pod-to-Pod communication.
2. Test Pod-to-Service communication.
3. Test cross-namespace communication.
4. Investigate DNS failures.
5. Inspect CoreDNS logs.
6. Implement `NetworkPolicy` using a policy-enforcing CNI.
7. Test ingress and egress restrictions.

> [!IMPORTANT]
> `NetworkPolicy` enforcement depends on the installed CNI. Do not assume a `NetworkPolicy` is being enforced merely because the Kubernetes API accepted it.

---

## Phase 16: Observability and Monitoring

### Concepts to Learn

- Kubernetes events
- Container logs
- Node metrics
- Pod metrics
- Prometheus
- Grafana
- Alertmanager
- Fluent Bit
- Elasticsearch / OpenSearch
- Distributed tracing
- OpenTelemetry

### Useful Commands

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl logs <pod-name> -n dev
kubectl logs <pod-name> -n dev --previous
kubectl top nodes
kubectl top pods -A
kubectl describe node <node-name>
```

### Practical

1. Install Prometheus and Grafana.
2. Connect Grafana to Prometheus.
3. Monitor CPU and memory.
4. Monitor Pod restarts.
5. Configure dashboards.
6. Configure alerts for high CPU and memory.
7. Monitor node health.
8. Collect container logs.
9. Investigate application failures using logs and metrics.

### Production Scenarios

- Pod restart count increasing.
- High CPU usage.
- Memory usage continuously increasing.
- Application latency.
- Node disk pressure.
- Missing metrics.
- Monitoring alerts without corresponding application failure.

---

## Phase 17: Production-Level Kubernetes Troubleshooting

This is one of the most important phases. Follow this standard investigation workflow for every incident:

### Step 1: Identify the Affected Resource

```bash
kubectl get pods -A
kubectl get nodes -o wide
kubectl get deployments -A
kubectl get services -A
```

### Step 2: Inspect the Resource

```bash
kubectl describe pod <pod-name> -n <namespace>
```

### Step 3: Check Logs

```bash
kubectl logs <pod-name> -n <namespace>
```

For previous crashed containers:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

### Step 4: Inspect Events

```bash
kubectl get events -n <namespace> \
  --sort-by=.metadata.creationTimestamp
```

### Step 5: Inspect YAML Configuration

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml
```

### Step 6: Verify Dependencies

Check:

- ConfigMaps
- Secrets
- Services
- Endpoints / EndpointSlices
- PVCs
- Node resources
- RBAC
- Network policies

### Step 7: Fix the Root Cause and Verify

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl get pods -n <namespace>
kubectl get events -n <namespace> \
  --sort-by=.metadata.creationTimestamp
```

---

## Phase 18: Common Production Troubleshooting Scenarios

Practice each scenario independently.

### Scenario 1: Pod in `Pending` State

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get nodes
kubectl describe node <node-name>
kubectl get events -A
```

Check:

- Insufficient CPU
- Insufficient memory
- `nodeSelector` mismatch
- Taints and tolerations
- PVC `Pending`
- `ResourceQuota`
- Affinity rules

### Scenario 2: `CrashLoopBackOff`

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

Check:

- Application process exits
- Incorrect command or arguments
- Missing environment variables
- Invalid configuration
- Failed health checks
- Memory limits

### Scenario 3: `ImagePullBackOff`

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Check:

- Image name
- Image tag
- Registry access
- `imagePullSecrets`
- Network connectivity
- Registry credentials

### Scenario 4: `OOMKilled`

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl top pod <pod-name> -n <namespace>
kubectl top nodes
```

Check:

- Container memory limit
- Actual memory consumption
- Memory requests
- Node memory pressure
- Application memory leak

### Scenario 5: Node `NotReady`

Investigate:

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get pods -A -o wide
kubectl get events -A
```

Check:

- Kubelet health
- Container runtime
- Node memory pressure
- Disk pressure
- Network connectivity
- Node conditions
- System DaemonSets

For KIND, also inspect the Docker container running the node:

```bash
docker ps -a
docker logs <kind-node-container>
```

### Scenario 6: Service Not Working

Investigate:

```bash
kubectl get services -n dev
kubectl describe service <service-name> -n dev
kubectl get endpoints <service-name> -n dev
kubectl get endpointslices -n dev
```

Check:

- Service selector
- Pod labels
- `targetPort`
- Pod readiness
- Network connectivity

### Scenario 7: DNS Not Resolving

Investigate:

```bash
kubectl get pods -n kube-system
kubectl get services -n kube-system
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Check:

- CoreDNS health
- DNS configuration
- Service DNS name
- Network connectivity
- Namespace and search-domain assumptions

### Scenario 8: PVC Stuck in `Pending`

Investigate:

```bash
kubectl get pvc -A
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl get storageclass
```

Check:

- Available PV capacity
- `StorageClass`
- Access modes
- Provisioner
- Volume binding mode

### Scenario 9: Readiness Probe Failing

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

Check:

- Wrong endpoint
- Wrong port
- Application startup time
- Network interface binding
- Incorrect probe configuration

### Scenario 10: RBAC `Forbidden` Error

Investigate:

```bash
kubectl auth can-i get pods -n dev
kubectl get role -n dev
kubectl get rolebinding -n dev
kubectl get clusterrolebinding
```

Check:

- `ServiceAccount`
- `Role` permissions
- `RoleBinding`
- Namespace scope
- Requested API resource and verb

### Scenario 11: HPA Not Scaling

Investigate:

```bash
kubectl get hpa -A
kubectl describe hpa <hpa-name> -n <namespace>
kubectl top pods -A
kubectl get pods -n kube-system
```

Check:

- Metrics Server
- Resource requests
- Scaling targets
- HPA events
- Current metrics

### Scenario 12: Ingress Returning `502`

Investigate:

```bash
kubectl get ingress -A
kubectl get services -A
kubectl get endpointslices -A
kubectl get pods -A
kubectl get events -A
```

Check:

- Ingress Controller
- Backend Service
- Service `targetPort`
- Pod readiness
- Application response

---

## Phase 19: Kubernetes Production Simulation Labs

Do not just read these scenarios — create the failures yourself and troubleshoot them.

| Lab | Intentionally Introduce |
| :-: | --- |
| 1 | Invalid container image |
| 2 | Wrong container command |
| 3 | Invalid Service selector |
| 4 | Wrong Service `targetPort` |
| 5 | Missing ConfigMap |
| 6 | Missing Secret |
| 7 | `OOMKilled` |
| 8 | Failing readiness probe |
| 9 | Failing liveness probe |
| 10 | Insufficient CPU requests |
| 11 | Invalid `nodeSelector` |
| 12 | Tainted node |
| 13 | PVC size mismatch |
| 14 | Incorrect RBAC |
| 15 | Invalid Ingress backend |
| 16 | DNS resolution failure |
| 17 | Failed rolling deployment |
| 18 | Node `NotReady` investigation |
| 19 | HPA metrics unavailable |
| 20 | `NetworkPolicy` blocking traffic |

For every lab, document:

1. What happened?
2. What was the error?
3. Which commands did you execute?
4. What was the root cause?
5. How did you fix it?
6. How would you prevent it in production?

---

## Phase 20: AWS EKS Production-Level Practice

After completing the local Kubernetes fundamentals, move to AWS EKS.

### Topics to Learn and Practice

1. EKS architecture
2. Managed node groups
3. Self-managed node groups
4. EKS access entries
5. IAM Roles for Service Accounts (IRSA)
6. EKS Pod Identity
7. VPC CNI
8. CoreDNS
9. EBS CSI Driver
10. EKS cluster upgrades
11. Managed add-on upgrades
12. Rolling node-group upgrades
13. Karpenter
14. Cluster Autoscaler
15. AWS Load Balancer Controller
16. ALB Ingress
17. Route 53 integration
18. CloudWatch monitoring
19. EKS security and RBAC
20. Multi-AZ architecture
21. Disaster recovery
22. Backup and restore

### Production Exercises

- Upgrade an EKS cluster.
- Upgrade worker nodes.
- Troubleshoot a node in `NotReady`.
- Troubleshoot pods stuck in `Pending`.
- Troubleshoot EBS volume attachment failures.
- Troubleshoot ALB health-check failures.
- Troubleshoot IAM permission issues.
- Configure HPA.
- Configure Karpenter.
- Investigate node resource pressure.
- Perform a rolling deployment.
- Perform a rollback.
- Investigate application DNS failures.

> [!WARNING]
> Never run an EKS upgrade or node replacement exercise against a production cluster as a learning experiment.

---

## Daily Kubernetes Command Cheatsheet

### Cluster

```bash
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
```

### Pods

```bash
kubectl get pods -A
kubectl get pods -n dev
kubectl get pods -o wide -n dev
kubectl describe pod <pod-name> -n dev
kubectl logs <pod-name> -n dev
kubectl logs <pod-name> --previous -n dev
kubectl exec -it <pod-name> -n dev -- /bin/sh
kubectl delete pod <pod-name> -n dev
```

### Deployments

```bash
kubectl get deployments -A
kubectl describe deployment <name> -n dev
kubectl scale deployment <name> --replicas=3 -n dev
kubectl rollout status deployment/<name> -n dev
kubectl rollout history deployment/<name> -n dev
kubectl rollout undo deployment/<name> -n dev
```

### Services

```bash
kubectl get svc -A
kubectl describe svc <name> -n dev
kubectl get endpoints -n dev
kubectl get endpointslices -n dev
kubectl port-forward service/<name> 8080:80 -n dev
```

### Resources

```bash
kubectl top nodes
kubectl top pods -A
kubectl describe node <node-name>
kubectl get resourcequota -A
kubectl get limitrange -A
```

### Configuration

```bash
kubectl get configmaps -A
kubectl get secrets -A
kubectl get serviceaccounts -A
kubectl get events -A
```

### Storage

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclass
```

### Troubleshooting

```bash
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl get nodes -o wide
```

---

## Final Learning Checklist

- [ ] Kubernetes architecture
- [ ] Cluster and node management
- [ ] Namespaces
- [ ] Pods
- [ ] Deployments
- [ ] ReplicaSets
- [ ] Rolling updates and rollback
- [ ] Services
- [ ] DNS
- [ ] ConfigMaps
- [ ] Secrets
- [ ] Health probes
- [ ] CPU and memory management
- [ ] `OOMKilled` troubleshooting
- [ ] Scheduling
- [ ] Taints and tolerations
- [ ] Persistent volumes
- [ ] Persistent volume claims
- [ ] StatefulSets
- [ ] DaemonSets
- [ ] Jobs and CronJobs
- [ ] Ingress
- [ ] RBAC
- [ ] `securityContext`
- [ ] Helm
- [ ] HPA
- [ ] VPA
- [ ] Karpenter
- [ ] CNI
- [ ] `NetworkPolicy`
- [ ] Prometheus and Grafana
- [ ] Production troubleshooting
- [ ] AWS EKS
- [ ] Cluster upgrades
- [ ] Disaster recovery

---

## Final Goal

By completing these practicals, you should be able to independently:

- Deploy and manage Kubernetes applications.
- Troubleshoot Pod and container failures.
- Investigate networking and DNS problems.
- Resolve CPU and memory-related issues.
- Troubleshoot scheduling and storage failures.
- Manage deployments, rollbacks, and autoscaling.
- Understand and operate EKS environments.
- Investigate production incidents systematically.
