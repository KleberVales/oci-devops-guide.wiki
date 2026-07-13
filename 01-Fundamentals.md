# 1. DevOps introduction

## 1.1 DevOps

## 1.2 OCI DevOps Service

## 1.3 Case Study – I: Migrating and Modernizing the Vision Stays Website on OCI

### 1.3.1 What is Cloud Native
### 1.3.2 Project Phases

# 2. Microservices and Containerization

## 2.1 Microservices Architecture: Overview

## 2.2 Design Methodology of Microservices

## 2.3 Introduction to Containerization

## 2.4 Docker Component

## 2.5 Working with Docker Images

## 2.6 Introduction to Oracle Cloud Infrastructure Registry OCIR

## 2.7 Managing OCIR

## 2.8 OCIR Images Concepts

## 2.9 Introduction to Container Instance

## 2.10 Features and Use Cases of Container Instances

## 2.11 Working with Container Instance - I

## 2,12 Working with Container Instance - II

# 3. Kubernetes Basics

## 3.1 Introduction to Kubernetes

## 3.2 Kubernetes Architecture

## 3.3 Kubernetes Components

## 3.4 Kubernetes Features

## 3.5 Kubernetes Basic Commands

---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. DevOps introduction

## 1.1 DevOps

DevOps emerged as a solution to overcome the challenges created by the separation between Development (Dev) and Operations (Ops) teams, who traditionally worked in silos, leading to delays, production failures, and internal conflicts.

It promotes collaboration, automation, and a continuous culture, enabling fast and stable software delivery. The DevOps lifecycle consists of 8 integrated phases: Plan, Code, Build, Test, Release, Deploy, Operate, and Monitor.

Unlike just Agile or Continuous Integration alone, DevOps covers the entire process, ensuring Continuous Delivery (CI/CD), constant monitoring, and fast feedback.

Key benefits include:

- Higher software quality and stability.
- Reduced costs and delivery time.
- Improved team engagement and collaboration.
- Faster and more predictable innovation.

## 1.2 OCI DevOps Service

The OCI DevOps Service is Oracle Cloud's solution for CI/CD (Continuous Integration and Continuous Delivery), which simplifies the software delivery lifecycle. It allows you to store, version, build, test, and deploy applications in an automated, integrated, and secure manner.

**Main Features:**

- **Code Repositories:** Private repositories on OCI or integration with GitHub, GitLab, and Bitbucket.
- **Build Pipelines:** Automated pipelines that build and test code on every commit or pull request.
- **Deployment Pipelines:** Orchestrate deployments to OCI Compute, Functions, and OKE (Oracle Kubernetes Engine).
- **Deployment Strategies:** Support for blue-green, canary, and rolling updates to reduce risk and avoid downtime.
- **Integration with OCI Services:** Works with VMs, Kubernetes, Functions, Vault, Artifact Repositories, and others.

🧩 Available Instance Types

| Instance Type | Description |
| :--- | :--- |
| Bare Metal | Direct access to the physical server. Ideal for high performance and isolation. |
| Virtual Machine (VM) | Virtualized environment that shares physical hardware with other VMs. |
| Flexible Instances | VMs that temporarily boost CPU performance during usage spikes. |

## 1.3 Case Study – I: Migrating and Modernizing the Vision Stays Website on OCI

Context

- **Client Tricia** (Vision Stays hotel chain) → wants to migrate their static website to the cloud and add new features like online booking and third-party integration.
- **Consultant Steve** → presents the benefits of migrating to Oracle Cloud Infrastructure (OCI) using a cloud-native approach.

### 1.3.1 What is Cloud Native

- Applications designed to leverage cloud scalability, elasticity, resilience, and flexibility.
- Technologies involved: microservices, containers, Kubernetes (OKE), functions, APIs, DevOps (CI/CD).

### 1.3.2 Project Phases

#### 1.3.2.1 Initial Migration

- Host the static website on OCI Compute (VM).
- Use OCI Load Balancer to distribute traffic, improve availability, and enhance security (SSL, routing, session persistence).
- Create IAM Policies for secure access control.

#### 1.3.2.2 Introducing New Features with Microservices

- Break down the monolith into microservices.
- Use OKE (Kubernetes) to manage containers.
- Implement serverless functions with OCI Functions.
- Store images and artifacts in OCI Container Registry and Artifact Registry.

#### 1.3.2.3 Integration and Communication

- Use OCI API Gateway to expose APIs and integrate with external systems.
- Apply Service Mesh for secure and observable communication between microservices.

#### 1.3.2.4 Database and Security

- Use Autonomous Database (serverless) for persistent data.
- Configure Web Application Firewall (WAF) for attack protection.
- Use OCI Vault for key and secret management.

#### 1.3.2.5 Automation and Observability

- Automate the development cycle with OCI DevOps Projects and OCI Resource Manager (Terraform).
- Monitoring with OCI Logging, Monitoring, and Notifications.

## 1.4 Case Study - II: Vision Stays Application

The Vision Stays is a case study that demonstrates how to design and deploy a scalable application on Oracle Cloud Infrastructure (OCI), using Cloud Native and DevOps practices.

**Main Architecture:**

