# 1. OCI DevOps Project: Basic Concepts

## 1.1 DevOps IAM Policies
## 1.2 DevOps Projects and Code Repositories
## 1.3 Validating an External Connection
## 1.4 Forking Repositories and Managing Pull Requests-I
## 1.5 Code Repository Insights
## 1.6 Artifacts and Registries
## 1.7 Environments

# 2. OCI DevOps Project: Continuous Integration and Continuous Delivery (CI-CD)

## 2.1 Introduction to CI/CD
## 2.2 Build Pipeline
## 2.3 OCI DevOps Deployment Pipeline
## 2.4 Adding a Shell Stage
## 2.5 Adding a Shell Stage II

# 3. OCI DevOps Project: Deployment Strategies

## 3.1 Deployment Strategies – Blue-Green Deployment
## 3.2 Deployment Strategies – Canary Deployment

# 4. OCI DevOps Project: Deployments with Helm Charts

## 4.1 Helm Overview
## 4.2 Helm Chart Structure and Basic Commands
## 4.3 Helm Chart Deployment to OKE
## 4.4 Provenance and Integrity of Helm Charts in Deployment Pipelines
## 4.5 Continuous Testing and OCI Support for External Tools


---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. OCI DevOps Project: Basic Concepts


## 1.1 DevOps IAM Policies

IAM (Identity and Access Management) policies are fundamental for configuring and managing access to DevOps services within Oracle Cloud Infrastructure (OCI). Each OCI service, including DevOps, integrates with IAM for authentication and authorization, ensuring only authorized users and resources can perform specific actions.

### Steps for Configuring IAM Policies in DevOps

1. User and Group Creation

   - Create users or add existing users to groups that will have permission to manage DevOps services.
   - These groups will be responsible for executing actions like creating repositories, build pipelines, and deployment pipelines.

2. Dynamic Group Creation

   - Create dynamic groups for DevOps resources (e.g., code repositories, build and deployment pipelines).
   - These resources need to interact with other OCI services, such as compute instances, OKE (Oracle Kubernetes Engine), or functions.
   - Example: a deployment pipeline needs access to manage target environments.

3. IAM Policy Definition

   - Create policies that define which users or dynamic groups have access to which resources and with what permissions.
   - By default, users in the "Administrators" group have full access to DevOps resources.

### Permission Types

Permissions are atomic authorization units that control the operations a user can perform:

Permission | Description
-- | --
inspect | View basic resource metadata
read | Read complete resource details
use | Use the resource without modifying it
create | Create new resources
update | Modify existing resources
delete | Delete resources
cancel | Cancel ongoing operations
move | Move resources between compartments

Verbs like inspect, read, use, and manage group related permissions to facilitate policy creation. The higher the verb level, the greater the access granted.

### DevOps Resource Types

To control all DevOps resources, use the aggregated type devops-family. You can also specify resources individually:

- devopsrepository
- devopsbuildpipeline
- devopsdeploypipeline

Recommendation: Create separate dynamic groups for each resource type to get more granular control over permissions.

### IAM Policy Example

```Plaintext

Allow dynamic-group CoderepoDynamicGroup to manage devops-family in compartment MyCompartment
Allow dynamic-group BuildDynamicGroup to manage devopsbuildpipeline in compartment MyCompartment

```

### Creation Tools

You can create groups, dynamic groups, and policies using the OCI Console, using the Policy Builder or the manual editor.

## 1.2 DevOps Projects and Code Repositories

### 📦 DevOps Projects

The Oracle Cloud Infrastructure (OCI) DevOps service is an end-to-end continuous integration (CI) and continuous delivery (CD) platform. It simplifies the software delivery process, allowing developers to automate each phase of the delivery lifecycle to release features faster and with fewer errors.

#### 🔧 Steps to Create a DevOps Project

1. **Create the DevOps Project**
   - Logical grouping of DevOps resources needed to implement a CI/CD workflow.
   - Includes private repositories, artifacts, and container registries.

2. **Create Environments**
   - Reference OCI compute resources where artifacts will be deployed.
   - Examples: function applications, compute instance groups, or Kubernetes clusters (OKE).

3. **Create Build Pipelines**
   - Define stages like compilation, testing, and artifact delivery.
   - Can automatically trigger a deployment.

