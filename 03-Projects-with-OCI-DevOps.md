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



# 2. OCI DevOps Project: Continuous Integration and Continuous Delivery (CI-CD)


## 2.1 Introduction to CI/CD

### Overview

In this module, we introduce CI/CD (Continuous Integration and Continuous Deployment) practices and explore how they are implemented using Oracle Cloud Infrastructure (OCI) DevOps services. The goal is to understand how automation can streamline software delivery, reduce manual errors, and minimize operational costs.

### Key Concepts

- **CI/CD Pipeline**: The backbone of modern DevOps environments, bridging development and operations by automating build, test, and deployment processes.
- **Continuous Integration (CI)**: Encourages frequent, incremental code changes. Each change triggers automated builds and tests to ensure code reliability.
- **Continuous Deployment (CD)**: Extends CI by automatically or manually deploying validated code changes to production environments.
- **Continuous Feedback**: Includes monitoring and performance optimization to ensure system health and notify teams of potential issues.

### OCI DevOps Workflow

The OCI DevOps workflow includes the following components:

- **DevOps Project**: Central hub containing code repositories, build pipelines, deployment pipelines, and artifact registry.
- **Build Pipeline**:
  - Builds and tests code.
  - Packages artifacts into OCI Artifact Registry or Container Registry.
- **Deployment Pipeline**:
  - Uses build artifacts and Kubernetes manifests.
  - Deploys applications to staging and production environments.
- **Integration with Other OCI Services**:
  - Supports deployment to OKE (Oracle Kubernetes Engine), Container Registry, and other compute environments.
  - Can integrate with existing CI/CD workflows from other cloud providers or on-premises setups.

### Benefits of CI/CD Automation

- Eliminates repetitive manual tasks.
- Reduces human errors.
- Enables faster product iteration.
- Provides standardized feedback loops.
- Accelerates delivery of software to customers.

### Next Steps

While this module focuses on the core CI/CD components, additional observability and security services such as Monitoring, Notifications, Logging, Vault, and IAM Policies will be covered in future modules.

---

By mastering CI/CD practices and OCI DevOps tools, teams can build robust, scalable, and cloud-native applications with greater efficiency and reliability.

## 2.2 Build Pipeline

### Overview

The Build Pipeline is the heart of the Continuous Integration workflow in OCI DevOps, responsible for compiling, testing, and preparing software applications before deployment.

### High-Level Flow

```text

Desenvolvedores → Commit no Repositório → Trigger do Build Pipeline → 
Build Runner → Execução dos Build Steps → Geração de Artefatos → 
Repositórios OCI → (Opcional) Trigger Deployment Pipeline

```

### Prerequisites

- OCI DevOps project created and configured
- Code repository configured
- Build specification file (build_spec.yaml)
- Logging capabilities enabled
- Adequate permissions for pipeline to interact with other OCI services

### Build Specification File (build_spec.yaml)

YAML configuration file that defines build steps and settings.

#### File Structure

1. Build Runner Configuration

```yaml
version: 1.0
timeoutInSeconds: 3600
runAs: root
shell: bash
```

2. Environment Variables

- Standard Variables: Regular variables for use within the stage
- Vault Variables: Secrets managed by Vault (persist between steps)
- Exported Variables: Variables exported to subsequent stages

3. Build Steps

Each step includes:

- Name
- Timeout limit
- Command to be executed

4. Output Artifacts

Defines build results for use in later stages.

### Supported Artifact Types

- Container Images - Built Docker images
- Deployment Configuration Files - YAML for instance groups
- Kubernetes Manifests - Specifications for Kubernetes
- Generic Artifacts - Universal files

### Build Pipeline Stages

1. Managed Build Stage (Mandatory)

- Position: First mandatory stage
- Function: Compiles and tests software using managed build runner
- Tasks:
   - Exports variables
   - Installs prerequisites
   - Compiles and packages code
   - Builds container images
   - Executes tests

2. Deliver Artifacts Stage (Optional)

- Position: After Managed Build
- Function: Publishes artifacts to OCI repositories
- Destinations:
   - OCI Container Registry
   - OCI Artifact Registry

3. Trigger Deployment Stage (Optional)

