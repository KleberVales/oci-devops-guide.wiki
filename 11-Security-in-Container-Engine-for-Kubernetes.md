# Adding a Service Account Authentication Token to Kubeconfig File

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


# Applying the Use of Signed Images from OCIR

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

# Encrypting Data at Rest and in Transit with Block Volume Service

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

# Encrypting Data at Rest and in Transit with File Storage Service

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
