- **Microservices:** customer service, hotel service, and booking service, containerized and deployed on OCI Container Engine for Kubernetes (OKE).
- **Serverless Functions:** Created for third-party integration, exposed and protected via OCI API Gateway.
- **Database:** Use of Autonomous JSON Database to store data generated by the microservices.
- **Front-end:** Hosted on OCI Compute VM with Load Balancer and Web Application Firewall (WAF) protection.

**DevOps and CI/CD:**

- Integration with OCI DevOps Project, using Code Repository, Build Pipelines, and Deployment Pipelines.
- Creation of artifacts stored in OCI Artifact/Container Registry.
- Deployment strategies: Blue-Green and Canary, ensuring reliability and reduced impact.

**Complementary Services:**

- **Notifications & Streaming:** Sending alerts (e.g., new bookings).
- **Vault:** Secure storage of credentials.
- **Observability (Monitoring, Logging, Events, Alerts):** Real-time metrics, automated responses, and detailed analysis to maintain performance and security.

Conclusion

This architecture illustrates how to combine microservices, containerization, serverless, and DevOps practices on OCI to deliver modern, secure, scalable, and highly available applications.

# 2. Microservices and Containerization

## 2.1 Microservices Architecture: Overview

### 2.1.1 What are Microservices

- A development approach that divides an application into independent components, communicating via APIs.
- Each service can be developed, tested, and deployed autonomously.
- Allows using different languages within the same application (e.g., Node.js, Python, Java).

## Main Characteristics

- **Loosely coupled**: Changes in one service don't impact others.
- **Scalability**: Each microservice can be scaled individually.
- **Resilience**: Failures in one service don't bring down the entire application.
- **Maintainability**: Easy to update or replace just one part.

## Typical Architecture

- **API Layer**: Entry point for external requests.
- **Logic Layer**: Focus on specific business tasks, potentially using different languages.
- **Data Store Layer**: Each microservice can have its own database.
- **Containerization**: Services run in containers (typically managed by Kubernetes).

## Microservices vs Monolithic

- **Monolithic**: Entire application as a single block, difficult to scale, maintain, and resilient to failures.
- **Microservices**: Independent, flexible, scalable, with greater reuse via APIs.

## Communication Between Microservices

- Can be synchronous (HTTP, gRPC) or asynchronous (messaging like Kafka, RabbitMQ via AMQP).
- Can be for one receiver (command pattern) or multiple receivers (event-driven).
- Binary protocols like gRPC are efficient for internal communication.

# 2. Design Methodology of Microservices

The Design Methodology of Microservices describes the principles, practices, and methodologies that guide the creation of microservices-based applications, focusing on scalability, resilience, and autonomy.

## 12-Factor App Methodology

One of the most used methodologies in microservices design is the 12-Factor App, created by Heroku in 2011. It defines 12 principles that directly align with the microservices philosophy:

1. **Codebase** – Each microservice should have its own code repository, facilitating CI/CD.
2. **Dependencies** – Dependencies should be managed via package managers (Maven, Gradle, etc.) or Dockerfile.
3. **Configuration** – Configurations should be externalized (e.g., environment variables), not hardcoded.
4. **Backing Services** – External services (DB, messaging, cache) should be replaceable only via configuration.
5. **Build, Release, Run** – Clearly separate build, release, and execution phases.
6. **Processes** – Services should be stateless; when needed, use Redis, Memcached etc. for state.
7. **Port Binding** – Applications should expose services via port binding, without depending on external servers.
8. **Concurrency** – Scale horizontally by adding service instances.
9. **Disposability** – Services should start/stop quickly and tolerate failures without global impact.
10. **Dev/Prod Parity** – Development, staging, and production environments should be identical (e.g., containers).
11. **Logs** – Logs should be treated as centralized streams for monitoring and observability.
12. **Admin Processes** – Administrative tasks (e.g., data cleanup, A/B testing) should be separated from the main app.

## Benefits of Microservices Design

- **Low coupling**: Components can be changed or replaced independently.
- **Horizontal scalability**: Allows adding service instances on demand.
- **Fault tolerance**: Failures in one service don't crash the entire system.
- **Simplified security and monitoring**: Isolation per service.
- **Autonomous teams**: Each team can be responsible for a specific microservice.

## Challenges of Microservices Design

- **Architectural complexity**: Dozens or hundreds of services need to communicate.
- **Higher costs**: Robust infrastructure required (containers, orchestration, monitoring).
- **Difficult debugging**: Distributed logs make error analysis more complex.
- **Complex global testing**: Integration of multiple services is challenging.
- **Requires organizational maturity**: Agile and DevOps culture are important prerequisites.

## Conclusion

Microservices design, based on methodologies like the 12-Factor App, is highly advantageous for companies with complex systems or requiring high scalability. However, adoption requires planning, infrastructure investment, and teams mature in DevOps and agile culture.

# 3. Introduction to Containerization

Containerization is a modern form of virtualization that allows running applications in isolated environments called containers, all sharing the same underlying operating system. The heart of this technology is the container engine, which acts as the runtime environment, managing container creation, deployment, and execution.

A container can be compared to a digital suitcase that carries everything an application needs to run: binaries, libraries, configuration files, and dependencies. This encapsulation ensures the application is portable and environment-independent, running the same way on bare metal, virtual machines, or cloud platforms.

## Containerization vs. Virtualization

- **Traditional virtualization**: Each virtual machine (VM) contains a complete operating system, generating higher resource consumption. It's like having several independent houses on the same plot, each with its own structure.

