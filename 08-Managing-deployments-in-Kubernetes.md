# Pulling images from registry during deployment

During application deployment in a Kubernetes cluster, it's common for container images to need to be pulled from a container registry.
In OKE (Oracle Kubernetes Engine), these images typically come from Oracle Cloud Infrastructure Registry (OCIR).

For this process to work correctly, two main steps must be followed:

### 🔑 Step 1: Create a Docker Registry Secret

- Use the kubectl create secret command to create a secret with OCI credentials.
- This secret will store the authentication data needed to access OCIR.

Simplified command example:

```bash
kubectl create secret docker-registry ocirsecret \
  --docker-server=phx.ocir.io \
  --docker-username='<tenancy-namespace>/<oci-username>' \
  --docker-password='<oci-auth-token>' \
  --docker-email='<email>'
```

📌 Where:

- phx.ocir.io → OCIR server name (here, phx is the Phoenix region).
- tenancy-namespace → Object Storage namespace of your tenancy (can be a random code or the tenancy name in lowercase in older accounts).
- oci-username → OCI user used for authentication.
- oci-auth-token → authentication token generated in the OCI console. (Note: if there are special characters, put them in single quotes ' ').
- email → email address associated with the account.

### 🔑 Step 2: Configure the Application Manifest

In the application manifest file (usually deployment.yaml or podspec), you need to:

1. Define the image in the container:
   - Specify the image name and repository location in OCIR.
   - Add parameters like imagePullPolicy and ports.

Example:

```yaml
containers:
  - name: minha-aplicacao
    image: phx.ocir.io/<tenancy-namespace>/meu-repositorio/minha-imagem:latest
    imagePullPolicy: IfNotPresent
    ports:
      - containerPort: 8080
```

2. Reference the secret created for authentication:

```yaml
imagePullSecrets:
  - name: ocirsecret
```

This way, Kubernetes will know which secret to use to authenticate with OCIR and pull the image correctly.

# Supported labels for different use cases - I

This topic covers the main labels that Container Engine for Kubernetes (OKE) uses to control topology and pod distribution in Oracle Cloud Infrastructure environments.

### Concepts of Region, Availability Domain and Fault Domain

- Region\
The geographical location where OCI hosts data centers. Regions are independent and can have up to three Availability Domains (ADs).

- Availability Domain (AD)\
A data center within a region, connected to other ADs by low-latency, high-bandwidth network. Each AD has isolated infrastructure (power, cooling).

- Fault Domain (FD)\
A grouping of hardware within an AD. Each AD can have up to three FDs, providing additional protection against hardware failures.

### Main Labels

1. topology.kubernetes.io/zone

- Automatically added to each worker node by OKE.
- Controls pod scheduling on nodes from different Availability Domains.
- Should use the abbreviated version of AD in the value, for example:
   - PHX-AD-1, PHX-AD-2 (Phoenix)
   - UK-LONDON-1-AD-1, UK-LONDON-1-AD-2 (London)

2. oci.oraclecloud.com/fault-domain

- Automatically assigned to nodes (managed and virtual) based on Fault Domain.
- Allows distributing pods across FDs for greater resilience.
- Essential in regions with single AD to ensure high availability.

3. node.kubernetes.io/exclude-from-external-load-balancers

- When present on a node, causes LoadBalancer type Services to not include this node in the backend.
- Useful for isolating maintenance or test nodes without removing them from the cluster.

### Practical Example of Scheduling by Zone and Fault Domain

In this example, an NGINX Deployment will only be scheduled on nodes that are in Availability Domain PHX-AD-1 and Fault Domain FAULT-DOMAIN-3. If no nodes exist with these combinations, the pod will remain in Pending status.


```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-az-fd
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-az-fd
  template:
    metadata:
      labels:
        app: nginx-az-fd
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - PHX-AD-1
              - key: oci.oraclecloud.com/fault-domain
                operator: In
                values:
                - FAULT-DOMAIN-3
            topologyKey: kubernetes.io/hostname
      containers:
      - name: nginx
        image: nginx
```

# OCI Service Operator for Kubernetes

The OCI Service Operator for Kubernetes is an open-source add-on that allows you to create, configure, and manage Oracle Cloud Infrastructure resources directly from within your Kubernetes cluster, using only kubectl commands.

### What it is and why use it

This operator natively integrates your cluster with OCI, eliminating the need to switch between Console, CLI, or other tools. You define OCI resources as part of the Kubernetes manifest and the operator automatically handles the lifecycle of these objects.

### Architecture and components

- Operator Framework\
Provides the foundation for developing and running Kubernetes operators in a scalable way.

- Operator SDK\
Library that uses controller-runtime to abstract control logic and facilitate creating new operators.

- Operator Lifecycle Manager (OLM)\
Manages the installation, update, and removal of operators in declarative mode.

The OCI Service Operator is distributed as an OLM bundle, which includes all necessary CRDs, RBAC rules, ConfigMaps, and deployments to run in your cluster.

### Supported OCI Services

- Autonomous Database\
Provisioning of transactional, analytical, and data warehouse databases with automatic patching and tuning.

- MySQL HeatWave\
Managed open-source MySQL database, optimized for cloud-native workloads.

