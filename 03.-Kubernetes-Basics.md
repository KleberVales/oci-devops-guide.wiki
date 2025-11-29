# 2. Introduction to Kubernetes

Kubernetes (also called K8s) is an open-source platform for managing containerized workloads and services, offering declarative configuration and automation.

It solves the main challenges encountered when running microservices in distributed environments, such as:

- Containers failing or crashing.
- Scheduling containers on specific machines.
- Difficulty updating or rolling back containerized applications.
- Scaling containers up or down according to demand.

🚩 The Problem

- Developers create applications in containers (as Jamal did).
- They work well in test environments, but when they reach production, the operations team (Tricia) needs to handle hundreds of containers.
- Managing this manually is unfeasible → need for automation.

🎼 The Solution: Kubernetes

Kubernetes acts as an orchestra conductor:

- Defines how many containers of each type should run.
- Decides which servers (nodes) they should be executed on.
- Monitors container health and replaces failed ones.
- Automatically scales according to load.

🖥️ Basic Architecture

- Master Node → Control component, responsible for maintaining the application's "desired state".
- Worker Nodes → Machines that run the containers.
- Pods → The smallest unit in Kubernetes, composed of one or more containers that work together.

⚙️ Practical Example

- Tricia defines she wants to run:
  - 3 containers of microservice A
  - 2 containers of microservice B
  - 2 containers of microservice C

➡ Kubernetes automatically distributes these pods to available worker nodes.\
➡ If a node fails, new pods are created on healthy nodes.

🌟 Main Benefits of Kubernetes

- Self-healing → If a container fails, it's automatically recreated.
- Automatic scaling → Adjusts resources according to workload.
- Zero downtime → Allows running updates and continuous deployments without unavailability.
- Resource efficiency → Optimizes cloud infrastructure usage.
- Simplified automation → Complex operations can be done with a few commands.

# 3. 📌 Kubernetes Architecture

Kubernetes architecture consists of two main planes that work together to ensure cluster operation and scalability.

### 🏗️ 1. Cluster Architecture

#### 🔹 Control Plane

The Control Plane is the cluster management layer.
While the Data Plane (Worker Nodes) runs applications, the Control Plane makes decisions and coordinates everything.

- kube-apiserver
- etcd
- kube-scheduler
- kube-controller-manager

#### 🔹 Data Plane (Worker Nodes)

The Data Plane is the part of the cluster responsible for running applications.
Worker nodes are virtual machines (VMs) or physical machines, managed in node pools in OKE.

Each worker node:

- Runs Pods → basic execution units in Kubernetes.
- Containers run inside Pods.
- Containers are created from images stored in registries (e.g., Oracle Container Registry – OCIR, Docker Hub, GitHub Container Registry).

Additionally, each node contains essential components:

- Kubelet → ensures that pods defined in the manifest are running.
- Kube-proxy → handles networking and traffic balancing between pods and services.
- Container Runtime (e.g., Docker, containerd) → executes containers.

### 🧭 Deployment

- A cluster can contain one master node (Control Plane) and several worker nodes (Data Plane)
- Can be deployed on-premises or on cloud providers, like Oracle Cloud Infrastructure (OCI)

Responsible for managing and orchestrating the cluster, ensuring that the current state of resources matches the desired state. It includes components such as:

# 4. Kubernetes Components

### Application in the cluster (logical objects)

#### 2. Pod
- Basic unit of Kubernetes.
- Groups containers, storage, and network IP.
- Usually contains one main container, but can have sidecars (e.g., logs, proxy).
- Each pod has a private IP, but they are ephemeral → if they die, they get a new IP.

#### 3. Service
- Creates a stable endpoint to access pods that constantly change IP.
- Service types:
    - ClusterIP → Default, accessible only within the cluster.
    - NodePort → Exposes the service via node IP + fixed port.
    - LoadBalancer → Creates an external load balancer (e.g., OCI Load Balancer).

#### 4. Ingress
- Controls external traffic routing to multiple services.
- Allows mapping domains and routes (e.g., /placeorder → Service A, /cancelorder → Service B).
- Supports secure protocols (HTTPS) and multiple services under the same IP.

#### 5. Deployment
- Kubernetes object for managing pod replicas.
- Allows:
   - Automatic pod creation and updates.
   - Horizontal scaling.
   - Rolling back to previous versions.
   - Rolling updates without downtime.

#### 6. ConfigMap
- Stores configuration variables in key-value format.
- Avoids the need to rebuild images when a config changes.
- E.g.: Database URLs, environment variables.

#### 7. Secret
- Similar to ConfigMap, but for sensitive data.
- E.g.: passwords, tokens, SSH keys.
- Stored in base64 format and used with cluster encryption.

#### 8. Volumes
- Allow data persistence, since pods are ephemeral.
- Data stored in volumes survives pod restarts.
- Used, for example, in databases.

#### 9. StatefulSets
- Used for stateful applications, like MySQL, PostgreSQL, Oracle DB.
- Guarantees:
  - Stable network identifiers.
  - Persistent storage.
  - Ordered scaling and updates.