- **Containerization**: All containers share the same operating system kernel but have their own isolated spaces. It's like a building where each floor represents a container: separated, but still using the same infrastructure. This makes containers lighter, faster, and more efficient.

## Benefits of Containerization

- **Portability**: Containers run uniformly in any environment.
- **Agility**: Applications start quickly and can be moved easily.
- **Efficiency**: Sharing the OS kernel and layer reuse optimize resource usage.
- **Fault isolation**: Problems in one container don't affect others.
- **Simplified management**: Orchestration tools like Kubernetes (OKE in Oracle Cloud) automate tasks like deployment, scaling, and monitoring.
- **Security**: Isolation and well-defined permissions reduce attack risks.

# 4. Docker Component

Docker is an essential platform for containerization, composed of several components that work together to manage images, containers, networks, and volumes. Understanding this architecture is fundamental to using Docker efficiently.

## Main Docker Components

- **Docker Client**
  The interface through which developers or DevOps professionals interact with Docker. The client sends commands (like docker run, docker ps, docker stop) to the Docker Daemon. This communication happens via REST APIs and can be local or remote.

- **Docker Daemon (dockerd)**
  A background process that manages images, containers, volumes, and networks. It listens to client requests and executes the requested actions. The Daemon can communicate with multiple clients simultaneously.

- **Docker Registry**
  Service responsible for storing and distributing images.
  - **Public**: Docker Hub, Docker Cloud.
  - **Private**: Can be created and hosted, for example, in Oracle Cloud Infrastructure Registry (OCIR).
  Within the registry, there are repositories that store one or more versions of the same image.

## Containers vs. Virtual Machines

- **Virtual Machines (VMs)**
  - Each VM runs a complete operating system (guest OS).
  - Heavier (several GBs).
  - Take minutes to start.
  - Guarantee strong isolation and security.
  - Suitable when running applications requiring different operating systems.

- **Containers**
  - Share the host operating system kernel.
  - Extremely lightweight (a few MBs).
  - Start in seconds.
  - Allow running many more applications on a single server.
  - Favor portability, speed, and reduced cost.

In summary, containers offer a more agile and efficient solution than VMs in modern development and production scenarios.

## Essential Docker Commands

- `docker run <image>` → Creates and runs a container.
- `docker start <id|name>` → Starts a stopped container.
- `docker stop <id|name>` → Stops a running container.
- `docker restart <id|name>` → Restarts a container.
- `docker ps` → Lists running containers.
- `docker ps -a` → Lists all containers (active and stopped).
- `docker logs <id|name>` → Shows container logs.
- `docker inspect <id|name>` → Displays container details.
- `docker rm <id|name>` → Removes a container.

## Conclusion

Docker combines client, daemon, and registries to simplify the container lifecycle. It overcomes the limitations of traditional virtual machines, offering a lightweight, fast, and highly portable solution, essential for microservices and DevOps environments.

# 6. Working with Docker Images

## Introduction
In this lesson, we learned about **Dockerfiles** and the main commands used to create and manage Docker images.  
A **Dockerfile** is a text file that defines a Docker image, describing step by step how it will be built. This allows creating custom environments to meet specific project needs.

---

## Dockerfile

### What is a Dockerfile?
- A **Dockerfile** contains instructions for creating a custom Docker image.
- Essential when existing images don't meet project needs or require different runtime requirements.
- Serves as a **sequential definition** of the image construction.

### Main Dockerfile Instructions
- **FROM**: Starting point of the image (can be `scratch` or an existing base image).
- **RUN**: Executes commands during image build.
- **WORKDIR**: Defines the working directory inside the image.
- **COPY**: Copies files from host to image.
- **ENV**: Defines default environment variables accessible inside the container.
- **EXPOSE**: Opens network ports for external communication.
- **CMD**: Specifies the default command to execute when the container starts.
- **ENTRYPOINT**: Defines the main container process, making it more flexible than `CMD`.
- **LABEL**: Adds metadata (e.g., `maintainer`) for organizing and identifying the image.

---

## Main Docker Commands for Images

- **Baixar imagem do Docker Hub**  
  ```bash
  docker image pull <image-name>
  ```

- **Construir imagem a partir de Dockerfile**
  ```bash
   docker build -t <image-name> <path-to-dockerfile>
  ```

- **Criar imagem a partir de container em execução**
  ```bash
  docker commit <container-id> <image-name>
  ```
- **Taguear uma imagem**
  ```bash
  docker tag <source-image> <target-image>
  ```
- **Enviar imagem para Docker Hub**
  ```bash
  docker login
  docker image push <image-name>
  ```
- **Listar imagens locais**
  ```bash
   docker image list
   # ou
   docker images
   ```
- **Remover imagem**
  ```bash
  docker image remove <image-name>
  # ou
  docker rmi <image-name>
  ```

# 8. Introduction to Oracle Cloud Infrastructure Registry OCIR

## What is OCIR?

Oracle Cloud Infrastructure Registry (OCIR) is a fully managed container registry provided by Oracle.
It allows developers to store, manage, and share container images in a secure and scalable environment.
OCIR supports both private and public registries and is fully compliant with Open Container Initiative (OCI) standards, ensuring compatibility with Docker and Kubernetes ecosystems.

## Key Features and Benefits

