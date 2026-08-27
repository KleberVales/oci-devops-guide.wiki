# 1. OKE and working with managed nodes

## 1.1 Introduction to OKE
## 1.2 Basic and Advanced Kubernetes Cluster
## 1.3 Kubernetes Serverless with Virtual Nodes
## 1.4 Supported Images and Shapes for Worker Nodes
## 1.5 Prerequisites for Creating an OKE Cluster
## 1.6 Policy Configuration for Cluster Creation and Deployment
## 1.7 Creating Kubernetes Clusters Using Console Workflows
## 1.8 Network Resource Configuration for Custom Cluster Creation and Deployment
## 1.9 Understanding Network Connectivity for Pods in Worker Nodes – Part I
## 1.10 Understanding Network Connectivity for Pods in Worker Nodes – Part II

# 2. Setting up OKE Cluster access 

## 2.1 Accessing a Cluster Using Kubectl
## 2.2 Connecting to Managed Nodes Using SSH
## 2.3 Configuring a Bastion for Cluster Access – Part I
## 2.4 Configuring a Bastion for Cluster Access – Part II

# 3. Working with Virtual Nodes in OKE 

## 3.1 Comparing Virtual Nodes with Managed Nodes
## 3.2 Prerequisites for Configuring Cluster with Virtual Nodes
## 3.3 Management of Virtual Nodes and Pools and Resource Allocation

# 4. Working with Self‐Managed Nodes 

## 4.1 Self-managed node overview and prerequisites


# 5. Managing deployments in Kubernetes

## 5.1 Pulling images from registry during deployment
## 5.2 Supported labels for different use cases - I
## 5.3 OCI Service Operator for Kubernetes
## 5.4 Managing Ingress Controllers
## 5.5 Running applications on ARM-based nodes
## 5.6 Running applications on GPU nodes

 
# 6. Configuring Storage for Kubernetes Clusters in OKE 

## 6.1 Configuring Storage for Kubernetes Clusters
## 6.2 Provisioning PVCs in Block Volume Service
## 6.3 Expanding a Block Volume
## 6.4 Specifying Block Volume Performance
## 6.5 Specifying File System Types for Block Volumes
## 6.6 Provisioning PVCs in File Storage Service

# 7. Administering and Managing OKE Clusters 

## 7.1 Managing Worker Node Capacity Types
## 7.2 Using Custom Cloud-init Startup Scripts to Configure Managed Nodes
## 7.3 Overview of Kubernetes Metrics Server
## 7.4 Horizontal Pod Autoscaler in Kubernetes
## 7.5 Vertical Pod Autoscaler in Kubernetes
## 7.6 Updating Cluster to Newer Kubernetes Versions
## 7.7 Configuring DNS Server for Kubernetes Clusters


# 8. Security in Container Engine for Kubernetes

## 8.1 Adding a Service Account Authentication Token to Kubeconfig File
## 8.2 Applying the Use of Signed Images from OCIR
## 8.3 Encrypting Data at Rest and in Transit with Block Volume Service
## 8.4 Encrypting Data at Rest and in Transit with File Storage Service

---
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---

# 1. OKE and working with managed nodes

## 1.1 Introduction to OKE

Oracle Cloud Infrastructure Container Engine for Kubernetes (OKE) is a fully managed, scalable, and highly available service that allows you to deploy containerized applications in the cloud in a simple and secure manner.

It is built on Kubernetes - an open source system that facilitates the deployment, scaling, and management of containerized applications. OKE uses CNCF (Cloud Native Computing Foundation) certified Kubernetes versions, ensuring compliance and reliability. Additionally, the service is ISO-IEC 27001, 27017, and 27018 compliant, which reinforces security standards.

### Main Characteristics:

- Flexibility: choose between running applications on virtual nodes (serverless) or managed nodes.
- Easy creation: clusters can be created through the OCI Console or via REST API.
- Simplified management: use tools like kubectl, Kubernetes Dashboard, and Kubernetes API to manage clusters.
- Distributed control: the master/control plane nodes (etcd, API server, controller manager, etc.) are fully managed by Oracle, ensuring high availability and self-healing. The worker nodes remain under user control, who can choose compute shapes and customize according to their needs.
- Integration: OKE connects with container registries, CI/CD frameworks, networking solutions, storage, and security.

### Benefits:

- Simplifies Kubernetes cluster creation and maintenance, eliminating infrastructure management complexity and costs.
- Ensures visibility, control, and security for DevOps teams.
- Facilitates collaboration by allowing granular access management in production clusters.
- Integrates container orchestration with Oracle Cloud's advanced infrastructure, offering consistent performance.

## 1.2 Managed Nodes (for comparison).

Before understanding Virtual Nodes, it's important to remember how Managed Nodes work:

- They are compute instances (VMs or bare metal) within the user's tenancy.
- Require the team to configure, update, and manage Kubernetes on the nodes.
- Include components such as:
  - Kubelet: the host's "brain".
  - Container Runtime (CRI-O or containerd).
- Allow custom configurations (e.g., GPUs, NVMe, ARM/x86), but require technical knowledge and constant maintenance.

## 1.4 Kubernetes Serverless with Virtual Nodes

OKE (Oracle Kubernetes Engine) offers the possibility to run Kubernetes in serverless mode through Virtual Nodes. This functionality eliminates the need to manually manage node infrastructure, allowing teams to focus exclusively on applications.

### Virtual Nodes

- Are fully managed, highly available nodes that present themselves to Kubernetes as real nodes.
- Based on the CNCF Virtual Kubelet project, which translates the integration between Kubernetes and OCI.
- Oracle is the first major cloud provider to offer a fully managed serverless Kubernetes solution.
- Located within a single Availability Domain and Fault Domain in OCI.

### Main Components:

1. Pod Management → pod lifecycle management is handled by Virtual Kubelet.
2. Container Instance Management → container execution using OCI container instances.

### Characteristics and Benefits

- Simplified scalability: supports up to 1,000 pods per Virtual Node (with expectations to increase this limit).
- Optimized cost: you pay only for resources consumed by applications, without costs for idle infrastructure.
- High pod density: supports more than 10 times the number of pods compared to a traditional node.
- Application focus: eliminates concerns about upgrades, troubleshooting, or node capacity.
- Serverless Kubernetes Experience: offers native elasticity and strong isolation through OCI Container Instances.

## 1.5 Supported Images and Shapes for Worker Nodes

When creating a cluster in Oracle Kubernetes Engine (OKE), you can customize worker nodes by choosing both the operating system image and the shape (CPU and memory configuration). This flexibility allows adapting the cluster to specific application needs.

### Supported Images for Managed Nodes

OKE supports different types of Oracle Linux images:

1. Platform Images

- Images provided by Oracle containing only the operating system.
- During the first boot, OKE installs and configures the necessary software.
- Examples: Oracle Linux 8.5, Oracle Linux 7.9.
- Do not have explicit reference to Kubernetes or "OKE" in the name.

2. OKE Images

- Based on platform images, but optimized for use in OKE clusters.
- Come pre-configured with necessary packages.
- Significantly reduce node provisioning time (up to half compared to platform images).
- Name follows the format:

 ```php-template

    <platform-image-name>-OKE-<kubernetes-version>-<OKE-build-number>

```

Example: Oracle-Linux-8.7-Gen2-GPU-OKE-1.25.4-549.
    - Must always match the Kubernetes version used in the node pool.

3. Custom Images

  - Created by the user from platform or OKE images.
  - Allow including additional configurations, specific software, or customizations.
  - Must contain Oracle Linux as base and access to a yum repository.
  - Kubernetes is installed by OKE during provisioning, which may alter some kernel configurations.
  - Support only for images returned by the command:

```pgsql

    oci ce node-pool-options get

```

### Supported Shapes

Shapes define the computing power of worker nodes (CPU, memory, and hardware type).

- Managed Nodes

  - Supported:
    - Flexible shapes (except burstable like VM.Standard.E3.Flex)
    - Bare metal shapes (standard and GPU)
    - HPC shapes (except RDMA networks)
    - VM shapes (standard, GPU and Dense I/O)

  - Not supported:
    - Dedicated VM host shapes
    - Micro VM shapes
    - Bare metal HPC shapes on RDMA networks
    - Burstable flexible shapes (VM.Standard.E3.Flex)

- Virtual Nodes

   - Supported:
     - Pod.Standard.A1.Flex
     - Pod.Standard.E3.Flex
     - Pod.Standard.E4.Flex

  - Not supported:
    - All other shapes outside the list above.

To check the shapes available in your tenancy:

```bash

oci ce node-pool-options get --node-pool-options-id all

```



## 1.10 Understanding Network Connectivity for Pods in Worker Nodes – Part I

In Kubernetes, pods need unique and routable IP addresses to communicate:

  - With each other,
  - With the cluster control plane,
  - With pods in other clusters,
  - With services like storage,
  - And, in some cases, with the internet.

This communication is enabled by the Container Network Interface (CNI).

### 1. What is CNI?

  - CNI (Container Network Interface) is a specification and set of libraries for configuring networks in Linux containers.
  - It allows different plugins to be used to assign IPs and configure network connections in pods.

### 2. Role of CNI Plugins in Kubernetes

  - Configure network interfaces for pods.
  - Assign IP addresses and maintain active connections.
  - Each network type uses a specific CNI plugin:
     - VCN-native pod networking → OCI VCN-native CNI plugin
     - Overlay network (e.g., Flannel) → Flannel CNI plugin

⚠️ Important: a cluster (or node pool within it) must use a single type of CNI plugin, and this choice cannot be changed after cluster creation.

