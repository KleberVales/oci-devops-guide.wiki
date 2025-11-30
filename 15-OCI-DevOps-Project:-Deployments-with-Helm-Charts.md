# Helm Overview

## What is Helm?

Helm is a tool that facilitates the management of Kubernetes applications. Instead of dealing with multiple complex and error-prone YAML files, Helm allows packaging, installing, and updating Kubernetes applications efficiently through **Helm Charts**.

Helm is comparable to package managers like `pip` for Python or `yum` for CentOS. It's an official Kubernetes project and part of the **Cloud Native Computing Foundation (CNCF)**.

---

## Traditional Deployment Challenges

- Large applications can contain over 40 microservices
- Each service may require multiple Kubernetes resources (Deployment, Service, Secret, etc.)
- Manual deployment in environments like Test, QA, and Prod is laborious and error-prone
- YAMLs are difficult to maintain and scale

---

## Solution: Helm Chart Package

- Helm allows packaging all Kubernetes resources into a single **Chart Package**
- Helm commands easily install and update applications
- The Helm Client reads `kubeconfig` and interacts with Kubernetes via REST API
- All resources defined in YAML are automatically created in the cluster

---

## Helm Architecture

- **Helm Client**: Command-line interface to interact with Kubernetes
- **Helm Chart Package**: Contains application YAML files and configurations
- **Kubeconfig**: File used to authenticate and direct commands to the cluster
- **Kubernetes REST API**: Interface used by Helm to create resources in the cluster

---

## Fundamental Concepts

### 1. Helm Chart

- Helm package containing all YAML files needed to run an application
- Includes `values.yaml` file with default configurations
- Can be customized according to environment (Test, QA, Prod)

### 2. Release

- Instance of a Chart running in the Kubernetes cluster
- A Chart can be installed multiple times, generating multiple releases
- Example:
  - `helm install A wordpress` → creates release A
  - `helm install B wordpress` → creates release B

### 3. Chart Repository

- Repository for storing and sharing Helm Charts
- Similar to GitHub (code) or Docker Hub (images)
- Useful commands:
  - `helm repo add bitnami https://charts.bitnami.com/bitnami`
  - `helm search repo wordpress`

---

## Conclusion

Helm simplifies Kubernetes application deployment by offering:

- Centralized management via Helm Charts
- Automated installation and updates
- Package reuse across multiple environments
- Error reduction and productivity increase

> Next lesson: deep dive into Helm Charts and best practices.

# Helm Chart Structure and Basic Commands

## Overview

Helm is a tool that facilitates the management of Kubernetes applications through packages called **charts**. These charts consist of YAML configuration files and templates that are rendered into Kubernetes manifests.

---

## Helm Chart Directory Structure

A typical Helm Chart contains the following components:

### 📁 `templates/`

- Contains template files that will be combined with configuration values
- Rendered into Kubernetes manifests (Deployment, Service, etc.)
- Use Go language template syntax (`{{ ... }}`)

### 📄 `values.yaml`

- File with default configuration values for templates
- Can be overridden during `helm install` or `helm upgrade` commands

### 📄 `chart.yaml`

- Chart metadata: name, version, maintainer, website, dependencies and keywords

### 📄 `LICENSE`

- Chart license

### 📄 `README.md`

- Useful information for chart users

### 📁 `charts/`

- Directory for manually managed chart dependencies

---

## File Types

- **Template Files**: multiple files defining Kubernetes resources
- **Configuration File**: usually single (`values.yaml`) with default values

---

## Basic Helm Commands

### 🔧 `helm install`

- Installs a chart from a repository
- Requires repository to be pre-configured

### 📋 `helm list`

- Lists all charts installed in the cluster

### ⬆️ `helm upgrade`

- Updates a release with new values
- Generates a new revision number for the existing release

### ⏪ `helm rollback`

- Reverts a release to a previous version
- Arguments: release name and revision number (optional)

### ❌ `helm uninstall`

- Removes a release and all associated resources
- Releases the release name for future use

---

## Important Notes

- The `values.yaml` file is essential for templates
- Values defined in it can be overridden during installation or update
- Helm offers powerful template rendering to generate final manifests

---

## Conclusion

In this lesson, we explored the structure of a Helm Chart and basic commands to start using Helm for managing Kubernetes applications. With these fundamentals, you can install, update, revert, and remove applications efficiently and safely.

> Next lesson: best practices for creating and maintaining Helm Charts.

# Helm Chart Deployment to OKE

## Overview

OCI DevOps Service supports **Helm Chart** deployment directly to **Container Engine for Kubernetes (OKE)** clusters. This functionality allows developers to create continuous integration and delivery pipelines that include Helm deployment automation for OKE environments, with support for automatic rollback.

---

## Prerequisites

Before starting Helm Chart deployment to OKE, ensure:

- Create an OKE cluster (public or private)
- Build the Helm Chart in an OCI DevOps build pipeline
- Store the Helm Chart in **OCI Container Registry** or an **Open Container Initiative (OCI)** compatible repository
- Create a reference to the `values.yaml` file, which must be located in **OCI Artifact Registry**

---

## Helm Chart Structure

- Contains **templates** of YAML files for Kubernetes resources
- Includes `values.yaml` file with default values for templates
- Templates are rendered into Kubernetes manifests during deployment

