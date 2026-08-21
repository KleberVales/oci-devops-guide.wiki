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

## 1.2 Basic and Advanced Kubernetes Cluster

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

## 1.3 Kubernetes Serverless with Virtual Nodes

OKE (Oracle Kubernetes Engine) offers the possibility to run Kubernetes in serverless mode through Virtual Nodes. This functionality eliminates the need to manually manage node infrastructure, allowing teams to focus exclusively on applications.

### Managed Nodes (for comparison)

Before understanding Virtual Nodes, it's important to remember how Managed Nodes work:

- They are compute instances (VMs or bare metal) within the user's tenancy.
- Require the team to configure, update, and manage Kubernetes on the nodes.
- Include components such as:
  - Kubelet: the host's "brain".
  - Container Runtime (CRI-O or containerd).
- Allow custom configurations (e.g., GPUs, NVMe, ARM/x86), but require technical knowledge and constant maintenance.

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

## 1.4 Supported Images and Shapes for Worker Nodes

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

## 1.5 Prerequisites for Creating an OKE Cluster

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

## 1.6 Policy Configuration for Cluster Creation and Deployment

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

## 1.7 Creating Kubernetes Clusters Using Console Workflows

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

## 1.8 Network Resource Configuration for Custom Cluster Creation and Deployment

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

## 1.9 Understanding Network Connectivity for Pods in Worker Nodes – Part I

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

## 1.10 Understanding Network Connectivity for Pods in Worker Nodes – Part II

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







