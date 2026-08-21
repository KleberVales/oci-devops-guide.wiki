# 1. Terraform: Infrastructure as Code

## 1.1 What is Infrastructure as Code?
## 1.2 Benefits and Overview
## 1.3 Terraform Commands
## 1.4 Variables
## 1.5 Provider
## 1.6 Resources
## 1.7 Outputs
## 1.8 Modules
## 1.9 State
## 1.10 Preparing the Environment
## 1.11 Terraform Workflow
## 1.12 Change Infrastructure - Updating Your Configuration Files

# 2. OCI Resource Manager

## 2.1 Resource Manager Introduction and Concepts
## 2.2 Creating Your First Stack
## 2.3 Using Source Providers
## 2.4 Importing Existing Infrastructure
## 2.5 Drift Detection
## 2.6 Templates
## 2.7 Remote-exec and Endpoints


---
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---

# 1. Terraform: Infrastructure as Code

## 1.1 What is Infrastructure as Code?

### 📌 Overview

Infrastructure as Code (IaC) is the practice of managing and provisioning IT infrastructure through machine-readable configuration files, instead of manual and interactive tools. This approach brings:

- Efficiency: reduces manual tasks and optimizes resource usage.
- Consistency: ensures uniformity and predictability in processes and configurations.
- Scalability: allows systems to handle increasing loads without compromising performance or reliability.

### 🎯 Objective 1 – Terraform Fundamentals

- What Terraform is and why it's important in the IaC context.
- Core concepts:
   - Providers
   - Resources
   - State
- Basic Terraform workflow:
   - init → initialize environment
   - plan → view execution plan
   - apply → apply changes
   - destroy → remove infrastructure

### 🎯 Objective 2 – Terraform with Oracle Cloud Infrastructure (OCI)

- Terraform configuration to interact with OCI.
- OCI resource management with Terraform, including:
   - Compute instances
   - Network components
   - Storage
- Implementation of practical examples and real use cases to consolidate learning.

### 🎯 Objective 3 – OCI Resource Manager

- Introduction to OCI Resource Manager, Oracle's managed service for Terraform.
- Benefits:
   - Simplifies infrastructure as code management.
   - Automates tasks with greater reliability.
- Advanced features:
   - Job creation and management
   - Drift detection (detection of deviations between declared configuration and actual state)
   - Integration with corporate automation flows.

## 1.2 Benefits and Overview

### 📌 Overview

Terraform, developed by HashiCorp, is one of the most popular and versatile Infrastructure as Code (IaC) tools. It allows automating the provisioning, updating, and destruction of infrastructure resources, reducing manual effort and human errors.

With Terraform, you can:

- Ensure consistency between environments (development, test, and production).
- Scale resources according to demand, ideal for dynamic workloads.
- Version infrastructure in systems like Git, enabling collaboration and traceability.
- Work with multiple cloud providers and on-premises environments in a unified way.
- Reuse configurations through modules, simplifying complex architectures.
- Maintain a clear audit trail of changes, reinforcing transparency and compliance.

### ⚙️ Essential Terraform Concepts

🔑 1. Fundamental Commands

- terraform init → initializes environment and downloads necessary plugins.
- terraform plan → shows execution plan before applying changes.
- terraform apply → applies changes and provisions resources.
- terraform destroy → removes created infrastructure.

🔌 2. Providers

- Plugins that allow Terraform to interact with cloud providers and APIs.
- Define available resources and data sources.

🏗️ 3. Resources

- Are the central building blocks of infrastructure.
- Represent services like virtual machines, databases, networks, storage, among others.

📦 4. Variables

- Make configuration files flexible and reusable.
- Allow parameterizing values without changing main code.

📤 5. Outputs

- Extract and display useful information from configuration.
- Facilitate data sharing between different parts of infrastructure.

🧩 6. Modules

- Group related resources into reusable packages.
- Promote organization, standardization, and code reuse.

📂 7. State

- File that maintains current infrastructure state.
- Essential for Terraform to know what already exists and what needs to be changed.
- Ensures consistency between code and provisioned resources.