- E.g.: in a MySQL cluster, only the primary pod receives writes, and secondary pods are synchronized.

--- 
### 🔑 Control Plane Components

The Control Plane contains the main cluster management services:

#### 1. API Server

  - Entry point for all external requests (kubectl, REST API).
  - Authenticates and routes calls to other internal components.

#### 2. etcd

  - Key-value database that stores the entire cluster state.
  - Stores configs, metrics, and metadata of pods, services, and deployments.

#### 3. Kube-scheduler

  - Responsible for allocating pods to nodes.
  - Analyzes resource limits, availability, and requirements declared in the YAML manifest.

#### 4. Controller Manager

- Runs various controllers that monitor cluster state:
  - Replication Controller
  - Endpoint Controller
  - Namespace Controller
  - Service Account Controller
  - DaemonSet Controller
  - Job Controller
- Corrects discrepancies between current state and desired state.

#### 5. Cloud Controller Manager

- Introduced in Kubernetes 1.6 (still in alpha phase).
- Allows direct integration with cloud providers (like OCI, AWS, GCP).
- Runs provider-specific controllers.

--- 

### 🔑 Worker Node Components

Nodes execute pods and have three main services:

#### 1. Kubelet
- Manages pods within the node.
- Ensures that containers defined in manifests are running and healthy.

#### 2. Kube-proxy
- Acts as network proxy and internal load balancer.
- Ensures communication between pods and also between pods and services.

#### 3. Container Runtime
- Responsible for executing containers.
- Kubernetes supports OCI-compatible runtimes: Docker, CRI-O, rkt.

# 5. 📌 Kubernetes Features

⚙️ Kubernetes Features

Kubernetes offers various advanced features for managing containerized applications:

- Health Checks:
  - Readiness Probes → checks if the app is ready to receive traffic.
  - Liveness Probes → detects if the app is alive, replacing inactive pods.
- Networking → connects containers, isolates workloads, and exposes services.
- Service Discovery → allows containers to find and connect with each other.
- Load Balancing → distributes traffic between container replicas.
- Logging → generates logs per pod, allowing application behavior monitoring.
- Rolling Updates → updates containers in production with minimal downtime.
- Automatic Bin Packing → intelligently distributes containers across nodes, considering resources and constraints.
- Replication & Autoscaling → maintains the desired number of replicas, increasing or reducing according to CPU or custom metrics.
- Volume Management → ensures data persistence even if pods are restarted.
- Resource Usage Monitoring → monitors CPU, memory consumption and associated costs.

# 6. Demo: Kubernetes Basic Commands - I

When working with Kubernetes, we mainly use the kubectl command-line tool.
With it, you can interact with the cluster, inspect resources, create or remove objects, and perform maintenance operations.

Here are the most used basic commands:

1. Cluster Information

- kubectl version → shows client and server Kubernetes version.
- kubectl cluster-info → displays information about the running cluster.
- kubectl get nodes → lists all cluster nodes and their status.

2. Working with Pods

- kubectl get pods → lists pods running in the default namespace.
- kubectl get pods -n <namespace> → lists pods in a specific namespace.
- kubectl describe pod <pod-name> → shows pod details, including events and status.
- kubectl logs <pod-name> → displays pod logs.
- kubectl exec -it <pod-name> -- /bin/sh → accesses pod interactive terminal.
- kubectl delete pod nginx-pod

3. Working with Deployments

- kubectl get deployments → lists existing deployments.
- kubectl create deployment <name> --image=<image> → creates a simple deployment.
- kubectl scale deployment <name> --replicas=<n> → scales a deployment to the desired number of replicas.
- kubectl rollout status deployment/<name> → checks update status.
- kubectl rollout undo deployment/<name> → undoes the last update.

4. Working with Services

- kubectl get services → lists configured services.
- kubectl expose deployment <name> --type=NodePort --port=80 → exposes a deployment as a service.

5. Working with Configurations and YAML Files

- kubectl apply -f <file.yaml> → applies configuration defined in a YAML file.
- kubectl delete -f <file.yaml> → removes resource defined in the file.
- kubectl get all → lists all resources in the current namespace.

6. Namespaces

- kubectl get namespaces → lists all namespaces.
- kubectl create namespace <name> → creates a new namespace.
- kubectl delete namespace <name> → removes a namespace.

7. Debugging

- kubectl describe <resource> <name> → shows detailed information about a resource.
- kubectl top pods → displays CPU and memory usage per pod (requires metrics-server).
- kubectl top nodes → displays CPU and memory usage per node.

# 6. Demo: Kubernetes Basic Commands - II
# 7. Demo: Kubernetes Basic Commands - III
# 8. Demo: Kubernetes Basic Commands - IV
# 9. Demo: Kubernetes Basic Commands - V
# 10. Demo: Kubernetes Basic Commands - VI
# 11. Demo: Kubernetes Basic Commands - VII
# 12. Demo: Kubernetes Basic Commands - VIII
# 13. Demo: Kubernetes Basic Commands - IX
# 14. Demo: Kubernetes Basic Commands - X
# 15. Demo: Kubernetes Basic Commands - XI