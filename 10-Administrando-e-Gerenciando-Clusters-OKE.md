# Managing Worker Node Capacity Types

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

# Using Custom Cloud-init Startup Scripts to Configure Managed Nodes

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

# Overview of Kubernetes Metrics Server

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

# Horizontal Pod Autoscaler in Kubernetes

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

# Vertical Pod Autoscaler in Kubernetes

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

# Updating Cluster to Newer Kubernetes Versions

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

# Configuring DNS Server for Kubernetes Clusters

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