### ✅ Conclusion

Understanding these fundamental Terraform concepts is the first step to efficiently managing and automating your infrastructure. By mastering commands, providers, resources, variables, outputs, modules, and state, you'll be prepared to apply IaC best practices in any environment.

## 1.3 Terraform Commands

### 📌 Overview

The Terraform CLI (Command Line Interface) is the tool used to interact with Terraform, allowing you to create, manage, and deploy infrastructure as code resources. It's essential for executing IaC workflows efficiently and automatically.

### 🔑 Main Terraform Commands

- terraform version
   - Displays the currently installed Terraform version.
   - Useful for ensuring consistency in team environments.

- terraform init
   - Prepares the working directory for other commands.
   - Initializes backend configuration and downloads necessary providers and modules.
   - Is the first step before any operation.

- terraform validate
   - Verifies if configuration files are syntactically valid and consistent.
   - Helps identify errors before executing changes.

- terraform plan
   - Shows changes that will be applied based on current configuration.
   - Generates an execution plan for review before application.

- terraform apply
   - Executes proposed actions from the plan.
   - Creates, updates, or removes resources to align infrastructure with code.

- terraform destroy
   - Removes all resources defined in configuration.
   - Useful for tearing down environments that are no longer needed.

- terraform output
   - Displays output values defined in root module.
   - Facilitates information sharing between configurations or summarizing current state.

- terraform fmt
   - Reorganizes configuration files in standard Terraform style.
   - Maintains consistency and readability in code, facilitating collaboration.

### ✅ Conclusion

Mastering these fundamental Terraform commands is essential for efficiently, securely, and collaboratively managing infrastructure as code. They compose the core of Terraform workflow, from initialization to controlled resource destruction.

## 1.4 Variables

### 📌 Overview

Variables in Terraform allow making configurations more dynamic, reusable, and easier to maintain. They enable parameterization of configuration files, simplifying adjustments without needing to directly modify resource blocks.

### 🏗️ Variable Definition

- A variable block can contain:
- description → explains the variable's purpose.
- type → defines data type (e.g., string, number, bool).
- default → default value used if no other is provided.
- validation → rules to ensure provided value is valid.

Example:

```Hcl
variable "compartment_ID" {
  description = "OCI compartment OCID"
  type        = string
  default     = "default_compartment_ID"
  validation {
    condition     = length(var.compartment_ID) > 0
    error_message = "compartment_ID must be provided."
  }
}

variable "availability_domain" {
  description = "OCI availability domain name"
}
```

### 📦 Using Variables in Resources

Variables are referenced with the prefix var. within resource blocks.

Example usage in an OCI Instance resource:

```Hcl

resource "oci_core_instance" "example_instance" {
  availability_domain = var.availability_domain
  compartment_id      = var.compartment_ID
  # outros parâmetros...
}

```

This ensures the instance is created in the compartment and availability domain defined dynamically.

### 📂 terraform.tfvars File

- The terraform.tfvars file is used to assign values to variables.
- It separates configuration data from infrastructure code, keeping files cleaner and more organized.

Example of terraform.tfvars:

```Hcl

compartment_ID       = "ocid1.compartment.oc1..aaaaexample"
availability_domain  = "Uocm:PHX-AD-1"

```

These values are automatically applied to the variables defined in the code.

### ✅ Benefits of Using Variables

- Flexibility: easy adaptation to different environments (dev, test, prod).
- Reuse: avoids code duplication.
- Simplified maintenance: centralized changes in variables, without directly modifying resources.
- Scalability: facilitates adjustments in large infrastructures.

## 1.5 Provider

### 📌 Overview

A Terraform provider is a plugin that allows Terraform to interact with a specific infrastructure platform — such as Oracle Cloud Infrastructure (OCI), Docker, or on-premises environments. Providers are essential components that function as a bridge between Terraform configuration files and the services you want to manage.

Each provider implements its own set of resources, data sources, and specific functionalities, allowing you to control and automate infrastructure in a consistent and centralized manner.