- Prerequisite: Deployment pipeline must exist
- Function: Automatically triggers deployment pipeline
- Supported environments: OKE, Instance Groups, Functions

4. Wait Stage (Optional)

- Position: Any point (except first)
- Function: Pauses the process for specified time
- Duration: Defined in seconds

### Pipeline Execution

#### Trigger Methods

- Manual
   - "Start Manual Run" button in OCI Console

- Automatic
   - Repository event-based triggers:
      - OCI Code Repository
      - GitLab
      - GitHub

- Events: Push, Pull Request

#### Monitoring

- Console: Shows graph with stages and progress
- Build History: Status and results of previous builds
- Logs: Execution details for troubleshooting

### Management

#### Supported Operations

- Create, edit, delete pipelines
- Configure parameters
- Customize stages
- Monitor progress

## 2.3 OCI DevOps Deployment Pipeline

### Overview

The **Deployment Pipeline** is an essential component of the *continuous deployment* process within a DevOps project. It is responsible for delivering artifacts to target environments, following specific requirements defined by the workflow.

---

### When to Use Continuous Deployment

#### Suitable Scenarios

- Faster feature releases
- Deployment is a continuous routine in the business
- Need to discover issues before production release
- Resources available to automate development cycle with minimal manual intervention

#### Unsuitable Scenarios

- One-time deployment
- Automated tests not mature enough
- Business cases requiring User Acceptance Test (UAT) before production
- High-risk, high-profile projects

---

### Continuous Delivery vs Continuous Deployment

#### Continuous Delivery

- Includes at least one manual step for approval and production deployment
- May include additional manual or automatic steps in complex projects

#### Continuous Deployment

- Automatic releases of every change that passes the production pipeline
- No human intervention
- Automatic deploy if all tests pass

---

### Deployment Pipeline Advantages

- **Automatic Trigger**: Automatic execution from existing CI platforms
- **Manual Trigger**: On-demand execution as needed
- **Multi-environment**: Deploy to different environments in multiple regions
- **Flexible Approaches**: Parallel or serial execution
- **Complete Automation**: Includes testing and delivery for dev, testing, staging and production
- **Manual Approval**: Possibility to include manual approval stages

### Deployment Pipeline Workflow

graph TB
    A[Build Output] --> B[Container Registry]
    A --> C[Artifact Registry]
    B --> D[Target Environment]
    C --> D
    D --> E[Deployment]
    E --> F[Logging Service]
    E --> G[Notification Service]

### Detailed Steps

- Storage: Build output stored as image in Container Registry
- Copy: Image artifacts and configuration files copied to target environment
- Deployment: Artifacts deployed and ready for operation
- Logging & Monitoring: Logs sent to OCI Logging Service for auditing

### Release Strategy

graph LR
    A[Build Pipeline] --> B[Test Environment]
    B --> C[Staging Environment]
    C --> D[Canary Test]
    D --> E[Production]

### Release Stages

#### Release Environments

- **Test Environment**
  - Regression tests
  - Security tests

- **Staging Environment**
  - Smoke tests
  - User acceptance tests (UAT)

- **Canary Test**
  - Redirecting a small percentage of production traffic
  - Data and metrics collection
  - Observing behavior with real users

- **Production**
  - Full release after positive feedback from previous tests

---

### Deployment Pipeline Management

#### Supported Operations

- **Editing**: Add, modify or delete stages
- **Configuration**: Define parameters to override default values
- **Execution**: Manual or automatic via build pipeline
- **Monitoring**: Real-time tracking of each stage's progress
- **Rollback**: Revert to previous version in case of failure

---

### Stage Types

#### 1. Deployment Environment Stage

- Selection of target environment for deploy
- Supported environments:
  - Oracle Kubernetes Engine (OKE)
  - Instance Groups
  - Functions

#### 2. Control Stage

- Pipeline progress management
- Coordination between different stages

#### 3. Integration Stage

- Function invocation for custom logic
- Custom script execution

---

### Parameter Configuration

#### Characteristics

- **Placeholders**: Names that exist in DevOps resources
- **Scope**: Available for all resources within the pipeline
- **Values**: Must be defined before pipeline execution

#### Precedence

- **Argument Value**: Overrides default value during execution
- **Build Pipeline**: Parameters defined in build take precedence over deployment ones