### 3. CNI Plugin Version Management

  - When creating the cluster, it uses the latest plugin version.
  - You can:
     - Let Oracle manage updates automatically, or
     - Opt for manual updates, taking responsibility for keeping the version aligned with cluster needs.

### 4. Flannel CNI Plugin

  - Provides a private overlay network for pods.
  - Does not use IPs from the VCN CIDR, allowing better address utilization.
  - Ensures pods communicate within the cluster with isolation and security.
  - Compatibility:
     - Works with managed node pools
     - ❌ Does not work with virtual node pools

### 5. How Flannel Works in Practice

  - When creating a cluster with Flannel:
     - You specify CIDR block for Kubernetes services.
     - Also specify CIDR block for pods.
  - Important restrictions:
     - The pod CIDR cannot overlap the API endpoint, worker nodes, or load balancers CIDR.
     - Each worker node receives a /25 CIDR block (128 addresses).
         - 1 IP is reserved → 127 IPs available for pods per node.
         - This is sufficient, since the pod limit per node is 110.

### 6. Cluster Pod CIDR Block

  - Defines the total address space available for pods in the cluster.
  - Configured as:
     - Automatic in quick create, or
     - Explicit in custom create.
   - Cannot be changed after cluster creation.
   - Default value: /16 CIDR block. 
     - Supports up to 512 nodes in the cluster.
   - For more than 512 nodes → use custom create with larger CIDR.

## 1.11 Understanding Network Connectivity for Pods in Worker Nodes – Part II

### OCI VCN-native Pod Networking CNI Plugin

The OCI VCN-native pod networking CNI plugin from Oracle Cloud Infrastructure is used to optimize network connectivity for pods in Kubernetes clusters. It allows pods to use unique private IP addresses directly from VCN subnets, facilitating communication between pods, services, and OCI resources.

### Subnet Structure

#### 1. Dual Subnet Configuration

  - Worker nodes are connected to two different subnets in the node pool configuration.
  - Creates a more flexible networking environment.

#### 2. Worker Node Subnet

  - Facilitates communication between control plane processes (kube-apiserver, kube-controller-manager, kube-scheduler) and worker node processes (kubelet, kube-proxy).
  - Can be public or private.

#### 3. Pod Subnet

  - Enables pod-to-pod communication and direct access to pods via private pod IPs.
  - Must be a regional subnet.
  - Allows communication with OCI services (via Service Gateway) and with the internet (via NAT Gateway).

### Functioning

  - Each worker node has a primary VNIC with a main IP address.
  - Can have secondary VNICs, each with multiple secondary IPs.
  - Pods use secondary IPs assigned from a VNIC.
  - Each VNIC supports up to 31 secondary IPs, which directly impacts the number of pods per node.

### Important Considerations

  - Supported in virtual and managed node pools.
  - Requires Kubernetes 1.22 or higher.
  - OKE images released before June 2022 should not be used.
  - Compatible with service meshes like OCI Service Mesh, Istio and Linkerd (currently supported in Oracle Linux 7, OL8 support is planned).
  - Worker nodes need to be on Kubernetes 1.26+ for service mesh.

### Security

  - It's necessary to configure specific security rules for pod and worker node subnets.
  - Ingress and egress rules should be defined according to OCI official documentation.

### Plugin Updates

  - The plugin receives periodic updates.
  - Updates can be:
      - Automatic (default, done by Oracle).
      - Manual (administrator chooses the version).
  - Updates are only applied after worker node restarts.
  - To check for pending updates:
   ```bash
     kubectl logs -n kube-system daemonset/vcn-ip-native-cni
   ```





# 2. Setting up OKE Cluster access 

## 2.1 Basic and Advanced Kubernetes Cluster

When creating a cluster in Oracle Container Engine for Kubernetes (OKE), you must choose between two cluster types: Basic Cluster or Enhanced Cluster. Each offers different levels of functionality, support, and guarantees.

### Basic Cluster

- Supports all essential Kubernetes and OKE functionalities.
- Includes a Service Level Objective (SLO), meaning Oracle guarantees a minimum level of availability, but there is no financial SLA (no compensation in case of failure).
- Does not support:
  - Virtual Node Pools.
  - Granular configuration and advanced management of cluster add-ons.
  - Workload Identity for advanced security.
  - Scalability for larger numbers of worker nodes.
  - Financial SLA for the Kubernetes API Server.

### Enhanced Cluster

- Supports all Basic Cluster functionalities and adds advanced features:
  - Virtual Nodes: simplify infrastructure management, eliminating the need to manually manage worker nodes.
  - Managed Cluster Add-ons: granular control over add-ons (CoreDNS, kube-proxy, Kubernetes Dashboard, etc.), version selection, enable/disable, and automatic updates.
  - Increased scalability: allows a larger number of worker nodes in the same cluster, reducing operational overhead and improving resource utilization.
  - Workload Identity: integration with OCI IAM policies so applications in pods can directly access OCI resources with specific permissions.
  - Security monitoring: OCI Audit records all API calls made by Kubernetes workloads.
  - Financial SLA: guarantees availability and uptime of the Kubernetes API Server, with compensation in case of failures.

### Important points when creating clusters
- Via Console: by default, a new cluster is created as Enhanced, unless explicitly configured as Basic.
- Via CLI or API: by default, new clusters are Basic, unless you specify Enhanced.
- It's possible to upgrade a Basic Cluster to Enhanced, but downgrading from Enhanced to Basic is not possible.

## 1.6 Prerequisites for Creating an OKE Cluster

Before creating an OKE (Oracle Kubernetes Engine) Cluster, some fundamental prerequisites need to be met to ensure successful configuration.

1. Tenancy in Oracle Cloud Infrastructure (OCI)

- You need to have access to a tenancy (Oracle Cloud account).
- OKE is available in all OCI regions, so it can be used regardless of location.
- The tenancy serves as the foundation for all cluster configuration and deployment.

2. Quotas (Service Limits)

It's essential to verify that the tenancy has sufficient resource limits to support the cluster. Among the main ones:

- Compute Instance Quota: number of CPU cores and memory available for compute instances.

  - For a basic cluster, at least 1 compute instance is required.
  - For a highly available cluster in a region with 3 ADs (Availability Domains), at least 3 compute instances are required (one in each AD).

- Block Volume Quota: required to create Persistent Volumes in Kubernetes.
 
  - Each persistent volume claim must request at least 50 GB.

- Load Balancer Quota: required if cluster services need to expose applications through load balancers.
- VCN and Subnet Quota: there must be availability of virtual networks and subnets in the tenancy to support cluster infrastructure.

3. Dedicated Compartment

- It's recommended to create a dedicated compartment for OKE resources.
- This compartment will contain elements such as:

  - Virtual Cloud Network (VCN)
  - Subnets
  - Internet Gateways
  - Route Tables
  - Security Lists

- Best practice: create one compartment per team to facilitate organization and governance.

4. Networking Resources

- The network must be configured before cluster creation.
- Includes VCNs, regional subnets (preferably for high availability), gateways, routes, and security rules.
- During cluster creation, you can choose to:

  - Let OKE automatically create and configure the network.
  - Use pre-existing networking resources (pre-configured).

5. Policies and Permissions (IAM Policies)

- The user needs to be in a group with adequate permissions to manage OKE.
- Options:

  - Be part of the Tenancy Administrators group.
  - Be part of a group with specific policies for Container Engine for Kubernetes.

- Policies are fundamental to define who can create, manage, and access clusters.

6. Cluster Access Tools

- kubectl (Kubernetes CLI) is required.

  - Can be used through OCI CloudShell or installed locally.

- Each user must configure their kubeconfig file for the cluster (not shareable between users).
- Additionally, the user needs adequate permissions (defined via IAM policies) to operate in the cluster.

## 1.7 Policy Configuration for Cluster Creation and Deployment

To create and manage clusters in Oracle Kubernetes Engine (OKE), you need to configure policies in OCI Identity and Access Management (IAM). These policies define which user groups can perform specific actions on cluster-related resources.

### 1. Admin Group (Tenancy Default)

- When a tenancy is created, the Administrators group is automatically configured.
- Users in this group have broad permissions and can manage resources without needing additional policies.

### 2. Policies for Users Outside the Administrators Group

- If permissions need to be granted to other groups, specific policies must be created.
- These policies allow groups to:

  - Create, update, and delete clusters and node pools.
  - Manage instances, networks, and IPs.
  - Configure networking resources associated with OKE.

### 3. Required Policies

Examples of essential policies:

- Allow group <group-name> to manage instance-family in <location>
- Allow group <group-name> to use subnets in <location>
- Allow group <group-name> to read virtual-network-family in <location>
- Allow group <group-name> to use network-security-groups in <location>
- Allow group <group-name> to use vnics in <location>
- Allow group <group-name> to inspect compartments in <location>
- Allow group <group-name> to use private-ips in <location>
- Allow group <group-name> to manage public-ips in <location>

📌 Notes:

- <group-name> should be replaced with the user group name.
- <location> can be tenancy (root) or a specific compartment.
- For VCN-native clusters: use private-ips is mandatory.
- For clusters with public API endpoint, use vnics, use private-ips and manage public-ips permissions are also required.

### 4. Global Policy (Catch-all Policy)

A broader policy can be configured to simplify permissions:

- Allow group <group-name> to manage cluster-family in <location>

This policy guarantees complete administrative access to cluster-related resources.

### 5. Permissions for Automatic Network Creation (Quick Create)

If users are allowed to create clusters with automatic network via Quick Create, it's necessary to grant:

- Allow group <group-name> to manage vcns in <location>
- Allow group <group-name> to manage subnets in <location>
- Allow group <group-name> to manage internet-gateways in <location>
- Allow group <group-name> to manage nat-gateways in <location>
- Allow group <group-name> to manage route-tables in <location>
- Allow group <group-name> to manage security-lists in <location>

### 6. Optional Policies

In addition to required ones, some policies can expand control and security:

- Cloud Shell:
  - Allow group <group-name> to use cloud-shell in tenancy

- Vault and Encryption:
  - Allow group <group-name> to read vaults in <location>
  - Allow group <group-name> to read keys in <location>

- Clusters and Node Pools:
  - Allow group <group-name> to inspect clusters in <location>
  - Allow group <group-name> to use cluster-node-pools in <location>
  - Allow group <group-name> to read cluster-work-requests in <location>

- Service Gateway:
  - Allow group <group-name> to manage service-gateways in <location>
  - Allows cluster nodes to access resources within the region without exposing traffic to the public internet.

- Capacity Reservation:
  - Allow group <group-name> to use compute-capacity-reservations in <location>

## 1.8 Creating Kubernetes Clusters Using Console Workflows

Creating Kubernetes clusters in Oracle Kubernetes Engine (OKE) can be done in different ways, depending on the desired level of control and customization. The process can be performed via Console, CLI, API, or with Resource Manager/Terraform.

### 1. Permission Prerequisites

- You must be a member of the tenancy's Administrators group or be in a group with adequate permissions configured through IAM policies.

### 2. Quick Create Workflow

Quick Create is the fastest way to create a Kubernetes cluster.

  - Uses default configurations to speed up the process.
  - Automatically creates necessary networking resources:
     - Regional subnets for Kubernetes API endpoint,
     - Subnets for worker nodes,
     - Subnets for load balancers.
   - The load balancer receives a public subnet.
   - For the API endpoint and worker nodes, you can choose whether subnets will be public or private.

  👉 This method is ideal for those who want fast provisioning without needing to manually configure all resources.

### 3. Custom Create Workflow

Custom Create offers greater control and customization.

  - Allows configuring detailed cluster properties, including:
     - Existing networking resources (VCN, subnets, gateways, etc.),
     - Choice between public or private subnets,
     - Encryption with Vault keys,
     - Node pool definitions at creation time or later.
   - It's possible to create a cluster without node pools initially, and add them later.
     - This approach is recommended when you want to install Calico or another network policy provider before creating pods, avoiding rework.

  👉 This method is ideal for more complex scenarios requiring flexibility and total control.

### 4. Other Ways to Create Clusters

Besides the console, clusters can be created via:

  - CLI (Command Line Interface):
     - Offers commands to configure and manage OKE directly through the terminal.
  - API (Application Programming Interface):
     - Allows cluster creation through REST service calls.
     - Compatible with various SDKs (Java, Python, etc.).
   - Terraform Modules / Resource Manager:
     - OCI provides official Terraform modules for OKE.
     - Automate cluster configuration, reducing time and effort.
     - Can be used via Resource Manager Stack in the Console.

## 1.9 Network Resource Configuration for Custom Cluster Creation and Deployment

When creating a custom cluster in Oracle Kubernetes Engine (OKE), it's essential to correctly configure networking resources. These resources ensure connectivity, security, and efficient environment operation.

The main components include:

### 1. VCN Configuration

- Cluster foundation: The VCN (Virtual Cloud Network) needs a CIDR block wide enough (e.g., 10.0.0.0/16) to accommodate API endpoint, worker nodes, pods, and load balancers.
- Regional subnets: simplify failover between availability domains.
- DNS: enabling name resolution in the VCN is essential for communication.
- Gateways: depending on public/private subnets, Internet Gateway, NAT Gateway, or both will be needed.
- Route Tables: direct traffic to gateways as needed.

### 2. Subnet Configuration

  - Each cluster needs multiple subnets:
     - Subnet for Kubernetes API endpoint
     - Subnet for worker nodes
     - 1 or 2 subnets for load balancers (public or private)
     - Subnet for pods
     - Optional: subnet for bastion
   - The subnet CIDR blocks should not overlap the pod space.

### 3. Internet Gateway

  - Required when public subnets (worker nodes, API endpoint, load balancers) need internet access.
  - Configured in the route table with destination 0.0.0.0/0.

### 4. NAT Gateway

  - Used by private subnets that still need internet access (e.g., for updates).
  - Allows secure internet egress without exposing internal resources.
  - Added to the route table with destination 0.0.0.0/0.

### 5. Service Gateway

  - Essential for clusters with private subnets that need to access Oracle services (e.g., Object Storage).
  - Configured in the same VCN as the cluster, pointing to All region services in Oracle Services Network.
  - Route table should include rule directing service traffic to the Service Gateway.

### 6. Route Table Configuration

  - Public subnets (worker nodes, load balancers, API endpoint): route to Internet Gateway (0.0.0.0/0).
  - Private subnets: route to NAT Gateway (0.0.0.0/0) + Service Gateway (Oracle services).
  - Pods: if in private subnets with VCN-native CNI plugin, need route to NAT Gateway and Service Gateway.

### 7. DHCP Options

  - Configure DHCP with DNS type = Internet and VCN resolver.
  - Default configuration already meets most cases.

### 8. Security Rules

  - Defined in Network Security Groups (NSG) (recommended) or in Security Lists.
  - Need to ensure adequate ingress and egress rules for:
     - Kubernetes API endpoint
     - Worker nodes
     - Pods (with VCN-native networking)
     - Load balancers
     - Bastion (when applicable)
  - Rules can be summed if configured in NSG + Security Lists.

## 2.1 Accessing a Cluster Using Kubectl

Kubectl is the main command-line tool for managing Kubernetes clusters created with OCI Container Engine for Kubernetes (OKE).

### 📌 Prerequisites

- Have kubectl installed locally or use Cloud Shell, which comes with kubectl pre-configured.
- Configure the kubeconfig file, responsible for storing cluster access details.

### 📂 The kubeconfig file

- Default file: ~/.kube/config.
- Contains the necessary information to access the cluster.
- Allows managing multiple clusters through contexts.
- The current-context field defines which cluster kubectl commands will be directed to.

🔑 Important point:

The kubeconfig file includes an OCI command that dynamically generates an authentication token whenever a kubectl command is executed.

- This token is:
   - Short-lived
   - Specific to the cluster
   - Specific to each user

### ⚙️ Integration with OCI CLI profiles

- The command present in kubeconfig uses the current OCI CLI profile to generate tokens.
- If you use multiple profiles (multi-tenancy), you can specify which profile to use:

```bash

export OCI_CLI_PROFILE=<profile-name>

```


- Where <profile-name> corresponds to the name defined in the OCI CLI configuration file.

### ✅ Verifying cluster access

After correctly configuring kubeconfig:


```bash

kubectl get nodes

```

- The command should return the list of available nodes in the cluster.

### 🔐 Integration with CI/CD and MFA

- For automation with CI/CD tools, it is necessary to use Service Accounts with authentication tokens in kubeconfig.

- In environments protected with MFA (Multi-Factor Authentication):

- Update kubeconfig with extra parameters (--profile, --auth, security token).

- Configure the OCI_CLI_PROFILE environment variable for the profile verified by MFA.

Example:

```bash

export OCI_CLI_PROFILE=<mfa-profile>

```

#2. Accessing a Cluster Using Cloud Shell and Local Terminal

To manage a Kubernetes cluster in OCI (OKE), we use kubectl, which needs to be configured to connect to the correct cluster via the kubeconfig file. There are two main ways to access it: Cloud Shell and Local Shell.

### ☁️ 1. Cloud Shell Access

- If the cluster's Kubernetes API endpoint has a public IP address, it can be accessed via Cloud Shell.

- In the OKE Console, click on Access Cluster.

- A window will appear with the exact command to configure the kubeconfig file.

- If a kubeconfig file already exists in the default location, the new cluster information will be added as a new context.

- If you want to save the kubeconfig in another location or with a different name, you need to configure the KUBECONFIG environment variable pointing to that file.

- To validate access:

```bash

kubectl get nodes

```

→ Must list the cluster nodes.

### 💻 2. Local Terminal Access

- If the Kubernetes API endpoint does not have a public IP address, it is still possible to access it locally, provided your network is peered with the cluster's VCN.

- Main steps:

    - Generate an API Signing Key pair and register the public key in the user's OCI Console.

    - Install and configure the OCI CLI, which will be used to interact with the cluster.

    - Ensure that kubectl is installed on your machine and that its version is compatible with the Kubernetes version in the control plane.

    - Configure the kubeconfig file using the OCI CLI, saving it in the default directory (~/.kube/config) or specifying another path via the KUBECONFIG variable.

- To validate access:

```bash

kubectl version
kubectl get nodes

```

- kubectl version → shows the local kubectl version and the Kubernetes version on the control plane.
   - kubectl get nodes → returns the cluster nodes.

### ✅ Summary:

- Cloud Shell → simplified access when the cluster has a public IP.
- Local Terminal → requires additional configuration (API keys + OCI CLI + kubeconfig), but allows access even without a public IP, as long as the network is connected to the cluster's VCN.

## 2.2 Connecting to Managed Nodes Using SSH

During a Kubernetes cluster's lifecycle, you may need to access worker nodes for tasks such as maintenance, configuration inspection, log collection, or troubleshooting. This access should be enabled when needed and disabled after use, ensuring security.

SSH access can be done through Cloud Shell or local terminal, but brings additional risks as it exposes worker nodes to external connections.

### 🔑 Prerequisites

- If an SSH public key was provided during managed node pool creation, it's already installed on all worker nodes in that pool.
- Only worker nodes can be accessed via SSH (virtual nodes do not allow SSH).