### 🧭 Provider Types

1. Cloud Providers
   - Interact with cloud platforms like OCI, AWS, Google Cloud, among others.
   - Allow management of VMs, networks, storage, and other cloud resources.

2. On-Premises Providers
   - Support local infrastructure with tools like VMware, OpenStack, and Docker.
   - Automate physical and virtual resources in private data centers.

3. Specialized Providers
   - Manage specific services such as:
      - DNS
      - Databases (MySQL, PostgreSQL)
      - CDNs
      - Monitoring tools (Prometheus)
   - Expand Terraform usage beyond traditional infrastructure.

### ⚙️ Provider Configuration

- 🔹 required_providers Block

Defines the logical name of the provider and its source:

```Hcl

terraform {
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = ">= 4.0.0"
    }
  }
}

```

source: indicates where to find the plugin (Terraform Registry, private repository, etc.).

version: ensures compatibility and stability by defining the desired version.

- 🔹 provider Block

Contains authentication and configuration details:

```Hcl

provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}

```

- Values can be defined directly or referenced via terraform.tfvars.
- Token-based authentication can also be used by changing parameters as needed.

### ✅ Best Practices

- Always define the provider identifier correctly to ensure Terraform locates and uses the appropriate plugin.
- Use versioning to avoid incompatibilities in collaborative environments.
- Centralize credentials and sensitive parameters in files like terraform.tfvars to facilitate maintenance.

### 🎯 Conclusion

Understanding and correctly configuring providers is fundamental to leveraging Terraform's full potential. They allow you to manage a wide range of resources — in cloud, on-premises, or specialized services — from a single configuration file, promoting automation, consistency, and scalability.

## 1.6 Resources

### 📌 Overview

In Terraform, resources are the fundamental building blocks used to construct and manage infrastructure components. They represent services and elements like virtual machines, networks, storage volumes, databases, and much more. Each resource is defined declaratively, specifying the desired state of the infrastructure.

### 🧩 Resource Types

Resources can be grouped into categories, each with distinct purposes:

- Compute: virtual machine instances, containers, etc.
- Network: VCNs, subnets, gateways, security rules.
- Storage: block volumes, object buckets, files.
- These groups are often organized under the core prefix, such as in oci_core_instance.

### ⚙️ Resource Block Structure

```Hcl

resource "oci_core_instance" "example_instance" {
  availability_domain = var.availability_domain
  compartment_id      = var.compartment_ID
  shape               = "VM.Standard2.1"
  metadata = {
    ssh_authorized_keys = file("~/.ssh/id_rsa.pub")
  }
  # outros atributos...
}

```

- resource: keyword that starts the block.
- "oci_core_instance": resource type (compute instance in OCI).
- "example_instance": unique resource name within the configuration.
- Attributes: key-value pairs that define resource properties.
   - Can be required or optional, depending on the type.
- metadata: additional block for extra configurations, such as SSH keys.

## 1.7 Outputs

### 📌 Overview

In Terraform, the concept of outputs allows extracting and displaying information from provisioned resources after applying configurations. Outputs are defined in configuration files to make resource attributes or values externally accessible or referenceable by other parts of the infrastructure.

### 🧩 Purpose of Outputs

- Display important values after provisioning (e.g., IDs, IPs, names).
- Share data between modules or between different configurations.
- Facilitate integration with external scripts or automation tools.
- Assist in debugging and understanding the current state of infrastructure.

### ⚙️ Usage Example

- 🔹 Resource Block

```Hcl

resource "oci_core_subnet" "example_subnet" {
  # configurações do subnet...
}

resource "oci_core_instance" "example_instance" {
  subnet_id      = oci_core_subnet.example_subnet.id
  compartment_id = var.compartment_ID
  # outras configurações...
}

```

The example_instance resource dynamically references the created subnet ID, ensuring Terraform manages dependencies correctly.

- 🔹 Output Block

```Hcl

output "subnet_id" {
  value = oci_core_subnet.example_subnet.id
}

```