### Pipeline Execution

#### Trigger Methods

- **Automatic**: Via build pipeline (Trigger Deployment Stage)
- **Manual**: Through OCI Console

---

#### Organization

- **Editing**: Add/remove stages as needed
- **Update**: Name, parameters and artifacts
- **Re-execution**: Previous deployments can be rerun
- **Deletion**: Requires prior removal of all associated stages

---

#### Artifact Selection

##### Mapping

Artifacts generated by build pipeline are mapped to:

- **Manifest Files**: For OKE clusters
- **Deployment Files**: For instance groups
- **Container Images**: For container environments
- **Functions**: For serverless deployment

---

#### Monitoring and Visualization

- Deployment View

   - **Dashboard**: Real-time visualization
   - **Status**: Order and progress of stages
   - **Logs**: Real-time logs during execution

- Color Code

   - 🟡 **Yellow**: Stage running
   - 🟢 **Green**: Stage completed successfully
   - 🔴 **Red**: Stage failed

- History

   - **Snapshot**: Pipeline capture during deployment
   - **Tracking**: Monitored progress
   - **History**: Actions maintained for auditing

---

### Rollback Strategy

#### Configuration

- **Planning**: Must be defined during stage creation
- **Objective**: Minimize downtime in case of failure

#### Rollback Types

-  Automatic

   - **Activation**: "Yes" option during pipeline creation
   - **Behavior**: Automatic rollback to last successful version
   - **Validation**: If it fails, release is automatically reverted
   - **Execution**: Stages in progress continue, new stages are blocked

- Manual

   - **Activation**: "No" option for automatic rollback
   - **Process**:
      - Identify failed deployment
      - Select deployment ID based on timestamp
      - Execute rollback manually

#### Rollback Considerations

- Single stage rollback is considered new deployment
- Snapshot is provided only for the specific stage
- Deployment is marked as "failed" after rollback

---

### Cost Considerations

- **OCI DevOps**: Free service
- **Deployment Pipelines**: No additional cost

#### Applicable Costs

- Target environment runtimes
- Storage in Artifact Registry
- Storage in Container Registry

## 2.4 Adding a Shell Stage

### Overview

Adding a **Shell Stage** to the deployment pipeline in OCI DevOps simplifies the execution of custom commands. This functionality allows developers to execute bash commands and scripts directly on a container instance host within the tenancy, eliminating the need for complex configurations or dedicated runners.

### Benefits

- Eliminates dependency on dedicated runners or complex configurations in build pipeline
- Allows direct execution of bash commands in OCI environments
- Improves efficiency and productivity of deployment process
- Offers flexibility for inline commands or centralized repository storage

### YAML File Specification

The **command specification YAML file** is the core of Shell Stage configuration. It defines the commands and settings that will be executed during deployment.

#### Integration Methods

- **Inline**: Content specified directly in pipeline configuration
- **Artifact Registry**: Centralized storage for better organization and version control

---

### YAML Parameters

#### `version` (required)

- Defines command specification version
- Supported value: `0.1`
- Absence or invalid value causes Shell Stage failure

#### `component` (required)

- Specifies DevOps component
- Supported value: `command`
- Absence or invalid value causes Shell Stage failure

#### `timeoutInSeconds` (optional)

- Defines timeout for total file execution
- Default value: 8 hours
- Maximum allowed: 8 hours
- Each step can have its own individual timeout

#### `shell` (optional)

- Defines shell to be used globally
- Options: `/bin/sh` or `bash`
- Default value: `bash`

#### `failImmediatelyOnError` (optional)

- Defines if pipeline should stop when encountering error with exit code ≠ 0
- Recommended: `true` for better failure control

---

### Environment Variables

#### Variable Types

- **Custom Variables**: Defined in YAML and accessible in all steps
- **Vault Variables**: Values retrieved from Vault via secret OCID
  - Requires adequate policy in tenancy for access
- **Exported Variables**: Declared and used only within Shell Stages of the same pipeline

---

### Final Considerations

The Shell Stage and YAML specification file offer a powerful and flexible approach to customize the deployment process. By centralizing commands and configurations, developers gain control, organization, and efficiency.

---

> Content continuation will be covered in the next lesson.

## 2.5 Adding a Shell Stage II

