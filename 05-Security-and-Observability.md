# 1. DevSecOps

## 1.1 DevSecOps Introduction
## 1.2 Applying DevSecOps in OCI
## 1.3 DevSecOps Best Practices
## 1.4 OCI Vault: Overview
## 1.5 OCI Vault: Integration with OCI Services
## 1.6 OCI Vault: Secrets Overview

# 2. Observability Services

## 2.1 Introduction to Observability
## 2.2 Monitoring Introduction
## 2.3 Monitoring Queries
## 2.4 Logging Service
## 2.5 Events Service


---
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---

# 1. DevSecOps


## 1.1 DevSecOps Introduction

DevSecOps emerges as a natural extension of DevOps, bringing security into the agile development cycle as a shared responsibility among developers, operations, and security teams.

### Problem with the Traditional Model

- In traditional development, security was only addressed at the end of the cycle, with long manual audits.
- This caused delays in the delivery pipeline and increased the risk of vulnerabilities going unnoticed.
- Excessive focus on speed and features left security in the background.

### Common Risks Without DevSecOps

- Use of vulnerable libraries or dependencies.
- Leakage of sensitive data (misconfigured access, encryption failures, human error).
- Container images with vulnerabilities.
- Misconfiguration of orchestration tools (e.g., Kubernetes).

### How DevSecOps Works

- Integrates security from the early stages of the development cycle.
- Promotes the philosophy of "Shift Left Security," anticipating security practices such as:
   - code analysis,
   - vulnerability scanning,
   - infrastructure security.
- Reduces costs and time to fix issues.
- Aligns objectives between development, operations, and security teams.


## 1.2 Applying DevSecOps in OCI

Applying DevSecOps in Oracle Cloud Infrastructure (OCI) means integrating security practices into all phases of the DevOps lifecycle, from code commit to production deployment.

### Security Flow in DevOps with OCI

1. Code Repositories

- Developers follow policies and permissions when committing code.
- To integrate with external repositories (GitHub/GitLab), Personal Access Tokens must be used.
- Tokens and other sensitive data should be securely stored in OCI Vault.

2. CI/CD Pipeline

- The pipeline is triggered after a commit and may include security tools:
   - Application Dependency Management → identifies vulnerabilities in dependencies.
   - Integration with third-party tools (Sonatype, SonarQube, OverOps) for code quality and security analysis.
- Common Vulnerability Scoring System (CVSS) is used to classify the severity of issues.

3. Image Scanning

- After the build, the container image is pushed to the OCI Container Registry.
- The registry has integrated image scanning via the Vulnerability Scanning API.
- The pipeline only proceeds if the image is considered secure.

4. Automated Testing & Approval

- Automated tests include security, API integration, and UI testing.
- Use of control stage approval → pauses deployment until a reviewer manually validates the release’s security.

5. Deployment

- Applications can be deployed to:
   - Compute (VMs and Bare Metal)
   - OKE (Container Engine for Kubernetes)
   - OCI Functions (serverless)

- Security measures:
   - Security Lists and Network Security Groups (NSGs) to control traffic.
   - Compartments and IAM Policies to restrict access.
   - Kubernetes RBAC and Network Policies in OKE.
   - Secrets Management to securely store credentials.

6. Monitoring & Incident Response

- Use of native OCI services:
   - Monitoring, Logging, Application Performance Monitoring (APM).
   - Integration with Notifications for quick incident response.
   - Integration with external systems (ServiceNow, SIEMs) for incident management.

Encryption and Key Management to protect sensitive data.


## 1.3 DevSecOps Best Practices

### 1. Policy and Governance from the Start

- Implement security from the earliest stages of the development cycle.
- Clearly define roles and responsibilities for developers, operators, and security teams.
- Establish access and resource usage policies based on least privilege principles.

### 2. Identity and Access Management (IAM)

- Use OCI IAM to control who can access what.
- Create groups, policies, and compartment domains to isolate and protect resources.
- Automate policy enforcement with DevOps IAM Policies.

### 3. Privileged Access Management

- Control and monitor privileged access to critical systems.
- Audit actions of users with elevated permissions.
- Implement Vault Service to securely manage credentials and secrets.

### 4. Security Automation

- Reduce human errors by automating security processes.
- Use tools such as:
   - OS Management for patching and configuration.
   - Oracle Vulnerability Scanning Service to identify and fix vulnerabilities.

### 5. Continuous Discovery and Monitoring

- Perform full discovery of devices, tools, and accounts.
- Align all assets with the Zero Trust model, where no user or device is trusted by default.
- Use logging and monitoring to track activities and detect threats.

### 6. Network Segmentation

- Separate production, development, and testing environments.
- Reduce attack surface by isolating resources and applying environment-specific policies.

### 7. Continuous Training and Updates

- Train teams regularly on security practices.
- Stay updated with best practices and emerging techniques.
- Follow guidelines such as the OWASP DevSecOps Guideline during development and testing.

### 8. Credential Management in Code

- Avoid storing passwords and keys directly in code.
- Use tools like OCI Vault to securely manage the lifecycle of secrets.


## 1.4 OCI Vault: Overview

OCI Vault is a managed Oracle service that allows you to centrally store, protect, and manage encryption keys and secrets (such as credentials and passwords). It eliminates the need to keep sensitive data in configuration files or code.

### 2. Main Components

- Vaults: logical containers for storing keys and secrets.
- Keys: cryptographic entities that can have multiple versions.
- Secrets: sensitive credentials such as passwords, tokens, and API keys.

### 3. Types of Vault