- 🔹 Output Block

```Hcl

output "subnet_id" {
  value = oci_core_subnet.example_subnet.id
}

```

- After applying the configuration (terraform apply), Terraform will display the subnet ID as a result.
- This is useful for post-provisioning summary or for use in external scripts.

### ✅ Benefits

- Automation: facilitates using values in CI/CD pipelines.
- Organization: separates infrastructure logic from data presentation.
- Flexibility: allows reusing values without code duplication.

### 🎯 Conclusion

Outputs are a powerful tool for summarizing, sharing, and connecting resources inside and outside Terraform. By using outputs correctly, you improve the maintenance, integration, and traceability of your infrastructure as code.

## 1.8 Modules

### 📌 Overview

Modules in Terraform are self-contained packages of configurations that group related resources. They allow encapsulating and reusing infrastructure components, making your configurations more modular, organized, and easier to maintain.

### 🧩 Module Structure

A typical module contains:

- Input variables (variables.tf) → make the module flexible and reusable.
- Resources (main.tf) → define infrastructure components.
- Outputs (outputs.tf) → expose useful information after provisioning.

Example module located in modules/compute-instance/main.tf:

- Defines variables like instance_name, image_ID, and subnet_ID.
- Creates an OCI instance called example_instance, using variable values.

### 🔗 Using Module in Main File

In the main.tf file at the project root:

```Hcl

module "compute_instance" {
  source         = "./modules/compute-instance"
  instance_name  = "web-server"
  image_ID       = "ocid1.image.oc1..example"
  subnet_ID      = "ocid1.subnet.oc1..example"
}

``` 

- The module block references the module path.
- Provided values are passed to the module variables.
- The example_instance resource will be created based on these values.

### ✅ Module Benefits

- Reuse: use the same module in different environments (dev, test, prod).
- Standardization: maintains consistency in resource creation.
- Simplified maintenance: changes in the module propagate to all uses.
- Scalability: facilitates infrastructure growth with less effort.

### 🎯 Conclusion

By encapsulating components in modules, you transform your infrastructure into more scalable, reusable, and reliable code. Modules are ideal for teams seeking organization and efficiency in managing complex environments.

## 1.9 State

### 📌 Overview

Terraform state is a critical part of Terraform's operation. It maintains the mapping between configuration files and actual resources created in the infrastructure. The default state file is called terraform.tfstate and is essential for Terraform to know what already exists, what needs to be updated, and what should be destroyed.

### 🧩 State File Structure

The state file is a JSON that contains:

- Terraform version information.
- Managed resources and their attributes.
- Configurations and parameters used in creation.
- Metadata and dependencies between resources.

This detail allows Terraform to understand the current infrastructure and plan changes accurately.

### 🔄 State File Functions

- Current state tracking: maintains information about all created resources.
- Dependency management: ensures resources are created, updated, or destroyed in correct order.
- Concurrency control: uses state locking to prevent multiple operations from executing simultaneously on the same file, preventing conflicts.

### 🔐 State File Security

- The file may contain sensitive data (resource attributes, credentials, metadata).
- Should be protected against unauthorized access.
- Remote storage is recommended for enhanced security and collaboration.

### 🌐 Remote Storage

Terraform supports backends to store the state file remotely, such as:

- OCI Object Storage Buckets
- OCI Resource Manager
- HashiCorp Cloud

Benefits:

- Enhanced security (encryption and access control).
- Team collaboration (shared and secure access).
- Disaster recovery (backup and versioning).

## 1.10 Preparing the Environment

### 📌 Overview

Before creating your first Terraform configuration with Oracle Cloud Infrastructure (OCI), you need to prepare the environment. This process ensures Terraform is installed correctly and authentication with OCI is configured securely and efficiently.

### 🖥️ Terraform Installation

- Download: get the appropriate Terraform package for your operating system.
- Extraction: uncompress downloaded files.
- PATH: add Terraform binary to system PATH for terminal access.
- Verification: execute terraform version to confirm installation.

### ☁️ Using OCI Cloud Shell