4. **Create Deployment Pipelines**
   - Define steps to deploy artifacts to target environments.

5. **Configure IAM**
   - Create dynamic groups and IAM policies to manage user and pipeline access to DevOps resources.

6. **Configure Notifications**
   - Create topics and subscriptions to receive alerts about important project events.

7. **Enable Logging**
   - Uses OCI logging service to record outputs generated during pipeline executions.
   - Logs can be used for troubleshooting and integration with other OCI tools.

> ⚠️ The order of resource creation is not fixed, but repositories, registries, and environments must exist before creating pipelines.

### ✅ DevOps Project Benefits

- Centralizes all software delivery lifecycle resources.
- Accelerates software delivery with fewer manual errors.
- Improves security by reducing risks with automation.
- Allows integrated logging, monitoring, and notifications.
- Can be created via OCI Console, API, or CLI.

---

### 📁 Code Repositories

Code repositories are centralized version control and code management systems. They store previous code versions and related documentation, enabling efficient collaboration among developers.

#### 🔄 Repository Features

- **Branches**: local code copies for simultaneous work without affecting other developers.
- **Version Control**: essential for DevOps flows with frequent, small changes.
- **Private Repositories**: can be created within the DevOps project using OCI Code Repository (similar to Git).
- **Git Operations**: clone via HTTPS or SSH, commits, branch creation, etc.
- **OCID**: each repository receives a unique identifier when created.
- **Cost**: only for storage; no additional fees for repository usage.

#### 🌐 External Repository Mirroring

You can mirror external repositories like:

- GitHub
- GitLab
- Bitbucket Cloud
- Bitbucket Server
- Visual Builder Studio

##### 🔐 Authentication via OCI Vault

Before creating the external connection, store credentials in OCI Vault:

- **GitHub/GitLab/Visual Builder**: use Personal Access Token (PAT).
- **Bitbucket Cloud**: use username + App Password.
- **Bitbucket Server**: use STDP Access Token.

> 🔁 Mirroring occurs every 15 minutes by default, can be customized.

#### ⚡ Mirroring Advantages

- Speeds up build process by accessing code internally.
- Reduces latency and dependency on external servers.

---

With this, you have a complete overview of how to configure and use DevOps projects and code repositories in OCI. For more details, consult the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).

## 1.3 Validating an External Connection

### 📌 Overview

Validating external connections is an essential feature in Oracle Cloud Infrastructure (OCI) DevOps. It ensures that **personal access tokens (PATs)** used for authentication with external repositories are active and functional, preventing failures during build and deployment processes.

### 🎯 Validation Purpose

- Verify if the **personal access token** is still valid or expired.
- Ensure the external connection has **adequate authorization** and access to the selected repository.
- Prevent unexpected errors during builds and pipelines.
- Maintain **efficiency and productivity** of DevOps workflows.

> ⚠️ **Limitation**: Validation **is not applicable** for connections with **GitLab Server** and **Bitbucket Server**.

---

### 🛠️ How to Validate an External Connection

Follow the steps below to validate an external connection in OCI DevOps:

1. Access the **navigation menu** and click **Developer Services**.
2. Select **DevOps** and then **Projects**.
3. In the left sidebar, click **External Connections**.
4. Choose the external connection you want to validate.
5. Click **Validate Connection**.

#### 📋 Validation Result

- **Success**: A confirmation message will be displayed.
- **Failure**: An error notification will be presented.

> In case of failure, generate a new **personal access token** and store it securely in **OCI Vault**.

---

### ✅ Validation Benefits

- Prevents interruptions in build and deployment pipelines.
- Ensures external repositories are accessible.
- Reduces operational risks caused by expired tokens.
- Improves reliability of automated processes.

---

By regularly validating your external connections, you ensure continuous operation of your DevOps projects in OCI. For more details, follow the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).

## 1.4 Forking Repositories and Managing Pull Requests-I

### 📌 Overview

The **forking** and **pull requests** feature in Oracle Cloud Infrastructure (OCI) DevOps allows developers to collaborate safely and efficiently on software projects. Forking creates a copy of the original repository within the same tenancy, allowing modifications without affecting the main code. Pull requests facilitate integration of these changes to the original repository after review.

---