### Input Artifacts

**Input artifacts** define the files needed to execute the current Shell Stage. They can be of type `URL` or `generic artifact`.

#### Input Artifact Types

- **URL**:
  - Requires an external, publicly accessible HTTP URL
  - Must include the `location` parameter, which defines the destination path in the local filesystem

- **Generic Artifact**:
  - Requires the following mandatory parameters:
    - `artifactId`: Artifact OCID
    - `registryId`: Artifact Registry OCID
    - `path`: Destination path in local system
    - `version`: Artifact version

---

### `steps` Section in YAML

The `steps` section defines the actions that will be executed within the command specification file.

#### Step Attributes

- **type** (required): Step type that supports the value `command`
- **name** (optional): Friendly step name
- **command** (required): Single-line or multi-line commands, executed in the same shell session
- **shell** (optional): Shell type (`bash` or `/bin/sh`)
- **timeoutInSeconds** (optional): Step timeout (maximum: 8 hours)
- **onFailure** (optional): List of steps to execute in case of failure
- **failImmediatelyOnError** (optional): Defines if pipeline should continue in case of error (exit code ≠ 0)

---

### Shell Stage Use Cases

The Shell Stage offers versatility for various deployment scenarios:

- **Database Schema Migration**
  - Execute schema changes along with software artifact deployment

- **Development or Staging Environment Deployment**
  - Test changes before promoting to production

- **Non-OCI Platform Deployment**
  - WebLogic via CLI
  - AWS, Azure using artifacts generated in OCI

- **SaaS Integration**
  - Commands to interact with services like Oracle Integration Cloud

- **Integration Testing**
  - Simulate dependent services and validate artifacts before deploy

- **Kubernetes Resource Management**
  - Conditional commands to check readiness
  - Define resource creation order

- **Infrastructure Provisioning**
  - Use tools like Terraform or Ansible
  - Create infrastructure for tests or strategies like Highlander/Recreate

---

### Conclusion

The Shell Stage in OCI DevOps offers a powerful and flexible approach to customize and automate deployment processes. With support for custom commands, integration with multiple environments, and detailed control via YAML, this functionality significantly expands DevOps pipeline capabilities.

> Continue following the next topics to further deepen your mastery of OCI DevOps.


# 3. OCI DevOps Project: Deployment Strategies


## 3.1 Deployment Strategies – Blue-Green Deployment

### Overview

The **blue-green deployment strategy** is an approach that allows updating production applications with minimal risk and no downtime. It uses two identical production environments — **blue** (active) and **green** (standby) — switching between them as new versions are validated and approved.

---

### Objective

- Enable safe and continuous application updates
- Avoid downtime during deploys
- Facilitate quick rollback in case of failures
- Support A/B testing and production validations

---

### Practical Example

Tricia, a DevOps engineer, needs to add a medication tracking feature to an e-commerce site. To avoid downtime and ensure transaction stability, she uses the blue-green strategy:

- **Blue Environment**: current version in production, receiving user traffic
- **Green Environment**: new version deployed and validated, with no initial traffic
- After validation, traffic is redirected to the green environment
- The blue environment becomes standby and can be used for rollback or future tests

---

### Stages in OCI DevOps

The blue-green strategy in OCI DevOps consists of up to **four stages**, with two being optional:

1. **Deployment Stage**
   - Selection of two environments (OKE or Instance Group)
   - Choice of artifacts to be deployed
   - Load balancer for Instance Group or NGINX ingress controller for OKE

2. **Invoke Function Stage** *(optional)*
   - Custom function to validate the application in the standby environment

3. **Manual Approval Stage** *(optional)*
   - Manual approval step before traffic switching

4. **Blue-Green Traffic Shift Stage**
   - Redirect 100% of traffic to the validated standby environment

---

### Benefits

- **Zero downtime** during deploys
- **Quick rollback** in case of failures
- **A/B testing** with feature toggles and metric collection
- **Load balancing** facilitated between identical environments

---

### Disadvantages

- **High resource cost**: maintaining two production environments
- **Traffic switching risks**: sessions may fail or require new login
- **Database complexity**: schema changes may affect compatibility between environments

---

### Final Considerations