- Cloud Shell is a browser-based shell environment, pre-configured with Terraform.
- It comes integrated with your OCI tenancy, ready for immediate use.
- In this course, examples use Cloud Shell to simplify step reproduction.

### 🔑 Parameter Evaluation Order in Terraform

Terraform checks authentication parameters in the following priority order:

1. Configuration in provider block → highest priority.
2. Environment variables (e.g., export OCI_TENANCY_OCID=...).
3. Non-default profile in OCI configuration file (e.g., dev).
4. DEFAULT profile in OCI configuration file → used as fallback.

### 🐧 Linux Example

- Export environment variables directly:

```bash

export OCI_TENANCY_OCID="ocid1.tenancy.oc1..example"
export OCI_USER_OCID="ocid1.user.oc1..example"
export OCI_REGION="us-ashburn-1"

```

- These variables can also be defined in bash profiles for automatic loading.

### 🪟 Windows Example

- Set environment variables via PowerShell or System Settings.

### 🔐 Authentication with Security Token

- Security token can be used instead of API keys.
- The provider block becomes simpler since the token already contains necessary credentials.
- The token automatically expires after a period, ensuring additional security.

## 1.11 Terraform Workflow

### 📌 Overview

In this lesson, we learned how to create the first Terraform configuration in Oracle Cloud Infrastructure (OCI) and navigate the basic Terraform workflow. The process involves everything from writing the configuration file to creating and destroying resources, ensuring a complete infrastructure as code provisioning cycle.

### 🧩 Terraform Workflow Structure

1. Terraform Configuration File (main.tf)
   - File written in HCL (HashiCorp Configuration Language).
   - Contains provider blocks, resources, and variables.
   - Initial example: creating a VCN (Virtual Cloud Network) in OCI.

2. terraform init
   - Initializes the working environment.
   - Downloads necessary providers (e.g., oracle/oci).
   - Creates .terraform folder and log files.

3. terraform plan
   - Compares configuration with current infrastructure state.
   - Generates an execution plan showing what will be created, changed, or destroyed.
   - Example: plan indicating creation of 1 resource (VCN).

4. terraform apply
   - Applies changes described in the plan.
   - Creates, updates, or removes resources to align infrastructure with code.
   - Requires confirmation with "yes".
   - Displays OCID of created resource (e.g., VCN01).

5. terraform destroy
   - Removes all resources defined in configuration.
   - Reads state file and ensures correct destruction order.
   - Requires confirmation with "yes".
   - Example: removal of previously created VCN.

### 🖥️ OCI Cloud Shell Demonstration

- Using Code Editor in OCI Console to create iac directory and main.tf file.
- Initial provider block configuration (with commented lines for Cloud Shell).
- Creation of oci_core_virtual_network resource with parameters:
   - compartment_id (iac compartment OCID).
   - cidr_block, dns_label and display_name.
- Execution of init, plan, apply, and destroy commands directly in Cloud Shell.

## 1.12 Change Infrastructure - Updating Your Configuration Files

### 📌 Overview

In this lesson, we learned how to modify Terraform configurations to add more resources, improve reusability, and increase infrastructure management capability. The process involves:

- Using variables.
- Separating main.tf file into multiple files (variables.tf, provider.tf, etc.).
- Creating a terraform.tfvars file to store environment-specific values.
- Implementing modules to encapsulate and reuse resources.

### 🗂️ File Organization

- main.tf → contains main configuration (providers, resources, modules).
- variables.tf → defines variables like region, compartment_ocid, vcn01_cidr_block, vcn01_display_name.
- provider.tf → stores provider configuration block.
- terraform.tfvars → contains values assigned to variables, allowing reuse in different environments.

Terraform automatically combines all .tf files in the directory before applying, ensuring correct order.

### 🔧 Using Variables

- We replaced fixed values with variables (var.region, var.compartment_ocid, etc.).
- This increases flexibility and facilitates maintenance.
- The terraform.tfvars file allows defining different values for each environment (e.g., dev, test, prod).