### 🧪 Forking: Safe and Isolated Modifications

- Creates a **copy of the original repository** in any DevOps project of the same tenancy.
- Allows **independent changes** without modifying the upstream repository.
- Ideal for **collaboration**, testing, and new feature development.

#### 🔄 Fork and Clone Process

1. Locate the repository you want to contribute to.
2. **Fork** the repository to create a copy.
3. **Clone** the forked repository to your local environment.
4. Make local modifications (bugs, new features, optimizations).
5. Perform commits and **push** to the forked repository in OCI.
6. Create a **pull request** to integrate changes to the original repository.

---

### 🔁 Synchronization with Parent Repository

Keeping the fork updated with the original repository is essential. There are two strategies:

#### 1. **Merge Strategy**
- Merges changes from parent repository to fork.
- In case of conflict, requires manual resolution via Git commands.

#### 2. **Discard Strategy**
- Updates the fork by discarding conflicting local changes.
- Useful for restoring fork to parent repository state.

> ✅ You can **fork multiple times** and view details like link to parent repository and default branch.

---

### 📥 Pull Requests: Code Review and Integration

- Requests **approvers** to review and merge your changes.
- Ensures only **reviewed and quality code** is integrated into the main project.
- Encourages **collaboration** between developers and stakeholders.

#### ⚙️ Pull Request Features in OCI DevOps

- Comments, attachments, and commit difference viewing.
- Configuration to **automatically run builds** when creating PR.
- **Merge checks** to prevent conflicts and validate builds.
- Branch comparison using inline or side-by-side viewing.

---

### 🛠️ Pull Request Settings

- **Project Level**: applies settings to all project repositories.
  - Only project administrators can view and edit.
- **Repository Level**: allows more granular control.
  - Requires management permissions via IAM.

---

### ✅ Benefits

- Allows isolated and safe development.
- Facilitates code collaboration and review.
- Automates change validation and integration.
- Keeps repositories synchronized and organized.

---

Forking and pull requests are pillars of modern collaboration in DevOps. They help maintain code quality, accelerate deliveries, and promote teamwork. For more details, consult the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).

## 1.5 Code Repository Insights

### 📌 Overview

The **Code Repository Insights** feature in Oracle Cloud Infrastructure (OCI) DevOps provides a detailed view of development activities within code repositories. It offers **graphical and tabular data** that helps teams monitor progress, identify patterns, and detect bottlenecks in the development process.

These metrics are essential for **project planning**, **process optimization**, and **team productivity improvement**.

---

### 📈 Insight Categories

Insights are organized into **five main sections**, each focused on critical aspects of the code lifecycle:

#### 1. **Activity**
- Summary of important metrics such as:
  - Number of commits
  - Active contributors
  - Pull requests created

#### 2. **Code Frequency**
- Analyzes commit patterns over time.
- Allows viewing historical trends by team or individual.

#### 3. **Pull Requests**
- Displayed as stacked bar charts.
- Shows PR status over time (open, merged, rejected).

#### 4. **Review Time**
- Measures average PR review time.
- Helps identify delays and bottlenecks in the approval process.

#### 5. **Commits and PR Summary**
- In-depth view of contributions.
- Evaluates overall team productivity based on commits and PRs.

---

### ✅ Insight Benefits

- Quick identification of development bottlenecks.
- Improved collaboration and delivery planning.
- Tracking of individual and team productivity.
- Support for decision-making based on real data.

---

By using **Code Repository Insights**, DevOps teams can **optimize their workflows**, **reduce failures**, and **increase overall efficiency** of projects. For more details, consult the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).

## 1.6 Artifacts and Registries

### 📌 What are Artifacts?

An **artifact** is any binary file, package, manifest, image, or other type of file that makes up your application and is deployed to target environments. They are used to specify software package versions during the deployment process and must be defined with parameters like **name**, **type**, and **location** before build execution.

---

### 🗂️ Registry Types in OCI

Oracle Cloud Infrastructure (OCI) offers two main types of registries for storing, sharing, and managing artifacts:

#### 1. **Container Registry (OCIR)**
- Oracle-managed service based on open standards.
- Stores multiple versions of Docker images and related files (e.g., Helm charts).
- Used to deploy images to Kubernetes clusters via OKE.
- Supports push/pull of images to container environments.

