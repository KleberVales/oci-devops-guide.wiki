# Introduction to Observability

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

# Monitoring Introduction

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

# Monitoring Queries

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

# 📘 Logging Service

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

# 📘 Events Service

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