- OCI Streaming\
High-rate real-time data stream ingestion and consumption.

- Service Mesh\
Centralized, secure, and observable communication between microservices.

# Managing Ingress Controllers

The Ingress Controller in Kubernetes is the component responsible for applying rules defined in Ingress resources, acting as a load balancer and HTTP/HTTPS traffic router for internal cluster services.

### 🧭 What is an Ingress Resource?

- An Ingress Resource is a Kubernetes manifest that defines routing rules for external traffic.
- Allows consolidating multiple routes into a single entry point, avoiding creating multiple LoadBalancer type services.
- Ideal for managing public or private access to multiple services in a centralized way.

### ⚙️ Types of Ingress Controllers in OKE
- 🔸 OCI Native Ingress Controller
   - Automatically creates an OCI Flexible Load Balancer.
   - Natively integrates with OKE cluster.
   - Applies routing rule updates in real-time.
   - Runs as a single pod on a random worker node, ensuring balanced load distribution.

- 🔸 NGINX Ingress Controller
   - Widely used third-party solution.
   - Specialized in traffic balancing and routing.
   - Can consume more computational resources, especially with intensive HTTPS traffic.
   - Requires manual configuration and attention to scalability.

### ✅ Benefits of Consolidation via Ingress

- Reduces number of externally exposed services.
- Centralizes access control and routing.
- Facilitates maintenance and scalability of distributed applications.

# Running applications on ARM-based nodes

ARM-based nodes in Oracle Kubernetes Engine (OKE) offer an infrastructure alternative with better cost-performance ratio, enhanced security isolation, and consistent performance, thanks to the single-threaded core model of ARM processors.

### 🧠 Benefits of ARM Nodes

- Superior price/performance compared to traditional shapes
- Per-core security isolation, ideal for sensitive workloads
- Predictable performance for production applications

### 🧱 Types of ARM Shapes

You can choose between:

   - Bare Metal ARM (Ampere A1): high performance and full control
   - VM Flex ARM: flexibility in OCPU and memory allocation

Both are powered by the Ampere Altra processor, optimized for cloud-native workloads.

### 🧩 How to configure ARM nodes in OKE

- ARM shapes must be specified during cluster or node pool creation
- Can be done via Console, CLI, or API
- Clusters must be on Kubernetes version 1.19.7 or higher
- Once created, ARM shape cannot be changed to another type, nor vice-versa
- The image used in the node pool must be compatible with ARM

### 📦 Running Pods on ARM Nodes

In heterogeneous clusters (with ARM and x86 nodes), use the nodeSelector field in the pod manifest to ensure it's scheduled only on ARM nodes:

```yaml
spec:
  nodeSelector:
    kubernetes.io/arch: arm64
```

The nodeSelector compares node labels with values defined in the pod, ensuring precise scheduling.

### 🌐 Multi-Architecture Images

To run applications on multiple architectures (ARM and x86), use multi-arch images (manifest list), stored in OCI-compatible registries:

- Created from a single code tree
- Contain variants for ARM and x86 under the same tag
- Supported tools: Docker buildx, Podman, Builder

Example images:

- golang:alpine
- alpine:latest

### ✅ Final Considerations

- Choose ARM shapes based on application needs
- Use nodeSelector for exclusive scheduling on ARM nodes
- Use multi-arch images for cross-architecture compatibility
- Plan the initial configuration well, as shapes cannot be changed after creation
- With these practices, you ensure efficient, secure, and optimized infrastructure for modern applications in Kubernetes environments.

# Running applications on GPU nodes

GPU nodes leverage the parallel processing capability of NVIDIA cards for data-intensive workloads like machine learning and image processing. In OKE, these nodes are provided with special shapes and Oracle Linux images pre-loaded with CUDA libraries, ensuring immediate integration with your application.

### 🧩 Shapes and Images for GPU

- VM Shapes with GPU
   - VM.GPU2.1, VM.GPU3.1, VM.GPU3.2, VM.GPU3.4
   - VM.GPU.A10.1, VM.GPU.A10.2

- Bare Metal Shapes with GPU
   - BM.GPU2.2, BM.GPU3.8, BM.GPU4.8
   - BM.GPU.A100-V2.8, BM.GPU.A10.4

- Images
   - Always select the image with "GPU" in the name
   - Include CUDA (Compute Unified Device Architecture) for GPU usage

Shape availability varies by availability domain, service limits, and compartment quotas.

### ⚙️ GPU Node Configuration in OKE

- Requires Kubernetes 1.19.7 or higher.
- Define the GPU shape and Oracle Linux GPU image when creating the node pool (Console, CLI, or API).
- After provisioning, you cannot switch between GPU and non-GPU shapes.
- Ensure your VCN allows communication with the Kubernetes API.
- GPU is only supported in Managed Node Pools; Virtual Node Pools do not offer this functionality.

### 📦 Scheduling Pods on GPU Nodes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cuda-pod
spec:
  containers:
  - name: cuda-app
    image: nvcr.io/nvidia/cuda:11.0-runtime
    resources:
      limits:
        nvidia.com/gpu: 1
```

- Kubernetes will only schedule this pod on nodes that have at least 1 GPU available.

- Adjust the value according to the number of GPUs required by the application.




