---

## Deployment Steps

1. **Add Helm Chart stage to deployment pipeline**
2. **Automate deployment to OKE cluster**
3. **Configure automatic rollback in case of failure**
4. **Correctly reference Helm Chart and `values.yaml` file in OCI repositories**

---

## Benefits

- Automates deployment process to OKE
- Reduces manual errors and increases efficiency
- Supports automatic rollback for greater security
- Easily integrates with OCI DevOps CI/CD pipeline

---

## Conclusion

The **Helm Chart Deployment to OKE** feature in OCI DevOps simplifies the Kubernetes application lifecycle. With it, developers can build, test, and deploy releases safely and automatically, leveraging the power of Helm Charts and OKE scalability.

> Next lesson: advanced release management practices with Helm and OCI DevOps.

# Provenance and Integrity of Helm Charts in Deployment Pipelines

## Overview

The **provenance and integrity verification** feature for Helm Charts in OCI DevOps was developed to ensure that artifacts deployed to Kubernetes clusters are authentic and secure. It allows validating chart origin and integrity before deployment, mitigating compromise risks.

---

## Challenges Addressed

- Lack of native mechanisms to verify Helm Chart integrity
- Risk of deploying modified or corrupted artifacts
- Need to ensure charts come from trusted sources

---

## OCI DevOps Solution

- Verification of Helm Chart origin and integrity before deployment
- Integration with trusted sources like OCI DevOps pipelines or Helm itself
- New features in OCI DevOps Helm stage:
  - **Helm Provenance**
  - **Helm Verify**

---

## Helm Provenance

- Provenance is the record of a Helm Chart's origin and creation
- Includes metadata like name, version, maintainers, digital signatures, and checksums
- When packaging a chart, Helm generates a provenance file (`.prov`)
- This file serves as a record of authenticity and integrity

---

## Helm Verify

- Command that verifies authenticity and integrity of a Helm Chart
- Validates the provenance file and its digital signatures
- If verification is successful, the chart is considered safe for deployment
- If it fails, Helm issues an alert or error, blocking deployment

---

## Helm Attestation

### Verification Process

1. Package and sign the Helm Chart with a PGP key pair
2. Generate the provenance file and store it with the chart
3. Send the chart and `.prov` to **OCI Container Registry (OCIR)**
4. Optionally, store the public key in **OCI Vault**
5. During deployment, OCI DevOps verifies integrity using the public key
6. If verification fails, deployment is blocked

---

## Benefits

- Ensures Helm Charts haven't been altered since creation
- Establishes trust in deployed artifacts
- Improves Kubernetes deployment security
- Seamlessly integrates with OCI DevOps CI/CD pipeline

---

## Conclusion

Helm Chart provenance and integrity verification is an important advancement in Kubernetes application security. With this feature, OCI DevOps allows developers to deploy with confidence, knowing their charts are authentic and uncompromised.

> Next lesson: security best practices in DevOps pipelines.

# Continuous Testing and OCI Support for External Tools

## Overview

The adoption of automated pipelines doesn't eliminate the need for testing. On the contrary, **continuous testing** is essential to ensure quality, reliability, and speed in the software delivery process. OCI DevOps offers robust support for automated testing and integration with widely used external tools in the market.

---

## Importance of Continuous Testing

- **Early bug identification** in the software development lifecycle (SDLC)
- **Error and rework reduction**
- **Automation of repetitive tests** to accelerate executions
- **Support for testing at all SDLC stages**
- **Shared responsibility** between development and operations teams

### Integrable Test Types

- Unit tests
- Smoke tests
- Regression suites
- API testing
- Performance testing
- Load testing
- Endurance testing

---

## Example Pipeline with Tests

1. Developers approve code merge in repository
2. CI/CD pipeline detects changes and starts build
3. Build server executes unit tests as initial verification
4. Automated tests are executed against the build
5. Failures interrupt pipeline and notify responsible parties
6. Success results in deployment to production environments

---

## Integration with External Tools

OCI DevOps is flexible and integrates with popular DevOps tools like:

- **Jenkins**
- **GitLab**
- **GitHub**
- **Spinnaker**

### Supported Plugins and Tools

- **Chef Knife Plugin**: OCI interaction via Chef
- **Ansible Collection**: OCI resource provisioning with Ansible
- **Grafana Plugin**: OCI metrics visualization in Grafana dashboards
- **OCI DevOps Plugin for Jenkins**: Artifact upload and deployment execution
- **Compute Jenkins Plugin**: OCI resource management via Jenkins
- **Terraform Provider**: Connection with OCI services for infrastructure as code
- **Terraform Kubernetes Installer**: Kubernetes installation in OCI via Terraform

---

## Jenkins Integration Example

- Jenkins hosted in OCI to centralize build automation
- GitHub manages source code and triggers builds after each commit
- Web applications are deployed via CI/CD pipeline in OKE
- Jenkins plugin triggers deployment pipeline in OCI DevOps
- Tested and registered artifacts are deployed with OCI native benefits

---

## Conclusion

**Continuous testing** accelerates and strengthens CI/CD pipelines, ensuring high-quality software deliveries. **OCI DevOps** stands out for its ability to integrate with external tools, allowing teams to choose the best combinations for their business needs.

> Next lesson: security and observability strategies in DevOps pipelines.