### 🌐 1. Worker Nodes in Public Subnet

- Before connecting, you need to create an ingress rule in the Network Security Group (NSG) or Security List of the subnet:
   - Allow SSH (port 22).
   - Rule scope: 0.0.0.0/0 (allowing access from any source).
- Obtaining the worker node's public IP:
   - Via command:

```bash

     kubectl get nodes -o wide

```

    - Or via the OKE Console → Node Pool → Nodes.

- Connection via SSH from a Unix/Linux system:

```bash

ssh opc@<node_IP_address>

```

- If the private key is not located in ~/.ssh/id_rsa, use the -i option:

```bash

ssh -i /caminho/para/minha_chave opc@<node_IP_address>

```

- Alternatively, the private key can be configured in the SSH configuration file (~/.ssh/config or /etc/ssh/ssh_config):

```bash

Host mynode
    HostName <node_IP_address>
    User opc
    IdentityFile /caminho/para/minha_chave

```

- Correct permissions for the private key:

```bash

chmod 600 /caminho/para/minha_chave

```

### 🔒 2. Worker Nodes in Private Subnet

- These nodes only have private IPs, accessible only within the VCN.
- Access methods:
   - Cloud Shell private access, connecting without exposing nodes to the internet.
   - OCI Bastion Service (recommended by Oracle), which creates a secure layer for external connections.

### ✅ Summary

- Public Subnet → direct SSH access with public IP (subject to security rules).
- Private Subnet → restricted access; recommended to use OCI Bastion Service or Cloud Shell Private Access.

Always protect the private key and apply correct permissions.

## 2.3 Configuring a Bastion for Cluster Access – Part I

### 📌 Why Use Bastion?

- To perform operations on the cluster with kubectl or access worker nodes, you need access to the Kubernetes API endpoint.
- When the endpoint and nodes are in private subnets, security rules may prevent direct access.
- OCI Bastion Service solves this by providing a secure, controlled, and audited gateway to access resources in the VCN.

### 🔑 What is OCI Bastion Service?

- Deploys a bastion host within the VCN, functioning as an intermediary for SSH connections.
- Allows secure access to:
   - Compute Instances
   - OKE Clusters (API Endpoint and Worker Nodes)
   - Databases
- Supports Private Endpoints, ensuring resources in private subnets are securely accessible.
- Has granular access controls, allowing only authorized users to use the bastion.

### 👥 Responsibilities

- VCN Administrator
   - Creation of VCN, subnets, and security rules (for the cluster and for the bastion).

- Cluster Administrator
  - Creation and management of the bastion.
  - Configuration of access to Kubernetes API endpoint and worker nodes.
  - Creation of bastion sessions.

- Cluster User
  - Creation of bastion sessions to access the Cluster API endpoint.

⚠️ IAM Policies are fundamental to allow each group to perform their operations.

### 🔐 IAM Policies – Examples

- Security Admins (manage the bastion):
  - manage bastion-family
  - manage virtual-network-family
  - read instance-family
  - read instance-agent-plugins
  - inspect work-requests

- Bastion Users (create and use sessions):
  - use bastions in tenancy
  - read instances
  - read vcn
  - manage bastion-session
  - read subnets
  - read instance-agent-plugins
  - read vnic-attachments
  - read vnics

- Fine-grained policies (e.g., restricted access to a host with a specific user):
  - Example: restrict session to OS user (session_username) on a target compute instance.

- Security Auditors (read-only):
  - read bastion-family
  - inspect tenancy

### ⚙️ Network Configuration

- Create a private subnet for the bastion in the same VCN as the cluster.
- Add security rules:
   - Egress → TCP/6443 from bastion to Kubernetes API endpoint subnet.
   - Ingress → TCP/6443 in API endpoint subnet to allow traffic from bastion.
- This ensures communication between bastion and Kubernetes API endpoint.

### 🛠️ Cluster Administrator Steps

- Create a bastion in OCI Console.
- Define properties:
  - CIDR Block Allow List (e.g., 0.0.0.0/0 or restricted IP ranges).
- Share the bastion OCID with cluster users.
- Configure IAM Policies to limit accessible resources (e.g., only API endpoint, no SSH access to worker nodes).

### 📄 Example Policy for Cluster Users

Allows creating, connecting, and terminating bastion sessions to access the Kubernetes API endpoint on port 6443:

```text

Allow group cluster-users to manage bastion-session in compartment ABC 
where target.subnet.id = 'ocid1.subnet.oc1..xxxxx' 
and target.port = 6443

```

### 👩‍💻 Cluster User Steps

- Create the kubeconfig file for the cluster (via OCI CLI).
- Edit the kubeconfig → update the server: line with IP and port (6443).
- Create a bastion session (via Console or CLI).
- Get the SSH Tunnel command (includes private key, local port, session IP and port).
- Execute the SSH Tunnel command in local terminal or Cloud Shell.

➡️ From there, kubectl commands can be executed until the session times out.

### ✅ Summary

- OCI Bastion Service ensures secure access to API endpoint and worker nodes in private subnets.
- Administrators configure network, policies, and bastion.
- Users create secure sessions via bastion to operate on the cluster with kubectl.

## 2.4 Configuring a Bastion for Cluster Access – Part II

### 📌 Context

In this second part, the focus is on enabling SSH access to cluster worker nodes through OCI Bastion Service.
While the first part covered access to the Kubernetes API endpoint, we'll now see how to configure the bastion to allow direct node management.

### 👥 Responsibilities and Steps

#### 🔹 VCN Administrator

Responsible for configuring the network so the bastion can mediate SSH connections to worker nodes.

Steps:

- Create a subnet for the bastion within the same VCN as the cluster.

  - If a subnet is already configured for bastion access to the API endpoint, it can be reused.

- Configure security rules:

  - Egress Rule (TCP/22) → Allow traffic from bastion subnet to worker node subnet (SSH).
  - Ingress Rule (TCP/22) → Allow incoming traffic in worker node subnet from the bastion.

#### 🔹 Cluster Administrator

Responsible for enabling nodes and creating the bastion.

Steps:

- Enable bastion agent on worker node (via Console).
  - Wait up to 10 minutes for the plugin to activate.
  - Confirm Bastion Plugin status is Running before proceeding.

- Create the bastion:
  - Define name, VCN, subnet and CIDR Block Allow List.
  - Share the bastion OCID with cluster users.

- Configure IAM Policies so users have permission to create sessions and use the bastion.
  - If necessary, restrict permissions to limit access scope to resources.

#### 🔹 Cluster User

Responsible for starting bastion sessions and performing SSH access.

Steps:

- Create bastion session (via Console or CLI).
  - Session will be linked to the bastion and target worker node.

- Get the SSH Tunnel command (Console or CLI).
  - The command includes parameters like private key, destination address and port (22).

- Execute the SSH Tunnel command:
  - Can be run on local workstation or Cloud Shell.
  - If needed, replace the private key in the command with the correct path to the .pem file used.

- After establishing the tunnel, the user will have direct SSH access to the worker node, valid until session timeout.

### ✅ Benefits

- The bastion acts as a secure intermediary for SSH.
- Allows auditing and access control to worker nodes.
- Ensures only authorized users can interact with nodes, reducing infrastructure exposure.

### 📌 Final Summary

- VCN Admin → Configures network and security rules.
- Cluster Admin → Activates bastion agent, creates bastion and defines IAM policies.
- Cluster User → Creates session, executes SSH Tunnel and accesses worker nodes.


# 3. Working with Virtual Nodes in OKE 

## 3.1 Comparing Virtual Nodes with Managed Nodes

When creating a node pool in Oracle Container Engine for Kubernetes (OKE), you can choose between Managed Nodes or Virtual Nodes. Although both support running containerized applications, there are important differences in terms of management, scalability, networking, and costs.

### ⚙️ 1. Management Approach

- Managed Nodes
   - Users are responsible for node management.
   - Control over configurations, Kubernetes upgrades, and cluster capacity management.
   - Available in both basic clusters and enhanced clusters.

- Virtual Nodes
   - Serverless experience: OCI manages Kubernetes upgrades and security patches.
   - Available only in enhanced clusters.
   - User focuses only on applications, not infrastructure.

### 🖥️ 2. Resource Allocation

- Managed Nodes
   - Resource allocation at node pool level.
   - User defines CPU and memory for nodes.

- Virtual Nodes
   - Allocation at pod level.
   - User defines requests and limits directly in pod specification.

### 🔀 3. Load Balancing

- Managed Nodes
   - Load balancing between worker nodes.
   - Load Balancer security rules must be manually configured.

- Virtual Nodes
   - Load balancing between pods (not between nodes).
   - Traffic is distributed to pod IP addresses.
   - Syntax: pod-ip:nodeport (vs. node-ip:nodeport).

### 🌐 4. Pod Networking

- Managed Nodes
   - Support for VCN-Native Pod Networking and Flannel CNI Plugin.

- Virtual Nodes
   - Only VCN-Native Pod Networking is supported.
   - Each virtual node has only 1 VNIC.
   - IPs are not pre-allocated before pod creation.
   - Need to configure NAT Gateway and Service Gateway in subnet route tables.

### 📈 5. Scaling

- Managed Nodes
   - User manually adjusts cluster capacity (number of nodes and pools).
   - Support for autoscaling for nodes and pods.

- Virtual Nodes
   - Automatic scalability managed by OCI.
   - Each virtual node supports up to 500 pods.
   - Possibility to increase pools or number of virtual nodes as needed.

### 💰 6. Pricing

