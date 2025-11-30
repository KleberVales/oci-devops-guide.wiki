# Deployment Strategies – Blue-Green Deployment

## Overview

The **blue-green deployment strategy** is an approach that allows updating production applications with minimal risk and no downtime. It uses two identical production environments — **blue** (active) and **green** (standby) — switching between them as new versions are validated and approved.

---

## Objective

- Enable safe and continuous application updates
- Avoid downtime during deploys
- Facilitate quick rollback in case of failures
- Support A/B testing and production validations

---

## Practical Example

Tricia, a DevOps engineer, needs to add a medication tracking feature to an e-commerce site. To avoid downtime and ensure transaction stability, she uses the blue-green strategy:

- **Blue Environment**: current version in production, receiving user traffic
- **Green Environment**: new version deployed and validated, with no initial traffic
- After validation, traffic is redirected to the green environment
- The blue environment becomes standby and can be used for rollback or future tests

---

## Stages in OCI DevOps

The blue-green strategy in OCI DevOps consists of up to **four stages**, with two being optional:

1. **Deployment Stage**
   - Selection of two environments (OKE or Instance Group)
   - Choice of artifacts to be deployed
   - Load balancer for Instance Group or NGINX ingress controller for OKE

2. **Invoke Function Stage** *(optional)*
   - Custom function to validate the application in the standby environment

3. **Manual Approval Stage** *(optional)*
   - Manual approval step before traffic switching

4. **Blue-Green Traffic Shift Stage**
   - Redirect 100% of traffic to the validated standby environment

---

## Benefits

- **Zero downtime** during deploys
- **Quick rollback** in case of failures
- **A/B testing** with feature toggles and metric collection
- **Load balancing** facilitated between identical environments

---

## Disadvantages

- **High resource cost**: maintaining two production environments
- **Traffic switching risks**: sessions may fail or require new login
- **Database complexity**: schema changes may affect compatibility between environments

---

## Final Considerations

The blue-green strategy is ideal for organizations seeking security, stability, and flexibility in their deployment processes. Despite costs and complexities, the benefits in terms of reliability and user experience are significant.

> The canary deployment strategy will be covered in the next lesson.

# Deployment Strategies – Canary Deployment

## Overview

The **canary deployment strategy** is a technique that reduces the risk of introducing software updates to production. It performs a gradual rollout of the new version to a small subset of users before making it available to everyone.

---

## Objective

- Validate new versions with real users in production
- Mitigate risks of large-scale failures
- Allow quick and safe rollback
- Ensure zero downtime during updates

---

## How It Works

1. The new version is deployed to a **canary environment** (no initial traffic)
2. Validation tests are executed via DevOps pipeline
3. A subset of users is redirected to the canary environment
4. Based on reception and validation, traffic is gradually increased
5. After approval, the version is promoted to the production environment

---

## Stages in OCI DevOps

The canary strategy in OCI DevOps consists of **five stages**, with one being optional:

1. **Canary Deployment Stage**
   - Selection of canary environment (OKE or Instance Group)
   - Choice of artifacts to be deployed
   - Load balancer for Instance Group or NGINX Ingress Controller for OKE

2. **Invoke Function Stage** *(optional)*
   - Custom function to validate the application in the canary environment

3. **Traffic Shift Stage**
   - Partial traffic redirection to the canary environment

4. **Manual Approval Stage**
   - Manual approval step before promotion to production

5. **Production Stage**
   - Deployment of validated version to production environment

---

## Benefits

- **Real testing in production** with real users
- **Quick and safe rollback** to previous version
- **Zero downtime** during updates
- **Side-by-side comparison** between old and new versions

---

## Disadvantages

- **Operational overhead**: multiple environments and complex monitoring
- **Slow rollout**: manual validations may delay release
- **Complex observability**: requires dedicated monitoring systems
- **Exposure to bugs**: early users may face critical failures

---

## Final Considerations

The canary strategy is ideal for organizations wanting to perform controlled tests with real users before releasing a new version at scale. Combined with OCI DevOps CI/CD, it offers a safe, efficient, and feedback-driven release cycle.

> Continue exploring other deployment strategies in the next lesson to enhance your DevOps pipelines.