### 📦 Introduction to Modules

- We created a vcn_module directory to encapsulate VCN (Virtual Cloud Network) creation.
- Module structure:
   - main.tf → defines the resource (oci_core_virtual_network).
   - variables.tf → declares variables used within the module.
   - outputs.tf → exposes values that can be reused outside the module (e.g., VCN OCID).
- In the root main.tf, we replaced the resource block with module invocation:

```Hcl
module "vcn01" {
  source              = "./vcn_module"
  compartment_ocid    = var.compartment_ocid
  vcn01_cidr_block    = var.vcn01_cidr_block
  vcn01_display_name  = var.vcn01_display_name
}
```

### 🔄 Workflow Execution

1. terraform init → re-executed after introducing modules, to validate and download dependencies.
2. terraform plan → shows execution plan, now based on the module.
3. terraform apply → creates the VCN as defined in the module.
4. Module reuse → we copied the module invocation to create a second VCN (vcn02), this time passing values directly in the module block.

### ✅ Conclusion

- Separating files (main.tf, variables.tf, provider.tf, terraform.tfvars) improves organization and readability.
- Using variables and tfvars allows reuse and flexibility across environments.
- Creating modules promotes standardization, reuse, and infrastructure scalability.
- This is the first step toward exploring more advanced features, such as OCI Resource Manager.


# 2. OCI Resource Manager

## 2.1 Resource Manager Introduction and Concepts

OCI Resource Manager is a managed service from Oracle Cloud Infrastructure (OCI) that automates the provisioning and management of cloud resources using Terraform. It allows DevOps teams and infrastructure administrators to manage environments consistently, securely, and efficiently, without needing to manually execute Terraform commands.

### Key Concepts

- Configuration Source Provider
Allows accessing external configurations and integrating them with OCI. Supports providers like Bitbucket, Bitbucket Cloud, GitHub, and GitLab, ensuring integration with version control systems.

- Configuration
Refers to the set of Terraform files that define variables, resources, and providers. It's the foundation of all infrastructure managed by Resource Manager.

- Stacks
Represent a collection of Terraform configurations that define and organize infrastructure resources as a single unit, facilitating consistency and reuse.

- Actions (Available Actions on a Stack)
   - Plan: shows changes that would be applied before executing.
   - Apply: creates or updates resources defined in the configuration.
   - Destroy: removes previously created resources.
   - Edit: allows modifying the configuration.
   - Drift Detection: detects differences between declared configuration and actual infrastructure.
   - Import State: imports current state of existing resources into Terraform.

- Jobs
Represent operations executed on stacks (creation, update, or destruction).

   - Accepted: request received.
   - In Progress: executing.
   - Succeeded: completed successfully.
   - Failed: execution failed.
   - Cancelling: in cancellation process.
   - Canceled: operation canceled.

- Templates
Standardized configuration templates that allow reusing infrastructure patterns across different environments. Ensure consistency, reduce errors, and accelerate provisioning process.

## 2.2 Creating Your First Stack

In this section, we'll see how to create the first stack in OCI Resource Manager, step by step, using an existing Terraform configuration.

### Step 1 – Prepare Terraform Configuration

1. Locate your project's .tf files (excluding terraform.tfstate or *.tfvars).
2. Create a .zip file containing only necessary configuration files and modules.
   - Example command:

         ```bash

             zip -ur myconf.zip *.tf

          ```

    - The -r parameter ensures recursive inclusion (for modules).

3. Verify the contents of the compressed file:

```bash

unzip -l myconf.zip

```

### Step 2 – Upload to OCI Resource Manager

1. Access OCI console → Developer Services → Resource Manager → Stacks.
2. Click Create Stack and select Zip File as configuration source.
3. Upload the .zip file.
   - Object Storage or Git Provider could also be used, but .zip is simpler in this case.
4. Define:
   - Stack name (e.g., My First Stack).
   - Description (optional).
   - Compartment where it will be created.
   - Terraform version (e.g., 1.2 – the latest supported).

### Step 3 – Variables