- Managed Nodes
   - Billing based on provisioned compute instances (nodes).

- Virtual Nodes
   - Billing based on exact resource consumption per pod (CPU and memory).

### ✅ Summary

Management Approach → How the cluster manages virtual nodes.
In Virtual Nodes, the provider (e.g., OCI Virtual Node Pool) manages the infrastructure, you don't need to manage individual VMs.

Resource Allocation → How CPU/memory are provisioned.
In Virtual Nodes, resources are allocated on-demand for pods, without you having to "pre-reserve" capacity as you would with a physical node/VM.

Load Balancing → How to distribute loads between pods running on virtual nodes.
Kubernetes continues using Services and Ingress, but the backend can be virtual nodes with elastic scalability.

Pod Networking → How pods in Virtual Nodes connect with each other and with external services.
Typically use CNI plugin (Container Networking Interface) integrated with the cloud, so each pod gets an IP from VCN/Subnet.

Scaling → Virtual Nodes allow elastic autoscaling, because there's no fixed VM limit; pods can be scheduled on-demand without waiting for physical node provisioning.

## 3.2 Prerequisites for Configuring Cluster with Virtual Nodes

Creating clusters with Virtual Nodes in Oracle Kubernetes Engine requires attention to three main areas: IAM policies, node pool configuration, and network structure. Below are the detailed requirements:

### 🔐 1. Required IAM Policies

✅ For all users (administrators and non-administrators)

It's necessary to create a policy in the root compartment that authorizes the Container Engine for Kubernetes service to create container instances with VNICs connected to VCN subnets.

- This policy is mandatory for virtual nodes to be properly provisioned.

### 👤 For non-administrator users

In addition to the global policy, non-administrator users need specific permissions to:

- Manage virtual node pools
- Read virtual network family resources
- Manage VNICs in the compartment

### ⚙️ 2. Virtual Node Pool Configuration

When creating a cluster with virtual nodes, you must configure a Virtual Node Pool with the following parameters:

- Number of virtual nodes: defines how many nodes will be created
- Availability domains: distribute nodes to ensure high availability
- Regional subnets: recommended for better performance
- Pod Shape: defines processor type and resources for pods
- Resource specification: CPU and memory must be declared in the pod manifest

Accurate resource definition ensures optimal performance for your applications.

### 🌐 3. Network Configuration

- 🔸 Pod-to-Pod Communication
   - Uses VCN-native pod networking
   - Requires a private regional subnet to host pods
   - Oracle recommends that the pod subnet and virtual node subnet be the same

- 🔸 Network Security
   - Use Network Security Groups (NSGs) to control access to pod subnet
   - It's possible to associate up to 5 NSGs per pool
   - NSGs are recommended instead of Security Lists

- 🔸 Virtual Node Communication
   - Configure a private regional subnet or AD-specific subnet
   - This subnet should be different from the Load Balancer subnet
   - Ideally, it should be the same subnet used by pods

### ✅ Conclusion

To configure a cluster with virtual nodes in OKE, you need:

- Define appropriate IAM policies
- Create and configure a Virtual Node Pool with precise parameters
- Plan the network with well-defined private subnets and NSGs

## 3.3 Management of Virtual Nodes and Pools and Resource Allocation

This topic covers essential tasks for creating, managing, and adjusting virtual node pools in Oracle Kubernetes Engine (OKE), plus explains how resource allocation (CPU, memory, and storage) works for pods running on these nodes.

### 🧩 Virtual Node Pool Management

- 🔹 Creation and Listing
   - Virtual Node Pools are created exclusively in enhanced clusters.
   - Can be created via Console, CLI, or API.
   - In pool listings, they are identified as "virtual" in the Node Type column.
   - To view details, access the clusters page, click the cluster name, and navigate to resources → Node Pools → Virtual Nodes.

- 🔹 Update

You can:

- Change pool name for better organization
- Dynamically adjust the number of virtual nodes according to workload
- Configure distribution across availability domains (AD) and fault domains
- Customize:
   - Node communication subnet
   - Pod subnet
   - Network Security Groups (NSGs)
   - Labels and Taints for scheduling control

- 🔹 Deletion
   - Node pool deletion is permanent and irreversible.
   - It's recommended to apply cordon (prevents new pods) and drain (relocates existing pods) commands before deletion to avoid interruptions.

### 🧠 Virtual Node Management

   - Virtual nodes are automatically created when configuring a Virtual Node Pool.
   - Can be listed and managed via Console, CLI, or API.
   - To get details of a specific node, go to cluster → Node Pools → Virtual Nodes → select the desired node.

### 📊 Resource Allocation for Pods

- 🔹 CPU and Memory
   - Allocation is done per pod, not per node.
   - Allocation rules:
      - If only limit is defined → OKE uses the limit value
      - If only request is defined → OKE uses the request value
      - If both are defined → OKE uses the limit value
      - If neither is defined → OKE uses 0.125 OCPU and 0.5 GB per container

It's recommended to define request = limit to ensure predictability and efficiency.

- 🔹 Maximum Capacity
   - Depends on Virtual Node Pool shape.
   - Example: Standard.E3.Flex and Standard.E4.Flex → up to 64 cores / 128 vCPUs

### 🌐 Network and Storage

- 🔸 Network Bandwidth
   - Proportional to number of OCPUs: 1 Gbps per OCPU
   - Limits:
      - Minimum: 1 Gbps
      - Maximum: 40 Gbps

- 🔸 Storage
   - Each pod receives 15 GB for container root filesystem
   - Part is used by container images
   - The remainder can be used as application temporary storage


# 4. Working with Self‐Managed Nodes 

## 4.1 Self-managed node overview and prerequisites

In Oracle Kubernetes Engine (OKE), a self-managed node is essentially a worker node that you create and host manually in a compute instance or instance pool within the OCI Compute service.

Unlike managed nodes or virtual nodes, self-managed nodes are not automatically grouped into node pools. Therefore, they are also known as BYON – Bring Your Own Nodes.
If you need to simplify the administration of multiple self-managed nodes, you can use Compute Instance Pool to manage these nodes collectively.

### ✅ Use Cases

Self-managed nodes bring benefits for specific situations, such as:

- Specialized workloads: allow configuring compute instances with shapes and image combinations that are not available in managed or virtual nodes.
   - E.g.: GPU shapes for hardware-accelerated workloads.
   - E.g.: High-frequency CPUs for high-performance computing.

- Full configuration control: offer freedom to customize each instance according to workload requirements.
- High-performance cluster networks: ideal for OCI Cluster Networks, which provide high bandwidth and low latency with RDMA.
- Complex distributed tasks: using instance pools, you can create efficient infrastructure for large-scale distributed workloads.

### 🔑 Prerequisites

Before integrating a self-managed node into an OKE cluster, it's important to observe two main points:

1. Cluster Requirements:
   - The cluster must be an Enhanced Cluster type.
   - You must use the Flannel CNI Plugin for pod networking (VCN-Native is not supported).
   - The control plane must be running Kubernetes v1.25 or higher.
   - The version difference between the control plane's Kubernetes and worker nodes' Kubernetes cannot exceed two minor versions (version skew).

2. Image Requirements:
   - Use Oracle Linux 7.x or Oracle Linux 8.x images.
   - The image must have a release date equal to or later than 03/28/2023.
   - You need to obtain the correct image OCID (e.g., OKE Worker Node Oracle Linux 7.x or 8.x).
   - The Kubernetes version in the image needs to be aligned with Kubernetes version skew policy (compatibility is not automatically verified by OKE).


# 5. Managing deployments in Kubernetes

## 5.1 Pulling images from registry during deployment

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

## 5.2 Supported labels for different use cases - I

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

## 5.3 OCI Service Operator for Kubernetes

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

## 5.4 Managing Ingress Controllers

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

## 5.5 Running applications on ARM-based nodes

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

## 5.6 Running applications on GPU nodes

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


# 6. Configuring Storage for Kubernetes Clusters in OKE 

## 6.1 Configuring Storage for Kubernetes Clusters

### 🌐 Overview

In Kubernetes, containers use the root filesystem by default. However, this space is ephemeral: when the container is deleted or recreated, all data is lost.

To solve this, we use the concept of persistent volumes (PVs), which ensure that stored information survives the container's lifespan.

### 🛡️ Persistent Volumes (PV)

- Represent stable and durable storage space, independent of pod or container existence.
- Keep data accessible even if pods are destroyed or recreated.

### 📥 Persistent Volume Claim (PVC)

- The way users or applications request storage within the cluster.
- Functions as a "space request" that Kubernetes fulfills by binding the PVC to an available PV.
- Abstracts storage complexity, making it easier for developers to consume.

### 🧩 Storage Classes

- Allow dynamic creation of persistent volumes.
- Each storage class defines a "provisioning profile" (e.g., disk type, performance, replication).
- Automate the process, eliminating manual volume configuration.

### ☁️ Storage Options in OCI

In Oracle Cloud Infrastructure (OCI), we have two main options for configuring persistent volumes in Kubernetes clusters (OKE):

1. OCI Block Volume Service
   - Offers block volumes that can be attached to pods.
   - Ideal for scenarios requiring high performance and low-level storage.

2. OCI File Storage Service (FSS)
   - Provides fully managed file systems, accessible by multiple pods.
   - Suitable for shared workloads requiring simultaneous access.

### 🔄 Provisioning Flow

- Create a PVC within the Kubernetes cluster.
- Kubernetes searches for a compatible PV or creates one dynamically based on the configured storage class.
- The PVC is bound to the PV, ensuring pods can access persistent storage.
- OCI provides the block or file resources as specified.

## 6.2 Provisioning PVCs in Block Volume Service