- **Scalable and Highly Available**: Built on OCI's resilient infrastructure.
- **Private and Public Access**: Control image visibility as needed.
- **Multi-architecture Support**: Handles manifest lists for different platforms (ARM, AMD64).
- **Helm Chart Support**: Store and manage Helm charts alongside images.
- **Integration with OKE**: Seamless use with Oracle Kubernetes Engine.
- **Secure Access**: Supports service gateway for private communication within OCI VCNs.
- **IAM Integration**: Authentication through OCI Identity for controlled access.
- **Regional Availability**: Pull and push images from the same region for low latency.
- **Repository Quotas**: Up to 500 repositories per region, 500GB total storage, and 100,000 images per repository.
- **Anywhere Access**: Work with container CLI locally, on-premises, or from the cloud.

## Core Concepts

- **Image**: A read-only template with instructions for creating a container, including application code and dependencies.
- **Repository**: A named collection of related images, often representing different versions of the same application.
- **Tag**: A label identifying a specific version of an image (e.g., v1.0, latest).
- **Region Key**: Identifies the OCI region where the registry is hosted (e.g., iad.ocir.io).
- **Tenancy Namespace**: A unique string assigned to each OCI tenancy, used in registry paths.
- **Registry Identifier**: Combination of region key and tenancy namespace (e.g., iad.ocir.io/namespace).
- **Image Path**: Full path to a specific image, including repository name and tag (e.g., iad.ocir.io/namespace/myapp:latest).

### Example

Suppose you have a repository named project01/acme-web-app in the Ashburn region (iad), with tenancy namespace abc123xyz.

The fully qualified image path would be:

```bash
iad.ocir.io/abc123xyz/project01/acme-web-app:4.6.3
```

# 9. Managing OCIR

## Introduction
**Oracle Cloud Infrastructure Registry (OCIR)** can be managed in three main ways:
1. **Repository Management**  
2. **Image Management**  
3. **Security Management**  

---

## 1. Repository Management
- It's possible to **create an empty repository** in a compartment, with a unique name across the entire tenancy.  
- There is a **repository limit per region**.  
- Repositories can be **moved between compartments**, either for billing or access control reasons.  
- Repositories can be **deleted**, and deletion can take up to **48 hours** to free up storage.  

---

## 2. Image Management

### Basic Operations
- **View images** via OCI Console or with `docker images` after logging into OCIR.  
- **Push images**:
  1. Use `docker tag` to create a copy of the local image with the full OCIR repository path.  
  2. Use `docker push` to send the image.  
- **Pull images**:
  - Login to OCIR with **auth token**.  
  - Execute `docker pull <image-path>`.  

### Image Deletion
- Images can be **deleted** and recovered for up to **48 hours**. After that, removal is permanent.  
- It's possible to **remove only tags** (untagging), without deleting the image.  

### Retention Policies
- Define automatic deletion criteria, such as:
  - Images not used for X days.  
  - Images without specific tags.  
- Verification occurs **hourly**.  
- There are:
  - **Global policies per region** (default: keep all images).  
  - **Custom policies per repository** (only one at a time).  
- Policies must be configured in **all regions** of the tenancy, if necessary.  

---

## 3. Integration with Kubernetes
- During deployment, specify in the **application manifest**:  
  - The image, repository, and credentials.  
- For images in OCIR:
  1. Create a **Docker registry secret** with `kubectl`.  
  2. Reference this secret in the **application manifest**.  

---

## 4. Security Management

### IAM Policies
- Access control via **users and groups** with policies for **inspect, read, use and manage** on repositories.  
- Before performing push/pull, it's necessary to:  
  - Have an **OCI username**.  
  - Have a valid **auth token**.  

### Image Vulnerability Scanning
- OCIR can **scan images** against known vulnerabilities (CVE databases).  
- Uses the **OCI Vulnerability Scanning Service (VSS)** and REST API.  
- Need to configure IAM policies to allow VSS reading on repositories and compartments.  

---

## 5. Prerequisites for using OCIR
- Tenancy must be **subscribed to a region** that has OCIR.  
- Have access to **Docker CLI** locally.  
- User must belong to a group with adequate policies (or admin).  
- User needs to have **OCI username** and **auth token** for authentication.  

---

## Conclusion
- OCIR allows **storing, managing and protecting Docker images** in OCI.  
- Supports **retention policies**, **vulnerability scanning** and **direct integration with OKE (Kubernetes)**.  
- With proper IAM Policies, it's possible to ensure **security and governance** in the image lifecycle.  

# 11. OCIR Images Concepts

## Introduction
Before understanding **images in OCIR (Oracle Cloud Infrastructure Registry)**, it's important to know about the **Open Container Initiative (OCI)**.  
- Created in **June 2015** by Docker and other industry leaders.  
- Objective: **create open industry standards** for container formats and runtimes.  
- Provides a **vendor-neutral, portable, and open** environment for container specifications and runtimes.  

The OCI specification is divided into two parts:  
1. **Image Specification (Image Spec)** → defines how to create an OCI image.  
2. **Runtime Specification (Runtime Spec)** → defines how to run an image as a container.  

---

## OCI Image Specification
The **Image Spec** defines how to create an OCI image. Includes:  
- **Image Manifest** → describes image configuration and layers for a specific OS/architecture.  
- **File System Serialization** → describes filesystem changes (adding/removing files) in the form of layers.  
- **Image Configuration** → JSON format that describes the image and its relationship with layers.  

