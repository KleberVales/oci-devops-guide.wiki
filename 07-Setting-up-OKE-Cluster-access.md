# 1. Accessing a Cluster Using Kubectl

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

# 3. Connecting to Managed Nodes Using SSH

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

# 4. Configuring a Bastion for Cluster Access – Part I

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

# 5. Configuring a Bastion for Cluster Access – Part II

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

















