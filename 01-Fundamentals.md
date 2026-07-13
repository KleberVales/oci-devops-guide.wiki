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

# DevOps: Overview

DevOps emerged as a solution to overcome the challenges created by the separation between Development (Dev) and Operations (Ops) teams, who traditionally worked in silos, leading to delays, production failures, and internal conflicts.

It promotes collaboration, automation, and a continuous culture, enabling fast and stable software delivery. The DevOps lifecycle consists of 8 integrated phases: Plan, Code, Build, Test, Release, Deploy, Operate, and Monitor.

Unlike just Agile or Continuous Integration alone, DevOps covers the entire process, ensuring Continuous Delivery (CI/CD), constant monitoring, and fast feedback.

Key benefits include:

- Higher software quality and stability.
- Reduced costs and delivery time.
- Improved team engagement and collaboration.
- Faster and more predictable innovation.

# OCI DevOps Service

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

# Case Study – I: Migrating and Modernizing the Vision Stays Website on OCI

## Context

- **Client Tricia** (Vision Stays hotel chain) → wants to migrate their static website to the cloud and add new features like online booking and third-party integration.
- **Consultant Steve** → presents the benefits of migrating to Oracle Cloud Infrastructure (OCI) using a cloud-native approach.

## What is Cloud Native

- Applications designed to leverage cloud scalability, elasticity, resilience, and flexibility.
- Technologies involved: microservices, containers, Kubernetes (OKE), functions, APIs, DevOps (CI/CD).

## Project Phases

### 1. Initial Migration

- Host the static website on OCI Compute (VM).
- Use OCI Load Balancer to distribute traffic, improve availability, and enhance security (SSL, routing, session persistence).
- Create IAM Policies for secure access control.

### 2. Introducing New Features with Microservices

- Break down the monolith into microservices.
- Use OKE (Kubernetes) to manage containers.
- Implement serverless functions with OCI Functions.
- Store images and artifacts in OCI Container Registry and Artifact Registry.

### 3. Integration and Communication

- Use OCI API Gateway to expose APIs and integrate with external systems.
- Apply Service Mesh for secure and observable communication between microservices.

### 4. Database and Security

- Use Autonomous Database (serverless) for persistent data.
- Configure Web Application Firewall (WAF) for attack protection.
- Use OCI Vault for key and secret management.

### 5. Automation and Observability

- Automate the development cycle with OCI DevOps Projects and OCI Resource Manager (Terraform).
- Monitoring with OCI Logging, Monitoring, and Notifications.

# Case Study - II: Vision Stays Application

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

## Conclusion

This architecture illustrates how to combine microservices, containerization, serverless, and DevOps practices on OCI to deliver modern, secure, scalable, and highly available applications.


