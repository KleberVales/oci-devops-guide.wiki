# Resource Manager Introduction and Concepts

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

# Creating Your First Stack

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

# Using Source Providers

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

# Importing Existing Infrastructure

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

# Drift Detection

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

# Templates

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

# Remote-exec and Endpoints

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