The blue-green strategy is ideal for organizations seeking security, stability, and flexibility in their deployment processes. Despite costs and complexities, the benefits in terms of reliability and user experience are significant.

> The canary deployment strategy will be covered in the next lesson.

## 3.2 Deployment Strategies – Canary Deployment

### Overview

The **canary deployment strategy** is a technique that reduces the risk of introducing software updates to production. It performs a gradual rollout of the new version to a small subset of users before making it available to everyone.

---

### Objective

- Validate new versions with real users in production
- Mitigate risks of large-scale failures
- Allow quick and safe rollback
- Ensure zero downtime during updates

---

### How It Works

1. The new version is deployed to a **canary environment** (no initial traffic)
2. Validation tests are executed via DevOps pipeline
3. A subset of users is redirected to the canary environment
4. Based on reception and validation, traffic is gradually increased
5. After approval, the version is promoted to the production environment

---

### Stages in OCI DevOps

The canary strategy in OCI DevOps consists of **five stages**, with one being optional:

1. **Canary Deployment Stage**
   - Selection of canary environment (OKE or Instance Group)
   - Choice of artifacts to be deployed
   - Load balancer for Instance Group or NGINX Ingress Controller for OKE

2. **Invoke Function Stage** *(optional)*
   - Custom function to validate the application in the canary environment

3. **Traffic Shift Stage**
   - Partial traffic redirection to the canary environment

4. **Manual Approval Stage**
   - Manual approval step before promotion to production

5. **Production Stage**
   - Deployment of validated version to production environment

---

### Benefits

- **Real testing in production** with real users
- **Quick and safe rollback** to previous version
- **Zero downtime** during updates
- **Side-by-side comparison** between old and new versions

---

### Disadvantages

- **Operational overhead**: multiple environments and complex monitoring
- **Slow rollout**: manual validations may delay release
- **Complex observability**: requires dedicated monitoring systems
- **Exposure to bugs**: early users may face critical failures

---

### Final Considerations

The canary strategy is ideal for organizations wanting to perform controlled tests with real users before releasing a new version at scale. Combined with OCI DevOps CI/CD, it offers a safe, efficient, and feedback-driven release cycle.

> Continue exploring other deployment strategies in the next lesson to enhance your DevOps pipelines.


# 4. OCI DevOps Project: Deployments with Helm Charts

## 4.1 Helm Overview

### What is Helm?

Helm is a tool that facilitates the management of Kubernetes applications. Instead of dealing with multiple complex and error-prone YAML files, Helm allows packaging, installing, and updating Kubernetes applications efficiently through **Helm Charts**.

Helm is comparable to package managers like `pip` for Python or `yum` for CentOS. It's an official Kubernetes project and part of the **Cloud Native Computing Foundation (CNCF)**.

---

### Traditional Deployment Challenges

- Large applications can contain over 40 microservices
- Each service may require multiple Kubernetes resources (Deployment, Service, Secret, etc.)
- Manual deployment in environments like Test, QA, and Prod is laborious and error-prone
- YAMLs are difficult to maintain and scale

---

### Solution: Helm Chart Package

- Helm allows packaging all Kubernetes resources into a single **Chart Package**
- Helm commands easily install and update applications
- The Helm Client reads `kubeconfig` and interacts with Kubernetes via REST API
- All resources defined in YAML are automatically created in the cluster

---

### Helm Architecture

- **Helm Client**: Command-line interface to interact with Kubernetes
- **Helm Chart Package**: Contains application YAML files and configurations
- **Kubeconfig**: File used to authenticate and direct commands to the cluster
- **Kubernetes REST API**: Interface used by Helm to create resources in the cluster

---

### Fundamental Concepts

#### 1. Helm Chart

- Helm package containing all YAML files needed to run an application
- Includes `values.yaml` file with default configurations
- Can be customized according to environment (Test, QA, Prod)

#### 2. Release

- Instance of a Chart running in the Kubernetes cluster
- A Chart can be installed multiple times, generating multiple releases
- Example:
  - `helm install A wordpress` → creates release A
  - `helm install B wordpress` → creates release B

#### 3. Chart Repository

- Repository for storing and sharing Helm Charts
- Similar to GitHub (code) or Docker Hub (images)
- Useful commands:
  - `helm repo add bitnami https://charts.bitnami.com/bitnami`
  - `helm search repo wordpress`