### 🔎 Overview

OCI Block Volume Service provides durable, high-performance storage that can be consumed by pods through PersistentVolumeClaims (PVCs).

This process ensures Kubernetes workloads have persistent volumes connected efficiently and securely.

### 🔌 Connectivity and Plugins

To integrate Block Volume Service with Kubernetes, two plugins are available:

- CSI Volume Plugin (recommended)
   - Constantly developed and evolving.
   - Default StorageClass for clusters from Kubernetes version 1.24 (oci-bv).

- FlexVolume Plugin (legacy)
   - Associated StorageClass: oci.
   - Maintained for compatibility, but not recommended for new clusters.

### 🔐 Policies and Permissions

When the cluster is in a different compartment than the worker nodes, additional permissions are required:

- Grant permission for the cluster type to manage volumes.
- Grant permission for the cluster type to manage volume attachments.

These policies ensure worker nodes can access Block Volume Service volumes.

### 📏 Size and Expansion

- Minimum 50GB: any request below this value is rounded up to 50GB.
- PVC expansion: enabled by adding allowVolumeExpansion: true field in the StorageClass definition.
- Tags: can be defined during cluster creation to facilitate organization, grouping, and metadata annotations.

### 📝 Example PVC Manifest

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mynginxclaim
spec:
  storageClassName: oci-bv
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
```

- apiVersion: Kubernetes API version (v1).
- kind: resource type, here PersistentVolumeClaim.
- metadata: PVC information (e.g., name).
- spec: desired state of the PVC:
   - storageClassName: oci-bv (CSI).
   - accessModes: ReadWriteOnce → read/write by a single node.
   - resources.requests.storage: requested capacity (50Gi).

### ⚡ Creation and Verification Commands

- Criar PVC:
```bash
kubectl create -f pvc.yaml
```

- Verificar status do PVC:
```bash
kubectl get pvc
```

### 🧩 Usage in Pods

Once created, the PVC can be consumed in pods, for example:

- Declaring the volume in the pod.
- Associating the volume with the PVC (mynginxclaim).
- Mounting it to a path (mountPath) inside the container.

This mechanism ensures storage is provisioned on demand, avoiding resource waste.

## 6.3 Expanding a Block Volume

### 🔎 Overview

In Container Engine for Kubernetes (OKE), you can dynamically increase the size of a block volume using the CSI Volume Plugin (blockvolume.csi.oraclecloud.com), without generating downtime for pods using that volume.

### ⚙️ Prerequisites and Support

- Kubernetes 1.19 or higher.
- The oci-bv StorageClass (default for CSI plugin) comes pre-configured with allowVolumeExpansion: true.
- Only expansion is allowed → you cannot reduce (shrink) the size of a volume.
- Best practice: create a backup before performing expansion.

### 📝 StorageClass Configuration

To enable expansion in a custom StorageClass, you need to include:


```yaml
allowVolumeExpansion: true
```

The default oci-bv already has this field configured.

### 🔧 Expansion Process

1. Edit PVC:
   - In the PVC manifest, within resources.requests.storage, update the value to the new size.
   - Example: from 100Gi → 200Gi.

2. Apply changes:


```bash
kubectl apply -f pvc.yaml
```


3. Wait for rescan:
   - The worker node's operating system performs a disk rescan (may take a few minutes).
   - The new size becomes automatically available to pods, without needing to restart.

4. Confirm expansion:

```bash
kubectl get pvc <nome_pvc> -o yaml
```

### 📌 Important Points

- Expansion is dynamic and without downtime.
- You cannot reduce the size of a volume (only increase).
- Backups are recommended before the operation.
- The functionality depends on the cluster version (Kubernetes ≥ 1.19).

## 6.4 Specifying Block Volume Performance

### 🔎 Overview

In OCI Block Volume Service, volumes can be configured with different performance levels, defined in Volume Performance Units (VPUs). This configuration allows adjusting cost and performance according to the application's I/O (Input/Output) requirements.

### 🎯 Performance Levels

- 0 VPUs → Low cost (lower performance).
- 10 VPUs → Balanced (Balanced Performance, default configuration).
- 20 VPUs → High performance, indicated for workloads requiring higher IOPS rate and lower latency.

⚠️ Values other than 0, 10, and 20 are not supported.

### 📝 Configuration in StorageClass

Performance definition is done in the StorageClass used by the CSI Volume Plugin (blockvolume.csi.oraclecloud.com).

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: oci-high
provisioner: blockvolume.csi.oraclecloud.com
parameters:
  vpusPerGB: "20"
allowVolumeExpansion: true
```

In this case, `oci-high` defines a volume with 20 VPUs (high performance).

## 📦 Provisioning a PVC

To create a PersistentVolumeClaim (PVC) using this StorageClass:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: oci-pvc-high
spec:
  storageClassName: oci-high
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
```

- The PVC references oci-high, ensuring the created volume will be provisioned with 20 VPUs.
- After creation, this PVC can be used in pods or other Kubernetes objects.

### ⚠️ Limitations

- The performance level cannot be changed after PVC creation.
    - If you need to change performance, you must create a new StorageClass with the desired VPUs and then provision a new PVC.
- Once provisioned, the volume is tied to the performance defined at creation time.

## 6.5 Specifying File System Types for Block Volumes

Block volumes in OCI Block Volume Service offer flexibility in choosing the file system, allowing you to adjust configuration according to application type and workload.

### Available File System Types

- ext3
    - Includes built-in journaling, offering greater reliability and availability.
    - Eliminates the need for consistency checks after power failures or unexpected shutdowns.
    - Suitable for applications focused on single read/write threads handling small files.

- ext4 (default on block volumes)
   - Evolution of ext3, with additional features such as:
       - Extents (contiguous allocation of physical blocks).
       - Pre-allocation to optimize storage usage.
       - Delayed allocation for better performance.
       - Faster file system checking.
       - More robust journaling.
   - It's the default configured file system and suitable for a wide variety of workloads.
- XFS
   - Known for high performance in journaling.
   - Advanced support for large files and file system sizes.
   - Highly scalable for multiple I/O threads.
   - Suitable for applications processing multiple read/write threads and large files.

### How to specify the file system type

- When creating a Persistent Volume Claim (PVC) using the CSI volume plugin (blockvolume.csi.oraclecloud.com), the user can define the file system type in the Storage Class.
- Use the parameter:

```bash
    csi.storage.k8s.io/fstype
