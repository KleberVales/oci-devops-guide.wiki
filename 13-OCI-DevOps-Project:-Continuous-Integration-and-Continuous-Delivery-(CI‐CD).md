# Introduction to CI/CD

## Overview

In this module, we introduce CI/CD (Continuous Integration and Continuous Deployment) practices and explore how they are implemented using Oracle Cloud Infrastructure (OCI) DevOps services. The goal is to understand how automation can streamline software delivery, reduce manual errors, and minimize operational costs.

## Key Concepts

- **CI/CD Pipeline**: The backbone of modern DevOps environments, bridging development and operations by automating build, test, and deployment processes.
- **Continuous Integration (CI)**: Encourages frequent, incremental code changes. Each change triggers automated builds and tests to ensure code reliability.
- **Continuous Deployment (CD)**: Extends CI by automatically or manually deploying validated code changes to production environments.
- **Continuous Feedback**: Includes monitoring and performance optimization to ensure system health and notify teams of potential issues.

## OCI DevOps Workflow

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

## Benefits of CI/CD Automation

- Eliminates repetitive manual tasks.
- Reduces human errors.
- Enables faster product iteration.
- Provides standardized feedback loops.
- Accelerates delivery of software to customers.

## Next Steps

While this module focuses on the core CI/CD components, additional observability and security services such as Monitoring, Notifications, Logging, Vault, and IAM Policies will be covered in future modules.

---

By mastering CI/CD practices and OCI DevOps tools, teams can build robust, scalable, and cloud-native applications with greater efficiency and reliability.

# Build Pipeline

## Overview

The Build Pipeline is the heart of the Continuous Integration workflow in OCI DevOps, responsible for compiling, testing, and preparing software applications before deployment.

## High-Level Flow

```text

Desenvolvedores → Commit no Repositório → Trigger do Build Pipeline → 
Build Runner → Execução dos Build Steps → Geração de Artefatos → 
Repositórios OCI → (Opcional) Trigger Deployment Pipeline

```

## Prerequisites

- OCI DevOps project created and configured
- Code repository configured
- Build specification file (build_spec.yaml)
- Logging capabilities enabled
- Adequate permissions for pipeline to interact with other OCI services

## Build Specification File (build_spec.yaml)

YAML configuration file that defines build steps and settings.

### File Structure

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

## Supported Artifact Types

- Container Images - Built Docker images
- Deployment Configuration Files - YAML for instance groups
- Kubernetes Manifests - Specifications for Kubernetes
- Generic Artifacts - Universal files

## Build Pipeline Stages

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

## Pipeline Execution

### Trigger Methods

- Manual
   - "Start Manual Run" button in OCI Console

- Automatic
   - Repository event-based triggers:
      - OCI Code Repository
      - GitLab
      - GitHub

- Events: Push, Pull Request

### Monitoring

- Console: Shows graph with stages and progress
- Build History: Status and results of previous builds
- Logs: Execution details for troubleshooting

## Management

### Supported Operations

- Create, edit, delete pipelines
- Configure parameters
- Customize stages
- Monitor progress

# OCI DevOps Deployment Pipeline

## Overview

The **Deployment Pipeline** is an essential component of the *continuous deployment* process within a DevOps project. It is responsible for delivering artifacts to target environments, following specific requirements defined by the workflow.

---

## When to Use Continuous Deployment

### ✅ Suitable Scenarios

- Faster feature releases
- Deployment is a continuous routine in the business
- Need to discover issues before production release
- Resources available to automate development cycle with minimal manual intervention

### ❌ Unsuitable Scenarios

- One-time deployment
- Automated tests not mature enough
- Business cases requiring User Acceptance Test (UAT) before production
- High-risk, high-profile projects

---

## Continuous Delivery vs Continuous Deployment

### Continuous Delivery

- Includes at least one manual step for approval and production deployment
- May include additional manual or automatic steps in complex projects

### Continuous Deployment

- Automatic releases of every change that passes the production pipeline
- No human intervention
- Automatic deploy if all tests pass

---

## Deployment Pipeline Advantages

- **Automatic Trigger**: Automatic execution from existing CI platforms
- **Manual Trigger**: On-demand execution as needed
- **Multi-environment**: Deploy to different environments in multiple regions
- **Flexible Approaches**: Parallel or serial execution
- **Complete Automation**: Includes testing and delivery for dev, testing, staging and production
- **Manual Approval**: Possibility to include manual approval stages

## Deployment Pipeline Workflow

graph TB
    A[Build Output] --> B[Container Registry]
    A --> C[Artifact Registry]
    B --> D[Target Environment]
    C --> D
    D --> E[Deployment]
    E --> F[Logging Service]
    E --> G[Notification Service]

## Detailed Steps

- Storage: Build output stored as image in Container Registry
- Copy: Image artifacts and configuration files copied to target environment
- Deployment: Artifacts deployed and ready for operation
- Logging & Monitoring: Logs sent to OCI Logging Service for auditing

## Release Strategy

graph LR
    A[Build Pipeline] --> B[Test Environment]
    B --> C[Staging Environment]
    C --> D[Canary Test]
    D --> E[Production]

## Release Stages

### Release Environments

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

## Deployment Pipeline Management

### Supported Operations

- **Editing**: Add, modify or delete stages
- **Configuration**: Define parameters to override default values
- **Execution**: Manual or automatic via build pipeline
- **Monitoring**: Real-time tracking of each stage's progress
- **Rollback**: Revert to previous version in case of failure