After upload, the wizard will request values for variables defined in Terraform code:

- Some may be automatically filled (e.g., compartment OCID, region).
- Others require manual input, such as:
   - subnet_cidr_block → example: 10.0.1.0/24
   - vcn_name → example: vcn01

### Step 4 – Review and Stack Creation

- Review information.
- Click Create (without selecting Run Apply automatically to see all steps).
- The stack is now created and ready for execution.

### Step 5 – Executing Plan

- Go to the stack and select Plan.
- Resource Manager will display real-time logs.
- Result will show:
   - Resources to add
   - Resources to change
   - Resources to destroy
- Example output:
   - 2 resources to be added
   - Nothing to modify or destroy

### Step 6 – Executing Apply

- After reviewing plan, click Apply.
- Logs are displayed, and at the end you'll see Apply Complete message.
- Resources defined in Terraform are now created in OCI.

### Step 7 – Resource Verification

- Navigate to Networking → Virtual Cloud Networks.
- Confirm VCNs and subnets were created according to configuration.

### Step 8 – Editing a Stack

There are two main ways to edit a stack:

1. Upload new .zip
   - Click Edit Stack.
   - Upload new .zip with Terraform changes.
   - Example: change VCN Name from vcn01 to vcn02.
   - Run Plan → Apply again.

2. Edit directly in OCI Code Editor
   - Access Edit Terraform Configuration in Code Editor.
   - Modify files directly in console (e.g., change vcn02 to vcn03).
   - Save changes.
   - Run Plan or Apply directly from editor.

## 2.3 Using Source Providers

OCI Resource Manager allows using Terraform Source Providers as configuration repositories. This ensures integration with code versioning systems and facilitates centralized management of your IaC configurations.

### Supported Providers

OCI supports the following services as Configuration Source Providers:

- GitHub
- GitLab
- Bitbucket Cloud
- Bitbucket Server

### Workflow

1. Create Repository
   - Configure a repository in your chosen provider (e.g., GitHub) containing your Terraform files (.tf).
   - Configure .gitignore file to avoid versioning unwanted files like terraform.tfstate and *.tfvars.

2. Manage Authentication
   - For GitHub, you can:
      - Add an SSH Key to your account (using Cloud Shell public key).
      - Create a Personal Access Token (classic) with permissions:
         - repo
         - repo_status
         - repo_deployment
         - public_repo

3. Create Source Provider in OCI
   - Access: Developer Services → Resource Manager → Configuration Source Providers.
   - Provide:
      - Provider name (e.g., iac_github).
      - Compartment.
      - Endpoint (github.com for public accounts).
      - Access token.
   - Validate connection to confirm provider was configured correctly.

4. Create Stack Using Source Provider
   - Go to Resource Manager → Stacks → Create Stack.
   - Select Source Code Control System.
   - Choose configured provider (e.g., GitHub) and select repository/branch.
   - Provide values for variables defined in Terraform (e.g., VCN name, CIDR block).
   - Complete stack creation.

5. Execute Plan and Apply
   - As with any stack, run:
      - Plan → shows resources to be created, modified, or destroyed.
      - Apply → applies changes and creates/updates resources in OCI.

### Updating Configuration

1. To change resources, simply:
   - Modify Terraform files locally (e.g., rename vcn01 to vcn02).
   - Commit and push to remote repository.
   - Run Plan or Apply in Resource Manager.

2. OCI will automatically detect changes and apply adjustments (creating, modifying, or destroying resources as needed).

## 2.4 Importing Existing Infrastructure

OCI Resource Manager allows importing existing infrastructure in a compartment and automatically generating corresponding Terraform configuration. This process is useful when you want to start managing existing resources as code without manually recreating them.

### 🔹 Main Process Steps

1. Compartment Selection
   - During new stack creation, you can choose an existing compartment containing resources to be imported.

2. Resource Scanning
   - Resource Manager scans the compartment and identifies existing resources.
   - Import can be limited to specific categories (e.g., Core for VCN networks).