Vault Type | Characteristics
-- | --
Virtual Private Vault | Dedicated partition in HSM, up to 1,000 key versions, backup in Object Storage.
Shared Vault | Shared partition in HSM, more economical, no external backup support.

### 4. Types of Keys

- Master Encryption Keys: created or imported by the user; used to generate other keys.
- Data Encryption Keys: dynamically generated and protected by envelope encryption.
- Wrapping Keys: used to import external keys (Bring Your Own Key - BYOK).

### 5. Supported Algorithms

- AES (symmetric)
- RSA (asymmetric)
- ECDSA (digital signature)

### 6. Protection Modes

Mode | Description
-- | --
HSM | Cryptographic operations occur inside the Hardware Security Module.
Software | Key stored in internal server, can be exported for external use.

### 7. Integrations

- Compatible with OCI SDK, CLI, and API.
- Integrates with services such as Object Storage, Block Storage, File Storage, among others.

### 8. Key Rotation

- Each key has versions.
- Rotation generates a new version or allows importing another.
- Old versions can still be used to decrypt legacy data.

### 9. Best Practices

- Use Vault to avoid exposing secrets in code.
- Rotate keys periodically to reduce risks.
- Implement BYOK when required for compliance or integration with other environments.


## 1.5 OCI Vault: Integration with OCI Services

### 1. Services Integrable with OCI Vault

OCI Vault can be directly integrated with various Oracle Cloud services for data-at-rest encryption management. Main services include:

- Object Storage Buckets
- File Storage
- Boot Volumes and Block Volumes
- Streams in Stream Pools
- Kubernetes Secrets in OKE clusters
- Autonomous Container Databases

📌 Important: Integration is regional, meaning resources must use keys from a Vault located in the same region.

### 2. Oracle-Managed Encryption vs. Vault

- By default, all data at rest is automatically encrypted with Oracle-managed keys.
- Even without Vault, OCI services always encrypt data — and this encryption cannot be disabled.
- Oracle uses an internally managed master key to generate service-specific data keys.

### 3. Use of Customer-Managed Keys

- You can choose to use a master key from your own Vault instead of Oracle’s key.
- This is mandatory in Security Zone compartments, where Oracle keys are prohibited.
- Keys can be:
   - Generated by the Vault
   - Imported externally (BYOK)

### 4. How Encryption Works with Vault

🔐 Encryption Process:
- The service (e.g., Object Storage) requests a data key.
- This key is encrypted with the Vault’s master key.
- The data key is used to encrypt the content (e.g., log file).
- Both the encrypted content and encrypted data key are stored.
- The plaintext data key is immediately removed from memory.

🔓 Decryption Process:
- The service sends the encrypted data key to the Vault.
- The Vault decrypts it using the master key.
- The plaintext data key is returned to the service.
- The service uses this key to decrypt the content.
- The key is again removed from memory after use.

### 5. Security and Control
- The Vault is protected by FIPS 140-2 Level 3 compliant HSMs.
- Access to the Vault and keys is controlled via OCI IAM Policies, which can be restricted by service, user, or specific key.
- No OCI service has direct access to plaintext data keys — they are always retrieved on demand and discarded after use.

### ✅ Benefits of Vault Integration

Benefit | Description
-- | --
Advanced encryption | Protection with HSM and envelope encryption
Full key control | You manage lifecycle, rotation, and access to keys
Compliance and security | Meets strict security requirements, such as Security Zones
Data-at-rest protection | Even if accessed improperly, data remains indecipherable


## 1.6 OCI Vault: Secrets Overview

### 1. What Are Secrets in OCI Vault?

Secrets are sensitive data such as passwords, tokens, API keys, or credentials that can be used by Oracle Cloud Infrastructure services or external applications. Storing secrets in Vault is much safer than keeping them in configuration files or source code.

### 2. Creation and Management of Secrets

- Can be created via:
   - OCI Console
   - SDK, CLI, or REST API

- Each secret has:
   - A unique and persistent

```text

Allow group adm-admins to manage adm-family in compartment <nome-do-compartimento>

```

Or, if you prefer granularity:

```text

Allow group adm-admins to manage adm-knowledge-base in compartment <nome>
Allow group adm-admins to manage adm-vulnerability-audit in compartment <nome>
Allow group adm-admins to manage adm-work-requests in compartment <nome>

```

### 3. Steps to Configure Vulnerability Audit with ADM

🧩 Step 1: Configure IAM Policies  
Create policies to allow groups to manage ADM resources.

📚 Step 2: Create Knowledge Base  
Access the ADM service in the OCI Console.  

Click on **Create Knowledge Base**, name it, and confirm.

🚀 Step 3: Create DevOps Project and Pipeline  
Create a DevOps project and configure the build pipeline.

🔍 Step 4: Add Vulnerability Audit Stage  
- In the `build_spec.yaml` file, add a stage with:
   - type: vulnerability_audit
   - buildType: Maven
   - pomFilePath: path to pom.xml
   - packagesToIgnore: tolerated packages
   - maxPermissibleCvssScore: severity threshold
   - knowledgeBaseId: OCID of the knowledge base
   - compartmentId: OCID of the compartment
   - reportName: name of the audit report

### 4. How Vulnerability Audit Works

- The code commit triggers the DevOps pipeline.
- The build environment is configured.
- The audit stage reads the dependencies from pom.xml.
- Dependencies are checked against the knowledge base.
- CVEs found are compared with the severity threshold.
- If they exceed the threshold, the build fails; otherwise, it proceeds.

### 5. Viewing the Results

- Access the reports in ADM to:
   - View the dependency tree.
   - Check CVEs and CVSS scores.
   - Prioritize fixes based on severity.