---

## OCI Runtime Specification
The **Runtime Spec** defines how to run the image as a container.  
Main responsibilities:  
- Image management.  
- Container lifecycle management.  
- Container creation and execution.  
- Container resource management.  

### Runtime Examples
- **containerd** → manages the entire container lifecycle (CNCF project).  
- **rkt** → container engine for Cloud Native environments.  
- **CRI-O** → implementation of Kubernetes runtime interface, compatible with OCI.  
- **runc** → CLI for running containers following OCI specification (reference implementation created by Docker).  

Some runtimes (e.g., *rkt*) execute all tasks; others (e.g., *containerd*) use low-level runtimes (e.g., *runc*).  

---

## OCI Image Layout
The layout specification defines how images and blobs are organized.  
- Directory structure separated by hash algorithms.  
- Support for multiple transports: **tar/zip, NFS, HTTP, FTP, rsync**.  
- Important files:  
  - **oci-layout.json** → base marker with layout version.  
  - **index.json** → entry point for image descriptors and references.  
- The layout allows building runtime bundles following manifests and layers.  

---

## Layers in Images
- An **OCI image** is composed of:  
  - **Image Manifest** + **Image Config** + **Layers**.  
- **Layers**:  
  - Are **read-only**.  
  - Represent differences between previous and current layers.  
- **Writable Layer (Container Layer)**:  
  - Created during container execution.  
  - Contains runtime changes (additions, modifications, deletions).  
  - Is removed when the container is deleted.  

👉 Multiple containers can be created from the same image, each with its own writable layer.  
👉 Modified containers can be **repackaged into new images**, adding the writable layer as a new layer.  

---

## OCIR and Image Management
- After **push to OCIR**, it's possible to view **layers and image details**.  
- This facilitates identifying the correct image or removing those no longer needed.  

---

## High-Level Workflow
1. Developer creates a **Dockerfile** with steps to build the image.  
2. Use `docker build` to generate the image.  
3. The image is sent (**push**) to **OCIR**.  
4. The image is used to create containers in:  
   - **Oracle Kubernetes Engine (OKE)**.  
   - **Oracle Functions**.  
   - **Compute VMs** or other compatible runtimes.  

---

## Conclusion
- **Images in OCIR** follow the open standards of **OCI**.  
- **Layer-based** structure improves efficiency and reuse.  
- OCIR acts as a **secure and centralized repository** for managing Docker images compatible with OCI specification.  

# 16. Introduction to Container Instance

## Initial Scenario
- Alex wants to test his containerized applications without needing to use **OKE (Oracle Kubernetes Engine)**, as the project doesn't require large scale.  
- The applications are **isolated web apps** or **RESTful APIs**.  
- He's looking for a **simple, fast, and secure** solution, without needing to manage servers.  

---

## Traditional Alternative (and Problem)
- Provision a **VM**, install a container runtime, and run the application.  
- However, this generates **operational complexity**:  
  - VM management.  
  - Operating system patching.  
  - Manual container runtime updates.  

---

## Solution: OCI Container Instances
- Fastest and most **direct way** to run containers.  
- **No need to manage infrastructure** – just provide the container image.  
- Oracle manages:  
  - Container runtime.  
  - Compute resources.  
- Runs on compute infrastructure **fully managed and optimized for container workloads**.  

---

## Security and Isolation
- **Hypervisor-level isolation**.  
- Doesn't share **OS kernel**, **CPU** or **memory** with other instances.  
- Reduces **attack surface** and increases security.  

---

## Main Benefits
- Flexibility and scalability.  
- On-demand execution, without needing pre-provisioned infrastructure.  
- Ideal for containerized cloud workloads requiring **simplicity and agility**.  

# 17. Features and Use Cases of Container Instances

## Key Features

### 1. Serverless Experience
- Containers run on **serverless compute**, optimized for container workloads.  
- Underlying infrastructure fully **managed and hardened by OCI**.  
- No need to provision, patch, or manage servers.  

---

### 2. Simple, Pay-Per-Use Pricing
- Pay only for **CPU and memory resources** allocated to the instance.  
- Price equal to regular compute instances.  
- **No additional costs** for serverless platform operations.  
- **No billing when instance is not active** (if containers stop and autorestart policy is not enabled).  

---

### 3. Simplicity, Speed and Flexibility
- Easy execution with few parameters via **CLI, API or OCI Console**.  
- Flexible configuration:  
  - Choice of **shape** (E3 or E4 Flex).  
  - Definition of **CPU, memory and network**.  
  - Possibility to configure **environment variables, startup options and resource limits**.  
- Containers can be configured exactly as needed.  

---

### 4. Maximum CPU and Memory
- It's possible to allocate **all CPU and memory resources of the shape** to the instance.  
- Supports intensive workloads:  
  - Up to **64 cores (~128 vCPU)**.  
  - Up to **1,024 GB of memory**.  

---

### 5. OCI-Compliant
- Support for **Open Container Initiative (OCI)** container images.  
- Integration with **OCI Container Registry**.  

---

### 6. Security, Networking, and Observability
- **Strong Isolation**:  
  - Dedicated instance, with strong isolation (no kernel, CPU or memory sharing).  
  - Enhanced security without performance loss.  