#### 2. **Artifact Registry**
- Stores software packages, libraries, `.zip` files, and other file types.
- Files are retrieved when the deployment pipeline is triggered.
- Ideal for managing versions and integrity of files used in deploys.

---

### 🧩 Artifact Registry Key Concepts

#### 🔖 Repository and Artifact Name
- When creating a repository, you can define a name or let the system generate one automatically.
- When uploading an artifact, you define the **path** and **version**, which together form the artifact name.
- Slashes (`/`) in the name don't create directory structure but help with organization.

#### 🔢 Versioning
- Allows associating builds with specific artifact versions.
- Facilitates rollback to previous versions in case of failures.

#### 🔒 Immutability
- Repositories can be marked as **immutable**.
- Immutable artifacts cannot be replaced after upload.
- Ensures integrity and consistency in rollbacks and deployments.

#### 📊 Service Limits
- Maximum of **500 repositories** per enabled region.
- Limit of **500 GB** total storage per tenancy.
- Billing only for storage used.
- Support for integration with external registries.

---

### 🧱 Referencable Artifact Types in OCI DevOps

You can create references for the following artifact types:

| Artifact Type           | Description                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| **Container Image**     | Collection of container images to manage application versions.              |
| **Deployment Configuration** | YAML file defining artifacts and their locations for deployment.           |
| **Kubernetes Manifest** | Kubernetes API object specification with desired state.                     |
| **General Artifacts**   | Files like binaries, `.zip`, libraries, and other generic types.           |

> Except container images, all other types can point to Artifact Registry or be defined inline.

---

### ✅ Benefits

- Centralized management of deployment files.
- Version control and integrity with immutable repositories.
- Support for multiple formats and integration with external registries.
- Flexibility to configure artifacts according to application type.

---

For more details, consult the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).

## 1.7 Environments

### 📌 What is an Environment?

In Oracle Cloud Infrastructure (OCI) DevOps, an **environment** is a set of compute resources where application artifacts are deployed. It functions as the **target platform** for your applications and can be configured in any OCI region, including different from the deployment pipeline region.

Environment choice depends on factors like **flexibility**, **security**, **speed**, **portability**, and **cost**.

---

### 🧭 Supported Environment Types

#### 🖥️ Bare Metal
- **More control and security**, but **less versatility** and **higher cost**.
- Ideal for projects requiring dedicated, constant, and secure space.

#### 💻 Virtual Machines (VMs)
- Allow running different operating systems on a single machine.
- More versatile than bare metal, with **quick provisioning** and **resource sharing**.
- Each VM requires its own operating system.
- Good option for applications requiring multiple operating environments.

#### 📦 Kubernetes Clusters (OKE)
- Run groups of portable, lightweight, and isolated containers.
- Share operating system, libraries, and patches.
- **Lower resource consumption** and **quick deployment**.
- Ideal for high-density environments and teams needing efficient scaling.

#### ⚡ Functions (Serverless)
- On-demand computing with **deployment in milliseconds**.
- Provider manages servers; developer focuses only on code.
- Best option for **dynamic workloads** with variable usage.
- **Cost based on actual consumption**.

---

### 🛠️ How to Create an Environment

1. Access the **OCI Console**.
2. Navigate to the **DevOps** service.
3. Create a new **environment** or select an existing one.
4. Configure parameters according to the desired environment type.

> 💡 Environments can be created in regions different from the deployment pipeline region, allowing **global distribution**.

---

### ⚖️ Trade-off Comparison

| Environment    | Control | Security | Cost  | Flexibility | Speed     |
|----------------|---------|----------|-------|-------------|-----------|
| Bare Metal     | High    | High     | High  | Low         | Low       |
| Virtual Machine| Medium  | Medium   | Medium| Medium      | Medium    |
| Kubernetes     | Medium  | Medium   | Low   | High        | High      |
| Functions      | Low     | Medium   | Low   | High        | Very High |

---

### ✅ Benefits

- Support for multiple environment types according to application needs.
- Deployment in different OCI regions.
- Flexibility to scale and optimize resources.
- Strategic choice between control, cost, and speed.

---

For more details, consult the [official Oracle documentation](https://docs.oracle.com/en/cloud/iaas/devops/).









