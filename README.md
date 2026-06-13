# Introduction to Kubernetes Course

---

## Table of Contents

1. [Introduction to Kubernetes](#1-introduction-to-kubernetes)
   - 1.1 [Modern Software Architecture, Containerization, and Kubernetes](#11-modern-software-architecture-containerization-and-kubernetes)
   - 1.2 [Docker and Kubernetes](#12-docker-and-kubernetes)
   - 1.3 [Kubernetes Architecture](#13-kubernetes-architecture)
2. [Deploying Software on K8s](#2-deploying-software-on-k8s)
   - 2.1 [Deploying a First (Stateless) Application](#21-deploying-a-first-stateless-application)
   - 2.2 [Scaling and Monitoring an Application](#22-scaling-and-monitoring-an-application)
   - 2.3 [Deploying, Scaling, and Monitoring a Stateful Application](#23-deploying-scaling-and-monitoring-a-stateful-application)
   - 2.4 [Deploying, Scaling, and Monitoring Kubernetes Storage](#24-deploying-scaling-and-monitoring-kubernetes-storage)
3. [Data Engineering and MLOps](#3-data-engineering-and-mlops)
   - 3.1 [Networking, Load Balancing and Security](#31-networking-load-balancing-and-security)
   - 3.2 [Data Pipelines on K8s](#32-data-pipelines-on-k8s)
   - 3.3 [MLOps on K8s](#33-mlops-on-k8s)
4. [Kubernetes as Part of DevOps for Software Engineers](#4-kubernetes-as-part-of-devops-for-software-engineers)
   - 4.1 [Where Kubernetes Fits in the DevOps Lifecycle](#41-where-kubernetes-fits-in-the-devops-lifecycle)
   - 4.2 [CI/CD Pipelines and Kubernetes](#42-cicd-pipelines-and-kubernetes)
   - 4.3 [Infrastructure as Code with Kubernetes](#43-infrastructure-as-code-with-kubernetes)
   - 4.4 [Observability: Logging, Metrics, and Tracing](#44-observability-logging-metrics-and-tracing)
   - 4.5 [GitOps: Kubernetes-Native Delivery](#45-gitops-kubernetes-native-delivery)
   - 4.6 [Kubernetes Security for Engineers](#46-kubernetes-security-for-engineers)
   - 4.7 [Developer Workflow on Kubernetes](#47-developer-workflow-on-kubernetes)

---

## 1. Introduction to Kubernetes

### 1.1 Modern Software Architecture, Containerization, and Kubernetes

#### From Monoliths to Microservices

Historically, software was built as a **monolithic application** — one large codebase where all features (user interface, business logic, database access) were tightly coupled together and deployed as a single unit.

```
MONOLITH
┌─────────────────────────────────┐
│         Single Application      │
│  ┌──────┐ ┌──────┐ ┌────────┐  │
│  │  UI  │ │Logic │ │  Data  │  │
│  └──────┘ └──────┘ └────────┘  │
│       All in one process        │
└─────────────────────────────────┘
  → Hard to update one part without touching others
  → Long release cycles
  → Scaling requires duplicating the ENTIRE app
```

Modern software uses **microservices** — small, independently deployable services that each handle a focused responsibility:

```
MICROSERVICES
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  Auth    │  │ Products │  │  Orders  │  │  Notify  │
│ Service  │  │ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     └──────────────┴─────────────┴──────────────┘
                       API Gateway / Message Bus
  → Each service is independently deployable
  → Teams can work in parallel
  → Scale only what needs scaling
```

#### Containers as the Delivery Unit

Each microservice is packaged into a **container** — a lightweight, self-contained unit that bundles the application code together with all its runtime dependencies (libraries, configs, OS tools). Containers ensure the service runs identically whether on a developer's laptop, a test server, or production cloud.

```
CONTAINER
┌──────────────────────────┐
│    Your Application      │
│  ┌────────────────────┐  │
│  │  App Code          │  │
│  │  Runtime (Node.js) │  │
│  │  Libraries         │  │
│  │  Config files      │  │
│  └────────────────────┘  │
│    Runs on any host OS   │
└──────────────────────────┘
```

A modern application may consist of **hundreds or thousands** of containers running simultaneously. Manually managing them — deciding where each runs, restarting failures, distributing load — is impractical. This is where **Kubernetes** comes in.

#### What is Kubernetes?

- **Kubernetes (K8s)** is an open-source container orchestration platform originally developed by Google, now maintained by the CNCF (Cloud Native Computing Foundation).
- It automates the deployment, scaling, and management of containerized applications across a cluster of machines.
- It is **cloud-native**: designed specifically to operate in cloud environments where infrastructure (compute, network, storage) is elastic and programmable.
- Every major cloud provider offers Kubernetes as a **managed service**: Amazon EKS, Google GKE, Azure AKS.
- `kubectl` is the primary CLI tool for interacting with Kubernetes. Syntax: `kubectl <command> <object> [options]`. Use `kubectl --help` to explore.

---

### 1.2 Docker and Kubernetes

#### Responsibilities: Docker vs. Kubernetes

These two technologies are **complementary, not competing**:

| Responsibility                  | Docker                        | Kubernetes                        |
|---------------------------------|-------------------------------|-----------------------------------|
| Build container images          | ✅ Yes (`docker build`)        | ❌ No                             |
| Run a single container locally  | ✅ Yes (`docker run`)          | ❌ Not its purpose                |
| Orchestrate containers at scale | ❌ Limited (Docker Compose)    | ✅ Core purpose                   |
| Schedule containers on nodes    | ❌ No                          | ✅ Yes                            |
| Self-heal failed containers     | ❌ No                          | ✅ Yes                            |
| Manage networking between pods  | ❌ No                          | ✅ Yes                            |

**Container Orchestration** is the automated management of containers across many machines — handling scheduling (where to deploy), networking (how they communicate), storage (how to persist data), and recovery (restarting failures).

Kubernetes acts as the **orchestrator** and delegates the actual container running to a **Container Runtime** (Docker, containerd, CRI-O). Kubernetes never builds Docker images — you do that with Docker tooling and push them to a container registry (e.g., Docker Hub, ECR, GCR). Kubernetes then pulls and runs those images.

#### Kubernetes Manifests

Kubernetes objects are described in **Manifests** — YAML (or JSON) files that declare the desired state of your system. They are **declarative**: you describe *what* you want, not *how* to achieve it. Kubernetes figures out the steps.

```yaml
# Example: a simple Deployment manifest
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 5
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
          image: nginx:1.25.4
          ports:
            - containerPort: 80
```

`kubectl` reads this manifest, sends it to the Kubernetes API server, and Kubernetes reconciles the current cluster state toward the desired state. Apply with: `kubectl apply -f <manifest.yml>`

---

### 1.3 Kubernetes Architecture

Kubernetes is composed of several layers, from largest to smallest:

```
KUBERNETES CLUSTER
┌─────────────────────────────────────────────────────────┐
│                        CLUSTER                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │               CONTROL PLANE (Master)             │   │
│  │  ┌──────────┐ ┌───────────┐ ┌────────────────┐  │   │
│  │  │  API     │ │ Scheduler │ │ Controller     │  │   │
│  │  │  Server  │ │           │ │ Manager        │  │   │
│  │  └──────────┘ └───────────┘ └────────────────┘  │   │
│  │  ┌──────────┐                                    │   │
│  │  │   etcd   │  (Cluster state database)          │   │
│  │  └──────────┘                                    │   │
│  └─────────────────────────────────────────────────┘   │
│                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐ │
│  │    NODE 1     │  │    NODE 2     │  │   NODE 3    │ │
│  │  ┌─────────┐  │  │  ┌─────────┐  │  │  ┌───────┐ │ │
│  │  │  Pod A  │  │  │  │  Pod C  │  │  │  │ Pod E │ │ │
│  │  │ [C1,C2] │  │  │  │  [C3]   │  │  │  │ [C4]  │ │ │
│  │  └─────────┘  │  │  └─────────┘  │  │  └───────┘ │ │
│  │  ┌─────────┐  │  │  ┌─────────┐  │  │            │ │
│  │  │  Pod B  │  │  │  │  Pod D  │  │  │            │ │
│  │  └─────────┘  │  │  └─────────┘  │  │            │ │
│  │  [kubelet]    │  │  [kubelet]    │  │  [kubelet] │ │
│  │  [Docker]     │  │  [Docker]     │  │  [Docker]  │ │
│  └───────────────┘  └───────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

#### Control Plane

The **Control Plane** is the brain of the cluster. It makes global decisions like scheduling and responds to cluster events. Key components:

- **API Server**: the single entry point for all cluster operations. `kubectl` communicates with it.
- **Scheduler**: watches for new pods and assigns them to nodes based on available resources.
- **Controller Manager**: runs control loops that reconcile desired state with actual state (e.g., ensures the right number of pod replicas exist).
- **etcd**: a distributed key-value store that holds the entire cluster state. It is the single source of truth.

#### Nodes (Worker Machines)

Nodes are the machines (VMs or physical servers) that run your workloads. Each node runs:

- **kubelet**: an agent that receives instructions from the Control Plane and manages the containers on that node.
- **Container Runtime** (e.g., Docker/containerd): the engine that actually runs containers.
- **kube-proxy**: manages network rules to enable communication to and from pods.

Clusters scale from **1–3 nodes** (development) to **thousands of nodes** (large production systems).

#### Pods

A **Pod** is the smallest deployable unit in Kubernetes. Key characteristics:

- Contains **one or more containers** that share the same network namespace and storage volumes.
- Containers in the same pod communicate via `localhost`.
- Pods are **ephemeral** — they can be killed, restarted, or moved to a different node at any time.
- Each pod is assigned a unique IP address, but this IP changes every time the pod is recreated.

```
POD
┌──────────────────────────────────┐
│           Pod (shared network)   │
│  ┌───────────────┐               │
│  │  Container A  │  (main app)   │
│  │  port: 8080   │               │
│  └───────────────┘               │
│  ┌───────────────┐               │
│  │  Container B  │  (sidecar:    │
│  │               │   log agent)  │
│  └───────────────┘               │
│  Shared: Volume, IP, localhost   │
└──────────────────────────────────┘
```

#### Services

Because pod IPs change on restart, **Services** provide a stable network endpoint. A Service:

- Gets a permanent IP and DNS name within the cluster.
- Routes traffic to matching pods using label selectors.
- Automatically updates its routing when pods are replaced.

```
CLIENT REQUEST
      │
      ▼
┌─────────────┐        ┌─────────┐
│   Service   │───────▶│  Pod 1  │
│  (stable IP)│───────▶│  Pod 2  │
└─────────────┘───────▶│  Pod 3  │
                        └─────────┘
  Service IP never changes; pod IPs change freely
```

---

## 2. Deploying Software on K8s

### 2.1 Deploying a First (Stateless) Application

#### Core `kubectl` Commands

| Command                               | Purpose                                              |
|---------------------------------------|------------------------------------------------------|
| `kubectl apply -f <manifest.yml>`     | Create or update objects declared in the manifest    |
| `kubectl create -f <manifest.yml>`    | Create new objects (fails if they already exist)     |
| `kubectl get <object>`                | List objects (e.g., `kubectl get pods`)              |
| `kubectl describe <object> <name>`    | Detailed info about a specific object                |
| `kubectl delete -f <manifest.yml>`    | Delete objects declared in the manifest              |
| `kubectl logs <pod-name>`             | View container logs in a pod                         |
| `kubectl exec -it <pod-name> -- bash` | Open a shell inside a running container              |

#### Kubernetes Manifests Structure

Every manifest has two mandatory top-level sections:

```yaml
apiVersion: apps/v1       # Which Kubernetes API group and version to use
kind: Deployment           # The type of object to create
metadata:                  # Identifying information
  name: my-app
  labels:
    app: my-app
spec:                      # The desired state — what you want Kubernetes to achieve
  replicas: 3
  ...
```

#### Stateless Applications and Deployments

A **stateless application** holds no persistent data between requests. Each instance is identical and interchangeable. Examples: web servers, REST APIs, frontend apps.

```
STATELESS DEPLOYMENT (3 replicas)

User Request ──▶ Load Balancer
                      │
           ┌──────────┼──────────┐
           ▼          ▼          ▼
       ┌───────┐  ┌───────┐  ┌───────┐
       │ Pod-A │  │ Pod-B │  │ Pod-C │
       │ nginx │  │ nginx │  │ nginx │
       └───────┘  └───────┘  └───────┘
  All pods are identical — any can handle any request
  If Pod-A dies, Kubernetes recreates it automatically
```

**Full Deployment manifest:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 5                     # Run 5 identical pods
  selector:
    matchLabels:
      app: nginx                  # Manage pods with this label
  template:                       # Blueprint for each pod
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25.4     # Docker image from a registry
          ports:
            - containerPort: 80   # Port the container listens on
```

**Deploy it:** `kubectl apply -f nginx-deployment.yml`  
**Delete it:** `kubectl delete -f nginx-deployment.yml`  
**List pods:** `kubectl get pods`

Pods receive random, unpredictable names (e.g., `nginx-deployment-7d4f8b-xkq2p`) because all replicas are equivalent — no pod has a special identity.

---

### 2.2 Scaling and Monitoring an Application

#### Scaling

Scaling adjusts the number of running pod replicas to match demand:

- **Scale up**: add replicas to handle increased load.
- **Scale down**: remove replicas to save resources during low demand.

```
LOW TRAFFIC          →         HIGH TRAFFIC
┌───┐                         ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐
│Pod│                         │Pod│ │Pod│ │Pod│ │Pod│ │Pod│
└───┘                         └───┘ └───┘ └───┘ └───┘ └───┘
  1 replica                          5 replicas (scaled up)
```

Two ways to scale:

1. **Edit the manifest** — change `replicas: 5` to `replicas: 10`, then `kubectl apply -f manifest.yml`
2. **Imperative command** — `kubectl scale deployment nginx-deployment --replicas=10`

> Important: the application itself must be designed for horizontal scalability — stateless, no hardcoded assumptions about being a single instance.

#### Monitoring

Monitoring provides real-time visibility into application health, resource usage, and errors.

| Tool             | Purpose                                                     |
|------------------|-------------------------------------------------------------|
| `kubectl`        | Basic object status and logs                                |
| Prometheus       | Metrics collection and alerting (industry standard)         |
| Grafana          | Visualization dashboards on top of Prometheus metrics       |
| Loki             | Log aggregation designed for Kubernetes                     |

Key `kubectl` monitoring commands:

```bash
kubectl get pods                          # Status of all pods
kubectl get pods -o wide                  # Pods + which node they're on
kubectl describe pod <pod-name>           # Full events and config detail
kubectl logs <pod-name>                   # Container stdout/stderr
kubectl top pods                          # CPU/memory usage (requires metrics-server)
kubectl get services                      # All services and their endpoints
```

---

### 2.3 Deploying, Scaling, and Monitoring a Stateful Application

#### What is a Stateful Application?

A **stateful application** maintains data that must persist across restarts. When a pod is replaced, the new pod must be able to recover the saved state and continue from where the previous one left off.

Examples: databases (PostgreSQL, MySQL, MongoDB, Redis), message brokers (Kafka, RabbitMQ), distributed coordination services (ZooKeeper).

```
STATEFUL: DATABASE CLUSTER (3 replicas)

               Write ──▶ ┌──────────────┐
                         │   pod-db-0   │  (primary)
               Read  ──▶ │  PostgreSQL  │
                         └──────┬───────┘
                                │ replication
                    ┌───────────┴────────────┐
                    ▼                        ▼
             ┌──────────────┐        ┌──────────────┐
             │   pod-db-1   │        │   pod-db-2   │
             │  (replica)   │        │  (replica)   │
             └──────────────┘        └──────────────┘
  Each pod has a STABLE, PREDICTABLE identity — crucial for replication
```

#### StatefulSets vs. Deployments

| Feature                     | Deployment (Stateless)         | StatefulSet (Stateful)              |
|-----------------------------|--------------------------------|-------------------------------------|
| Pod naming                  | Random (`app-7d4f8-xkq2`)      | Ordered (`pod-0`, `pod-1`, `pod-2`) |
| Pod identity                | Interchangeable                | Unique and stable                   |
| Creation order              | All at once (parallel)         | One by one (ordered)                |
| Deletion order              | Any order                      | Reverse order (last in, first out)  |
| Persistent storage per pod  | Shared or none                 | Dedicated per-pod volume            |
| DNS entry per pod           | No                             | Yes (`pod-0.service.namespace.svc`) |

#### StatefulSet Manifest

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-db
  labels:
    app: postgres
spec:
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
```

Deploy: `kubectl apply -f postgres-statefulset.yml`

Scaling a StatefulSet:

- **Scale up**: new pods created in order — `pod-3`, `pod-4`, ...
- **Scale down**: pods deleted in reverse order — highest index first.

This ordering matters because stateful systems (like database primaries and replicas) often depend on a specific pod (e.g., `pod-0`) fulfilling a leader/primary role.

---

### 2.4 Deploying, Scaling, and Monitoring Kubernetes Storage

#### The Storage Problem

Containers are ephemeral — their local filesystem is destroyed when the container stops. Stateful apps need storage that **outlives** the container.

```
WITHOUT PERSISTENT STORAGE
┌─────────┐         ┌────────────┐
│  Pod    │ stores  │ /data/db   │  ← Deleted when pod dies
│ (db)    │ ──────▶ │ (container │
└─────────┘         │  filesystem│
   Pod dies         └────────────┘
   ↓
   New pod starts with EMPTY filesystem — data lost!

WITH PERSISTENT VOLUME
┌─────────┐         ┌────────────┐         ┌────────────────┐
│  Pod    │ mounts  │ /data/db   │ backed  │ PersistentVol  │
│ (db)    │ ──────▶ │ (mount pt) │ ──────▶ │ (lives outside │
└─────────┘         └────────────┘    by   │  the pod)      │
   Pod dies                                └────────────────┘
   ↓
   New pod mounts the same PV — data intact!
```

#### The Three Storage Objects

```
┌──────────────────────────────────────────────────────────────┐
│                   STORAGE FLOW IN KUBERNETES                  │
│                                                              │
│  StorageClass  ──defines rules for──▶  PersistentVolume     │
│  (SC)                                  (PV)                  │
│  "Use SSD,                             "50Gi block storage   │
│   replicate 3x,                         on node aws-az-1a"   │
│   backup daily"                                 ▲            │
│                                                 │ bound to   │
│                                    PersistentVolumeClaim     │
│                                    (PVC)                     │
│                                    "I need 5Gi              │
│                                     ReadWriteOnce"           │
│                                                 ▲            │
│                                                 │ used by    │
│                                               Pod            │
└──────────────────────────────────────────────────────────────┘
```

- **StorageClass (SC)**: created by your cluster admin, defines the *type* of storage (SSD vs HDD, backup policy, availability zone). This is the template.
- **PersistentVolume (PV)**: the actual storage resource — a piece of disk provisioned either manually by an admin or automatically via a StorageClass.
- **PersistentVolumeClaim (PVC)**: a request made by a pod for storage. Acts as a ticket: "I need 5Gi of SSD storage." Kubernetes matches it to a suitable PV.

#### Dynamic Provisioning

With a StorageClass defined, storage is provisioned automatically when a PVC is created — no admin intervention needed:

1. Pod creates a PVC requesting 5Gi of "standard" class storage.
2. Kubernetes sees the PVC and checks the `standard` StorageClass.
3. StorageClass triggers the cloud provider to provision a new disk.
4. A PV is automatically created and bound to the PVC.
5. Pod mounts the PV at its specified mount path.

#### Manifest: Pod + PVC

```yaml
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  storageClassName: "standard"    # Which StorageClass to use
  accessModes:
    - ReadWriteOnce                # Only one node can mount read/write
  resources:
    requests:
      storage: 5Gi
---
# Pod that uses the PVC
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
    - name: my-app
      image: my-app:latest
      volumeMounts:
        - name: app-data
          mountPath: /data         # Where the volume appears inside the container
  volumes:
    - name: app-data
      persistentVolumeClaim:
        claimName: app-pvc         # References the PVC above
```

#### Access Modes

| Mode              | Meaning                                         | Use case                  |
|-------------------|-------------------------------------------------|---------------------------|
| `ReadWriteOnce`   | One node can mount read/write                   | Databases                 |
| `ReadOnlyMany`    | Many nodes can mount read-only                  | Shared config files       |
| `ReadWriteMany`   | Many nodes can mount read/write simultaneously  | Shared file systems (NFS) |

#### Storage `kubectl` Commands

```bash
kubectl get sc          # List StorageClasses
kubectl get pvc         # List PersistentVolumeClaims
kubectl get pv          # List PersistentVolumes
kubectl describe pvc <name>  # See binding status and events
```

---

## 3. Data Engineering and MLOps

### 3.1 Networking, Load Balancing and Security

#### Labels and Selectors

**Labels** are arbitrary key-value pairs attached to Kubernetes objects. They are the primary mechanism for grouping and selecting objects.

```yaml
# Attaching labels to a pod
metadata:
  labels:
    environment: production
    app: payment-service
    has_GPU: "true"
    version: "v2.1"
```

**Selectors** query objects by their labels — used in Services, Deployments, and scheduling:

```yaml
# Service selecting pods by label
selector:
  environment: production
  app: payment-service

# Scheduling a pod only to GPU nodes
nodeSelector:
  has_GPU: "true"
```

#### Pod Networking

Every pod gets its own **cluster-wide IP address**. Containers within the same pod share this IP and communicate over `localhost`. Pods across different nodes communicate directly using the cluster network.

```
NODE 1                              NODE 2
┌─────────────────────┐             ┌─────────────────────┐
│  Pod A: 10.0.0.5    │  cluster   │  Pod C: 10.0.1.3    │
│  Pod B: 10.0.0.8    │  network   │  Pod D: 10.0.1.7    │
└─────────────────────┘ ──────────▶ └─────────────────────┘
  Pod A can reach Pod D directly at 10.0.1.7
  BUT: these IPs change when pods restart — use Services instead
```

#### Service Types

| Service Type    | Accessible From         | Description                                              |
|-----------------|-------------------------|----------------------------------------------------------|
| `ClusterIP`     | Inside the cluster only | Default type; stable internal IP for pod-to-pod traffic  |
| `NodePort`      | Outside via node IP     | Exposes a fixed port on every node                       |
| `LoadBalancer`  | Internet (external)     | Provisions a cloud load balancer with a public IP        |
| `ExternalName`  | Inside the cluster      | DNS alias to an external service                         |

#### Load Balancer Service

A `LoadBalancer` service automatically provisions a cloud provider load balancer (e.g., an AWS ALB or GCP TCP Load Balancer) that distributes external traffic across pods:

```
INTERNET
    │
    ▼
┌───────────────────┐
│   Cloud Load      │  ← Public IP, provisioned by cloud provider
│   Balancer        │
└────────┬──────────┘
         │ distributes traffic
    ┌────┴──────┬──────────┐
    ▼           ▼          ▼
┌───────┐   ┌───────┐  ┌───────┐
│ Pod 1 │   │ Pod 2 │  │ Pod 3 │
│(app)  │   │ (app) │  │ (app) │
└───────┘   └───────┘  └───────┘
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80           # Port the load balancer listens on
      targetPort: 8080   # Port the pods listen on
```

#### Ingress

**Ingress** is a higher-level routing object for HTTP/HTTPS traffic. Instead of one LoadBalancer per service (expensive), a single Ingress controller handles routing for multiple services based on path or hostname:

```
INTERNET
    │
    ▼
┌──────────────────────────────────┐
│         Ingress Controller        │
│  (e.g., nginx-ingress, Traefik)   │
└──────────────┬───────────────────┘
               │ routes by rule
    ┌──────────┼────────────────────┐
    │          │                    │
    ▼          ▼                    ▼
/api/*      /shop/*             /auth/*
┌───────┐  ┌───────┐          ┌───────┐
│  API  │  │ Shop  │          │  Auth │
│ Svc   │  │ Svc   │          │  Svc  │
└───────┘  └───────┘          └───────┘
  All services share one external IP/domain
```

#### Security in Kubernetes

Security is multi-layered in Kubernetes:

| Security Facet         | Mechanism                                         |
|------------------------|---------------------------------------------------|
| Secrets management     | `Secret` objects (base64-encoded, not encrypted by default — use Sealed Secrets or Vault for production) |
| Encrypted communication| TLS between services via service mesh (Istio, Linkerd) |
| User authentication    | Certificates, OIDC tokens, or webhook auth        |
| Authorization          | RBAC (Role-Based Access Control) — who can do what to which resources |
| Network policies       | Restrict which pods can talk to which pods         |
| Pod security           | SecurityContext, PodSecurityAdmission (limit root, read-only filesystems) |

---

### 3.2 Data Pipelines on K8s

#### Data Pipeline Concepts

A **data pipeline** is a sequence of steps that move, transform, and analyze data from a source to a destination.

```
DATA PIPELINE FLOW

┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   EXTRACT    │────▶│  TRANSFORM   │────▶│     LOAD     │
│              │     │              │     │              │
│ Source DBs   │     │ Clean, join, │     │ Data         │
│ APIs         │     │ aggregate,   │     │ Warehouse    │
│ Files/Streams│     │ enrich data  │     │ Data Lake    │
└──────────────┘     └──────────────┘     └──────────────┘
       ETL (Extract → Transform → Load): Transforms before loading — suits structured DWs
       ELT (Extract → Load → Transform): Loads raw first — suits data lakes with ad-hoc queries
```

#### Mapping Pipelines to Kubernetes

| Pipeline Component       | Kubernetes Object            |
|--------------------------|------------------------------|
| ETL/ELT processing steps | Pods (Deployment or StatefulSet) |
| Intermediate data storage| PersistentVolumes            |
| Batch jobs               | Kubernetes Jobs              |
| Scheduled recurring jobs | Kubernetes CronJobs          |
| Horizontal scaling       | HorizontalPodAutoscaler      |

#### Open Source Tools for Kubernetes Data Pipelines

| Stage         | Tools                                              |
|---------------|----------------------------------------------------|
| Extract       | Apache NiFi, Apache Kafka, Kafka Connect, Debezium |
| Transform     | Apache Spark, Apache Flink, dbt, PostgreSQL        |
| Load          | Apache Spark, Kafka with KSQL, PostgreSQL          |
| Object Storage| MinIO, Ceph (on top of PVs)                        |
| Orchestration | Apache Airflow, Prefect, Dagster                   |

---

### 3.3 MLOps on K8s

#### What is MLOps?

**MLOps (Machine Learning Operations)** applies DevOps principles to the machine learning lifecycle: developing, deploying, monitoring, and retraining models in production.

```
MLOPS LIFECYCLE

┌─────────────┐    ┌────────────┐    ┌─────────────┐    ┌─────────────┐
│  Data Prep  │───▶│  Training  │───▶│  Evaluation │───▶│  Deployment │
│  & Feature  │    │  (Experiment│    │  & Validation│   │  (Serving)  │
│  Engineering│    │   Tracking) │    │             │    │             │
└─────────────┘    └────────────┘    └─────────────┘    └──────┬──────┘
                                                                │
                         ┌──────────────────────────────────────┘
                         ▼
               ┌─────────────────────┐
               │  Production Monitor │
               │  (Accuracy, Drift,  │
               │   Latency, Volume)  │
               └──────────┬──────────┘
                          │ triggers retraining if drift detected
                          └──────────────────────────▶ back to Training
```

#### How MLOps Maps to Kubernetes

| MLOps Component             | Kubernetes Realization                              |
|-----------------------------|-----------------------------------------------------|
| Isolated experiments        | Namespaces + dedicated Pods                         |
| Distributed training        | Jobs with multiple GPU-equipped pods                |
| Model storage               | PersistentVolumes / object storage (MinIO, S3)      |
| Model serving               | Deployment + Service (or KServe for advanced serving)|
| Pipeline orchestration      | CronJobs, Argo Workflows, Kubeflow Pipelines        |
| Drift monitoring            | Prometheus custom metrics + Grafana alerts           |

#### Key MLOps Frameworks on Kubernetes

| Framework   | Purpose                                                                      |
|-------------|------------------------------------------------------------------------------|
| **MLflow**  | Experiment tracking, model registry, simple model serving                    |
| **Kubeflow**| End-to-end ML platform built on Kubernetes (pipelines, notebooks, serving)   |
| **KServe**  | Standardized model serving with autoscaling, canary deployments              |
| **Argo**    | Workflow engine for complex DAG-based ML pipelines                            |

---

## 4. Kubernetes as Part of DevOps for Software Engineers

DevOps is the practice of combining software **development** (Dev) and **operations** (Ops) into a single continuous workflow — enabling teams to build, test, deploy, and monitor software faster and more reliably. Kubernetes has become a foundational tool in the modern DevOps toolkit.

---

### 4.1 Where Kubernetes Fits in the DevOps Lifecycle

The DevOps lifecycle is often represented as an infinity loop — continuous development feeding into continuous operations:

```
DevOps Infinity Loop with Kubernetes

    ┌──────────────────────────────────────────────────────────────┐
    │                                                              │
    │   PLAN ──▶ CODE ──▶ BUILD ──▶ TEST ──▶ RELEASE ──▶ DEPLOY  │
    │     ▲                                                   │   │
    │     │                                                   ▼   │
    │   MONITOR ◀── OPERATE ◀── CONFIGURE ◀── PROVISION ◀────┘   │
    │                                                              │
    │  WHERE KUBERNETES PLAYS A ROLE:                              │
    │  BUILD   → Docker image built, pushed to registry            │
    │  TEST    → K8s spins up ephemeral test environments          │
    │  RELEASE → Manifests versioned in Git                        │
    │  DEPLOY  → kubectl apply / GitOps controller deploys         │
    │  OPERATE → K8s self-heals, scales, routes traffic            │
    │  MONITOR → Prometheus/Grafana on K8s                         │
    └──────────────────────────────────────────────────────────────┘
```

---

### 4.2 CI/CD Pipelines and Kubernetes

**Continuous Integration (CI)** automatically builds and tests every code change. **Continuous Delivery/Deployment (CD)** automatically delivers those changes to production (or a staging environment).

Kubernetes enables CD by providing a stable, declarative target to deploy to:

```
CI/CD PIPELINE FLOW

Developer pushes code
        │
        ▼
┌───────────────────┐
│   CI Server       │  (GitHub Actions, GitLab CI, Jenkins, Tekton)
│  1. Run tests     │
│  2. Build Docker  │
│     image         │
│  3. Push to       │
│     Registry      │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Container        │  (Docker Hub, ECR, GCR, Harbor)
│  Registry         │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  CD Tool /        │  (ArgoCD, Flux, Spinnaker, kubectl in pipeline)
│  GitOps           │
│  Controller       │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Kubernetes       │
│  Cluster          │  ← New pods rolled out, old ones terminated
└───────────────────┘
```

#### Deployment Strategies in Kubernetes

| Strategy          | Description                                                   | Risk Level |
|-------------------|---------------------------------------------------------------|------------|
| **Rolling Update**| Gradually replaces old pods with new ones; zero downtime     | Low        |
| **Blue/Green**    | Two identical environments; switch traffic instantly          | Very Low   |
| **Canary**        | Send small % of traffic to new version; monitor before full rollout | Very Low |
| **Recreate**      | Kill all old pods, then create new ones; brief downtime       | High       |

```
CANARY DEPLOYMENT EXAMPLE

         All Traffic
             │
     ┌───────▼───────────────┐
     │   Service (Selector)   │
     └───┬───────────────┬───┘
         │ 90%           │ 10%
         ▼               ▼
   ┌──────────┐    ┌──────────┐
   │ Pod v1.0 │    │ Pod v2.0 │  ← Monitor for errors
   │ (stable) │    │ (canary) │
   └──────────┘    └──────────┘
   
   If v2.0 looks good → gradually shift more traffic to it
   If v2.0 has issues → roll back instantly by removing canary pods
```

---

### 4.3 Infrastructure as Code with Kubernetes

**Infrastructure as Code (IaC)** means defining your infrastructure in version-controlled files rather than clicking through UIs or running manual commands. Kubernetes manifests are a form of IaC.

```
WITHOUT IaC                     WITH IaC (Kubernetes + Helm + Terraform)
───────────────                 ─────────────────────────────────────────
Manual kubectl commands          Manifests committed to Git
Undocumented changes             Peer-reviewed via Pull Requests
Hard to reproduce                Reproducible across dev/staging/prod
No audit trail                   Full Git history as audit trail
Config drift between envs        Identical state guaranteed by controller
```

#### Key IaC Tools in the Kubernetes Ecosystem

| Tool           | Purpose                                                                  |
|----------------|--------------------------------------------------------------------------|
| **Helm**       | Package manager for Kubernetes — bundles manifests into reusable "charts" |
| **Kustomize**  | Overlay system for customizing base manifests per environment             |
| **Terraform**  | Provision the Kubernetes cluster itself (nodes, networking, IAM)          |
| **Pulumi**     | IaC using real programming languages (Python, TypeScript) to define K8s resources |

**Helm example** — install a production-ready PostgreSQL with one command:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-postgres bitnami/postgresql \
  --set auth.postgresPassword=secret \
  --set primary.persistence.size=20Gi
```

This provisions dozens of correctly configured Kubernetes objects (Deployment, Service, PVC, ConfigMap, Secret) in seconds.

---

### 4.4 Observability: Logging, Metrics, and Tracing

Observability answers the question: *"What is my system doing right now, and why?"* It has three pillars:

```
THE THREE PILLARS OF OBSERVABILITY

┌────────────────┐  ┌────────────────┐  ┌────────────────────┐
│    METRICS     │  │     LOGS       │  │      TRACES        │
│                │  │                │  │                    │
│ Numeric time-  │  │ Timestamped    │  │ End-to-end request │
│ series data    │  │ event records  │  │ path across        │
│                │  │                │  │ microservices      │
│ "CPU = 87%"    │  │ "ERROR: DB     │  │ "Request took      │
│ "Req/s = 1200" │  │  connection    │  │  450ms total:      │
│ "Error rate    │  │  refused at    │  │  auth 20ms,        │
│  = 0.1%"       │  │  14:32:05"     │  │  db 400ms,         │
│                │  │                │  │  cache 30ms"       │
│ Tool: Prometheus│  │ Tool: Loki,   │  │ Tool: Jaeger,      │
│ + Grafana      │  │ Elasticsearch  │  │ Tempo, Zipkin      │
└────────────────┘  └────────────────┘  └────────────────────┘
```

#### Standard Kubernetes Observability Stack

```
APPLICATION PODS
      │ scrape /metrics endpoint
      ▼
┌─────────────┐
│  Prometheus │  (stores metrics time-series)
└──────┬──────┘
       │ query
       ▼
┌─────────────┐          ┌──────────────────┐
│   Grafana   │ ◀──────  │   Alertmanager   │
│  Dashboards │          │ (PagerDuty, Slack)│
└─────────────┘          └──────────────────┘

LOG FLOW:
Pod stdout/stderr ──▶ Fluentd/Promtail ──▶ Loki/Elasticsearch ──▶ Grafana/Kibana
```

Key `kubectl` commands for troubleshooting in production:

```bash
kubectl get events --sort-by=.lastTimestamp     # Cluster-wide recent events
kubectl logs <pod> --previous                   # Logs from a crashed container
kubectl logs <pod> -c <container>               # Logs from a specific container in pod
kubectl describe node <node-name>               # Node pressure, conditions, capacity
kubectl top nodes                               # Node CPU/memory
kubectl top pods --all-namespaces               # All pod resource usage
```

---

### 4.5 GitOps: Kubernetes-Native Delivery

**GitOps** is a deployment pattern where Git is the single source of truth for both application code **and** infrastructure configuration. A GitOps controller continuously syncs the cluster state to match what is declared in Git.

```
GITOPS FLOW

Developer pushes manifest change to Git
        │
        ▼
┌─────────────────────────┐
│  Git Repository          │
│  (desired state)         │
│  /manifests/             │
│    deployment.yml        │
│    service.yml           │
│    ingress.yml           │
└─────────┬───────────────┘
          │ GitOps controller watches repo
          ▼
┌─────────────────────────┐
│  GitOps Controller       │
│  (ArgoCD or Flux)        │
│                          │
│  Detects drift between   │
│  Git state ≠ Cluster state│
│  → Applies changes       │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│  Kubernetes Cluster      │  ← Always matches Git
│  (actual state)          │
└─────────────────────────┘

BENEFITS:
✓ Full audit trail (every change is a Git commit)
✓ Easy rollback (git revert → cluster reverts automatically)
✓ Drift detection (cluster divergence triggers alerts)
✓ PR-based approvals for production changes
```

| GitOps Tool | Approach                                                          |
|-------------|-------------------------------------------------------------------|
| **ArgoCD**  | Pull-based; UI dashboard; per-application sync; RBAC              |
| **Flux**    | Pull-based; CLI-first; strong Helm integration; multi-tenant      |

---

### 4.6 Kubernetes Security for Engineers

Security in Kubernetes operates at multiple layers. As a software engineer, you interact with these daily:

#### Namespaces for Environment Isolation

```
CLUSTER
├── namespace: development    ← developers have full access
├── namespace: staging        ← limited access; mirrors production config
└── namespace: production     ← restricted access; requires approval to deploy
```

Namespaces provide soft isolation — teams and environments share the cluster but can't accidentally affect each other's resources.

#### RBAC (Role-Based Access Control)

RBAC defines *who* can do *what* to *which* resources:

```yaml
# Role: allow reading pods in a namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
# Bind the Role to a user
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: development
subjects:
  - kind: User
    name: alice
roleRef:
  kind: Role
  name: pod-reader
```

#### Secrets Management

```
BAD: hardcoded in source code or manifests
   image: my-app
   env:
     - name: DB_PASSWORD
       value: "supersecret"    ← visible in Git history forever

GOOD: use Kubernetes Secrets
   env:
     - name: DB_PASSWORD
       valueFrom:
         secretKeyRef:
           name: db-credentials
           key: password       ← value stored in encrypted Secret object
```

Production secret management often uses **HashiCorp Vault** or **AWS Secrets Manager** integrated with Kubernetes via the Secrets Store CSI Driver.

#### Network Policies

By default, all pods can communicate with all other pods. **NetworkPolicy** restricts this:

```yaml
# Only allow pods with label app=api to receive traffic on port 5432
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-access-policy
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
```

---

### 4.7 Developer Workflow on Kubernetes

As a software engineer working in a team that uses Kubernetes, your day-to-day workflow typically looks like this:

```
TYPICAL ENGINEER WORKFLOW

1. LOCAL DEVELOPMENT
   ┌────────────────────────────────────────────┐
   │ Write code → Test locally (Docker Compose  │
   │ or Minikube/kind for K8s locally)          │
   └────────────────────────────────────────────┘
                        │
                        ▼
2. BUILD & CI
   ┌────────────────────────────────────────────┐
   │ Push branch → CI builds Docker image →     │
   │ Runs unit + integration tests              │
   └────────────────────────────────────────────┘
                        │
                        ▼
3. STAGING DEPLOY
   ┌────────────────────────────────────────────┐
   │ Merge to main → CD deploys to staging K8s  │
   │ namespace → QA validates                   │
   └────────────────────────────────────────────┘
                        │
                        ▼
4. PRODUCTION DEPLOY
   ┌────────────────────────────────────────────┐
   │ Approval + merge → CD deploys to prod via  │
   │ rolling update or canary → Monitor metrics │
   └────────────────────────────────────────────┘
```

#### Local Kubernetes Tools

| Tool         | Purpose                                                          |
|--------------|------------------------------------------------------------------|
| **Minikube** | Run a single-node K8s cluster locally in a VM                   |
| **kind**     | Run K8s clusters using Docker containers as nodes (fast, CI-friendly) |
| **k3s/k3d**  | Lightweight K8s distribution; k3d runs it in Docker             |
| **Lens**     | GUI desktop app for managing and visualizing K8s clusters        |
| **k9s**      | Terminal UI for navigating K8s resources                        |
| **Helm**     | Package and deploy applications via reusable charts             |
| **Skaffold** | Automates build-push-deploy loop during local development        |
| **Telepresence** | Run a local service as if it were inside the remote K8s cluster |

#### Useful Commands Every Engineer Should Know

```bash
# Context and cluster management
kubectl config get-contexts                      # List available clusters
kubectl config use-context <cluster-name>        # Switch cluster
kubectl config set-context --current --namespace=dev  # Set default namespace

# Everyday debugging
kubectl get all -n <namespace>                   # All resources in a namespace
kubectl get pods -w                              # Watch pods in real-time
kubectl exec -it <pod> -- /bin/sh                # Shell into a pod
kubectl port-forward pod/<pod-name> 8080:80      # Forward pod port to localhost
kubectl cp <pod>:/path/to/file ./local-file      # Copy file from pod
kubectl rollout status deployment/<name>         # Watch a rolling deployment
kubectl rollout undo deployment/<name>           # Roll back to previous version

# Resource management
kubectl set image deployment/<name> <container>=<new-image>  # Update image
kubectl autoscale deployment <name> --min=2 --max=10 --cpu-percent=70  # HPA
```

#### Kubernetes and Helm for Engineers: The Package Workflow

```bash
# Search for an application chart
helm search hub postgresql

# Install with custom values
helm install my-app ./my-chart \
  --namespace production \
  --values prod-values.yaml \
  --set image.tag=v2.1.0

# Upgrade a running release
helm upgrade my-app ./my-chart --values prod-values.yaml

# Roll back if something goes wrong
helm rollback my-app 1       # Roll back to revision 1

# See what's deployed
helm list --all-namespaces
```

---

*Notes from: Introduction to Kubernetes — DataCamp course*