- **OCI Container Registry**:  
  - Private access.  
  - Support for image **security scanning**.  
- **Integrated Networking**:  
  - Instance connected to a **subnet in VCN**.  
  - Possibility to assign **public IP**.  
  - Containers in the same instance share network namespace (localhost/127.0.0.1).  
- **Access Control**:  
  - Permission control via **OCI IAM Policies**.  
- **Logging and Monitoring**:  
  - Logs available in Console or via API.  
  - Native metrics for CPU, memory, disk I/O, network (receive/transmit).  

---

## Use Cases

- **Running containerized workloads without Kubernetes**.  
- **Short-lived tasks**:  
  - Build and deployment jobs.  
  - Task automation.  
  - Data or media processing.  
- **DevOps operations and Data Processing**:  
  - Quick container creation via **API/CLI**.  
- **Isolated applications**:  
  - Web apps.  
  - RESTful APIs.  
- **Full stack application deployments**:  
  - Containers in the same instance communicate via localhost.  
- **Legacy monolithic application migration**:  
  - Containerization and execution without server or VM overhead.  
- **Intensive workloads**:  
  - Possibility to allocate large CPU and memory resources.  
- **Development and test environments**:  
  - Quick creation and removal.  
  - Replace local workstations or VMs.  
  - Allow backend testing in development.  

---

## Wrap Up
OCI Container Instances offer:
- Serverless, fast, and secure execution.  
- Pay-per-use, no extra costs.  
- Flexibility in resource configuration.  
- Strong security, integrated networking, and native monitoring.  
- Various use cases, from simple applications to intensive workloads.  

# 18. Working with Container Instance - I

## IAM Policies for Container Instances

### Resource Types
- **compute-container-instances**  
- **compute-containers**  
- Can also be used as **aggregate resource type**: `compute-container-family`.  

---

### Levels of Access and Permissions
- **Inspect** → inspection permission only.  
- **Read** → includes *inspect* + read.  
- **Use** → includes *inspect, read, update, start, stop, restart*.  
- **Manage** → includes **all** available permissions.  

#### Permission Prefixes
- For **compute-container-instances** → `compute_container_instance_<permission>`  
  - Example: `compute_container_instance_inspect`.  
- For **compute-containers** → `compute_container_<permission>`  
  - Example: `compute_container_inspect`.  

---

### Policy Syntax and Examples

#### Example 1 – Allow full container instance management
```text
Allow group <UserGroup> to manage compute-container-family in compartment ABC
Allow group <UserGroup> to use virtual-network-family in compartment ABC
Allow group <UserGroup> to read repos in tenancy

```

#### Example 2 – Control access via Network Security Groups
```text
Allow group ContainerInstanceLaunchers to use network-security-groups in compartment ABC
```

#### Example 3 – Allow access to private registries

1. Create a Dynamic Group:

```text
ALL {resource.type = 'computecontainerinstance'}
```

2. Allow the group access to read repositories:

```text

Allow dynamic-group <DynamicGroupName> to read repos in tenancy

```

# 19. Working with Container Instance - II

## Container Instance Creation Wizard

### Networking
- Configure the instance network details:  
  - Choose **VCN** and **subnet** (existing, new, or via OCID).  
  - Possibility to assign **public IPv4** if the subnet is public → internet access.  
- **Advanced options** include:  
  - Use of **Network Security Groups (NSG)** for traffic control.  
  - Specify **private IPv4**.  
  - Assign **DNS** and hostname within the network.  

---

### Advanced Options
- **Graceful shutdown timeout** → time for the OS to shut down before powering off.  
- **Container restart policy**:  
  - **Always** → always restarts (useful for critical services).  
  - **Never** → never restarts.  
  - **On failure** → restarts only on error.  
- **Tags** → organize resources with *free-form tags* or *defined tags*.  

---

## Configuring Containers