---

## Stage Types

### 1. Deployment Environment Stage

- Selection of target environment for deploy
- Supported environments:
  - Oracle Kubernetes Engine (OKE)
  - Instance Groups
  - Functions

### 2. Control Stage

- Pipeline progress management
- Coordination between different stages

### 3. Integration Stage

- Function invocation for custom logic
- Custom script execution

---

## Parameter Configuration

### Characteristics

- **Placeholders**: Names that exist in DevOps resources
- **Scope**: Available for all resources within the pipeline
- **Values**: Must be defined before pipeline execution

### Precedence

- **Argument Value**: Overrides default value during execution
- **Build Pipeline**: Parameters defined in build take precedence over deployment ones

## Pipeline Execution

### Trigger Methods

- **Automatic**: Via build pipeline (Trigger Deployment Stage)
- **Manual**: Through OCI Console

---

### Organization

- **Editing**: Add/remove stages as needed
- **Update**: Name, parameters and artifacts
- **Re-execution**: Previous deployments can be rerun
- **Deletion**: Requires prior removal of all associated stages

---

### Artifact Selection

#### Mapping

Artifacts generated by build pipeline are mapped to:

- **Manifest Files**: For OKE clusters
- **Deployment Files**: For instance groups
- **Container Images**: For container environments
- **Functions**: For serverless deployment

---

### Monitoring and Visualization

#### Deployment View

- **Dashboard**: Real-time visualization
- **Status**: Order and progress of stages
- **Logs**: Real-time logs during execution

#### Color Code

- 🟡 **Yellow**: Stage running
- 🟢 **Green**: Stage completed successfully
- 🔴 **Red**: Stage failed

#### History

- **Snapshot**: Pipeline capture during deployment
- **Tracking**: Monitored progress
- **History**: Actions maintained for auditing

---

### Rollback Strategy

#### Configuration

- **Planning**: Must be defined during stage creation
- **Objective**: Minimize downtime in case of failure

#### Rollback Types

##### Automatic

- **Activation**: "Yes" option during pipeline creation
- **Behavior**: Automatic rollback to last successful version
- **Validation**: If it fails, release is automatically reverted
- **Execution**: Stages in progress continue, new stages are blocked

##### Manual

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

# Adding a Shell Stage

## Overview

Adding a **Shell Stage** to the deployment pipeline in OCI DevOps simplifies the execution of custom commands. This functionality allows developers to execute bash commands and scripts directly on a container instance host within the tenancy, eliminating the need for complex configurations or dedicated runners.

---

## Benefits

- Eliminates dependency on dedicated runners or complex configurations in build pipeline
- Allows direct execution of bash commands in OCI environments
- Improves efficiency and productivity of deployment process
- Offers flexibility for inline commands or centralized repository storage

---

## YAML File Specification

The **command specification YAML file** is the core of Shell Stage configuration. It defines the commands and settings that will be executed during deployment.

### Integration Methods

- **Inline**: Content specified directly in pipeline configuration
- **Artifact Registry**: Centralized storage for better organization and version control

---

## YAML Parameters

### `version` (required)

- Defines command specification version
- Supported value: `0.1`
- Absence or invalid value causes Shell Stage failure

### `component` (required)

- Specifies DevOps component
- Supported value: `command`
- Absence or invalid value causes Shell Stage failure

### `timeoutInSeconds` (optional)

- Defines timeout for total file execution
- Default value: 8 hours
- Maximum allowed: 8 hours
- Each step can have its own individual timeout

### `shell` (optional)

- Defines shell to be used globally
- Options: `/bin/sh` or `bash`
- Default value: `bash`

### `failImmediatelyOnError` (optional)

- Defines if pipeline should stop when encountering error with exit code ≠ 0
- Recommended: `true` for better failure control

---

## Environment Variables

### Variable Types

- **Custom Variables**: Defined in YAML and accessible in all steps
- **Vault Variables**: Values retrieved from Vault via secret OCID
  - Requires adequate policy in tenancy for access
- **Exported Variables**: Declared and used only within Shell Stages of the same pipeline

---

## Final Considerations

The Shell Stage and YAML specification file offer a powerful and flexible approach to customize the deployment process. By centralizing commands and configurations, developers gain control, organization, and efficiency.

---

> Content continuation will be covered in the next lesson.

# Adding a Shell Stage II

## Input Artifacts

**Input artifacts** define the files needed to execute the current Shell Stage. They can be of type `URL` or `generic artifact`.

### Input Artifact Types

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

## `steps` Section in YAML

The `steps` section defines the actions that will be executed within the command specification file.

### Step Attributes

- **type** (required): Step type that supports the value `command`
- **name** (optional): Friendly step name
- **command** (required): Single-line or multi-line commands, executed in the same shell session
- **shell** (optional): Shell type (`bash` or `/bin/sh`)
- **timeoutInSeconds** (optional): Step timeout (maximum: 8 hours)
- **onFailure** (optional): List of steps to execute in case of failure
- **failImmediatelyOnError** (optional): Defines if pipeline should continue in case of error (exit code ≠ 0)

---

## Shell Stage Use Cases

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

## Conclusion

The Shell Stage in OCI DevOps offers a powerful and flexible approach to customize and automate deployment processes. With support for custom commands, integration with multiple environments, and detailed control via YAML, this functionality significantly expands DevOps pipeline capabilities.

> Continue following the next topics to further deepen your mastery of OCI DevOps.



