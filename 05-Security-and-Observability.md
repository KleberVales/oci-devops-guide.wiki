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


# 2. Observability Services


## 2.1 Introduction to Observability

The Oracle Cloud Infrastructure (OCI) Observability platform provides a set of services that help DevOps teams monitor, detect, and quickly respond to issues in applications and infrastructure.

### 🎯 Main DevOps priorities addressed with Observability:

1. End-to-end protection of information systems – security of data centers, networks, and applications.  
2. Understanding internal system flows – monitoring appropriate metrics to proactively identify anomalies.  
3. Agility in application delivery – adopting shift-left monitoring to detect performance issues in the early stages of the cycle.  
4. Accelerating Mean Time to Detect (MTTD) and Mean Time to Repair (MTTR) – reducing the average time to detect and resolve issues.  
5. Reducing failure and operational costs – incident mitigation and increased operational efficiency.  
6. Service improvement and customer satisfaction – using metrics and best practices to add value to the end user.  

### 🔄 Observability in the DevOps flow:

- Code Repo → monitor repositories and artifacts.  
- Build Pipeline → check success/errors in the build process.  
- Deploy Pipeline → track deployments in OKE, Compute, or Functions.  
- Infrastructure as Code → maintain consistent configurations (Terraform, Ansible, Puppet).  
- Operations (CRUD on resources) → monitor interactions with Object Storage, databases, etc.  
- Connectivity and security → monitor access via WAF, SSH (Bastion), key management (Vault), IAM, Cloud Guard, and Vulnerability Scanning.  

### 🛠️ Main Observability services in OCI:

- **Monitoring** → infrastructure and workload metrics, with configurable alarms.  
- **Logging** → log collection and analysis (via Fluentd, integrable with Streaming, Monitoring, and Functions).  
- **Application Performance Monitoring (APM)** → application diagnostics and performance.  
- **Notifications** → sending alerts to email, Slack, PagerDuty, or Functions.  
- **Events** → tracking resource changes and responding in near real-time.  

### 📌 Main use cases:

- Business decision-making based on operational data.  
- Insights into the environment with actionable data collection.  
- Proactive identification of issues before they affect users.  
- Automation for productivity and operational efficiency.  

## 2.2 Monitoring Introduction

The Monitoring Service is one of the fundamental services of the Oracle Cloud Infrastructure (OCI) Observability and Management platform. Its main goal is to enable active and passive monitoring of cloud resources:

- **Active (proactive/predictive):** predict problems and act before they impact the system.  
- **Passive (reactive):** track real-time metrics collected from resources to quickly react to failures.  

### 🔧 Key Concepts

- **Metrics:** data to be monitored, organized into namespaces such as `oci_computeagent`, `oci_devops_build`, `oci_devops_deployment`, etc.  
- **Alarms:** alerts configured to notify when metrics exceed defined thresholds.  
- **Dimensions:** filters applied to metrics (e.g., by resource ID, by instance shape).  
- **Interval & Statistics:** functions to aggregate raw data into time windows (e.g., average, maximum, minimum).  
- **Metric Stream:** individual set of aggregated data from a metric (e.g., memory usage across 10 different instances).  
- **Grouping Function:** feature that allows consolidating multiple streams into a single view.  

### 📌 Relevant Namespaces for DevOps

- `oci_devops_code_repos` → push/pull, number and size of repositories.  
- `oci_devops_build` → build execution time, successes/failures.  
- `oci_devops_deployment` → deployment time, execution failures.  
- `oci_adm` → vulnerabilities in application dependencies.  
- `oci_computecontainer` → CPU and memory usage (percentage and absolute).  

### 🔔 Alarms

- Defined from metrics, statistics, intervals, and trigger rules.  
- Possible states:  
   - **OK** → metric within expected range.  
   - **Firing** → metric exceeded the defined threshold.  
   - **Reset** → no triggers detected or absence of metrics.  
   - **Repeat** → continuous firing state with repeated notifications.  
   - **Suppression** → suspension of alerts during planned maintenance.  

### 🔄 Integrations

- **Notification Service:** sends alerts to email, SMS, Slack, PagerDuty, Functions, etc.  
- **Streaming Service:** sends alarm data to configured streams.  

### ✅ Benefits for DevOps

- Track build and deployment cycles with detailed metrics.  
- Ensure agile deliveries by quickly detecting failures.  
- Improve observability and reliability in the CI/CD flow.  

## 2.3 Monitoring Queries

The Monitoring Query Language (MQL) is a simple and powerful language of the OCI Monitoring Service that allows querying metrics and creating alarms based on specific conditions.

In the OCI Console, queries can be created in two modes:

- **Basic Mode:** predefined options for intervals and aggregations.  
- **Advanced Mode:** direct use of MQL syntax, offering greater flexibility for intervals, filters, and functions.  

### 🔧 Components of an MQL Expression

1. **Metric:** measurement unit associated with a resource.  
   - Example: `BuildSuccess` (count of successful builds), `BuildFailures`, `CpuUtilization`, `MemoryUsed`.  

2. **Statistic:** aggregation function applied to raw data points.  
   - Example: `sum`, `average`, `max`, `min`, `count`, `absent`.  

3. **Interval:** time window for data aggregation.  
   - Example: every 1m, 5m, 1h (in basic mode) or up to 1d (in advanced mode).  

4. **Dimensions:** optional filters in name/value pairs.  
   - Example: filter by project ID or resource OCID.  

5. **Grouping Function:** aggregates data from multiple metrics together.  
   - Example: group instances by availability domain.  

6. **Comparison Operators:** used to define conditions in alarms.  
   - Example: `>`, `<`, `=`, `!=`.  

### 📌 Basic Query Syntax

```php-templante

<metric>[<interval>].<statistic>()

```

- Example:

    - BuildSuccess[5m].sum() → returns the sum of successful builds every 5 minutes in the selected period.

### 🧩 Query Examples

- With dimensions:

```bash

DeploymentFailures[5m]{projectId="ocid1.project..."} .sum()

```

- → Total number of failures in a deployment pipeline per project every 5 minutes.

- With grouping function (nested query):


```bash

CpuUtilization[5m].count() > 80

```

- Number of hosts with CPU usage above 80% every 5 minutes.

- Nested query with Active Directory:

```scss

SuccessRate[5m].groupBy("availabilityDomain") < 0.99

```

- number of availability domains with success rate below 99%.

## 2.4 Logging Service

The **OCI Logging Service** is a highly scalable **observability and management** service that centralizes the collection, storage, search, and analysis of logs. It provides a **unified view** ("single pane of glass") of all logs in your tenancy, enabling performance monitoring, security, and auditing.

---

## 🔑 **Key Concepts**

* **Log**: A first-class resource in OCI, representing events captured in a given context (e.g., security operations, access, diagnostics).
* **Log Group**: Logical container that organizes logs within a compartment. Allows segregation of logs by project, applying specific IAM policies, and moving groups between compartments.
* **Log Sources**: Resources from which logs are collected (Compute, VCN, Object Storage, OKE, DevOps, etc.).
* **Log Categories**: Each service defines specific log categories. Example: Object Storage has categories *Read Access* (downloads) and *Write Access* (uploads).
* **Retention Policies**: Define the retention period of logs (1 to 6 months).

---

## 🗂️ **Types of Logs**

1. **Audit Logs**

   * Record OCI audit events (REST API calls executed by users, resources, or services).
   * Accessible directly in the Console, on the Audit page.
   * Essential for **security and compliance**.

2. **Service Logs**

   * Logs emitted by native OCI services (DevOps, API Gateway, Object Storage, VCN, etc.).
   * Contain operational and diagnostic information for each service.

3. **Custom Logs**

   * Capture information from custom applications running on OCI, other clouds, or on-premises environments.
   * Ingestion via **API** or the **Unified Monitoring Agent** (based on *fluentd*).

---

## ⚙️ **Tools and Features**

* **Service Connector Hub**: Routes logs to other OCI services (Monitoring, Notifications, Functions, Streaming, Object Storage, Database, or third-party tools).
* **Unified Monitoring Agent**: Managed agent (fluentd) for ingesting **custom logs** on compute instances.
* **Search and Visualization**:
  * Console, CLI, or APIs for advanced queries.
  * Filters by fields, text, keywords, or time ranges.
  * Visualization in charts (bar, pie, line, donut) with auto-refresh (5 or 15 minutes).
* **Before & After View**: Allows viewing the context of each log line relative to previous and subsequent records.
* **Export**: Filtered logs can be exported in JSON.

---

## 🔄 **Workflow**

1. **Collection**: Logs generated by resources, services, or applications.  
2. **Storage**: Stored in log groups within defined compartments.  
3. **Access**: Viewed and queried via Console, CLI, or APIs.  
4. **Actions**: Logs can trigger alarms, notifications, functions, or be exported for external storage/integration.  

---

## 🧑‍💻 **Example: DevOps Logs**