---

### Conclusion

Helm simplifies Kubernetes application deployment by offering:

- Centralized management via Helm Charts
- Automated installation and updates
- Package reuse across multiple environments
- Error reduction and productivity increase

> Next lesson: deep dive into Helm Charts and best practices.

## 4.2 Helm Chart Structure and Basic Commands

### Overview

Helm is a tool that facilitates the management of Kubernetes applications through packages called **charts**. These charts consist of YAML configuration files and templates that are rendered into Kubernetes manifests.

---

### Helm Chart Directory Structure

A typical Helm Chart contains the following components:

#### `templates/`

- Contains template files that will be combined with configuration values
- Rendered into Kubernetes manifests (Deployment, Service, etc.)
- Use Go language template syntax (`{{ ... }}`)

#### `values.yaml`

- File with default configuration values for templates
- Can be overridden during `helm install` or `helm upgrade` commands

#### `chart.yaml`

- Chart metadata: name, version, maintainer, website, dependencies and keywords

#### `LICENSE`

- Chart license

#### `README.md`

- Useful information for chart users

#### `charts/`

- Directory for manually managed chart dependencies

---

### File Types

- **Template Files**: multiple files defining Kubernetes resources
- **Configuration File**: usually single (`values.yaml`) with default values

---

### Basic Helm Commands

#### `helm install`

- Installs a chart from a repository
- Requires repository to be pre-configured

#### `helm list`

- Lists all charts installed in the cluster

#### `helm upgrade`

- Updates a release with new values
- Generates a new revision number for the existing release

#### `helm rollback`

- Reverts a release to a previous version
- Arguments: release name and revision number (optional)

#### `helm uninstall`

- Removes a release and all associated resources
- Releases the release name for future use

---

### Important Notes

- The `values.yaml` file is essential for templates
- Values defined in it can be overridden during installation or update
- Helm offers powerful template rendering to generate final manifests

---

### Conclusion

In this lesson, we explored the structure of a Helm Chart and basic commands to start using Helm for managing Kubernetes applications. With these fundamentals, you can install, update, revert, and remove applications efficiently and safely.

> Next lesson: best practices for creating and maintaining Helm Charts.

## 4.3 Helm Chart Deployment to OKE

### Overview

OCI DevOps Service supports **Helm Chart** deployment directly to **Container Engine for Kubernetes (OKE)** clusters. This functionality allows developers to create continuous integration and delivery pipelines that include Helm deployment automation for OKE environments, with support for automatic rollback.

---

### Prerequisites

Before starting Helm Chart deployment to OKE, ensure:

- Create an OKE cluster (public or private)
- Build the Helm Chart in an OCI DevOps build pipeline
- Store the Helm Chart in **OCI Container Registry** or an **Open Container Initiative (OCI)** compatible repository
- Create a reference to the `values.yaml` file, which must be located in **OCI Artifact Registry**

---

### Helm Chart Structure

- Contains **templates** of YAML files for Kubernetes resources
- Includes `values.yaml` file with default values for templates
- Templates are rendered into Kubernetes manifests during deployment

---

### Deployment Steps

1. **Add Helm Chart stage to deployment pipeline**
2. **Automate deployment to OKE cluster**
3. **Configure automatic rollback in case of failure**
4. **Correctly reference Helm Chart and `values.yaml` file in OCI repositories**

---

### Benefits

- Automates deployment process to OKE
- Reduces manual errors and increases efficiency
- Supports automatic rollback for greater security
- Easily integrates with OCI DevOps CI/CD pipeline

---

### Conclusion

The **Helm Chart Deployment to OKE** feature in OCI DevOps simplifies the Kubernetes application lifecycle. With it, developers can build, test, and deploy releases safely and automatically, leveraging the power of Helm Charts and OKE scalability.

> Next lesson: advanced release management practices with Helm and OCI DevOps.

## 4.4 Provenance and Integrity of Helm Charts in Deployment Pipelines

### Overview

The **provenance and integrity verification** feature for Helm Charts in OCI DevOps was developed to ensure that artifacts deployed to Kubernetes clusters are authentic and secure. It allows validating chart origin and integrity before deployment, mitigating compromise risks.

---

