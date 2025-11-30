# Self-managed node overview and prerequisites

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