* Can be enabled in the Console (choosing compartment, log name, log group, and retention period).  
* Structured in **JSON**, with fields such as:  
  * `specversion`: schema version.  
  * `type`: log category (*build*, *deployment*).  
  * `source`: project name or pipeline OCID.  
  * `subject`: target resource (e.g., instance, function, cluster).  
  * `id`: event UUID.  
  * `time`: date/time of log generation.  
  * `oracle.logid`, `loggroupid`, `tenantid`, `compartmentid`, `ingestedtime`.  
  * `data`: deployment IDs, pipeline, stage, DevOps messages, and log producer (service code or user scripts).  

---

## 🔐 **IAM Policies**

To manage and access logs, specific permissions are required:

* **Management of Log Groups and Logs**
  * `allow group <A> to manage log-groups in compartment <X>`  
  * `allow group <B> to manage logs in compartment <X>`  

* **Permission for instances to send logs**
  * `allow dynamic-group <instances> to use log-content in compartment <X>`  

* **Viewing logs in the Console**
  * `allow group <C> to read log-groups in tenancy`  
  * `allow group <C> to read log-content in tenancy`  

---

## 📊 **Use Cases**

* Centralization of security, audit, and operational logs.  
* Automated incident response (functions and notifications).  
* Detection of failures in DevOps pipelines (build/deploy).  
* Traffic and activity analysis in VCN and Object Storage.  
* Compliance and auditing of sensitive access (PII).  

---

✅ In summary, the **OCI Logging Service** is essential for **auditing, observability, and security** in enterprise environments, offering **advanced search, integration with other OCI services**, and robust controls via **IAM Policies**.

## 2.5 Events Service

The **OCI Events Service** enables **automation based on resource state changes** in the tenancy. It emits events whenever a change occurs in Oracle Cloud Infrastructure (OCI) resources, which can trigger rules and execute automated actions.

---

## 🔑 **Key Concepts**

* **Event**: Structured **JSON** message representing a change in a resource (e.g., bucket creation, backup failure, build completion).  
* **Rule**: Configuration object that filters events by type, resource, tags, or attributes, and defines actions to be executed when conditions are met.  
* **Action**: User-defined response when a rule is triggered (e.g., send notification, trigger function, stream to Streaming).  

---

## 🗂️ **Event Structure**

Events follow the **CloudEvent** standard and include:

* **Envelope**: Contains metadata such as origin (OCI service), event type, timestamp, and resource OCID.  
* **Payload**: Specific data about the resource and operation (e.g., repository creation, pipeline update).  

---

## ⚙️ **Types of Events**

1. **CRUD Operations**: Create, read, update, or delete resources (e.g., *createproject.begin*, *deletepipeline.end*).  
2. **Lifecycle Changes**: Resource state changes (e.g., instance started, stopped, or deleted).  
3. **System Events**: OCI system events, such as hardware failures or backup completion.  
4. **DevOps Events**: Changes in DevOps resources, such as:  
   * Projects  
   * Deployment artifacts  
   * Code repositories  
   * Build pipelines, stages, and runs  
   * Deployments and triggers  

---

## 🔄 **Workflow**

1. **Generation**: The resource generates an event (e.g., build pipeline created).  
2. **Filtering**: A **rule** evaluates whether the event matches conditions (type, tag, compartment).  
3. **Action**: If conditions are met, one or more **actions** are executed (e.g., trigger function, send alert via Notifications).  

---

## ⚡ **Supported Actions**

* **OCI Notifications**: Notify users via email, Slack, PagerDuty, etc.  
* **OCI Functions**: Automatically execute serverless scripts.  
* **OCI Streaming**: Route events for real-time analysis.  
* **Service Connector Hub**: Redirect events to other OCI services.  

---

## 📊 **Rule Metrics**

* **Matched Events**: Total events matching a rule.  
* **Successful Deliveries**: Events successfully delivered to configured actions.  
* **Failed Deliveries**: Events that failed to trigger actions.  

---

## 🧑‍💻 **Practical Example**

* A DevOps engineer creates a rule for *createproject.begin* events.  
* When a new project is created in DevOps, the event is emitted.  
* The rule triggers two actions:  
  1. **Function**: Automatic creation of schemas and tables in the ATP database.  
  2. **Notification**: Email sent to the administrator + incident created in PagerDuty.  

---

## 📌 **Use Cases**

* **Operations Automation**: Automatic resource creation, script execution, failure response.  
* **Cloud Governance**: Ensure compliance by automating responses to violations (e.g., non-standard instance automatically terminated).  
* **Event-Driven Microservices**: Build serverless applications based on events.  
* **Security and Auditing**: Integration with Streaming for analysis in SIEM and SOC systems.  

---

✅ In summary, the **OCI Events Service** provides intelligent automation for OCI environments, enabling quick responses to resource changes, increasing operational efficiency, governance, and security.