### Challenges Addressed

- Lack of native mechanisms to verify Helm Chart integrity
- Risk of deploying modified or corrupted artifacts
- Need to ensure charts come from trusted sources

---

### OCI DevOps Solution

- Verification of Helm Chart origin and integrity before deployment
- Integration with trusted sources like OCI DevOps pipelines or Helm itself
- New features in OCI DevOps Helm stage:
  - **Helm Provenance**
  - **Helm Verify**

---

### Helm Provenance

- Provenance is the record of a Helm Chart's origin and creation
- Includes metadata like name, version, maintainers, digital signatures, and checksums
- When packaging a chart, Helm generates a provenance file (`.prov`)
- This file serves as a record of authenticity and integrity

---

### Helm Verify

- Command that verifies authenticity and integrity of a Helm Chart
- Validates the provenance file and its digital signatures
- If verification is successful, the chart is considered safe for deployment
- If it fails, Helm issues an alert or error, blocking deployment

---

### Helm Attestation

#### Verification Process

1. Package and sign the Helm Chart with a PGP key pair
2. Generate the provenance file and store it with the chart
3. Send the chart and `.prov` to **OCI Container Registry (OCIR)**
4. Optionally, store the public key in **OCI Vault**
5. During deployment, OCI DevOps verifies integrity using the public key
6. If verification fails, deployment is blocked

---

### Benefits

- Ensures Helm Charts haven't been altered since creation
- Establishes trust in deployed artifacts
- Improves Kubernetes deployment security
- Seamlessly integrates with OCI DevOps CI/CD pipeline

---

### Conclusion

Helm Chart provenance and integrity verification is an important advancement in Kubernetes application security. With this feature, OCI DevOps allows developers to deploy with confidence, knowing their charts are authentic and uncompromised.

> Next lesson: security best practices in DevOps pipelines.

## 4.5 Continuous Testing and OCI Support for External Tools

### Overview

The adoption of automated pipelines doesn't eliminate the need for testing. On the contrary, **continuous testing** is essential to ensure quality, reliability, and speed in the software delivery process. OCI DevOps offers robust support for automated testing and integration with widely used external tools in the market.

---

### Importance of Continuous Testing

- **Early bug identification** in the software development lifecycle (SDLC)
- **Error and rework reduction**
- **Automation of repetitive tests** to accelerate executions
- **Support for testing at all SDLC stages**
- **Shared responsibility** between development and operations teams

#### Integrable Test Types

- Unit tests
- Smoke tests
- Regression suites
- API testing
- Performance testing
- Load testing
- Endurance testing

---

### Example Pipeline with Tests

1. Developers approve code merge in repository
2. CI/CD pipeline detects changes and starts build
3. Build server executes unit tests as initial verification
4. Automated tests are executed against the build
5. Failures interrupt pipeline and notify responsible parties
6. Success results in deployment to production environments

---

### Integration with External Tools

OCI DevOps is flexible and integrates with popular DevOps tools like:

- **Jenkins**
- **GitLab**
- **GitHub**
- **Spinnaker**

#### Supported Plugins and Tools

- **Chef Knife Plugin**: OCI interaction via Chef
- **Ansible Collection**: OCI resource provisioning with Ansible
- **Grafana Plugin**: OCI metrics visualization in Grafana dashboards
- **OCI DevOps Plugin for Jenkins**: Artifact upload and deployment execution
- **Compute Jenkins Plugin**: OCI resource management via Jenkins
- **Terraform Provider**: Connection with OCI services for infrastructure as code
- **Terraform Kubernetes Installer**: Kubernetes installation in OCI via Terraform

---

### Jenkins Integration Example

- Jenkins hosted in OCI to centralize build automation
- GitHub manages source code and triggers builds after each commit
- Web applications are deployed via CI/CD pipeline in OKE
- Jenkins plugin triggers deployment pipeline in OCI DevOps
- Tested and registered artifacts are deployed with OCI native benefits

---

### Conclusion

**Continuous testing** accelerates and strengthens CI/CD pipelines, ensuring high-quality software deliveries. **OCI DevOps** stands out for its ability to integrate with external tools, allowing teams to choose the best combinations for their business needs.

> Next lesson: security and observability strategies in DevOps pipelines.