```

- ext3 for ext3.
   - xfs for XFS.
   - If not specified, the default will be ext4.

### Creation Flow

1. Create a Storage Class with fstype defined (e.g., oci-bv-ext3).
2. Create the PVC referencing this Storage Class.
3. Create a Pod that references the PVC to use the volume.

### Important Note

- Once the file system is defined for the volume associated with a PVC, it cannot be changed later.
- To change the type, you must create a new Storage Class and a new PVC with the desired configuration.

## 6.6 Provisioning PVCs in File Storage Service

OCI File Storage Service (FSS) is a durable, scalable, distributed, enterprise-grade network file system. Integration with Kubernetes clusters is done through the CSI volume plugin, ensuring robust and efficient connection.

### Provisioning Scenarios

- Creating a new file system (dynamic with CSI):
   - Define and create a Storage Class.
   - (Optional) Specify the OCID of an existing mount target.
   - Define and create a PVC based on the Storage Class.
   - CSI automatically creates a new file system in the File Storage Service, along with the corresponding Persistent Volume (PV).

- Connecting to an existing file system (manual):
   - Manually create a File System and a Mount Target in the File Storage Service.
   - Define and create a Persistent Volume (PV) referencing this file system.
   - Create a PVC that binds to the PV.
   - Container Engine for Kubernetes automatically binds the PVC to the PV.

### Best Practices and Observations

- Resources created by CSI (such as file systems and mount targets) receive names starting with csi-fss- for easy identification.
- Do not manually modify resources created by CSI in the OCI console, as external changes are not synchronized with the cluster.
- When deleting a PVC created via CSI, the plugin automatically removes the associated file system, PV, and mount target.
- **Minimum Kubernetes versions:**
   - Dynamic file system creation: Kubernetes 1.22+.
   - Connection to existing systems: Kubernetes 1.18+.


# 7. Administering and Managing OKE Clusters 


## 7.1 Managing Worker Node Capacity Types

In Container Engine for Kubernetes (OKE), the capacity type chosen for worker nodes directly impacts workload availability and execution costs. There are three main options:

### Capacity Types

- On-Demand Capacity:
   - Default option.
   - Pay-per-second usage.
   - No capacity guarantee for very large workloads.

- Reserved Capacity:
   - Advance capacity reservation to ensure availability.
   - Ideal for critical events or demand peaks.
   - Reservation considers instance type, availability domain, and fault domain.
   - Instances launched against the reservation return capacity when terminated.
   - Possibility of multiple availability domains in a node pool using different reservations.
   - Changes to worker node properties only affect newly created nodes.

- Preemptible Capacity:
   - Most economical option, aimed at transient or fault-tolerant workloads.
   - Instances function like regular ones but can be terminated at any time when capacity is needed elsewhere.
   - OKE handles safe pod removal and tries to automatically replace preemptible nodes.
   - Instances receive automatic labels and taints:
   - oci.oraclecloud.com/oke-is-preemptible=true → control over pod scheduling.
   - Can configure whether boot volume should be permanently deleted after termination.
   - Limitations and compatibilities need to be considered.

### Required IAM Policies

To use capacity reservations, you need to configure permissions:

- Allow user groups to use reservations:
   - allow group <group_name> to use compute-capacity-reservations in <compartment/tenancy>

- Allow OKE service to use capacity reservations:
   - allow service OKE to use compute-capacity-reservations in tenancy
   - This policy must be configured at root level.

### Summary

The choice of worker node capacity type in OKE is strategic for balancing cost and availability:

- On-demand → flexibility.
- Reserved → capacity guarantee.
- Preemptible → economy for fault-tolerant workloads.

## 7.2 Using Custom Cloud-init Startup Scripts to Configure Managed Nodes

### 📌 Overview

Cloud-init is the industry standard for cloud instance initialization, widely supported by providers like Oracle Cloud Infrastructure (OCI). It allows automated system provisioning in both private cloud environments and bare metal installations.

In the context of Container Engine for Kubernetes (OKE), cloud-init is essential for configuring compute instances hosting managed nodes. Each instance receives a default startup script, executed at first boot, containing critical logic provided by OKE to ensure seamless integration with the Kubernetes environment.

### ✏️ Startup Script Customization

You can customize the default script by adding your own logic before or after the logic provided by OKE. This customization allows:

- Configuring SELinux policies for security and compliance.
- Disassociating ephemeral public IPs and assigning reserved public IPs.
- Configuring corporate or custom proxies.
- Installing mandatory antivirus and other security tools.

⚠️ Important: Do not modify the default OKE logic, only add your complementary logic.

### 🧰 Customization Methods

You can apply custom scripts when:

- Creating a new cluster
- Creating or modifying node pools

And you can do this via:

- Console
- CLI
- API

### 🔐 Example: Configuring SELinux with Cloud-init

SELinux is a robust security layer for Linux, allowing definition of resource access rules. It can operate in:

- Permissive mode: logs events without applying restrictions.
- Enforcing mode: blocks actions violating the policy.

By default, managed nodes use permissive mode. To activate enforcing mode, you can include specific lines below the default script in cloud-init, ensuring SELinux applies the defined security rules.

### ✅ Benefits

- Enhanced security with SELinux and antivirus
- Network control via proxies and reserved IPs
- Total flexibility in managed node configuration
- Corporate compliance with specific policies

## 7.3 Overview of Kubernetes Metrics Server

### 🧠 What is Metrics Server?

Kubernetes Metrics Server is the component responsible for aggregating resource usage data (CPU, memory) from each worker node through kubelet. This data is exposed via the Kubernetes Metrics API, allowing other cluster components to make decisions based on real-time metrics.

### 🔗 Integration with Autoscaling Add-ons

Metrics Server is essential for the operation of automatic scaling mechanisms:

- Horizontal Pod Autoscaler (HPA)
Dynamically adjusts the number of pods in a deployment based on resource usage, ensuring efficiency and performance.

- Vertical Pod Autoscaler (VPA)
Optimizes CPU/memory request and limit values of containers, based on collected metrics, improving resource allocation.

### ⚙️ Main Characteristics

- Versatility: Compatible with managed node pools and virtual node pools, offering flexibility in cluster architecture.
- Focus on autoscaling:
   - Specifically designed for automatic scaling.
   - Not recommended as primary source for monitoring solutions or metric export to external tools.

### ✅ Conclusion

Metrics Server is a critical component for modern Kubernetes environments, especially in Oracle Cloud Infrastructure (OCI) clusters where scalability and efficient resource usage are essential. While it doesn't replace observability tools like Prometheus, it's indispensable for enabling HPA and VPA with reliable data.

## 7.4 Horizontal Pod Autoscaler in Kubernetes

### 📌 Overview

Horizontal Pod Autoscaler (HPA) is a powerful Kubernetes tool that allows automatically scaling the number of pods in a cluster based on resource usage metrics. It's essential to ensure applications dynamically adjust to demand, maintaining performance and efficiency.

### 📊 Metrics Source

To function properly, HPA depends on a metrics source, such as Kubernetes Metrics Server, which collects CPU, memory, and other resource usage data directly from worker nodes.

### ⚙️ Resources and Functionality

- Dynamic scalability of:
   - Deployments
   - ReplicaSets
   - ReplicationControllers
   - StatefulSets

- Based on metrics like:
   - CPU utilization
   - Memory utilization
   - Custom metrics (via metrics API extensions)

- Target configuration:
   - You can define target resource usage percentages to guide scaling behavior.

### 🧩 Flexibility

- Compatible with:
   - Managed node pools
   - Virtual node pools

- Manual scaling also possible:
   - Updating manifest files directly
   - Without depending on HPA

### ⚠️ Considerations

- HPA is focused on scalability automation but doesn't replace monitoring tools.
- For complete observability, using solutions like Prometheus and Grafana together is recommended.

### ✅ Conclusion

Horizontal Pod Autoscaler is a versatile and efficient solution for intelligently and automatically scaling Kubernetes applications. It integrates perfectly with Container Engine for Kubernetes (OKE), offering refined control over resource usage and application resilience.

## 7.5 Vertical Pod Autoscaler in Kubernetes

### 📌 Overview

Vertical Pod Autoscaler automates the adjustment of CPU and memory requests and limits for containers in pods of a Deployment, StatefulSet, or ReplicaSet. Its goal is to ensure each pod has exactly the amount of resources needed, no more, no less.

### 🔍 Main Components

- Recommender\
Monitors current and historical resource consumption, generating recommended CPU and memory request values.

- Updater\
Identifies pods whose resources are misaligned with recommendations, deletes these pods and recreates them with new request values.

- Admission\
Plugin Intercepts new pod creation by controllers and automatically inserts correct request values before they are scheduled.

### ⚙️ How It Works

- Analyzes actual CPU and memory usage of containers.
- Scale down: reduces requests of pods requesting excessive resources.
- Scale up: increases requests of under-provisioned pods.
- Maintains defined ratio between requests and limits, respecting initial container configurations.

### 🛠️ Configuration

To enable VPA, you need:

1. Install a metrics source in the cluster (for example, Kubernetes Metrics Server).
2. Apply a VerticalPodAutoscaler Custom Resource Definition (CRD), specifying:
   - Target pods (by label selector).
   - Update policies (when and how to apply recommendations).
3. Adjust optional parameters, like operation mode (Off, Auto, Initial) and update intervals.

### 🎯 Benefits

- Resource optimization: avoids under or over-provisioning.
- Cost efficiency: reduces need for node over-provisioning.
- Automatic maintenance: no manual intervention to requeue pods.
- Better performance: containers with adequate resources have lower latency and more stability.

## 7.6 Updating Cluster to Newer Kubernetes Versions

### 🧠 Overview

When creating a cluster in Container Engine for Kubernetes (OKE), you choose the Kubernetes version for both control plane nodes and worker nodes. Each node pool can operate on its own version, and within the same pool nodes can also have different versions, respecting compatibility rules.

### 🔢 Versioning Format

Kubernetes adopts the x.y.z version format:

- x: major release (breaking compatibility)
- y: minor release (new features and improvements)
- z: patch release (bug fixes)

Example: 1.27.2 indicates major 1, minor 27, and patch 2.

### ⚖️ Version Skew Policy

Kubernetes allows worker nodes to be behind the control plane, as long as they don't exceed the maximum difference limit:

- Up to two minor versions behind for releases prior to 1.28
- Up to three minor versions behind starting from 1.28

If the difference is greater or if the worker node is on a version higher than the control plane, communication becomes incompatible.

### 🔄 Updating Control Plane Nodes

1. Initiate the upgrade process through OKE, selecting the new Kubernetes version.
2. The service applies the update in an orchestrated and automatic manner across all control plane nodes.
3. Thanks to high availability, there's no noticeable downtime in applications during the upgrade.

### 🛠️ Updating Worker Nodes

After control plane success, you can:

- Create new node pools already on the updated version.
- Update existing pools, as long as the version still follows the skew policy.
- Maintain legacy pools until they reach compatibility, without impacting the cluster.

### ✅ Summary and Best Practices

- Plan upgrades respecting the skew policy to avoid incompatibilities.
- Always prioritize control plane upgrade before worker nodes.
- Leverage multiple node pool capability to migrate workloads gradually.
- Validate application functionality and adjust resource limits after each upgrade.

## 7.7 Configuring DNS Server for Kubernetes Clusters

### 🌐 Overview

Every Kubernetes cluster includes a built-in DNS server for name resolution. Until version 1.14, the default was kube-dns; from 1.14 onwards, CoreDNS becomes the default DNS in clusters created by Container Engine for Kubernetes (OKE). In basic clusters, CoreDNS customizations may be removed during internal updates, while in enhanced clusters they persist.

### ⚙️ CoreDNS in Cluster

CoreDNS runs as a Deployment with replicas (default 3), in the kube-system namespace. It depends on a Service to expose DNS queries to the cluster, access to the API Server, and a ConfigMap containing the Corefile, which defines the DNS server behavior.

### 📝 Customizing CoreDNS

1. Create a YAML file with a ConfigMap:
   - apiVersion: v1
   - kind: ConfigMap
   - metadata:
      - name: coredns-custom
      - namespace: kube-system
   - data:
      - <domain>.server: custom configuration block (file must have .server extension)

2. In the configuration block, use CoreDNS directives. For example, to forward queries for example.com:

```yaml
example.com.server: |
  example.com:53 {
    forward . 1.1.1.1
  }
```

### 🚀 Applying and Validating

- Apply the ConfigMap:

```bash

kubectl apply -f coredns-custom.yaml

```

- Verify that the ConfigMap is correct:


```bash

kubectl get configmap coredns-custom -n kube-system -o yaml

```

- Force a CoreDNS reload by deleting the pods:

```bash

kubectl delete pod -n kube-system -l k8s-app=kube-dns

