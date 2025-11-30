# Configuring Storage for Kubernetes Clusters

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

# Provisioning PVCs in Block Volume Service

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

# Expanding a Block Volume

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

# Specifying Block Volume Performance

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

# Specifying File System Types for Block Volumes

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

# Provisioning PVCs in File Storage Service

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