3. Configuration Creation
   - After discovery, Resource Manager automatically generates Terraform files:
      - vars.tf → contains project variables.
      - provider.tf → defines provider information (Oracle).
      - core.tf → includes discovered resources, like VCNs and automatically created sub-resources.

4. Stack Inclusion
   - All generated configuration is added to the stack, allowing existing infrastructure to be managed as code (IaC – Infrastructure as Code).

## 2.5 Drift Detection

Drift Detection is an OCI Resource Manager feature that identifies differences (drift) between infrastructure defined in Terraform files and the actual state of resources in the cloud.

Drift occurs when manual changes are made directly to infrastructure outside Terraform, causing inconsistency, compliance risks, and loss of infrastructure as code (IaC) control.

### 🔹 How Drift Detection Works
   1. Drift Detection Execution
      - Terraform analyzes current infrastructure state and compares it with state defined in configuration files.
      - A report is generated if differences are found.

   2. Report Analysis
      - Report highlights which resources differ from expected.
      - Example: if a security rule was manually added to a Security List, report will show missing rule in Terraform files.

   3. Configuration Correction
      - Based on report, next step is updating Terraform files (e.g., adding manually created rule).
      - This ensures files correctly reflect current infrastructure state.

   4. Terraform Plan Execution
      - terraform plan shows changes that will be applied to align infrastructure with configuration files.

   5. Terraform Apply Execution
      - terraform apply applies changes, ensuring infrastructure matches expected state.

   6. New Drift Detection Execution
      - After applying changes, recommended to run drift detection again to confirm no more discrepancies.

## 2.6 Templates

In OCI Resource Manager, templates provide standardized configurations that simplify and automate cloud resource provisioning and management.

They allow defining common, reusable infrastructure patterns and reusing them across different environments, ensuring consistency, scalability, and efficiency.

### 🔹 Template Types
   - Oracle-provided templates: ready-made models offered by Oracle, including quickstarts, service templates, and architecture-based templates.
   - Private templates: created by users themselves from their Terraform configurations.

### 🔹 How Templates Work
   - 1. Configuration Definition
      - You start with your Terraform files (.tf) defining variables, resources, and providers.

   - 2. Template Creation
      - Files are grouped into a private template, encapsulating all necessary configuration.

   - 3. Template Reuse
      - With a single template, multiple stacks can be created (stack01, stack02, stack03...).
      - This accelerates creation of standardized environments in different compartments or regions.

   - 4. schema.yaml Usage (optional)
      - Allows customizing variable input dialogs displayed to users during stack creation.
      - Improves usability and makes templates more professional, displaying friendly names and fields organized in logical groups.

   - 5. Creating Stack from Template
      - Navigate to Developer Services → Stacks → Create Stack → Template.
      - Can choose between Oracle Templates or Private Templates.
      - When selecting private template, simply fill parameters (e.g., CIDR Blocks, VCN names) and create stack.

## 2.7 Remote-exec and Endpoints

Resource Manager allows executing commands on provisioned instances through the remote-exec provisioner. This functionality is useful for automatically configuring resources after provisioning.

### 🔹 Execution on Public Instances
   - When instance is created in public subnet with public IP and correct Security Lists or NSG rules, remote-exec can connect via SSH directly.
   - This way, commands can be automatically executed after provisioning.

### 🔹 Challenge with Private Instances
   - For instances created in private subnets, remote-exec cannot access directly via SSH.
   - In this case, Resource Manager Private Endpoint configuration is required.

### 🔹 Private Endpoints
   - Allow Resource Manager to connect to instances in private subnets, ensuring network security and isolation.
   - Can be created:
      - Through OCI Console
      - As part of Terraform stack, adding Private Endpoint resource in code.
   - Requirements:
      - A VCN and subnet already defined in configuration.

### 🔹 Terraform Configuration
1. Private Endpoint Resource – defines private endpoint in chosen subnet.
2. Data Block – relates private instance to endpoint that will be used.
3. Remote-exec Provisioner – uses data block host and executes desired commands on private instance.







