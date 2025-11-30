# Comparing Virtual Nodes with Managed Nodes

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

# Prerequisites for Configuring Cluster with Virtual Nodes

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

# Management of Virtual Nodes and Pools and Resource Allocation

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