```

### 🌍 External DNS

External DNS is an add-on that automates the creation and updating of DNS records in external providers (e.g., OCI DNS). It is not a DNS server, but a configuration tool. To expose services, simply add the annotation:


```yaml
metadata:
  annotations:
    external-dns.alpha.kubernetes.io/hostname: meuapp.exemplo.com

```



# 8. Security in Container Engine for Kubernetes

## 8.1 Adding a Service Account Authentication Token to Kubeconfig File

### Overview

When you configure a cluster's kubeconfig, by default it uses an OCI CLI command that generates a short-lived, user-specific access token. CI/CD tools and other automated processes require long-lived tokens not tied to a specific user. The solution is to create a Service Account in Kubernetes, assign it cluster administration permissions, and add that Service Account's token as a user in the kubeconfig.

### Step by Step

1. Create the Service Account and ClusterRoleBinding

- Create a Service Account in the desired namespace:

```bash

kubectl create serviceaccount my-ci-sa -n default

```

- Link this Service Account to a ClusterRoleBinding with cluster administrator permissions:


```bash

kubectl create clusterrolebinding my-ci-sa-binding \
  --clusterrole=cluster-admin \
  --serviceaccount=default:my-ci-sa

```

2. Obtain the Service Account Token

- List the Secrets in the namespace to identify the generated secret:

```bash

kubectl get secret -n default

```

- Extract the token (replace <secret-name> with the name of the Secret related to the Service Account):

```bash

TOKEN=$(kubectl get secret <secret-name> -n default \
  - o jsonpath="{.data.token}" | base64 --decode)

```

3. Add the Token to Kubeconfig

- Set the user credentials in kubeconfig using the extracted token:


```bash

kubectl config set-credentials ci-user \
  --token="$TOKEN"

```

- Update or create a context that uses this new user:

```bash

kubectl config set-context ci-context \
  --cluster=<nome-do-cluster> \
  --user=ci-user \
  --namespace=default

```

- Activate the context:

```bash

kubectl config use-context ci-context

```

## 8.2 Applying the Use of Signed Images from OCIR

### 📌 Overview

Ensuring the integrity and authenticity of container images is essential in production environments. In Oracle Container Engine for Kubernetes (OKE), you can enforce the use of signed images from Oracle Cloud Infrastructure Registry (OCIR), strengthening application lifecycle security.

### 🗝️ Image Signatures in OCIR

- An image in OCIR can have multiple signatures, each linked to a different encryption master key.
- This multi-key association adds extra layers of security to the verification process.

### ⚙️ Image Verification Policies

- Administrators can define up to five encryption master keys in a cluster image verification policy.
- If no key is specified:
   - Any signed image can be pulled, regardless of the key used.
   - Unsigned images can also be pulled, compromising security.

### 🖇️ Image Identification in OCIR

Each image is uniquely identified by:

1. Repository name
2. Tag
3. Alphanumeric digest

The digest ensures accuracy and integrity in image retrieval.

- In the OCIR Image Information tab, you can obtain:
   - The image's full path.
   - The corresponding digest.

### 🔐 Using Digest in Manifests

- When enabling image verification policy, all image references in pods and manifests must use the digest, not just tags.
- This change requires modification of existing manifests.
- For exceptional scenarios, you can override the policy by adding the annotation:


```bash

oracle.image-policy.k8s.io/break-glass: "true"

```

### 🛡️ Required Permissions

To reinforce security, specific permissions need to be granted:

1. Use of OCI Vault keys
   - Example policy:

```bash

     allow any user to use keys in tenancy where request.user.id = '<cluster-ocid>'

```

2. Access to repositories in OCIR
    - Example of a policy:

    ```bash

    allow any user to read repos in tenancy where request.user.id = '<cluster-ocid>'

    ```

### ✅ Conclusion

Image security in OKE is an essential pillar for protecting containerized applications. The signed image enforcement process ensures:

- Integrity (use of digests and signatures).
- Trusted sources (verification policies with specific keys).
- Controlled flexibility (use of annotations for exceptions).

## 8.3 Encrypting Data at Rest and in Transit with Block Volume Service

### 📌 Overview

Oracle Cloud Infrastructure (OCI) Block Volume Service ensures that all block volumes and their backups are encrypted at rest using AES 256-bit. By default, encryption is done with Oracle-managed keys, but you can choose to use your own keys created and managed in OCI Vault.

Additionally, the service also offers in-transit encryption for connections between instances and block volumes, increasing data security during transmission.

### 🔑 Data at Rest Encryption

- Default: Oracle-managed keys.
- Optional: User-managed keys via OCI Vault.
- If a key is disassociated, the volume returns to using Oracle's default key.
- etcd and Kubernetes secrets are also automatically encrypted at rest.

### 🔄 Data in Transit Encryption

- Paravirtualized attachments (VMs) → support in-transit encryption.
- iSCSI attachments (bare metal) → some shapes support in-transit encryption.
- Controlled by the isPVEncryptionInTransitEnabled property in each node pool.
- Can be configured via Console, CLI, or API.

### ⚙️ Configuration in Kubernetes (PVCs and StorageClasses)

When creating Persistent Volume Claims (PVCs) with Block Volume Service, you can define:

1. Encryption key (kms-key-id)
   - Defines the OCID of the master key in Vault.
   - Ensures data is encrypted with the chosen key.

2. Attachment type (attachment-type)
   - paravirtualized or iSCSI.
   - Must be defined as paravirtualized when in-transit encryption is enabled.

3. In-transit encryption (isPVEncryptionInTransitEnabled)
   - Enables or disables in-transit encryption per node pool.

### 📊 Interactions Between Configurations

isPVEncryptionInTransitEnabled | attachment-type | kms-key-id defined | Result
-- | -- | -- | --
true | paravirtualized | user-managed key | Encryption at rest and in transit with user key
true | paravirtualized | not defined | Encryption at rest and in transit with Oracle key
true | iSCSI | any value | Error (not supported)
false | paravirtualized | user-managed key | Encryption only at rest with user key
false | paravirtualized | not defined | Encryption only at rest with Oracle key
false | iSCSI | user-managed key | Encryption only at rest with user key
false | iSCSI | not defined | Encryption only at rest with Oracle key

### 🛠️ Provisioning Example

1. Create a StorageClass with:
   - provisioner: blockvolume.csi.oraclecloud.com
   - attachment-type: paravirtualized
   - kms-key-id: <Vault key OCID> (optional)

2. Create a PVC using this StorageClass.

3. Configure node pool with isPVEncryptionInTransitEnabled=true via Console, CLI, or API.

### ✅ Conclusion

- Encryption at rest is always applied (Oracle or user-managed keys).
- In-transit encryption depends on attachment type and node pool configuration.
- OKE offers flexibility to use your own keys in Vault, ensuring greater control and compliance.

## 8.4 Encrypting Data at Rest and in Transit with File Storage Service

### 📌 Overview

Oracle Cloud Infrastructure (OCI) File Storage Service (FSS) provides a fully managed, highly available, and scalable file system. Security is one of the service's pillars, ensuring data is protected both at rest and in transit.

### 🛡️ Data at Rest Encryption

- Default encryption: All file systems and snapshots are encrypted at rest using AES-256.
- Oracle-managed keys: By default, Oracle manages encryption keys.
- Customer-managed keys (CMK): You can choose to use your own keys stored in OCI Vault, ensuring greater control and compliance.
- Key rotation: If you use CMKs, you can define periodic rotation policies to reinforce security.
- Snapshots: Automatically inherit encryption policy from the source file system.

### 🔄 Data in Transit Encryption

- Access to File Storage Service is done via NFS v3.
- In-transit encryption is guaranteed through TLS (Transport Layer Security) when configured with Kerberos.
- NFS Kerberos Security:
   - Allows strong authentication and traffic encryption between clients and mount target.
   - Supports security modes like krb5 (authentication), krb5i (integrity), and krb5p (privacy, with full encryption).
- Secure network: Besides encryption, it's recommended to restrict access to mount target using:
   - VCN Security Lists or Network Security Groups (NSGs).
   - Export Options to limit access by IP, UNIX user, and specific permissions.

### ⚙️ Security Layers in File Storage Service

FSS applies multiple security layers, each reinforcing data protection:

1. IAM Policies – control who can create, list, and manage file systems, mount targets, and exports.
2. Network Security – defines which IPs or CIDRs can access the mount target.
3. NFS Export Options – apply restrictions by IP, user, and root privileges.
4. NFS v3 UNIX Security – read/write permissions based on UNIX users and groups.
5. NFS v3 Kerberos Security – authentication and traffic encryption at protocol level.

### ✅ Best Practices

- Always enable encryption at rest (already default).
- Use CMKs in OCI Vault for critical workloads or regulatory compliance requirements.
- Enable Kerberos with krb5p to ensure end-to-end encryption in transit.
- Restrict network access to mount target only to authorized IPs and subnets.
- Apply export options to limit privileges and reinforce isolation.

### 📊 Summary

Scenario | Data at Rest | Data in Transit | Recommendation
-- | -- | -- | --
Default (Oracle-managed keys) | AES-256 with Oracle keys | NFS without encryption | Use only for low-risk environments
Customer-managed keys (Vault) | AES-256 with CMKs | NFS without encryption | Greater key control
Kerberos enabled | AES-256 (Oracle or CMKs) | NFS with krb5/krb5i/krb5p | Best practice for production

### 🚀 Conclusion

File Storage Service in OCI ensures data security at multiple levels. With encryption at rest enabled by default and the possibility to activate in-transit encryption via Kerberos, you can adapt the solution to your organization's compliance and security needs.