### Identification
- Container name (doesn't need to be unique, each container is identified by **OCID**).  
- **Avoid sensitive information** in the name.  

### Container Image
- **Source options**:  
  - **OCI Container Registry (OCIR)** → repository managed by Oracle.  
  - **External Registry** (e.g., Docker Hub).  
    - Provide host, repository, tag.  
    - Authentication: *None, Basic, or OCI Vault Secret*.  
- **Vault Secrets** → recommended for secure credentials in private registries.  

### Environment Variables
- Customize container behavior.  
- Examples:  
  - `NGINX_PORT` to adjust port.  
  - `MYSQL_PASSWORD` to configure database password.  

---

## Container Resources
- **By default**, containers can use all available instance resources.  
- To limit resources:  
  - Enable **resource throttling**.  
  - Define limits in absolute values or percentages (CPU, memory).  

---

## Startup Options
- Additional configurations:  
  - **Working directory**.  
  - **Command**.  
  - **Command arguments**.  
- Allows customizing container behavior at startup.  

---

## Security Tab
- **Read-only root filesystem** → prevents writing to root FS.  
- **Run as non-root user** → executes with defined UID/GID (1–65535).  
  - UID **cannot be 0** (root).  
- **Linux Capabilities**:  
  - Add or remove specific capabilities.  
  - By default, several resources are already enabled, can be reduced for greater security.  

---

## Important Notes (Good to Know)
- **IAM Policies** must be correctly configured for users/groups.  
- It's possible to create up to **60 containers per instance**.  
- Supported operations: **start, stop, restart**.  
- Use of **standard shapes** → billing is paused when instance is stopped.  
- **Available metrics** in *Container Instance Details page*: health, capacity, performance.  
- When deleting an instance, **all data in ephemeral storage is lost**.  

---

## Conclusion
- In this second part, we explored the detailed creation and configuration of container instances in OCI:  
  - Network, advanced options, restart policies.  
  - Container configuration (image, variables, resources, startup and security).  
  - Best practices and important operational points.  

This lesson concludes the **Working with Container Instances (Part I and II)** module.  

# 3. Kubernetes Basics

## 3.1 Introduction to Kubernetes

Kubernetes (also called K8s) is an open-source platform for managing containerized workloads and services, offering declarative configuration and automation.

It solves the main challenges encountered when running microservices in distributed environments, such as:

- Containers failing or crashing.
- Scheduling containers on specific machines.
- Difficulty updating or rolling back containerized applications.
- Scaling containers up or down according to demand.

🚩 The Problem

- Developers create applications in containers (as Jamal did).
- They work well in test environments, but when they reach production, the operations team (Tricia) needs to handle hundreds of containers.
- Managing this manually is unfeasible → need for automation.

🎼 The Solution: Kubernetes

Kubernetes acts as an orchestra conductor:

- Defines how many containers of each type should run.
- Decides which servers (nodes) they should be executed on.
- Monitors container health and replaces failed ones.
- Automatically scales according to load.

🖥️ Basic Architecture

- Master Node → Control component, responsible for maintaining the application's "desired state".
- Worker Nodes → Machines that run the containers.
- Pods → The smallest unit in Kubernetes, composed of one or more containers that work together.

⚙️ Practical Example

- Tricia defines she wants to run:
  - 3 containers of microservice A
  - 2 containers of microservice B
  - 2 containers of microservice C

➡ Kubernetes automatically distributes these pods to available worker nodes.\
➡ If a node fails, new pods are created on healthy nodes.

🌟 Main Benefits of Kubernetes

- Self-healing → If a container fails, it's automatically recreated.
- Automatic scaling → Adjusts resources according to workload.
- Zero downtime → Allows running updates and continuous deployments without unavailability.
- Resource efficiency → Optimizes cloud infrastructure usage.
- Simplified automation → Complex operations can be done with a few commands.

# 3. 📌 Kubernetes Architecture

Kubernetes architecture consists of two main planes that work together to ensure cluster operation and scalability.

### 🏗️ 1. Cluster Architecture

#### 🔹 Control Plane

The Control Plane is the cluster management layer.
While the Data Plane (Worker Nodes) runs applications, the Control Plane makes decisions and coordinates everything.

- kube-apiserver
- etcd
- kube-scheduler
- kube-controller-manager

#### 🔹 Data Plane (Worker Nodes)

The Data Plane is the part of the cluster responsible for running applications.
Worker nodes are virtual machines (VMs) or physical machines, managed in node pools in OKE.

Each worker node:

- Runs Pods → basic execution units in Kubernetes.
- Containers run inside Pods.
- Containers are created from images stored in registries (e.g., Oracle Container Registry – OCIR, Docker Hub, GitHub Container Registry).

Additionally, each node contains essential components:

- Kubelet → ensures that pods defined in the manifest are running.
- Kube-proxy → handles networking and traffic balancing between pods and services.
- Container Runtime (e.g., Docker, containerd) → executes containers.

### 🧭 Deployment

- A cluster can contain one master node (Control Plane) and several worker nodes (Data Plane)
- Can be deployed on-premises or on cloud providers, like Oracle Cloud Infrastructure (OCI)

Responsible for managing and orchestrating the cluster, ensuring that the current state of resources matches the desired state. It includes components such as:

# 4. Kubernetes Components

### Application in the cluster (logical objects)

#### 2. Pod
- Basic unit of Kubernetes.
- Groups containers, storage, and network IP.
- Usually contains one main container, but can have sidecars (e.g., logs, proxy).
- Each pod has a private IP, but they are ephemeral → if they die, they get a new IP.

#### 3. Service
- Creates a stable endpoint to access pods that constantly change IP.
- Service types:
    - ClusterIP → Default, accessible only within the cluster.
    - NodePort → Exposes the service via node IP + fixed port.
    - LoadBalancer → Creates an external load balancer (e.g., OCI Load Balancer).

#### 4. Ingress
- Controls external traffic routing to multiple services.
- Allows mapping domains and routes (e.g., /placeorder → Service A, /cancelorder → Service B).
- Supports secure protocols (HTTPS) and multiple services under the same IP.

#### 5. Deployment
- Kubernetes object for managing pod replicas.
- Allows:
   - Automatic pod creation and updates.
   - Horizontal scaling.
   - Rolling back to previous versions.
   - Rolling updates without downtime.

#### 6. ConfigMap
- Stores configuration variables in key-value format.
- Avoids the need to rebuild images when a config changes.
- E.g.: Database URLs, environment variables.

#### 7. Secret
- Similar to ConfigMap, but for sensitive data.
- E.g.: passwords, tokens, SSH keys.
- Stored in base64 format and used with cluster encryption.

#### 8. Volumes
- Allow data persistence, since pods are ephemeral.
- Data stored in volumes survives pod restarts.
- Used, for example, in databases.

#### 9. StatefulSets
- Used for stateful applications, like MySQL, PostgreSQL, Oracle DB.
- Guarantees:
  - Stable network identifiers.
  - Persistent storage.
  - Ordered scaling and updates.
- E.g.: in a MySQL cluster, only the primary pod receives writes, and secondary pods are synchronized.

--- 
### 🔑 Control Plane Components

The Control Plane contains the main cluster management services:

#### 1. API Server

  - Entry point for all external requests (kubectl, REST API).
  - Authenticates and routes calls to other internal components.

#### 2. etcd

  - Key-value database that stores the entire cluster state.
  - Stores configs, metrics, and metadata of pods, services, and deployments.

#### 3. Kube-scheduler

  - Responsible for allocating pods to nodes.
  - Analyzes resource limits, availability, and requirements declared in the YAML manifest.

#### 4. Controller Manager

- Runs various controllers that monitor cluster state:
  - Replication Controller
  - Endpoint Controller
  - Namespace Controller
  - Service Account Controller
  - DaemonSet Controller
  - Job Controller
- Corrects discrepancies between current state and desired state.

#### 5. Cloud Controller Manager

- Introduced in Kubernetes 1.6 (still in alpha phase).
- Allows direct integration with cloud providers (like OCI, AWS, GCP).
- Runs provider-specific controllers.

--- 

### 🔑 Worker Node Components

Nodes execute pods and have three main services:

#### 1. Kubelet
- Manages pods within the node.
- Ensures that containers defined in manifests are running and healthy.

#### 2. Kube-proxy
- Acts as network proxy and internal load balancer.
- Ensures communication between pods and also between pods and services.

#### 3. Container Runtime
- Responsible for executing containers.
- Kubernetes supports OCI-compatible runtimes: Docker, CRI-O, rkt.

# 5. 📌 Kubernetes Features

⚙️ Kubernetes Features

Kubernetes offers various advanced features for managing containerized applications:

- Health Checks:
  - Readiness Probes → checks if the app is ready to receive traffic.
  - Liveness Probes → detects if the app is alive, replacing inactive pods.
- Networking → connects containers, isolates workloads, and exposes services.
- Service Discovery → allows containers to find and connect with each other.
- Load Balancing → distributes traffic between container replicas.
- Logging → generates logs per pod, allowing application behavior monitoring.
- Rolling Updates → updates containers in production with minimal downtime.
- Automatic Bin Packing → intelligently distributes containers across nodes, considering resources and constraints.
- Replication & Autoscaling → maintains the desired number of replicas, increasing or reducing according to CPU or custom metrics.
- Volume Management → ensures data persistence even if pods are restarted.
- Resource Usage Monitoring → monitors CPU, memory consumption and associated costs.

# 6. Kubernetes Basic Commands

When working with Kubernetes, we mainly use the kubectl command-line tool.
With it, you can interact with the cluster, inspect resources, create or remove objects, and perform maintenance operations.

Here are the most used basic commands:

1. Cluster Information

- kubectl version → shows client and server Kubernetes version.
- kubectl cluster-info → displays information about the running cluster.
- kubectl get nodes → lists all cluster nodes and their status.

2. Working with Pods

- kubectl get pods → lists pods running in the default namespace.
- kubectl get pods -n <namespace> → lists pods in a specific namespace.
- kubectl describe pod <pod-name> → shows pod details, including events and status.
- kubectl logs <pod-name> → displays pod logs.
- kubectl exec -it <pod-name> -- /bin/sh → accesses pod interactive terminal.
- kubectl delete pod nginx-pod

3. Working with Deployments

- kubectl get deployments → lists existing deployments.
- kubectl create deployment <name> --image=<image> → creates a simple deployment.
- kubectl scale deployment <name> --replicas=<n> → scales a deployment to the desired number of replicas.
- kubectl rollout status deployment/<name> → checks update status.
- kubectl rollout undo deployment/<name> → undoes the last update.

4. Working with Services

- kubectl get services → lists configured services.
- kubectl expose deployment <name> --type=NodePort --port=80 → exposes a deployment as a service.

5. Working with Configurations and YAML Files

- kubectl apply -f <file.yaml> → applies configuration defined in a YAML file.
- kubectl delete -f <file.yaml> → removes resource defined in the file.
- kubectl get all → lists all resources in the current namespace.

6. Namespaces

- kubectl get namespaces → lists all namespaces.
- kubectl create namespace <name> → creates a new namespace.
- kubectl delete namespace <name> → removes a namespace.

7. Debugging

- kubectl describe <resource> <name> → shows detailed information about a resource.
- kubectl top pods → displays CPU and memory usage per pod (requires metrics-server).
- kubectl top nodes → displays CPU and memory usage per node.

# 6. Demo: Kubernetes Basic Commands - II
# 7. Demo: Kubernetes Basic Commands - III
# 8. Demo: Kubernetes Basic Commands - IV
# 9. Demo: Kubernetes Basic Commands - V
# 10. Demo: Kubernetes Basic Commands - VI
# 11. Demo: Kubernetes Basic Commands - VII
# 12. Demo: Kubernetes Basic Commands - VIII
# 13. Demo: Kubernetes Basic Commands - IX
# 14. Demo: Kubernetes Basic Commands - X
# 15. Demo: Kubernetes Basic Commands - XI




