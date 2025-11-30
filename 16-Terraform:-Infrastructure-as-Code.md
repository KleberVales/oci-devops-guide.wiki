# What is Infrastructure as Code?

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

# Benefits and Overview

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

# Terraform Commands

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

# Variables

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





