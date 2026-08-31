Absolutely. We'll build the **complete 237-question answer bank**, without skipping questions. We'll go topic by topic so you can study it properly.

# Part 1 — Project & Experience

## Questions 1–15 with Senior-Level Answers

> **Important:** These answers use a realistic Azure DevOps project as a template. Replace details such as application type, Azure services, team size, and metrics with your actual experience.

---

## 1. Tell me about your current project and your role.

### Interview Answer

> I have around 8 years of overall IT experience, with approximately 5 years of hands-on experience in Azure DevOps and cloud technologies.
>
> In my current project, I work as a DevOps Engineer responsible for CI/CD automation, Azure infrastructure, Infrastructure as Code, containerization, deployment automation, monitoring, and production support.
>
> We use Git for source-code management and Azure DevOps for CI/CD. Infrastructure is managed using Terraform, applications are containerized using Docker, and where applicable, workloads are deployed on AKS.
>
> My responsibilities include designing and maintaining YAML pipelines, managing build and release processes, implementing Terraform modules, managing environment-specific deployments, integrating security and quality checks, troubleshooting production issues, and working with developers and infrastructure teams.
>
> I also focus on improving deployment reliability, reducing manual activities, and implementing standard and reusable DevOps processes.

### ⭐ Key points to mention

```text
8 years overall
5 years Azure DevOps
Azure
Azure DevOps
Terraform
Docker
AKS
CI/CD
Git
Monitoring
Production support
Automation
```

### Follow-up questions

* What is your application architecture?
* How many environments do you have?
* How many pipelines do you manage?
* How many people are in your team?
* What is your biggest contribution?
* What production issue have you solved?

---

# 2. Explain your complete DevOps architecture.

### Interview Answer

> In our architecture, developers commit code into Git repositories and raise pull requests. Branch policies enforce code reviews and pipeline validation before the code is merged.
>
> Once the code is merged, the CI pipeline starts automatically. It performs compilation or build activities, unit testing, code-quality checks, security scanning and artifact creation.
>
> For containerized applications, we build a Docker image and push it to Azure Container Registry.
>
> The deployment pipeline then promotes the same artifact across environments such as Dev, QA, UAT and Production.
>
> Environment-specific configurations are managed separately, while sensitive information is stored in Azure Key Vault.
>
> Infrastructure is provisioned and maintained using Terraform. For container workloads, deployments are made to AKS.
>
> Finally, Azure Monitor, Log Analytics and Application Insights are used for monitoring, logging and alerting.

### Architecture

```text
                    Developer
                        |
                        v
                  Git Repository
                        |
                        v
                  Pull Request
                        |
              +---------+---------+
              |                   |
         Code Review         PR Validation
              |                   |
              +---------+---------+
                        |
                        v
                  CI Pipeline
                        |
       +----------------+----------------+
       |                |                |
     Build           Testing         Security
       |                |                |
       +----------------+----------------+
                        |
                        v
                  Docker Build
                        |
                        v
                Azure Container Registry
                        |
                        v
                 Deployment Pipeline
                        |
          +-------------+-------------+
          |             |             |
         DEV           QA            UAT
                                      |
                                  Approval
                                      |
                                     PROD
                                      |
                                      v
                                     AKS
                                      |
                         +------------+------------+
                         |                         |
                   Azure Monitor             App Insights
```

### Infrastructure side

```text
Terraform
   |
   +--> VNet
   +--> Subnets
   +--> AKS
   +--> ACR
   +--> Key Vault
   +--> Storage
   +--> Monitoring
```

### ⭐ Senior-level point

Don't just list tools.

Explain **how the tools interact**.

---

# 3. What are your day-to-day responsibilities?

### Interview Answer

> My day-to-day responsibilities include maintaining and improving CI/CD pipelines, supporting application deployments, managing Azure infrastructure, working with Terraform, troubleshooting pipeline and deployment failures, and supporting production environments.
>
> I also work on Git branching and pull-request processes, Docker and AKS deployments, secret management, monitoring and alerting.
>
> Apart from daily operational activities, I work on automation and continuous improvement—for example, creating reusable YAML templates, automating infrastructure provisioning, improving deployment processes and reducing manual steps.
>
> I also collaborate with developers, architects and other infrastructure teams when there are application or production issues.

### Good responsibilities to mention

* YAML pipelines
* Terraform
* Azure
* AKS
* Docker
* Git
* Key Vault
* Monitoring
* Production support
* Automation
* Troubleshooting
* Code reviews
* Mentoring

---

# 4. What Azure services are you currently using?

### Interview Answer

> The Azure services I have worked with depend on the application architecture, but the major services include Azure DevOps, Azure Virtual Network, NSGs, Azure Kubernetes Service, Azure Container Registry, Key Vault, Storage Accounts, Azure SQL, Application Gateway, Azure Monitor, Log Analytics and Application Insights.
>
> I have also worked with managed identities, private endpoints and Azure RBAC for security and connectivity.

### Organize your answer

**DevOps**

```text
Azure Repos
Azure Pipelines
Azure Artifacts
Azure Boards
```

**Compute**

```text
AKS
VM
App Service
```

**Containers**

```text
ACR
AKS
Docker
```

**Networking**

```text
VNet
Subnet
NSG
Private Endpoint
Application Gateway
Load Balancer
```

**Security**

```text
Key Vault
RBAC
Managed Identity
Azure Policy
```

**Monitoring**

```text
Azure Monitor
Log Analytics
Application Insights
```

---

# 5. Explain your CI/CD process from code commit to production.

### Interview Answer

> The process starts when a developer commits code and creates a pull request. Branch policies enforce code review and automated validation.
>
> After the PR is approved and merged, the CI pipeline starts. It checks out the code, restores dependencies, builds the application, runs unit tests and performs code-quality and security checks.
>
> For containerized applications, we build a Docker image, tag it with a unique version and push it to Azure Container Registry.
>
> The CD process then deploys that same artifact to Dev, followed by QA and UAT. Production deployment requires the configured approval and checks.
>
> After deployment, we perform smoke or health checks and monitor the application using Azure Monitor, Log Analytics and Application Insights.
>
> If there is a deployment problem, we follow the rollback procedure and then perform root-cause analysis.

### Pipeline

```text
Commit
  ↓
PR
  ↓
Code Review
  ↓
Build
  ↓
Unit Test
  ↓
Code Quality
  ↓
Security Scan
  ↓
Docker Build
  ↓
Push to ACR
  ↓
DEV
  ↓
QA
  ↓
UAT
  ↓
Approval
  ↓
PROD
  ↓
Smoke Test
  ↓
Monitoring
```

### ⭐ Senior-level point

Say:

> **"We build once and promote the same artifact across environments."**

This demonstrates mature CI/CD thinking.

---

# 6. How many environments do you have?

### Interview Answer

> In a typical setup, we have multiple environments such as Development, QA, UAT and Production. Depending on the application, there may also be integration, performance or staging environments.
>
> Each environment has controlled configuration, access permissions and deployment policies.
>
> Development deployments can be more automated, while UAT and Production have additional validation and approval controls.

### Example

```text
DEV
 ↓
QA
 ↓
UAT
 ↓
PROD
```

### Follow-up

**Interviewer:** Why do you need multiple environments?

**Answer:**

> They allow us to validate the application progressively before exposing changes to production. Each environment serves a different purpose, such as development testing, integration testing, business validation and production delivery.

---

# 7. How do you promote code between environments?

### Interview Answer

> I prefer building the application only once and promoting the same immutable artifact through the environments.
>
> For example, if version 1.5 is built, we publish that artifact or Docker image and deploy version 1.5 to Dev, then QA, UAT and Production.
>
> Environment-specific values such as URLs, configuration and secrets are injected separately using variables, templates, Key Vault or configuration mechanisms.
>
> This prevents the common problem where the artifact deployed to Production is different from the one tested in QA.

### Example

```text
Build v1.5
    |
    +----> DEV
    |
    +----> QA
    |
    +----> UAT
    |
    +----> PROD
```

### ❌ Avoid saying

> "We rebuild the application separately for each environment."

That can create inconsistencies.

---

# 8. How do you handle production deployments?

### Interview Answer

> Production deployments are controlled and follow an approval-based process.
>
> Before deployment, we validate the artifact, pipeline results, test results and security checks. Production access is restricted, and deployment approvals or checks are configured.
>
> Depending on the application, we use rolling, blue-green or canary deployment strategies.
>
> Before a high-risk deployment, we also confirm the rollback strategy and monitoring.
>
> After deployment, we perform smoke or health checks and monitor the application for errors, latency and resource issues.

### Production process

```text
Code
 ↓
Build
 ↓
Test
 ↓
Security
 ↓
UAT
 ↓
Approval
 ↓
Production
 ↓
Health Check
 ↓
Monitor
```

---

# 9. What branching strategy do you follow?

### Interview Answer

> The branching strategy depends on the project, but I have worked with Git-based strategies where feature branches are created from the main development branch and changes are merged through pull requests.
>
> Branch policies enforce code review and build validation.
>
> For projects with formal releases, release and hotfix branches can also be used.
>
> I prefer keeping the branching strategy as simple as possible while maintaining proper release control.

### Example

```text
main
 |
 +---- feature/login
 |
 +---- feature/payment
 |
 +---- feature/report
 |
 +---- Pull Request
 |
 +---- main
```

For release-based projects:

```text
main
develop
feature/*
release/*
hotfix/*
```

### Follow-up

**Interviewer:** Which strategy do you prefer?

**Answer:**

> I prefer a simple trunk-based or short-lived feature branch approach where practical, because long-lived branches increase merge conflicts and integration problems. However, I follow the organization's existing release requirements.

---

# 10. What is the biggest production issue you have handled?

This is one of the **most important questions** for your experience level.

### Don't memorize a generic answer.

Use a real incident.

### Recommended structure

```text
Situation
   ↓
Impact
   ↓
Investigation
   ↓
Root Cause
   ↓
Immediate Fix
   ↓
Permanent Fix
   ↓
Prevention
```

### Example Answer

> One significant production issue I handled was a deployment where the new application version was successfully deployed, but some Pods started restarting continuously.
>
> I first checked the impact and application health. Then I checked the Kubernetes Pod status, events and container logs.
>
> We identified that the new deployment had an incorrect environment configuration, which caused the application to fail during startup.
>
> As an immediate mitigation, we rolled back to the previous stable version and restored the service.
>
> After that, we corrected the configuration and added validation to the deployment process so that incorrect configuration would be detected before production deployment.
>
> We also improved health checks and monitoring to identify similar problems earlier.

### ⭐ What interviewer is evaluating

They want to see:

* Ownership
* Troubleshooting
* Communication
* Production awareness
* Root-cause analysis
* Prevention

---

# 11. Tell me about a difficult pipeline issue you resolved.

### Interview Answer

> We had a situation where a pipeline that normally completed within a few minutes started taking significantly longer.
>
> Instead of rerunning the pipeline repeatedly, I compared the pipeline execution timeline with previous successful runs and identified which task had increased in duration.
>
> I checked the build agent, dependency downloads, Docker build, artifact publishing and external service calls.
>
> The bottleneck was identified in the dependency/build stage. We optimized dependency handling and introduced appropriate caching and pipeline improvements.
>
> After the change, the pipeline execution time returned closer to the expected duration.
>
> The important part was identifying the actual bottleneck using pipeline logs and timing rather than making assumptions.

### Senior-level thinking

Don't say:

> "I restarted the pipeline and it worked."

Explain **why** it failed.

---

# 12. What DevOps automation have you implemented?

### Interview Answer

> I have worked on automating several manual activities, particularly CI/CD deployments and infrastructure provisioning.
>
> For example, infrastructure that previously required manual Azure portal configuration can be provisioned using Terraform. Similarly, application deployments are automated through Azure DevOps YAML pipelines.
>
> I have also worked on reusable pipeline templates, automated testing, security scanning, Docker image creation, environment deployments and deployment validation.
>
> The objective is to make deployments repeatable, reduce human error and improve delivery speed.

### Automation examples

```text
Manual Infrastructure
        ↓
     Terraform

Manual Deployment
        ↓
   Azure Pipeline

Manual Configuration
        ↓
   Key Vault / Variables

Manual Validation
        ↓
 Automated Tests

Manual Monitoring
        ↓
 Alerts / Dashboards
```

---

# 13. What manual processes did you automate?

### Interview Answer

> I look for repetitive activities that are error-prone or consume significant engineering time.
>
> Examples include manual infrastructure provisioning, application deployment, environment configuration, Docker image creation and deployment validation.
>
> I automate these using Terraform, Azure DevOps YAML pipelines, scripts and reusable templates.
>
> The main benefits are consistency, repeatability, faster deployment and reduced dependency on individual engineers.

### Strong example

> Instead of manually creating Azure resources for every environment, we created reusable Terraform modules and automated the deployment through Azure DevOps.

---

# 14. What improvements have you made to your existing DevOps process?

### Interview Answer

> Some improvements I have worked on include standardizing YAML pipelines, creating reusable templates, implementing automated security and quality checks, improving deployment approvals, introducing infrastructure as code and improving monitoring.
>
> I also look for opportunities to reduce pipeline execution time and eliminate unnecessary manual steps.
>
> From a reliability perspective, I focus on deployment validation, rollback mechanisms and better observability.

### Improvement categories

| Area           | Improvement           |
| -------------- | --------------------- |
| CI/CD          | Reusable templates    |
| Security       | Secret scanning       |
| Infrastructure | Terraform             |
| Containers     | Image scanning        |
| Deployment     | Automated validation  |
| Production     | Monitoring/alerts     |
| Reliability    | Rollback              |
| Performance    | Pipeline optimization |

---

# 15. If you joined our team, what would you look at improving first?

### ⭐ Very important senior-level question

### Interview Answer

> I wouldn't make assumptions immediately. First, I would understand the existing architecture, deployment process, team practices and business requirements.
>
> I would look at areas such as deployment frequency, pipeline reliability, failure rate, deployment lead time, manual activities, security gaps, infrastructure consistency and monitoring.
>
> After understanding the current state, I would prioritize improvements based on business impact rather than simply changing tools.
>
> For example, if deployments are heavily manual, I might prioritize CI/CD automation. If infrastructure is manually managed, I might prioritize Terraform. If production incidents are difficult to diagnose, I would focus on observability and monitoring.
>
> My approach would be **understand → measure → prioritize → automate → validate**.

### ⭐ Excellent senior answer structure

```text
Understand
    ↓
Measure
    ↓
Identify bottleneck
    ↓
Prioritize
    ↓
Automate
    ↓
Measure improvement
```

---

# 🔥 Part 1 — Questions You Must Prepare Personally

For these questions, **don't rely entirely on my generic answers**:

### Q1 — Your actual project

Prepare:

```text
Project:
Application:
Architecture:
Azure Services:
CI/CD:
Git:
Terraform:
Docker:
AKS:
Monitoring:
Security:
Team size:
Your responsibilities:
```

### Q10 — Production incident #1

Prepare **one genuine incident**.

### Q11 — Pipeline problem

Prepare **one genuine pipeline failure**.

### Q12/Q13 — Automation

Prepare **2–3 real automations you implemented**.

### Q14 — Improvement

Prepare **one measurable improvement**, ideally with numbers.

For example:

> "Pipeline execution was around 25 minutes and we reduced it to approximately 12 minutes."

Only use numbers you can genuinely defend.

---

# 🎯 What EY/TCS/Coforge Can Do After These Questions

Once you answer these 15, an interviewer can drill down heavily.

For example:

**You:** "We use Terraform."

**Interviewer:**

> Where do you store state?

**You:**

> Azure Storage Account.

**Interviewer:**

> How do you handle state locking?

**Interviewer:**

> What happens if two pipelines run Terraform simultaneously?

**Interviewer:**

> How do you secure the state?

**Interviewer:**

> What happens if Terraform wants to recreate a production resource?

That's why we're going to prepare the **follow-up questions as well**, not just the first-level answers.

---

## Next Section

**Part 2 — Azure DevOps: Questions 16–35**

This will cover:

* Azure DevOps architecture
* Repos
* Pipelines
* Service connections
* Variable groups
* Secrets
* Key Vault
* Environments
* Approvals
* Checks
* Pipeline troubleshooting
* Azure DevOps security
* Azure DevOps Services vs Server


# Part 2 — Azure DevOps

## Questions 16–35 | Senior-Level Interview Answers

These answers are designed for your **8-year overall / 5-year Azure DevOps** profile. Focus on understanding the reasoning, because interviewers will often ask 2–3 follow-ups after your first answer.

---

## 16. What is Azure DevOps?

### Interview Answer

> Azure DevOps is Microsoft's platform for supporting the software development lifecycle. It provides tools for source-code management, CI/CD, project management, testing and package management.
>
> The major services are Azure Repos, Azure Pipelines, Azure Boards, Azure Test Plans and Azure Artifacts.
>
> From a DevOps perspective, I mainly use Azure Repos for Git, Azure Pipelines for CI/CD, Azure Artifacts for package management where required, and Azure DevOps Environments for deployment control.

### Main components

```text
Azure DevOps
│
├── Azure Repos       → Source code / Git
├── Azure Pipelines   → CI/CD
├── Azure Boards      → Work tracking
├── Azure Test Plans  → Testing
└── Azure Artifacts   → Package management
```

### ⭐ Senior-level point

Don't just say:

> "Azure DevOps is a CI/CD tool."

That's incomplete.

It is a **complete application lifecycle platform**, with CI/CD being one of its major capabilities.

---

# 17. Explain the major components of Azure DevOps.

### Answer

The main components are:

### 1. Azure Repos

Used for:

* Git repositories
* Branches
* Pull requests
* Code reviews
* Branch policies

### 2. Azure Pipelines

Used for:

* CI
* CD
* YAML pipelines
* Build
* Test
* Deployment
* Approvals

### 3. Azure Boards

Used for:

* Work items
* User stories
* Tasks
* Bugs
* Sprint planning

### 4. Azure Test Plans

Used for:

* Manual testing
* Test cases
* Test suites
* Test execution

### 5. Azure Artifacts

Used for hosting packages such as:

* NuGet
* npm
* Maven
* Python packages

---

# 18. Azure DevOps Services vs Azure DevOps Server?

### Answer

**Azure DevOps Services** is the cloud-hosted version managed by Microsoft.

**Azure DevOps Server** is installed and managed within the organization's own infrastructure.

| Azure DevOps Services            | Azure DevOps Server                 |
| -------------------------------- | ----------------------------------- |
| Microsoft-hosted                 | Customer-managed                    |
| Cloud-based                      | On-premises                         |
| Microsoft handles infrastructure | Organization handles infrastructure |
| Easier maintenance               | More administration                 |
| Regular cloud updates            | Controlled upgrades                 |

### Interview follow-up

**Why would an organization use Azure DevOps Server?**

> Organizations with strict regulatory, data residency, network isolation or legacy requirements may prefer an on-premises deployment.

---

# 19. What are Azure Repos?

### Answer

> Azure Repos provides Git repositories for managing source code. I use it for source-code version control, branch management, pull requests and code reviews.
>
> We can also configure branch policies to enforce minimum reviewers, build validation and other checks before code is merged.

### Typical workflow

```text
Developer
    ↓
Feature Branch
    ↓
Commit
    ↓
Pull Request
    ↓
Code Review
    ↓
Build Validation
    ↓
Merge
```

---

# 20. What are Azure Pipelines?

### Answer

> Azure Pipelines is the CI/CD component of Azure DevOps. It automates the process of building, testing, packaging and deploying applications.
>
> I have mainly worked with YAML pipelines because they provide version-controlled, reusable and maintainable pipeline definitions.

### Example

```text
Git
 ↓
Build
 ↓
Test
 ↓
Security Scan
 ↓
Artifact
 ↓
Deploy
 ↓
Validation
```

---

# 21. What are Azure Artifacts?

### Answer

> Azure Artifacts is a package-management service in Azure DevOps. It can host and share packages such as NuGet, npm, Maven and Python packages.
>
> It can be used to maintain internal libraries and dependencies while controlling access and versioning.

### Example

```text
Developer
   ↓
Build
   ↓
Internal Package
   ↓
Azure Artifacts
   ↓
Other Applications
```

---

# 22. What are service connections?

### Interview Answer

> A service connection provides Azure DevOps with authenticated access to external resources or services.
>
> For example, an Azure service connection can allow a pipeline to deploy resources to an Azure subscription.
>
> Service connections should be protected using least privilege and should not expose credentials directly in YAML files.

### Example

```text
Azure DevOps Pipeline
        |
        | Service Connection
        ↓
Azure Subscription
        |
        ↓
Resources
```

### Other examples

Service connections can be used for:

* Azure
* Docker registries
* Kubernetes
* GitHub
* AWS
* Other external systems

---

# 23. What types of service connections have you used?

### Answer

Depending on the project, common service connections include:

* Azure Resource Manager
* Docker Registry
* Kubernetes
* GitHub
* Generic/service-based connections

For Azure, authentication can use service principals or newer identity mechanisms such as workload identity federation where supported.

### ⭐ Senior-level point

If you have personally used only Azure Resource Manager connections, say that honestly.

Don't claim experience with every connection type.

---

# 24. How do you secure service connections?

### Interview Answer

I follow several controls:

1. **Least privilege**
2. Restrict pipeline access
3. Separate production and non-production access where appropriate
4. Protect production environments
5. Avoid credentials in YAML
6. Use short-lived/federated authentication where supported
7. Regularly review permissions
8. Monitor usage

### Example

```text
DEV Pipeline
    ↓
DEV Service Connection
    ↓
DEV Subscription/Resources
```

Instead of allowing the same highly privileged connection to everything.

### ❌ Bad approach

```text
All pipelines
     ↓
One Owner-level credential
     ↓
Entire Azure subscription
```

---

# 25. What are Azure DevOps variable groups?

### Answer

> Variable groups allow us to centrally manage variables that can be reused across multiple pipelines.
>
> They are particularly useful for common environment-specific configuration and can also contain secret variables.

Example:

```yaml
variables:
- group: dev-variables
```

Another environment:

```yaml
variables:
- group: prod-variables
```

### Example

```text
Variable Group: dev
 ├── API_URL
 ├── APP_NAME
 └── DATABASE_NAME

Variable Group: prod
 ├── API_URL
 ├── APP_NAME
 └── DATABASE_NAME
```

---

# 26. Variable vs Variable Group?

### Answer

A **pipeline variable** is generally defined within a pipeline or its scope.

A **variable group** is a centrally managed collection that can be shared across multiple pipelines.

### Example

```yaml
variables:
  environment: dev
```

versus:

```yaml
variables:
- group: dev-config
```

### When I use variable groups

They are useful when:

* Multiple pipelines need common values
* Environment-specific configuration needs central management
* Secrets need controlled access

For highly sensitive credentials, I prefer **Key Vault**.

---

# 27. What are secret variables?

### Answer

> Secret variables are protected pipeline variables whose values are masked in pipeline logs and are not intended to be exposed to users or scripts unnecessarily.

Example:

```yaml
variables:
  databasePassword: $(DB_PASSWORD)
```

The actual value should not be committed to Git.

### Important

Secret variables should not be considered a replacement for a proper secrets-management system.

For enterprise applications, I prefer:

```text
Azure Key Vault
       ↓
Pipeline/Application
```

---

# 28. How do you manage secrets in Azure DevOps?

### Strong Answer

> I avoid storing secrets directly in YAML, source code, Dockerfiles or Terraform code.
>
> For Azure-based workloads, I prefer Azure Key Vault as the central secrets store. Azure DevOps can retrieve required secrets securely through the appropriate integration and permissions.
>
> Access is controlled using identity and RBAC, and secrets are rotated according to organizational policy.

### Architecture

```text
                Azure Key Vault
                       ↑
                       |
               Secure Authentication
                       |
               Azure DevOps Pipeline
                       |
                       ↓
                    Deploy
```

### Secrets can include

* Passwords
* API keys
* Certificates
* Connection strings
* Tokens

---

# 29. What is Azure Key Vault integration?

### Answer

> Azure Key Vault integration allows pipelines or applications to retrieve secrets from Key Vault instead of storing them directly in pipeline configuration.
>
> The pipeline identity must have appropriate permission to access the required secrets.

Conceptually:

```text
Azure DevOps
     |
     | Identity
     ↓
Azure Key Vault
     |
     ↓
Secret
     |
     ↓
Application / Deployment
```

### ⭐ Follow-up

**Why is Key Vault better than storing secrets in YAML?**

> Because it separates secrets from source code and pipeline logic, provides centralized access control and supports proper secret lifecycle management.

---

# 30. What are Azure DevOps Environments?

### Answer

> Azure DevOps Environments represent deployment targets or logical environments such as Dev, QA, UAT and Production.
>
> They provide deployment history and can be used with approvals and checks to control deployments.

Example:

```text
Pipeline
   |
   +---- DEV
   |
   +---- QA
   |
   +---- UAT
   |
   +---- PROD
```

### Benefits

* Deployment tracking
* Approvals
* Checks
* Environment permissions
* Deployment history
* Better production control

---

# 31. What are approvals and checks?

### Answer

> Approvals and checks provide controls that must be satisfied before a pipeline can proceed to a protected resource or environment.

For example:

```text
Deploy UAT
    ↓
Validation
    ↓
Approval
    ↓
Deploy Production
```

Checks can be used for things such as:

* Manual approval
* Business-hours restrictions
* Branch restrictions
* Azure Policy-related controls
* REST/API-based checks
* Environment-specific conditions

### Important distinction

A **pipeline condition** is part of pipeline logic.

An **approval/check** protects the resource/environment from unauthorized or unwanted deployment.

---

# 32. How do you implement production approval?

### Answer

I create a protected Production environment and configure appropriate approval/check policies.

Typical flow:

```text
Build
 ↓
Test
 ↓
Security
 ↓
UAT
 ↓
Production Environment
 ↓
Approval
 ↓
Production Deployment
```

Only authorized users/groups should be able to approve production deployments.

### ⭐ Senior-level point

Production approval should be associated with the **protected environment/resource**, not simply implemented as an arbitrary `sleep` or manual script inside YAML.

---

# 33. How do you restrict who can deploy to production?

### Answer

I use multiple controls:

* Production environment permissions
* Approvals
* Branch policies
* Service connection permissions
* Role-based access control
* Separation of duties
* Restricted production credentials

Example:

```text
Developer
   X
   |
   | Cannot directly deploy
   |
Production Environment
   ↑
Approved Deployment Pipeline
   ↑
Authorized Approver
```

The exact permissions depend on the organization's security model.

---

# 34. How do you troubleshoot a failed Azure DevOps pipeline?

### ⭐ Very important

### Interview Answer

> I start by identifying the exact stage, job and task that failed rather than rerunning the entire pipeline immediately.
>
> I check the task logs and error message, determine whether the issue is related to code, dependencies, agent configuration, authentication, service connection, permissions, infrastructure or an external service.
>
> I also check whether there were recent changes to the repository, pipeline, agent image, task version or external dependencies.
>
> Once I identify the root cause, I fix it, rerun the required stage or pipeline and validate the result.

### Troubleshooting flow

```text
Pipeline Failed
      ↓
Which Stage?
      ↓
Which Job?
      ↓
Which Task?
      ↓
Read Logs
      ↓
Classify Problem
      |
      +---- Code
      +---- Dependency
      +---- Agent
      +---- Authentication
      +---- Permission
      +---- Network
      +---- Azure
      +---- External Service
      ↓
Fix
      ↓
Rerun
      ↓
Validate
```

### Example

If:

```text
Azure CLI task failed
```

I check:

1. Service connection
2. Authentication
3. Subscription
4. Permissions
5. Azure resource
6. CLI command
7. Azure service availability

---

# 35. How do you design secure Azure DevOps pipelines?

### ⭐ High-priority question

### Interview Answer

> I design pipelines with security integrated throughout the lifecycle rather than treating security as a final step.
>
> Source-code access is controlled through branch policies and PR reviews. Secrets are stored in Key Vault instead of source code. Service connections follow least privilege.
>
> During CI, I can include code-quality checks, SAST, dependency scanning and container image scanning.
>
> Production deployments are protected with environment approvals and restricted permissions.
>
> I also ensure pipeline logs don't expose credentials and that agents and dependencies are maintained appropriately.

### Secure pipeline

```text
Developer
   ↓
Git / Branch Policy
   ↓
Pull Request
   ↓
Code Review
   ↓
Build
   ↓
SAST
   ↓
Dependency Scan
   ↓
Unit Test
   ↓
Docker Build
   ↓
Image Scan
   ↓
ACR
   ↓
DEV
   ↓
QA / UAT
   ↓
Approval
   ↓
PROD
   ↓
Monitoring
```

### Security principles

```text
Least Privilege
       +
Secret Management
       +
Code Scanning
       +
Image Scanning
       +
Protected Environments
       +
Approval
       +
Auditability
```

---

# 🔥 Important Follow-Up Questions From Part 2

Interviewers can go deeper from these answers.

### If you say "Service Connection"

Expect:

> What authentication does it use?

> How do you secure it?

> What permissions does it have?

> How do you prevent developers from using the production connection?

---

### If you say "Key Vault"

Expect:

> How does the pipeline authenticate to Key Vault?

> What is Managed Identity?

> What is RBAC?

> What happens if the secret expires?

> How do you prevent secret exposure in logs?

---

### If you say "YAML"

Expect:

> What are stages, jobs and steps?

> Parameters vs variables?

> How do you create templates?

> How do you pass variables between stages?

> How do you implement conditions?

---

### If you say "Production approval"

Expect:

> Who can approve it?

> Can a developer bypass it?

> Where is the approval configured?

> How do you audit production deployments?

---

### If you say "Pipeline troubleshooting"

Expect:

> The YAML wasn't changed. Why did it suddenly fail?

A strong answer should mention:

```text
Agent image
Task version
Service connection
Credentials
External dependency
Package repository
Azure service
Network
```

---

# ⭐ Part 2 — Must Memorize the Concepts

You should be very comfortable explaining this architecture verbally:

```text
                  Azure DevOps
                       |
       +---------------+---------------+
       |               |               |
     Repos          Pipelines       Artifacts
       |               |
       |               |
      Git         CI/CD YAML
                       |
              +--------+--------+
              |        |       |
             DEV      QA      UAT
                               |
                           Approval
                               |
                              PROD
                               |
                              Azure
```

And the security architecture:

```text
             Azure DevOps
                  |
        +---------+---------+
        |                   |
   Service Connection    Key Vault
        |                   |
        ↓                   ↓
     Azure              Secrets
        |
        ↓
   Azure Resources
```

### The 5 concepts I would prioritize before your next interview

1. **YAML pipeline architecture**
2. **Service connections + authentication**
3. **Variable groups + Key Vault**
4. **Environments + approvals/checks**
5. **Pipeline troubleshooting**

These five areas can generate a **large number of follow-up questions** in a senior Azure DevOps interview.

---

**Next section: Part 3 — CI/CD & YAML, Questions 36–55.**

# Part 3 — CI/CD & YAML Pipelines

## Questions 36–55 | Senior-Level Interview Answers

This is one of the **highest-priority sections** for your profile. With 5 years of Azure DevOps experience, expect interviewers to go beyond basic YAML syntax and ask about **pipeline architecture, templates, variables, conditions, artifacts, multi-environment deployments, security, and troubleshooting**.

---

# 36. Explain CI and CD.

### Interview Answer

> CI stands for Continuous Integration. It means developers frequently integrate code changes into a shared repository, and automated builds and tests validate those changes.
>
> CD can mean Continuous Delivery or Continuous Deployment. Continuous Delivery means the application is always kept in a deployable state and can be released through an approved process. Continuous Deployment goes one step further by automatically deploying validated changes to production.
>
> In my projects, I use CI to build, test and validate the application, and CD to promote the validated artifact through different environments.

### Simple architecture

```text
              CI
Code → Build → Test → Scan → Artifact
                              |
                              ↓
              CD
          DEV → QA → UAT → PROD
```

### Important distinction

**Continuous Delivery:**

```text
Automatically ready for production
                    ↓
              Human approval
                    ↓
                  PROD
```

**Continuous Deployment:**

```text
Automatically ready
       ↓
Automatically deploy
       ↓
PROD
```

---

# 37. Classic Pipeline vs YAML Pipeline?

### Interview Answer

> Classic pipelines are configured through the Azure DevOps UI, while YAML pipelines are defined as code and stored in source control.
>
> I prefer YAML pipelines because they provide version control, code review, reuse through templates, easier replication and better traceability.
>
> Classic pipelines can still be useful for legacy applications where migrating the existing process isn't currently justified.

### Comparison

| Classic                              | YAML                    |
| ------------------------------------ | ----------------------- |
| UI-based                             | Code-based              |
| Configuration stored in Azure DevOps | Stored in Git           |
| Less convenient for versioning       | Version controlled      |
| Harder to reuse at scale             | Templates provide reuse |
| UI changes can be less visible       | Changes go through PR   |

### ⭐ Strong statement

> "For new projects, I generally prefer YAML because the pipeline itself becomes part of the application's version-controlled code."

---

# 38. Why do you prefer YAML pipelines?

### Answer

I prefer YAML because:

* Pipeline configuration is version controlled
* Changes can go through PR review
* Easy to reuse through templates
* Easier to maintain across multiple applications
* Supports parameterization
* Supports multi-stage pipelines
* Easier to audit
* Pipeline and application changes can be tracked together

### Example

```text
Application Repository
│
├── src/
├── Dockerfile
└── azure-pipelines.yml
```

This keeps the deployment process close to the application code.

---

# 39. Explain the structure of an Azure DevOps YAML pipeline.

### Answer

A typical pipeline contains:

```text
Pipeline
   |
   +── Trigger
   |
   +── Variables
   |
   +── Pool
   |
   +── Stages
          |
          +── Jobs
                 |
                 +── Steps
```

Example:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
  appName: myapp

stages:

- stage: Build
  jobs:
  - job: Build
    steps:
    - script: echo "Building application"

- stage: Deploy
  jobs:
  - deployment: Deploy
    environment: dev
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying"
```

### Important terms

* **Trigger** → determines when pipeline runs
* **Stage** → logical phase
* **Job** → collection of tasks
* **Step** → individual action
* **Agent/pool** → execution environment
* **Variable** → configuration value
* **Template** → reusable pipeline code

---

# 40. What are stages, jobs and steps?

### Answer

They form a hierarchy:

```text
Stage
  ↓
Job
  ↓
Step
```

### Stage

Represents a major phase.

Examples:

```text
Build
Deploy_DEV
Deploy_QA
Deploy_PROD
```

### Job

A collection of steps that execute together on an agent.

### Step

An individual task or script.

Example:

```yaml
stages:
- stage: Build

  jobs:
  - job: BuildApplication

    steps:
    - script: npm install
    - script: npm test
    - script: npm build
```

---

# 41. What are pipeline templates?

### Interview Answer

> Templates allow us to create reusable pipeline components instead of duplicating the same YAML across many applications.
>
> For example, if 20 applications have the same security scanning or Docker build process, I can create a common template and pass application-specific parameters to it.

### Example structure

```text
pipelines/
│
├── templates/
│   ├── build.yml
│   ├── security.yml
│   ├── docker.yml
│   └── deploy.yml
│
├── application1.yml
├── application2.yml
└── application3.yml
```

### Example

```yaml
stages:

- template: templates/build.yml

- template: templates/security.yml

- template: templates/deploy.yml
  parameters:
    environment: dev
```

### ⭐ Senior-level benefit

Templates provide:

* Standardization
* Reusability
* Easier maintenance
* Reduced duplication
* Centralized improvements

---

# 42. How do you create reusable YAML templates?

### Answer

I identify common pipeline logic and move it into templates.

For example:

```yaml
# templates/docker-build.yml

parameters:
- name: imageName
  type: string

steps:

- task: Docker@2
  inputs:
    command: build
    repository: ${{ parameters.imageName }}
```

Then applications can use:

```yaml
- template: templates/docker-build.yml
  parameters:
    imageName: myapplication
```

The application pipeline contains only the configuration specific to that application.

---

# 43. What are parameters in YAML?

### Answer

> Parameters allow us to pass values into templates and control pipeline structure. They are generally evaluated at compile time.

Example:

```yaml
parameters:
- name: environment
  type: string
  default: dev
```

Then:

```yaml
- script: echo "Deploying to ${{ parameters.environment }}"
```

### Common parameter types

* string
* boolean
* object
* number
* step
* stepList
* job
* stage

depending on the pipeline/template context.

---

# 44. Parameters vs Variables?

### ⭐ Very important

| Parameters                    | Variables                   |
| ----------------------------- | --------------------------- |
| Mainly compile-time           | Mainly runtime              |
| Used for template structure   | Used for configuration/data |
| Stronger typing               | Generally string-oriented   |
| Can control stages/jobs/steps | Often used during execution |
| Template expansion            | Runtime values              |

### Example

Parameter:

```yaml
parameters:
- name: deployProd
  type: boolean
  default: false
```

Variable:

```yaml
variables:
  environment: prod
```

### Simple explanation

> I use parameters when I want to control how the pipeline is constructed, and variables when I need values during pipeline execution.

---

# 45. What are runtime expressions?

### Answer

Azure DevOps provides expressions that are evaluated during pipeline execution.

For example, runtime conditions can determine whether a stage should execute based on previous stage results or variables.

Conceptually:

```yaml
condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
```

This means the stage runs only if:

```text
Previous stage succeeded
        AND
Branch = main
```

### Why useful?

Runtime expressions are useful for:

* Conditions
* Dynamic variables
* Branch-based deployment
* Stage dependencies
* Output variables

---

# 46. What are compile-time expressions?

### Answer

Compile-time expressions are evaluated while the YAML pipeline is being expanded before execution.

They are commonly represented using:

```yaml
${{ }}
```

Example:

```yaml
${{ parameters.environment }}
```

They are especially useful with templates and conditional insertion.

### Concept

```text
YAML
 ↓
Template expansion
 ↓
Final pipeline structure
 ↓
Execution
```

---

# 47. Explain pipeline conditions.

### Answer

Conditions determine whether a stage, job or step should execute.

Example:

```yaml
condition: succeeded()
```

Another example:

```yaml
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

This means:

```text
Pipeline succeeded
      AND
Branch = main
```

### Common conditions

```text
succeeded()
failed()
always()
succeededOrFailed()
```

### Example use case

You may want Production deployment only when:

```text
Build successful
AND
Branch = main
AND
UAT successful
```

---

# 48. How do you deploy only when code is merged into main?

### Answer

I can use a branch trigger:

```yaml
trigger:
- main
```

For deployment stages, I can additionally use conditions:

```yaml
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

### Important

I also protect the main branch through **branch policies** so that developers cannot bypass PR validation.

### Architecture

```text
Feature Branch
      ↓
PR
      ↓
Review + Validation
      ↓
Merge to main
      ↓
CI
      ↓
Deployment
```

---

# 49. How do you implement different configurations for Dev, QA, UAT and Production?

### Answer

I separate application code from environment-specific configuration.

Possible approaches include:

```text
Variable Groups
Environment Variables
Key Vault
YAML Templates
Configuration Files
```

Example:

```text
DEV
 ├── API_URL
 └── DB_NAME

QA
 ├── API_URL
 └── DB_NAME

PROD
 ├── API_URL
 └── DB_NAME
```

Sensitive values should come from Key Vault rather than being stored directly in YAML.

### ⭐ Important

The application artifact should remain the same.

Only the configuration should change.

---

# 50. How do you pass variables between stages?

### Answer

For values generated in one job or stage and needed later, I use **output variables**.

Conceptually:

```text
Build Stage
   |
   | Output Variable
   ↓
Deploy Stage
```

Example:

```yaml
jobs:

- job: Build
  steps:
  - bash: |
      echo "##vso[task.setvariable variable=imageTag;isOutput=true]1.5"
    name: setTag
```

The output can then be referenced from a dependent stage/job using the appropriate `dependencies` or `stageDependencies` syntax.

### ⭐ Interview tip

If the interviewer asks for exact syntax, be careful with:

* Job dependency
* Stage dependency
* Output variable name
* Step name

These details matter.

---

# 51. What are artifacts?

### Answer

> An artifact is a package of build output that can be consumed by later stages or deployments.

For example:

```text
Source Code
    ↓
Build
    ↓
Application Package
    ↓
Artifact
    ↓
Deploy
```

Artifacts can contain:

* Compiled binaries
* ZIP packages
* Configuration templates
* Deployment manifests
* Scripts

For container applications, the container image stored in ACR effectively serves as the deployable artifact.

---

# 52. Build artifact vs Pipeline artifact?

### Answer

Both are mechanisms for publishing and consuming files from pipelines, but Azure DevOps provides different artifact types with different implementation and usage characteristics.

A **Pipeline Artifact** is generally preferred for modern Azure Pipelines when moving files between stages/jobs because it is optimized for pipeline artifact storage and transfer.

Example:

```yaml
- publish: $(Build.ArtifactStagingDirectory)
  artifact: drop
```

Then a later stage downloads it.

### Interview answer

> I use pipeline artifacts when I need to pass build output between stages, while container-based applications generally use an image in ACR as the deployment artifact.

---

# 53. How do you implement rollback?

### Interview Answer

> Rollback depends on the deployment architecture. The main principle is to keep a known-good previous version available and make deployment reversible.
>
> For containerized applications, I keep immutable image tags and can redeploy the previous stable image.
>
> In Kubernetes, I can use Deployment rollout history and rollback mechanisms.
>
> For application packages, I can redeploy the previous artifact.
>
> For infrastructure, rollback requires more caution because reversing Terraform code can itself create destructive changes. I first understand the planned change and impact rather than blindly reverting.

### Container example

```text
Current:
v2

Previous:
v1

Failure
  ↓
Deploy v1
  ↓
Validate
```

### Kubernetes

```bash
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp
kubectl rollout status deployment/myapp
```

---

# 54. How would you design a complete enterprise CI/CD pipeline?

### ⭐ Very important architecture question

### Interview Answer

> I would design the pipeline with clear separation between CI and CD and make security part of the pipeline rather than an afterthought.
>
> CI would validate the code, run tests, perform security and quality scans, build the application and publish an immutable artifact.
>
> CD would promote the same artifact through Dev, QA and UAT and then require appropriate production approval and checks.
>
> For containerized applications, the image would be pushed to ACR and deployed to AKS. Infrastructure would be managed separately through Terraform.
>
> Monitoring and post-deployment validation would be included so that deployment success is based on application health, not just the pipeline completing successfully.

### Architecture

```text
                       Developer
                           |
                           v
                       Git / PR
                           |
                    Code Review
                           |
                           v
                    +-------------+
                    |     CI      |
                    +-------------+
                           |
              +------------+------------+
              |            |            |
            Build        Test        Security
              |            |            |
              +------------+------------+
                           |
                           v
                    Docker Build
                           |
                           v
                         ACR
                           |
                           v
                    +-------------+
                    |     CD      |
                    +-------------+
                           |
                 +---------+---------+
                 |         |         |
                DEV       QA        UAT
                                     |
                                 Approval
                                     |
                                    PROD
                                     |
                                    AKS
                                     |
                         +-----------+-----------+
                         |                       |
                    Monitoring             App Insights
```

### Security controls

```text
PR Policies
   +
Secret Management
   +
SAST
   +
Dependency Scanning
   +
Container Scanning
   +
RBAC
   +
Protected Environments
   +
Approvals
```

---

# 🔥 Senior-Level Follow-Up Questions

After these 20 questions, interviewers are very likely to drill deeper.

## If you say "YAML templates"

They may ask:

> How do you organize templates?

> Template vs variable?

> Parameter vs variable?

> How do you prevent a template from becoming too complex?

> How do you version shared templates?

---

## If you say "same artifact across environments"

They may ask:

> Why shouldn't you rebuild for every environment?

Good answer:

> Because rebuilding can produce a different artifact. Building once and promoting the same immutable artifact gives us better traceability and confidence that what we tested is what we deploy.

---

## If you say "rollback"

They may ask:

> How do you rollback database changes?

This is harder.

Good senior-level answer:

> Database rollback needs to be designed separately because schema changes are not always safely reversible. I prefer backward-compatible migrations, expand-and-contract patterns where appropriate, backups and a tested recovery procedure rather than assuming application rollback automatically means database rollback.

---

## If you say "Docker image"

They may ask:

> How do you tag images?

Avoid relying only on:

```text
latest
```

Prefer immutable identifiers such as:

```text
myapp:1.5.2
myapp:<build-id>
myapp:<commit-sha>
```

This makes deployments traceable and rollback easier.

---

# ⭐ 10 Questions From This Section You Must Master

If your interview is soon, concentrate heavily on:

1. **CI vs CD**
2. **Classic vs YAML**
3. **YAML structure**
4. **Stages, jobs and steps**
5. **Templates**
6. **Parameters vs variables**
7. **Runtime vs compile-time expressions**
8. **Multi-environment configuration**
9. **Rollback**
10. **Enterprise CI/CD architecture**

---

# 🧠 Senior-Level Principle

For a 5-year Azure DevOps engineer, don't answer:

> "I know YAML."

Instead, explain:

```text
How you structure it
        ↓
How you reuse it
        ↓
How you secure it
        ↓
How you promote artifacts
        ↓
How you handle failures
        ↓
How you rollback
        ↓
How you monitor
```

That demonstrates **engineering ownership**, not just tool familiarity.

---

**Next: Part 4 — Git, Questions 56–70.**

Absolutely. Let’s continue with the complete bank.

# Part 4 — Git

## Questions 56–70 | Senior-Level Interview Answers

For your experience level, don't prepare Git as a list of commands only. **EY, TCS and Coforge can easily turn a basic Git question into a troubleshooting or production scenario.**

---

# 56. What is Git?

### Interview Answer

> Git is a distributed version-control system used to track changes in source code and collaborate among developers.
>
> Each developer can have a local copy of the repository, including its history. Developers work on branches, commit changes locally and then push them to a remote repository such as Azure Repos.
>
> Git provides capabilities such as branching, merging, tagging, reverting and reviewing changes through pull requests.

### Basic workflow

```text
Working Directory
       ↓
     git add
       ↓
   Staging Area
       ↓
    git commit
       ↓
 Local Repository
       ↓
     git push
       ↓
 Remote Repository
```

---

# 57. Git vs GitHub vs Azure Repos?

### Answer

These are different concepts.

| Technology  | Purpose                                    |
| ----------- | ------------------------------------------ |
| Git         | Version-control system                     |
| GitHub      | Git hosting + collaboration platform       |
| Azure Repos | Git repository hosting within Azure DevOps |

For example:

```text
Git
 ↓
Azure Repos
 ↓
Azure Pipelines
```

Git itself doesn't provide Azure Pipelines or Azure Boards.

---

# 58. What is a Git repository?

### Answer

> A Git repository is a location where Git tracks source-code files and their history.
>
> It contains the current files as well as commit history, branches, tags and other Git metadata.

There are generally:

```text
Local Repository
       ↕
Remote Repository
```

Example:

```text
Developer Laptop
      |
      | git push
      ↓
Azure Repos
```

---

# 59. Explain Git branching.

### Answer

> A branch is an independent line of development. It allows developers to work on changes without directly modifying the main branch.

Example:

```text
main
 |
 +---- feature/login
 |
 +---- feature/payment
 |
 +---- bugfix/timeout
```

After development:

```text
feature/login
      ↓
Pull Request
      ↓
main
```

### Why branches?

* Isolate changes
* Parallel development
* Code review
* Safer releases
* Easier collaboration

---

# 60. What branching strategy have you used?

### Interview Answer

> I've worked with feature-based branching where developers create short-lived feature or bug-fix branches and merge them through pull requests after validation.
>
> The main branch is protected with policies such as mandatory reviewers and build validation.
>
> Depending on the project's release model, release and hotfix branches can also be used.

Example:

```text
main
 |
 +-- feature/A
 |
 +-- feature/B
 |
 +-- bugfix/C
 |
 +-- PR
 |
 +-- main
```

### ⭐ Senior-level answer

Don't say:

> "We always use GitFlow."

Instead:

> "The strategy depends on the team's release model. I prefer keeping branches short-lived and protecting the main branch with PR validation."

---

# 61. What is a Pull Request?

### Answer

> A Pull Request is a request to merge changes from one branch into another branch.
>
> It provides a controlled process for code review, automated validation and discussion before changes are merged.

Typical flow:

```text
Feature Branch
      ↓
Push
      ↓
Pull Request
      ↓
Code Review
      ↓
Build Validation
      ↓
Approval
      ↓
Merge
```

---

# 62. What are branch policies?

### Answer

> Branch policies enforce rules that must be satisfied before changes can be merged into a protected branch.

Examples include:

* Minimum number of reviewers
* Build validation
* Linked work items
* Comment resolution
* Restrictions on direct pushes

Example:

```text
Developer
   ↓
PR
   ↓
2 Reviewers
   +
Build Validation
   +
No unresolved comments
   ↓
Merge
```

### ⭐ Why important?

They prevent developers from bypassing the organization's quality controls.

---

# 63. What is `git clone`?

### Answer

`git clone` creates a local copy of a remote repository.

Example:

```bash
git clone https://example.com/repository.git
```

Conceptually:

```text
Remote Repository
       ↓
    git clone
       ↓
Local Repository
```

It downloads the repository and its history.

---

# 64. What is the difference between `git fetch` and `git pull`?

### ⭐ Very common question

### `git fetch`

Downloads changes from the remote repository but doesn't automatically merge them into your current branch.

```bash
git fetch origin
```

### `git pull`

Generally performs:

```text
git fetch
   +
git merge
```

or fetch plus another configured integration strategy.

Example:

```bash
git pull origin main
```

### Simple explanation

```text
fetch
Remote → Local remote-tracking information

pull
Remote → Local
        + integration
```

### Interview answer

> I use `fetch` when I want to inspect remote changes before integrating them. I use `pull` when I'm comfortable fetching and integrating the changes into my current branch.

---

# 65. What is `git merge`?

### Answer

> `git merge` combines changes from one branch into another branch.

Example:

```text
main
 |
 A
 |
 B
 |
 +-------- C  feature
 |
 D
```

If we merge feature into main:

```text
main
 |
 A
 |
 B
 |\
 | \
 D  C
 |  /
 | /
 M
```

Depending on the history, Git may perform:

* Fast-forward merge
* Three-way merge

---

# 66. What is a merge conflict?

### Answer

> A merge conflict occurs when Git cannot automatically determine how to combine changes from different branches.

For example:

```text
Developer A
   ↓
line 10 = value A

Developer B
   ↓
line 10 = value B
```

Git doesn't know which change should win.

### Conflict resolution process

```text
Merge
 ↓
Conflict
 ↓
Identify conflicting files
 ↓
Review changes
 ↓
Resolve manually
 ↓
git add
 ↓
git commit
```

Commands:

```bash
git status
git diff
git add <file>
git commit
```

### ⭐ Important

Don't blindly choose "ours" or "theirs."

Understand the business/application change first.

---

# 67. What is `git rebase`?

### Answer

> Rebase moves or reapplies commits from one branch onto another base commit. It creates a cleaner, more linear history.

Example:

```text
Before:

main:    A---B---C
              \
feature:       D---E
```

After rebase:

```text
main:    A---B---C
                  \
feature:           D'---E'
```

### Why use rebase?

* Cleaner history
* Reduces unnecessary merge commits
* Updates a feature branch with latest main changes

### Important warning

> I avoid rebasing shared branches because rebase rewrites commit history.

---

# 68. Merge vs Rebase?

### ⭐ Very common

| Merge                            | Rebase                              |
| -------------------------------- | ----------------------------------- |
| Preserves branch history         | Rewrites commit history             |
| Creates merge commit when needed | Produces linear history             |
| Safer for shared branches        | Better for private feature branches |
| Doesn't rewrite existing commits | Changes commit hashes               |

### Practical answer

> I use merge when preserving the existing history is important, especially for shared branches. I may use rebase on a private feature branch to bring it up to date with main and maintain a cleaner history.

### Rule

```text
Private feature branch
       ↓
Rebase can be useful

Shared branch
       ↓
Avoid rewriting history
```

---

# 69. What is `git reset` vs `git revert`?

### ⭐ Important senior-level question

### `git revert`

Creates a **new commit** that reverses the changes introduced by an earlier commit.

```text
A → B → C → D
        ↑
      revert
        ↓
A → B → C → D → E
```

History remains intact.

### `git reset`

Moves the branch pointer to another commit and can change working/staging state depending on the mode.

Examples:

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

### Interview answer

> For changes that have already been pushed to a shared branch, I generally prefer `git revert` because it preserves history. I use `reset` more carefully, usually on local/private work where rewriting history is acceptable.

### ⚠️ Be careful with

```bash
git reset --hard
```

It can discard local changes.

---

# 70. A developer accidentally pushed a secret/password to Git. What do you do?

### ⭐⭐⭐ Very important security scenario

Don't answer:

> "Delete the file and commit again."

That is **not sufficient**.

### Strong Interview Answer

> First, I would treat the credential as compromised and immediately rotate or revoke it.
>
> Removing it from the latest commit doesn't guarantee that it is gone from Git history because previous commits may still contain it.
>
> I would identify where the secret was exposed, rotate the credential, remove it from the repository and history using an appropriate Git history-rewriting approach if required by the organization's process, and then verify that the secret is no longer accessible.
>
> I would also investigate whether the credential was used by an unauthorized party and add secret scanning or other preventive controls.

### Process

```text
Secret Exposed
      ↓
Revoke / Rotate Secret
      ↓
Assess Exposure
      ↓
Remove Secret From Code
      ↓
Clean History If Required
      ↓
Audit Usage
      ↓
Move Secret To Key Vault
      ↓
Enable Secret Scanning
```

### ⭐ Critical point

**Rotate first.**

Even if you remove the secret from Git history, assume the exposed credential is compromised.

---

# 🔥 Git Troubleshooting Scenarios

These are particularly important for a senior DevOps interview.

---

## Scenario 1 — Pipeline suddenly checks out an old commit

Possible reasons:

```text
Wrong branch
Wrong commit/SHA
Pipeline trigger issue
Repository configuration
Checkout configuration
Submodule issue
```

Check:

```bash
git branch
git log --oneline
git rev-parse HEAD
```

Also inspect the pipeline's checkout configuration and commit associated with the run.

---

## Scenario 2 — Developer says their changes disappeared

Don't immediately blame Git.

Check:

```text
git status
git log
git reflog
git stash list
git branch
```

### `git reflog`

This can help locate previous HEAD positions and recover commits that are no longer referenced by a branch.

---

## Scenario 3 — Merge conflict in production release branch

Process:

```text
Stop merge
   ↓
Identify conflicting files
   ↓
Understand intended changes
   ↓
Resolve
   ↓
Run tests
   ↓
Commit resolution
   ↓
PR validation
   ↓
Merge
```

For production-related code, don't resolve conflicts mechanically without understanding the functional impact.

---

# 🧠 Git Commands You Should Be Comfortable With

```bash
git clone
git status
git branch
git switch
git checkout
git add
git commit
git push
git pull
git fetch
git merge
git rebase
git log
git diff
git stash
git cherry-pick
git revert
git reset
git tag
git reflog
```

You don't necessarily need to memorize every option.

You **do need to understand when and why to use them**.

---

# ⭐ Bonus: What is `git cherry-pick`?

This is not one of the core 15, but interviewers commonly ask it.

### Answer

> `git cherry-pick` applies the changes introduced by a specific commit onto the current branch.

Example:

```text
main
 |
 A---B---C

feature
 |
 A---B---C---D---E
```

If you want only commit `D`:

```bash
git cherry-pick <commit-id>
```

Result:

```text
main
 |
 A---B---C---D'
```

### Use case

A production hotfix exists on another branch and you need that specific fix without merging all other changes.

### Caution

Cherry-picking can create duplicate changes and may cause conflicts, so it should be used deliberately.

---

# ⭐ Bonus: What is `git stash`?

### Answer

> `git stash` temporarily stores uncommitted changes so that I can switch branches or perform another operation without committing unfinished work.

Example:

```bash
git stash
git switch main
```

Later:

```bash
git stash pop
```

### Example situation

```text
Working on Feature A
        ↓
Urgent production issue
        ↓
git stash
        ↓
Switch to hotfix
        ↓
Fix production
        ↓
Return to Feature A
        ↓
git stash pop
```

---

# 🎯 The 8 Git Questions You Must Master

For your interview, prioritize:

1. **Merge vs Rebase**
2. **Reset vs Revert**
3. **Fetch vs Pull**
4. **Merge conflicts**
5. **Branching strategy**
6. **Branch policies**
7. **Secret accidentally committed**
8. **Cherry-pick**

If you can answer these confidently with examples, you will handle most Git questions at this level.

---

# 🔥 Senior-Level Git Principle

The interviewer isn't really testing whether you remember:

```bash
git merge
git rebase
git reset
```

They're testing whether you understand:

```text
              Git Decision
                   |
        +----------+----------+
        |          |          |
     History    Safety      Collaboration
        |          |          |
     Preserve?  Shared?     Production?
        |          |          |
        +----------+----------+
                   ↓
             Choose command
```

For example:

> **Shared production branch + need to undo a bad commit → `git revert`**

rather than:

> **`git reset --hard`**

That distinction demonstrates senior-level Git knowledge.

---

**Next: Part 5 — Azure Core Services & Architecture, Questions 71–90.**
Great. This is another **high-priority section** for your profile because interviewers may move from Azure DevOps into Azure architecture very quickly.

# Part 5 — Azure Core Services & Architecture

## Questions 71–90 | Senior-Level Interview Answers

---

# 71. What Azure services have you worked with?

### Interview Answer

> I have mainly worked with Azure services related to DevOps, compute, networking, security, containers and monitoring.
>
> On the DevOps side, I have used Azure DevOps Repos and Pipelines. For compute and containers, I have worked with AKS, Azure VMs and, depending on the application, App Service.
>
> For networking, I have worked with VNets, subnets, NSGs, load balancing components and private connectivity.
>
> For security, I have worked with Key Vault, Azure RBAC and managed identities.
>
> For monitoring, I have worked with Azure Monitor, Log Analytics and Application Insights.

### Organize your answer

```text id="v5r4cc"
Azure
│
├── DevOps
│   ├── Repos
│   └── Pipelines
│
├── Compute
│   ├── AKS
│   ├── VM
│   └── App Service
│
├── Networking
│   ├── VNet
│   ├── Subnet
│   ├── NSG
│   ├── Load Balancer
│   └── Private Endpoint
│
├── Security
│   ├── Key Vault
│   ├── RBAC
│   └── Managed Identity
│
└── Monitoring
    ├── Azure Monitor
    ├── Log Analytics
    └── Application Insights
```

---

# 72. What is an Azure Resource Group?

### Interview Answer

> A Resource Group is a logical container used to manage related Azure resources.
>
> Resources in a resource group can be managed together for deployment, access control, monitoring and lifecycle operations.

Example:

```text id="5ecm40"
Resource Group
│
├── AKS
├── Key Vault
├── Storage Account
├── Public IP
└── Monitoring Resources
```

### Important point

A resource group is **not a physical location**.

It is a logical management boundary.

---

# 73. What is an Azure subscription?

### Answer

> An Azure subscription is a billing and management boundary for Azure resources. It also provides a scope at which permissions, policies and quotas can be managed.

Hierarchy:

```text id="2z8l2x"
Microsoft Entra Tenant
        |
     Management Group
        |
    Subscription
        |
   Resource Group
        |
      Resources
```

### Why use multiple subscriptions?

Organizations may separate:

* Production
* Non-production
* Business units
* Different applications
* Different security boundaries

---

# 74. What is an Azure VNet?

### Answer

> Azure Virtual Network, or VNet, is the fundamental private networking construct in Azure. It allows Azure resources to communicate securely with each other and with on-premises or other networks.
>
> A VNet contains address spaces and subnets, and we can apply network security and routing controls around those resources.

Example:

```text id="d7y2sp"
VNet: 10.0.0.0/16
│
├── AKS Subnet
│   10.0.1.0/24
│
├── App Subnet
│   10.0.2.0/24
│
└── Private Endpoint Subnet
    10.0.3.0/24
```

---

# 75. What is a subnet?

### Answer

> A subnet is a logical subdivision of an Azure VNet address space. Resources are placed into subnets so that network architecture and security rules can be applied at a more granular level.

Example:

```text id="8b76je"
VNet
10.0.0.0/16
       |
       +--- subnet1 10.0.1.0/24
       |
       +--- subnet2 10.0.2.0/24
       |
       +--- subnet3 10.0.3.0/24
```

### Why separate subnets?

For example:

```text id="g84c2c"
Web
 ↓
Application
 ↓
Database
```

Different tiers can have different network rules.

---

# 76. What is an NSG?

### Answer

> A Network Security Group is used to control inbound and outbound network traffic based on rules such as source, destination, port and protocol.

Example:

```text id="g5i3ru"
Internet
   |
   | TCP 443
   ↓
Web Subnet
   |
   | TCP 8080
   ↓
Application
```

You can restrict traffic so that only required communication is allowed.

### Example rule

```text
Source: Internet
Destination: Web
Port: 443
Action: Allow
```

Then:

```text
Port 22
Action: Deny
```

if SSH access isn't required.

---

# 77. NSG vs Azure Firewall?

### ⭐ Common question

### NSG

Primarily provides network-level filtering associated with subnets/NICs.

### Azure Firewall

A managed, centralized network security service with more advanced traffic inspection and control capabilities.

| NSG                     | Azure Firewall                |
| ----------------------- | ----------------------------- |
| Basic network filtering | Advanced centralized firewall |
| Subnet/NIC association  | Central network security      |
| L3/L4-oriented controls | More advanced capabilities    |
| Lightweight             | More feature-rich             |

### Interview answer

> I would use NSGs for basic subnet or NIC-level access control and Azure Firewall when centralized, more advanced network traffic control is required.

---

# 78. What is Azure Load Balancer?

### Answer

> Azure Load Balancer distributes network traffic across backend resources such as virtual machines or other supported compute targets.

It operates at the network transport layer and is designed for high availability and load distribution.

Conceptually:

```text id="84e5lw"
              Client
                |
                v
         Azure Load Balancer
           /      |      \
          /       |       \
        VM1      VM2      VM3
```

---

# 79. Azure Load Balancer vs Application Gateway?

### ⭐ Very important

| Load Balancer                                 | Application Gateway             |
| --------------------------------------------- | ------------------------------- |
| Layer 4                                       | Layer 7                         |
| TCP/UDP                                       | HTTP/HTTPS                      |
| Network-level load balancing                  | Application-level routing       |
| High-performance network traffic distribution | Web application routing         |
| Doesn't provide HTTP path-based routing       | Supports URL/path-based routing |

### Example

With Application Gateway:

```text
example.com/api
      ↓
Backend API

example.com/web
      ↓
Web Backend
```

### Senior answer

> I choose based on the traffic and routing requirements rather than treating one as a replacement for the other.

---

# 80. What is Azure Application Gateway?

### Answer

> Application Gateway is a Layer 7 web traffic load-balancing service. It can route HTTP/HTTPS traffic based on hostnames, paths and other application-level characteristics.
>
> It can also provide features such as TLS termination and Web Application Firewall capabilities depending on the configuration.

Example:

```text id="w6i2mq"
Internet
    |
    v
Application Gateway
    |
    +---- /api  → API
    |
    +---- /web  → Frontend
```

### With WAF

```text id="9v5pj8"
Internet
   ↓
Application Gateway + WAF
   ↓
Application
```

---

# 81. What is a Private Endpoint?

### Answer

> A Private Endpoint provides private network connectivity from a VNet to an Azure service using a private IP address.
>
> It helps reduce exposure to the public internet and is commonly used for services such as Key Vault, Storage and Azure SQL.

Example:

```text id="8q37sj"
VNet
 |
 +--- Private Endpoint
          |
          ↓
      Azure Key Vault
```

Instead of:

```text id="hprn6d"
Application
    |
Internet
    |
Public Azure Endpoint
```

### ⭐ Important

Private Endpoint uses **Azure Private Link** technology.

---

# 82. Private Endpoint vs Service Endpoint?

### ⭐ Common interview question

### Service Endpoint

Extends VNet identity to an Azure service through Azure's backbone, while the service endpoint generally remains publicly addressed.

### Private Endpoint

Provides a private IP address in your VNet for the service.

Conceptually:

```text id="ap4sv8"
Service Endpoint
VNet ────────> Azure Service
                 ↑
             Public endpoint
```

versus:

```text id="3y4qct"
Private Endpoint
VNet
 |
Private IP
 |
Azure Service
```

### Senior-level answer

> If the requirement is private IP-based connectivity and stronger network isolation, I would typically consider Private Endpoint.

---

# 83. What is Azure Key Vault?

### Answer

> Azure Key Vault is a managed service for securely storing and managing secrets, keys and certificates.

It can store:

```text
Secrets
Keys
Certificates
```

Example:

```text id="l6kq4x"
Application
     |
Managed Identity
     |
     ↓
Azure Key Vault
     |
     +-- Database Password
     +-- API Secret
     +-- Certificate
```

### Benefits

* Centralized secret management
* Access control
* Auditing
* Secret rotation
* Integration with Azure services

---

# 84. What is Managed Identity?

### ⭐ Very important

### Interview Answer

> Managed Identity allows an Azure resource to authenticate to supported Azure services without requiring developers to store credentials such as client secrets in the application.
>
> Azure manages the identity credentials.

Example:

```text id="t2v3gq"
Application / VM / AKS
        |
 Managed Identity
        |
        ↓
   Azure Key Vault
```

The application can request an access token and use it to access authorized resources.

### Types

There are two major types:

```text id="w84vxy"
Managed Identity
│
├── System-assigned
└── User-assigned
```

---

# 85. System-assigned vs User-assigned Managed Identity?

### Answer

### System-assigned

The identity is tied to the lifecycle of the Azure resource.

```text id="5h1gnw"
VM
 |
System Identity
```

If the VM is deleted, its system-assigned identity is also deleted.

### User-assigned

The identity exists independently and can be associated with multiple resources.

```text id="p1qf7s"
User Assigned Identity
       |
   +---+---+
   |       |
  VM      AKS
```

### When I use user-assigned identity

> When the same identity needs to be reused across multiple resources or when I want identity lifecycle to be independent from a particular resource.

---

# 86. What is Azure RBAC?

### Answer

> Azure Role-Based Access Control allows us to control who can access Azure resources, what they can do and at what scope.

Common roles include:

* Owner
* Contributor
* Reader

There are also many resource-specific built-in roles.

### Scope

Permissions can be assigned at different levels:

```text id="u4l2i0"
Management Group
       ↓
Subscription
       ↓
Resource Group
       ↓
Resource
```

### ⭐ Principle

Use **least privilege**.

Don't give:

```text
Owner
```

when:

```text
Reader
```

is sufficient.

---

# 87. What is Azure Monitor?

### Answer

> Azure Monitor is Microsoft's monitoring platform for collecting and analyzing telemetry from Azure resources and applications.
>
> It can be used for metrics, logs, alerts and dashboards.

Conceptually:

```text id="0v1e9v"
Azure Resources
      |
      ↓
Azure Monitor
      |
 +----+----+
 |         |
Metrics   Logs
 |         |
 +----+----+
      |
    Alerts
```

---

# 88. Azure Monitor vs Log Analytics vs Application Insights?

### ⭐ Very common

### Azure Monitor

The broader monitoring platform.

### Log Analytics

Used to collect and query logs using Kusto Query Language (KQL).

### Application Insights

Focused on application telemetry such as:

* Requests
* Dependencies
* Exceptions
* Performance
* Application traces

### Relationship

```text id="g6m1xx"
               Azure Monitor
                    |
          +---------+---------+
          |                   |
    Log Analytics       Application Insights
          |                   |
        Logs              App telemetry
```

### Interview answer

> Azure Monitor is the broader monitoring service, Log Analytics provides log collection and KQL-based analysis, and Application Insights provides application-level observability.

---

# 89. What is Azure Resource Manager?

### Answer

> Azure Resource Manager, or ARM, is Azure's management layer for deploying and managing resources.
>
> It provides a consistent way to create, update, delete and organize resources and supports features such as RBAC, tags, policies and deployment templates.

Conceptually:

```text id="c9yl0k"
User / Terraform / CLI / Portal
              |
              ↓
     Azure Resource Manager
              |
       +------+------+
       |      |      |
      VM     AKS    VNet
```

### Important

Terraform doesn't bypass Azure's resource-management layer. Terraform uses Azure APIs/provider mechanisms to manage Azure resources.

---

# 90. What is Azure Policy?

### ⭐ Important for senior roles

### Interview Answer

> Azure Policy is used to enforce organizational rules and compliance requirements across Azure resources.
>
> For example, an organization can require specific regions, enforce tagging, restrict certain resource types or ensure that resources meet security requirements.

Example:

```text id="a8x3tx"
Policy
 |
 +--- Require Environment Tag
 |
 +--- Allowed Regions
 |
 +--- Deny Public IP
 |
 +--- Require Encryption
```

### Policy effects can include

Conceptually:

```text
Audit
Deny
Modify
DeployIfNotExists
```

### Example scenario

Suppose the company says:

> Production resources must have an `Environment=Production` tag.

Azure Policy can enforce or audit this requirement.

---

# 🔥 Important Azure Scenario Questions

These are **not just theory**. Prepare these carefully.

---

## Scenario 1 — Application cannot connect to Azure SQL

Your troubleshooting approach:

```text id="v4v6q5"
Application
    ↓
DNS
    ↓
Network
    ↓
NSG / Firewall
    ↓
Private Endpoint?
    ↓
Authentication
    ↓
Azure SQL
```

Check:

1. DNS resolution
2. Network connectivity
3. NSG
4. Firewall rules
5. Private Endpoint
6. Private DNS
7. Authentication
8. Connection string
9. SQL availability

Don't immediately say:

> "Restart the application."

---

# Scenario 2 — Azure VM cannot be reached

Check:

```text id="v2i7pg"
VM Running?
    ↓
NIC
    ↓
NSG
    ↓
Route
    ↓
Public IP / Private IP
    ↓
Port
    ↓
OS Firewall
    ↓
Application Listening?
```

For Linux:

```bash id="n8s8w0"
ss -lntp
```

or:

```bash id="e0i2h9"
netstat -lntp
```

depending on what's installed.

---

# Scenario 3 — Application suddenly cannot access Key Vault

Check:

```text id="6p1j8f"
Identity
   ↓
RBAC / Access Permission
   ↓
Key Vault
   ↓
Network
   ↓
Private Endpoint
   ↓
DNS
   ↓
Secret
```

Possible causes:

* Managed identity changed
* RBAC permission removed
* Key Vault firewall changed
* Private endpoint/DNS problem
* Secret deleted/expired
* Wrong Key Vault

---

# Scenario 4 — Production resource was created in wrong region

Possible controls:

```text id="v9q8zr"
Azure Policy
     ↓
Allowed Locations
     ↓
Deny invalid deployment
```

This is one reason **Azure Policy should be part of enterprise governance**, rather than relying only on engineers remembering organizational rules.

---

# ⭐ Azure Architecture You Should Be Able to Explain

A good senior-level answer could look like:

```text id="e3f5wl"
                         Internet
                            |
                            v
                  Application Gateway
                       + WAF
                            |
                            v
                          AKS
                            |
              +-------------+-------------+
              |                           |
         Application                  Backend
              |                           |
              +-------------+-------------+
                            |
                      Private Network
                            |
             +--------------+--------------+
             |              |              |
          Key Vault      Azure SQL        Storage
             |              |              |
             +--------------+--------------+
                            |
                    Private Endpoints
                            |
                       VNet / Subnets
                            |
                      NSG / Firewall
```

Monitoring:

```text
AKS / Azure Resources
          |
          v
   Azure Monitor
      /       \
     /         \
Log Analytics  App Insights
```

Security:

```text
Managed Identity
      +
RBAC
      +
Key Vault
      +
Private Endpoint
      +
Azure Policy
```

---

# 🎯 Top 10 Azure Questions to Master

For EY/TCS/Coforge, I'd prioritize these:

1. **VNet and subnet**
2. **NSG**
3. **Load Balancer vs Application Gateway**
4. **Private Endpoint vs Service Endpoint**
5. **Managed Identity**
6. **RBAC**
7. **Key Vault**
8. **Azure Monitor / Log Analytics / Application Insights**
9. **Azure Policy**
10. **Troubleshooting Azure connectivity**

---

# 🧠 Senior-Level Pattern

For Azure troubleshooting, don't jump directly to a particular service.

Use this mental model:

```text id="p0p5km"
                 Problem
                    |
          +---------+---------+
          |                   |
       Identity             Network
          |                   |
     RBAC / MI          DNS / NSG / FW
          |                   |
          +---------+---------+
                    |
                 Service
                    |
              Configuration
                    |
               Application
                    |
                Monitoring
```

This systematic approach is much stronger in an interview than simply listing Azure commands.

---

**Next: Part 6 — Terraform / Infrastructure as Code, Questions 91–110.**
# Part 6 — Terraform / Infrastructure as Code

## Questions 91–110 | Senior-Level Interview Answers

For your profile, **Terraform is a very important area** if it appears on your CV. Interviewers may start with basic Terraform and quickly move into **state management, modules, remote state, locking, workspaces, secrets, drift, imports, dependencies and CI/CD integration**.

---

# 91. What is Infrastructure as Code?

### Interview Answer

> Infrastructure as Code, or IaC, means defining and managing infrastructure using code instead of manually creating resources through a portal.
>
> This makes infrastructure repeatable, version controlled, reviewable and easier to automate.

Without IaC:

```text
Engineer
   ↓
Azure Portal
   ↓
Create Resource
   ↓
Repeat manually
```

With IaC:

```text
Terraform Code
      ↓
Git
      ↓
Pull Request
      ↓
Terraform Plan
      ↓
Approval
      ↓
Terraform Apply
      ↓
Azure
```

### Benefits

* Repeatability
* Version control
* Automation
* Consistency
* Reviewability
* Disaster recovery
* Standardization

---

# 92. What is Terraform?

### Answer

> Terraform is an Infrastructure as Code tool from HashiCorp. It allows us to define infrastructure declaratively using configuration files and manage resources through providers.
>
> In Azure environments, Terraform uses the Azure provider to create and manage Azure resources.

Example:

```hcl id="3n4r7j"
resource "azurerm_resource_group" "example" {
  name     = "rg-demo"
  location = "East US"
}
```

Terraform determines what needs to change and communicates with Azure to reach the desired state.

---

# 93. Terraform vs ARM/Bicep?

### Answer

Both can be used to provision Azure infrastructure.

| Terraform               | ARM/Bicep                   |
| ----------------------- | --------------------------- |
| Multi-cloud capable     | Azure-focused               |
| HashiCorp ecosystem     | Microsoft ecosystem         |
| HCL                     | Bicep/JSON                  |
| Strong module ecosystem | Native Azure integration    |
| Uses providers          | Uses Azure Resource Manager |
| State file              | Azure deployment model      |

### Interview answer

> If the organization is heavily Azure-focused and wants native Azure tooling, Bicep can be a strong option. If the organization uses multiple clouds or wants one IaC framework across platforms, Terraform can be advantageous.

### ⭐ Senior-level point

Don't say:

> "Terraform is always better."

The correct answer depends on organizational requirements.

---

# 94. What is Terraform configuration?

Terraform configuration is generally written in `.tf` files using HCL.

Typical structure:

```text id="at2e9s"
terraform/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
└── modules/
```

### Common files

**main.tf**

Resources and infrastructure logic.

**variables.tf**

Input variables.

**outputs.tf**

Output values.

**providers.tf**

Provider configuration.

**terraform.tfvars**

Variable values, where appropriate.

---

# 95. What is a Terraform provider?

### Answer

> A Terraform provider is a plugin that allows Terraform to communicate with an external platform or API.

For Azure:

```hcl id="y5cl6x"
provider "azurerm" {
  features {}
}
```

Conceptually:

```text id="z1q0sa"
Terraform
    |
    ↓
Azure Provider
    |
    ↓
Azure APIs
    |
    ↓
Azure Resources
```

Providers exist for many platforms and services.

---

# 96. Explain the Terraform workflow.

### ⭐ Very important

The common workflow is:

```bash id="e2v5lj"
terraform init
terraform validate
terraform plan
terraform apply
```

### Step 1 — `terraform init`

Initializes the working directory and downloads required providers/modules.

### Step 2 — `terraform validate`

Checks whether the configuration is syntactically and structurally valid.

### Step 3 — `terraform plan`

Shows the proposed changes.

### Step 4 — `terraform apply`

Applies the approved changes.

### Typical enterprise flow

```text id="l6psba"
Developer
   ↓
Git PR
   ↓
terraform fmt
   ↓
terraform validate
   ↓
terraform plan
   ↓
Review
   ↓
Approval
   ↓
terraform apply
```

---

# 97. What is Terraform state?

### ⭐⭐⭐ Extremely important

### Interview Answer

> Terraform state is the data Terraform uses to keep track of the infrastructure it manages and the relationship between Terraform configuration and real resources.
>
> It allows Terraform to determine what has already been created and what changes are required during the next plan.

Conceptually:

```text id="xujw5e"
Terraform Code
      |
      +------+
             |
          State
             |
             ↓
        Azure Resources
```

Terraform compares the desired configuration and known state to determine required actions.

---

# 98. Why should Terraform state be stored remotely?

### Answer

For team environments, local state is problematic because:

```text id="1gjqsk"
Developer A
   ↓
local state

Developer B
   ↓
different local state
```

This can create inconsistency.

A remote backend provides:

* Shared state
* Centralized management
* Better collaboration
* State locking where supported
* Better security controls
* Backup/recovery options

For Azure, a common pattern is an Azure Storage Account backend.

Conceptually:

```text id="lh0txm"
Developer / Pipeline
        |
        ↓
Terraform
        |
        ↓
Azure Storage Backend
        |
        ↓
terraform.tfstate
```

---

# 99. How do you secure Terraform state?

### ⭐ Important

Terraform state can contain sensitive information depending on the resources and provider behavior.

I would:

1. Store it remotely
2. Restrict access using RBAC
3. Encrypt storage
4. Enable appropriate storage protections
5. Avoid exposing state in logs
6. Restrict who can run `terraform state` commands
7. Separate state between environments where appropriate

### Example

```text id="t8y4q5"
Terraform Pipeline
       |
       ↓
Managed Identity / Secure Auth
       |
       ↓
Azure Storage
       |
       ↓
Encrypted State
```

### Important

> Marking a Terraform variable as `sensitive` does not necessarily mean the value is absent from the state file.

That's an excellent senior-level point.

---

# 100. What is Terraform state locking?

### Answer

> State locking prevents multiple Terraform operations from modifying the same state simultaneously.

Without locking:

```text id="y7l4l7"
Pipeline A
   ↓
Terraform Apply
   ↓
State

Pipeline B
   ↓
Terraform Apply
   ↓
Same State
```

This can result in conflicts or corruption.

With locking:

```text id="q1pk7v"
Pipeline A
   ↓
Lock acquired
   ↓
Apply
   ↓
Lock released
```

Then Pipeline B can proceed.

### Senior-level answer

> For shared environments, state locking is important to prevent concurrent state modifications.

---

# 101. What are Terraform modules?

### Answer

> A Terraform module is a reusable collection of Terraform configuration that can be used to standardize infrastructure.

Example:

```text id="2uy5n9"
modules/
│
├── network/
├── aks/
├── keyvault/
└── storage/
```

Then:

```hcl id="y22ks8"
module "network" {
  source = "./modules/network"

  vnet_name = "vnet-prod"
}
```

### Benefits

* Reusability
* Standardization
* Reduced duplication
* Easier maintenance
* Consistent architecture

---

# 102. How do you design reusable Terraform modules?

### Interview Answer

> I keep modules focused on a specific infrastructure responsibility and expose only the values that should be configurable.
>
> I avoid creating a huge module that tries to manage the entire environment because it becomes difficult to maintain and test.

Example:

```text id="9squ7a"
Root Module
     |
 +---+---+---+
 |   |   |   |
 VNet AKS KeyVault
Module Module Module
```

### Good module characteristics

* Clear inputs
* Clear outputs
* Sensible defaults
* Minimal hidden behavior
* Documentation
* Versioning
* Consistent naming

---

# 103. What are Terraform variables?

### Answer

> Variables allow us to parameterize Terraform configurations so that the same code can be reused with different values.

Example:

```hcl id="o4q6y4"
variable "environment" {
  type = string
}
```

Then:

```hcl id="s7x1lq"
resource "azurerm_resource_group" "example" {
  name = "rg-${var.environment}"
}
```

We can supply:

```text
dev
qa
uat
prod
```

without duplicating the infrastructure code.

---

# 104. What are Terraform outputs?

### Answer

> Outputs expose values generated by Terraform so they can be consumed by users, modules or automation.

Example:

```hcl id="7s3h1y"
output "resource_group_id" {
  value = azurerm_resource_group.example.id
}
```

Then:

```text id="f8p1aw"
Terraform
   ↓
Output
   ↓
Pipeline / Other Module
```

Examples:

* Resource ID
* IP address
* AKS cluster name
* VNet ID

### Security point

Don't output sensitive values unnecessarily.

---

# 105. What is Terraform drift?

### ⭐⭐⭐ Very important

### Interview Answer

> Drift occurs when the actual infrastructure differs from what Terraform configuration and state expect, often because someone changed resources outside Terraform.

Example:

```text id="4m7j4w"
Terraform
  says:
CPU = 2

Azure Portal
  changed:
CPU = 4
```

Now infrastructure has drifted from the intended configuration.

### Detection

Run:

```bash id="1tq4zv"
terraform plan
```

Terraform may identify the difference.

### Prevention

> I prefer controlling infrastructure changes through Terraform and restricting unnecessary manual changes.

---

# 106. What happens if someone manually changes a Terraform-managed resource?

### Answer

It depends on what was changed and what Terraform detects.

On the next:

```bash id="l5k4h0"
terraform plan
```

Terraform compares the configuration, state and observed resource information.

It may show that the resource needs to be:

```text
Updated
Replaced
```

or otherwise reconciled.

### Example

```text id="r8i9op"
Terraform
Environment = dev

Portal change
Environment = prod

terraform plan
       ↓
Detect difference
       ↓
Possible corrective action
```

### ⭐ Senior answer

> I don't automatically apply the plan. First I determine whether the manual change was intentional, whether the Terraform code should be updated, or whether Terraform should restore the expected configuration.

---

# 107. What is `terraform import`?

### Answer

> `terraform import` associates an existing infrastructure resource with a Terraform resource address so Terraform can begin managing it.

Example conceptually:

```bash id="t6ik5u"
terraform import azurerm_resource_group.example <resource-id>
```

### Important

Importing doesn't automatically create the correct Terraform configuration for the resource.

You still need to make sure your `.tf` configuration accurately represents the resource.

### Process

```text id="r3l9o7"
Existing Azure Resource
        ↓
terraform import
        ↓
Terraform State
        ↓
Write matching Terraform configuration
        ↓
terraform plan
        ↓
No unexpected changes
```

---

# 108. What are Terraform workspaces?

### Answer

> Terraform workspaces allow multiple state instances to be associated with the same configuration.

For example:

```text id="e8i7sw"
Configuration
     |
 +---+---+
 |       |
dev     prod
state   state
```

However, I don't automatically use workspaces for every environment.

### Senior-level answer

> For simple cases, workspaces can separate state. For larger enterprise environments, I often prefer separate root configurations or directories with separate state backends because they provide clearer isolation and stronger control over environment-specific configuration.

### ⭐ Important

Don't say:

> "Workspaces are always the best way to manage Dev and Prod."

That's too simplistic.

---

# 109. How do you integrate Terraform with Azure DevOps?

### ⭐⭐⭐ Very important

A common approach:

```text id="9p1xif"
Developer
   ↓
Git PR
   ↓
Azure DevOps Pipeline
   ↓
Terraform Init
   ↓
Validate
   ↓
Plan
   ↓
PR Review
   ↓
Approval
   ↓
Apply
   ↓
Azure
```

### Example pipeline stages

```text id="z3k6lc"
Stage 1
Terraform Validate

        ↓

Stage 2
Terraform Plan

        ↓

Stage 3
Approval

        ↓

Stage 4
Terraform Apply
```

### Security

The pipeline should authenticate to Azure securely using an appropriate service connection/identity rather than storing credentials in the repository.

---

# 110. How do you handle Terraform changes in Production?

### ⭐⭐⭐ High-priority scenario

### Strong Interview Answer

> I don't allow developers to directly run unrestricted Terraform against production from their laptops.
>
> Production changes go through source control and a controlled CI/CD process.
>
> The pipeline performs formatting and validation, generates a Terraform plan, stores or exposes the plan for review, and requires appropriate approval before apply.
>
> Production state is stored remotely with restricted access and locking/concurrency controls.
>
> After deployment, I validate that the infrastructure and application are healthy.

### Architecture

```text id="e0qf7j"
Developer
    |
    ↓
Feature Branch
    |
    ↓
Pull Request
    |
    ↓
Review
    |
    ↓
Terraform Validate
    |
    ↓
Terraform Plan
    |
    ↓
Approval
    |
    ↓
Terraform Apply
    |
    ↓
Production Azure
```

---

# 🔥 Important Terraform Scenario Questions

## Scenario 1 — Terraform plan wants to destroy a production resource

### What would you do?

**Don't run `apply`.**

First:

```text id="s6x9m8"
Plan
 ↓
Identify resource
 ↓
Why does Terraform think it changed?
 ↓
Check code
 ↓
Check state
 ↓
Check Azure
 ↓
Check provider/version
 ↓
Check lifecycle/configuration
 ↓
Determine intended change
```

Then decide whether the resource should:

* Be updated
* Be recreated
* Be imported
* Have configuration corrected
* Have state corrected

### Strong interview statement

> "I never blindly approve a destructive Terraform plan in production."

---

# Scenario 2 — Terraform state is locked

### Answer

First determine:

* Which process acquired the lock?
* Is another pipeline currently running?
* Did a previous pipeline fail unexpectedly?
* Is the lock stale?

Only after confirming there is no active Terraform operation should the lock be handled according to the backend's supported recovery process.

### Don't immediately do:

```bash id="q6v8xg"
terraform force-unlock
```

### Why?

Because if another Terraform operation is actually running, forcing the lock can create serious state-management problems.

---

# Scenario 3 — Terraform pipeline failed halfway through apply

### Answer

Don't immediately rerun everything blindly.

First:

```text id="7z0a8x"
Check pipeline logs
       ↓
Check Terraform state
       ↓
Check Azure resources
       ↓
Run terraform plan
       ↓
Understand remaining changes
       ↓
Apply if safe
```

Terraform is designed to reconcile the desired state, so the next plan helps determine what remains to be done.

---

# Scenario 4 — Developer asks you to store an Azure password in `terraform.tfvars`

### Answer

I would not commit the secret to Git.

Better options:

```text id="9j8q2e"
Azure Key Vault
      +
Secure pipeline variables
      +
Managed Identity / secure authentication
```

If Terraform genuinely requires a secret value, I would ensure it is passed securely and understand that **sensitive values may still exist in Terraform state**, so state security becomes critical.

---

# ⭐ Terraform Questions You Must Master

For your interviews, prioritize these **10**:

1. **What is Terraform?**
2. **Terraform workflow**
3. **Terraform state**
4. **Remote backend**
5. **State locking**
6. **Modules**
7. **Drift**
8. **Import**
9. **Terraform + Azure DevOps**
10. **Production Terraform workflow**

---

# 🧠 Senior-Level Terraform Mental Model

Remember this:

```text id="s4f4z8"
             Terraform
                 |
        Desired Configuration
                 |
                 ↓
             Terraform
               State
                 |
                 ↓
              Azure
                 |
                 ↓
             terraform
                plan
                 |
        +--------+--------+
        |                 |
    No change          Change
        |                 |
        |              Review
        |                 |
        |              Approve
        |                 |
        |                Apply
        |                 |
        +--------+--------+
                 |
             Validate
```

The most important concept is:

> **Terraform is not just a provisioning tool. It is a desired-state management system, and state management is one of the most critical parts of operating Terraform safely.**

---

# 🔥 One Question EY/TCS/Coforge May Ask

### "You have Terraform, Azure DevOps and Azure. Explain how you would provision a complete AKS environment."

A strong high-level answer:

```text id="0f4t6d"
              Git
               |
               ↓
         Azure DevOps PR
               |
               ↓
        Terraform Pipeline
               |
        +------+------+
        |             |
      Plan         Security
        |             |
        +------+------+
               |
            Approval
               |
               ↓
          Terraform Apply
               |
               ↓
        Azure Infrastructure
               |
    +----------+----------+
    |          |          |
   VNet       AKS      Key Vault
    |          |          |
    |          |      Managed Identity
    |          |
    |       Node Pools
    |
  Subnets
    |
NSG / Routing
               |
               ↓
          Monitoring
               |
      Azure Monitor /
     Log Analytics /
    Application Insights
```

Then say:

> "I would separate infrastructure provisioning from application deployment. Terraform would provision and manage the Azure infrastructure, while Azure DevOps CI/CD would build and deploy the application workload to AKS."

That last sentence is particularly important because it demonstrates that you understand **separation of responsibilities between IaC and application CI/CD**.

---

**Next: Part 7 — Docker & Containers, Questions 111–130.**
# Part 7 — Docker & Containers

## Questions 111–130 | Senior-Level Interview Answers

For your **5 years of Azure DevOps experience**, Docker questions are likely to be practical rather than purely theoretical. Be prepared for questions around **Dockerfiles, images, containers, networking, volumes, multi-stage builds, security, ACR and troubleshooting**.

---

# 111. What is Docker?

### Interview Answer

> Docker is a containerization platform that packages an application together with its dependencies into a standardized image that can run consistently across environments.
>
> A container is an isolated runtime instance created from an image.

Simple architecture:

```text id="5u8vqa"
Application
    +
Dependencies
    +
Runtime
    ↓
 Docker Image
    ↓
 Docker Container
```

### Example

```text id="f5t6x1"
Developer Machine
      ↓
Docker Image
      ↓
Dev
      ↓
QA
      ↓
Production
```

The same image can be promoted across environments.

---

# 112. What is the difference between a Docker image and container?

### ⭐ Very common

### Docker Image

> An immutable package containing the application, runtime, libraries and instructions required to create a container.

### Container

> A running instance of an image.

Think:

```text id="1j4k5z"
Image
  |
  +---- Container 1
  |
  +---- Container 2
  |
  +---- Container 3
```

One image can be used to create multiple containers.

### Simple analogy

```text id="v7j8e4"
Image     = Template
Container = Running instance
```

---

# 113. What is a Dockerfile?

### Answer

> A Dockerfile is a text file containing instructions used to build a Docker image.

Example:

```dockerfile id="z5f4u3"
FROM nginx:alpine

COPY ./dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Common instructions

```text id="h2f8s9"
FROM
RUN
COPY
ADD
WORKDIR
ENV
ARG
EXPOSE
USER
ENTRYPOINT
CMD
```

---

# 114. Explain `CMD` vs `ENTRYPOINT`.

### ⭐ Important

Both define what runs when a container starts, but they behave differently.

### CMD

Provides default command/arguments.

```dockerfile id="h2j6s3"
CMD ["nginx", "-g", "daemon off;"]
```

CMD can be overridden by providing a different command when starting the container.

### ENTRYPOINT

Defines the main executable for the container.

```dockerfile id="q5s8b1"
ENTRYPOINT ["python"]
```

Then:

```bash id="9n4h0c"
docker run myimage app.py
```

effectively runs the configured entrypoint with `app.py` as an argument.

### Senior-level answer

> I generally use ENTRYPOINT when the container has a fixed primary executable and CMD for default arguments or defaults that may reasonably be overridden.

---

# 115. What is the difference between `COPY` and `ADD`?

### Answer

Both can copy files into an image.

### COPY

Simple and explicit:

```dockerfile id="5g8x3m"
COPY app.jar /app/app.jar
```

### ADD

Has additional behavior, such as handling local tar archives and supporting certain URL-related behavior depending on Docker's implementation.

### Best practice

> I generally prefer `COPY` because it is more explicit. I use `ADD` only when I specifically need its additional behavior.

---

# 116. What is a Docker image layer?

### Answer

> Docker images are built from layers. Many Dockerfile instructions create filesystem layers that can be reused through the build cache.

Example:

```dockerfile id="j7q4n2"
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Conceptually:

```text id="r6f8k2"
Layer 1 → Base image
Layer 2 → Working directory
Layer 3 → package files
Layer 4 → npm dependencies
Layer 5 → Application code
```

### Why important?

Layer caching can significantly improve build performance.

---

# 117. How do you optimize a Docker image?

### ⭐⭐⭐ Important

I would use several techniques:

### 1. Multi-stage builds

Separate build dependencies from runtime.

### 2. Smaller base image

Use an appropriate minimal runtime image where practical.

### 3. `.dockerignore`

Prevent unnecessary files from entering the build context.

### 4. Optimize layer ordering

Put less frequently changed steps before frequently changed steps.

### 5. Remove unnecessary packages

Don't install tools that aren't required at runtime.

### 6. Run as non-root

Use a dedicated application user.

### Example

```dockerfile id="8m4n1x"
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build


FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
```

This keeps build dependencies out of the final runtime image.

---

# 118. What is a multi-stage Docker build?

### Answer

> A multi-stage Docker build uses multiple `FROM` statements so that build-time dependencies can be separated from the final runtime image.

Example:

```text id="3z6h1v"
Stage 1
Build Environment
    |
    +-- Compiler
    +-- Dependencies
    +-- Source Code
    |
    ↓
Build Output
    |
    ↓
Stage 2
Runtime Image
    |
    +-- Only required application
    +-- Runtime
```

### Benefits

* Smaller image
* Reduced attack surface
* Faster deployment
* Cleaner runtime environment

---

# 119. What is `.dockerignore`?

### Answer

`.dockerignore` prevents unnecessary files from being sent as part of the Docker build context.

Example:

```text id="q2w5j8"
.git
node_modules
*.log
.env
terraform.tfstate
coverage
```

### Why important?

It can:

* Reduce build context
* Improve build performance
* Avoid accidentally including sensitive/unnecessary files
* Reduce image size when those files would otherwise be copied

### Important

`.dockerignore` is **not a complete security mechanism**.

Secrets should never be placed in the build context in the first place if they can be avoided.

---

# 120. What is Docker networking?

### Answer

Docker provides networking mechanisms that allow containers to communicate with each other and with external systems.

Common network types include:

```text id="1x5c0f"
bridge
host
none
overlay
```

### Bridge

Common default for standalone Docker containers.

```text id="j3t9m4"
Container A
     |
     +---- Docker Bridge ----+
                             |
                         Container B
```

### Overlay

Commonly associated with multi-host container networking such as Docker Swarm.

### In Kubernetes

Container networking is handled by Kubernetes and the cluster's networking implementation rather than relying simply on standalone Docker bridge networking.

---

# 121. How do containers communicate with each other?

### Answer

On a user-defined Docker network, containers can communicate using container/service names.

Example:

```text id="6g3y0h"
Frontend
   |
   | http://backend:8080
   ↓
Backend
```

Docker's internal DNS can resolve the service/container name on the network.

### Example

```bash id="4k7m3p"
docker network create app-network
```

Then containers can be attached to the same network.

---

# 122. What are Docker volumes?

### Answer

> Docker volumes provide persistent storage that exists independently of the container's writable filesystem.

Without a volume:

```text id="1z5m9w"
Container
   |
Delete container
   ↓
Data may be lost
```

With a volume:

```text id="t7r2x6"
Container
   |
   ↓
Volume
   |
   ↓
Persistent Data
```

### Example

```bash id="8x4n2s"
docker volume create appdata
```

### Important

For cloud-native applications, I generally avoid storing important persistent application data inside the container filesystem.

---

# 123. What is the difference between `EXPOSE` and publishing a port?

### ⭐ Common trick question

In a Dockerfile:

```dockerfile id="7x2h9c"
EXPOSE 8080
```

`EXPOSE` documents the port the application expects to use. It does **not by itself publish the port to the host**.

To publish a port:

```bash id="h6r3k1"
docker run -p 8080:8080 myapp
```

Conceptually:

```text id="6n5p8x"
Host:8080
    |
    ↓
Container:8080
```

---

# 124. How do you secure Docker containers?

### ⭐⭐⭐ Important

I would apply several controls:

### Image security

* Use trusted base images
* Scan images for vulnerabilities
* Keep base images updated
* Avoid unnecessary packages

### Runtime security

* Don't run as root
* Use read-only filesystem where practical
* Limit capabilities
* Restrict network access
* Use resource limits

### Secrets

Don't bake secrets into:

```text
Dockerfile
Image
Source Code
```

Instead use:

```text id="x7q3k1"
Key Vault / Secret Manager
        ↓
Runtime
```

### Supply chain

Use:

* Image scanning
* Dependency scanning
* Trusted registries
* Immutable image tags
* Signed/provenance-aware artifacts where supported

---

# 125. How do you scan Docker images for vulnerabilities?

### Answer

I can integrate image scanning into the CI pipeline.

Typical flow:

```text id="e5t9w2"
Source
  ↓
Build Image
  ↓
Image Scan
  ↓
If acceptable
  ↓
Push to ACR
  ↓
Deploy
```

Depending on the organization's tooling, scanning may be performed using services/tools such as:

* Microsoft Defender for Cloud capabilities
* Trivy
* Snyk
* Other enterprise security scanners

### Policy example

```text id="3p7m2c"
Critical vulnerability
       ↓
Pipeline fails
       ↓
Image NOT promoted
```

The exact severity threshold should be defined by the organization's security policy rather than hardcoded blindly.

---

# 126. What is Azure Container Registry?

### Answer

> Azure Container Registry, or ACR, is Microsoft's managed private container registry for storing and distributing container images and related OCI artifacts.

Architecture:

```text id="8q5w3z"
Azure DevOps
     |
     ↓
Docker Build
     |
     ↓
Security Scan
     |
     ↓
Azure Container Registry
     |
     ↓
AKS
```

### Benefits

* Private registry
* Azure integration
* Access control
* Geo-replication options depending on SKU/architecture
* Image management
* Integration with AKS and CI/CD

---

# 127. How do you authenticate Azure DevOps to ACR?

### Answer

A common approach is an Azure DevOps service connection or another secure identity-based authentication mechanism with appropriate permissions.

Conceptually:

```text id="g7w4s2"
Azure DevOps Pipeline
       |
       ↓
Secure Identity
       |
       ↓
ACR
```

The pipeline should have only the permissions it needs.

### Example flow

```text id="k4j8p3"
Docker Build
     ↓
Docker Login
     ↓
Docker Push
     ↓
ACR
```

### ⭐ Security point

Avoid putting ACR usernames/passwords directly in YAML.

---

# 128. What is Docker image tagging strategy?

### Answer

I prefer immutable and traceable tags.

For example:

```text id="w8p5c2"
myapp:1.5.2
myapp:<build-id>
myapp:<commit-sha>
```

A commit SHA is particularly useful for traceability.

Example:

```text id="r5v9q1"
myapp:a84f92c
```

Then:

```text id="c3x7m8"
Deployment
    ↓
myapp:a84f92c
```

We can identify exactly which source commit produced the deployed image.

### Avoid relying on:

```text id="3z8p1a"
latest
```

for production deployments because it is mutable and makes rollback and traceability harder.

---

# 129. A Docker container is running but the application is not accessible. How do you troubleshoot?

### ⭐⭐⭐ Very important scenario

I would troubleshoot from the inside out:

```text id="m9v2x4"
Container Running?
       ↓
Application Process Running?
       ↓
Listening on Expected Port?
       ↓
Container Port Correct?
       ↓
Port Published?
       ↓
Network Connectivity?
       ↓
Application Logs?
       ↓
Dependency Connectivity?
```

Useful commands:

```bash id="f6r8t2"
docker ps
docker logs <container>
docker inspect <container>
docker exec -it <container> sh
```

Check the listening port inside the container:

```bash id="p3n7v5"
ss -lntp
```

if available.

### Example problem

Application listens on:

```text id="x2q8m1"
127.0.0.1:8080
```

instead of:

```text id="n5k3r7"
0.0.0.0:8080
```

In that case, external access may fail even though the process is running.

---

# 130. Explain a complete Docker → ACR → AKS CI/CD flow.

### ⭐⭐⭐⭐⭐ Very important for your profile

### Interview Answer

> I would build the application in CI, create a Docker image, run tests and security scans, tag the image with an immutable identifier such as the commit SHA, and push it to ACR.
>
> The CD pipeline would then deploy that exact image to AKS across the required environments. I would avoid rebuilding the image for each environment and instead change environment-specific configuration through Kubernetes configuration, secrets or external configuration services.

### Complete architecture

```text id="r4y7u2"
Developer
    |
    ↓
Azure Repos
    |
    ↓
Pull Request
    |
    +---- Code Review
    |
    +---- CI Validation
    |
    ↓
Azure DevOps Pipeline
    |
    ↓
Build Application
    |
    ↓
Docker Build
    |
    ↓
Unit Tests
    |
    ↓
Image Scan
    |
    ↓
Tag with Commit SHA
    |
    ↓
Azure Container Registry
    |
    ↓
DEV
    |
    ↓
QA
    |
    ↓
UAT
    |
    ↓
Production Approval
    |
    ↓
AKS PROD
```

### Example

```text id="w7m2k5"
Source Commit
a84f92c
    |
    ↓
myapp:a84f92c
    |
    ↓
ACR
    |
    ↓
AKS
```

This gives you:

```text id="q6x4p9"
Traceability
+
Repeatability
+
Rollback
+
Security
```

---

# 🔥 Docker Scenario Questions You Should Prepare

## Scenario 1 — Docker image is 2 GB. How do you reduce it?

Answer:

```text id="j8r3x5"
Check base image
      ↓
Multi-stage build
      ↓
Remove build dependencies
      ↓
.dockerignore
      ↓
Reduce unnecessary packages
      ↓
Optimize layers
      ↓
Use appropriate runtime image
```

Don't simply say:

> "Use Alpine."

A smaller base image isn't automatically the right choice. Compatibility and operational requirements matter.

---

# Scenario 2 — Container works locally but fails in Kubernetes

Check:

```text id="e2f7m4"
Configuration
    ↓
Environment Variables
    ↓
Secrets
    ↓
Port
    ↓
Health Probes
    ↓
CPU/Memory
    ↓
Image
    ↓
Network
    ↓
Service
    ↓
Application Logs
```

Typical causes:

* Missing environment variable
* Wrong secret
* Wrong port
* Incorrect startup command
* Image architecture mismatch
* Resource limits
* Failed readiness/liveness probe

---

# Scenario 3 — Image builds successfully but cannot be pushed to ACR

Check:

```text id="u7r1c8"
ACR reachable?
       ↓
Authentication?
       ↓
Service Connection?
       ↓
RBAC?
       ↓
Repository name?
       ↓
Image tag?
       ↓
ACR policy/configuration?
```

Typical permission issue:

> Pipeline identity doesn't have sufficient permission to push images.

---

# Scenario 4 — Production deployed wrong Docker image

First determine:

```text id="y8k2r5"
Which tag was deployed?
        ↓
Which image digest?
        ↓
Which commit?
        ↓
Which pipeline run?
```

This is why immutable image identifiers and deployment traceability are important.

---

# ⭐ 10 Docker Questions You Must Master

For your interview, prioritize:

1. **Image vs Container**
2. **Dockerfile**
3. **CMD vs ENTRYPOINT**
4. **Multi-stage build**
5. **Image optimization**
6. **Docker networking**
7. **Volumes**
8. **Container security**
9. **ACR authentication**
10. **Docker → ACR → AKS pipeline**

---

# 🧠 Senior-Level Docker Mental Model

Don't think:

```text
Docker = Build Image
```

Think:

```text
                 Docker
                    |
        +-----------+-----------+
        |           |           |
      Build       Secure      Run
        |           |           |
      Image       Scan       Container
        |           |           |
        +-----------+-----------+
                    |
                    ↓
                   ACR
                    |
                    ↓
                   AKS
                    |
                    ↓
               Production
```

And remember this interview statement:

> **Build once, scan once, store the immutable image, and promote the same image through environments.**

That is a strong DevOps principle and connects Docker, Azure DevOps, ACR and AKS into one coherent deployment strategy.

---

**Next: Part 8 — Kubernetes / AKS, Questions 131–155.**

# Part 8 — Kubernetes & AKS

## Questions 131–155 | Senior-Level Interview Answers

This is one of the **most important sections for your profile**. With 5 years in Azure DevOps, interviewers at EY, TCS and Coforge may go beyond Kubernetes definitions and ask you to **troubleshoot pods, deployments, services, ingress, probes, scaling, networking, secrets, AKS upgrades and production incidents**.

---

# 131. What is Kubernetes?

### Interview Answer

> Kubernetes is an open-source container orchestration platform used to deploy, manage, scale and operate containerized applications.
>
> It provides capabilities such as scheduling, service discovery, rolling deployments, self-healing, scaling and configuration management.

Conceptually:

```text
                    Kubernetes Cluster
                           |
        +------------------+------------------+
        |                  |                  |
      Node 1             Node 2             Node 3
        |                  |                  |
      Pod A              Pod B              Pod C
      Pod D              Pod E              Pod F
```

Kubernetes continuously works to maintain the desired state defined by the user.

---

# 132. What is AKS?

### Answer

> Azure Kubernetes Service, or AKS, is Microsoft's managed Kubernetes service on Azure.
>
> Azure manages important parts of the Kubernetes control-plane infrastructure, while we manage the workloads and configure the worker nodes/node pools and cluster resources according to the architecture.

Typical architecture:

```text
Azure
 |
 +-- AKS
      |
      +-- Control Plane
      |
      +-- Node Pool
           |
           +-- Node
           |    |
           |    +-- Pod
           |    +-- Pod
           |
           +-- Node
                |
                +-- Pod
```

### Why AKS?

* Managed Kubernetes
* Azure integration
* Entra ID integration
* ACR integration
* Azure networking
* Azure Monitor
* Autoscaling options

---

# 133. Explain Kubernetes architecture.

### ⭐⭐⭐ Very important

At a high level:

```text
                 Control Plane
        +-----------------------------+
        | API Server                  |
        | Scheduler                   |
        | Controllers                 |
        | etcd                        |
        +-------------+---------------+
                      |
                      |
              Worker Nodes
        +-------------+-------------+
        |                           |
      Node 1                      Node 2
        |                           |
      kubelet                     kubelet
        |                           |
      Pods                        Pods
```

### Main components

### API Server

Central entry point for Kubernetes API requests.

### etcd

Distributed key-value store containing cluster state.

### Scheduler

Determines where pods should run.

### Controllers

Continuously work toward the desired state.

### kubelet

Agent running on each worker node that manages pod lifecycle.

### Container runtime

Runs containers on the node.

---

# 134. What is a Kubernetes Pod?

### Answer

> A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and certain storage resources.

Most applications use:

```text id="n4j8s2"
Pod
 |
 +-- Container
```

But a pod can contain multiple tightly coupled containers:

```text id="p7w2k5"
Pod
 |
 +-- Application Container
 |
 +-- Sidecar Container
```

### Important

Pods are generally **ephemeral**.

You shouldn't treat a pod's local filesystem or IP as permanent infrastructure.

---

# 135. What is a Deployment?

### Answer

> A Kubernetes Deployment manages a set of replicated pods and provides declarative updates and rollout capabilities.

Example:

```yaml id="2m7q8x"
apiVersion: apps/v1
kind: Deployment

spec:
  replicas: 3
```

Conceptually:

```text
Deployment
    |
    ↓
ReplicaSet
    |
 +--+--+--+
 |  |  |
Pod Pod Pod
```

### Deployment provides

* Replica management
* Rolling updates
* Rollbacks
* Desired-state management

---

# 136. Deployment vs ReplicaSet?

### Answer

A ReplicaSet ensures the desired number of pod replicas are running.

A Deployment manages ReplicaSets and provides higher-level rollout functionality.

```text id="a3p6y9"
Deployment
     |
     ↓
ReplicaSet
     |
 +---+---+---+
 |   |   |
Pod Pod Pod
```

### Interview answer

> I normally create and manage applications through Deployments rather than directly managing ReplicaSets because Deployments provide rollout and revision management.

---

# 137. What is a Kubernetes Service?

### Answer

> A Kubernetes Service provides a stable network endpoint for accessing a group of pods.

Pods can be recreated and their IP addresses can change.

The Service provides a stable abstraction.

```text id="c5x8n2"
             Service
                |
       +--------+--------+
       |        |        |
      Pod      Pod      Pod
```

Common service types:

```text id="7w4p9k"
ClusterIP
NodePort
LoadBalancer
ExternalName
```

---

# 138. Explain ClusterIP vs NodePort vs LoadBalancer.

### ClusterIP

Default service type.

Accessible inside the cluster.

```text id="j4s7v2"
Pod → Service → Pod
```

### NodePort

Exposes a port on each node.

```text id="q5m8z1"
External
   ↓
Node IP:NodePort
   ↓
Service
   ↓
Pods
```

### LoadBalancer

Typically provisions/integrates with an external load-balancing capability in the cloud environment.

```text id="t9p3r6"
Internet
   ↓
Azure Load Balancer
   ↓
Kubernetes Service
   ↓
Pods
```

### Senior answer

> For production HTTP applications, I would generally prefer an ingress-based architecture where appropriate rather than exposing every application directly through a separate LoadBalancer service.

---

# 139. What is Kubernetes Ingress?

### Answer

> Ingress provides HTTP/HTTPS routing from outside the cluster to services inside the cluster based on rules such as hostname and path.

Example:

```text id="e5v2k7"
                  Internet
                     |
                     ↓
                  Ingress
                 /       \
                /         \
          /api             /web
            ↓                ↓
        API Service      Web Service
            ↓                ↓
          Pods             Pods
```

### Example

```text id="f3x8q1"
api.example.com
       ↓
API Service

web.example.com
       ↓
Frontend Service
```

---

# 140. Ingress vs Azure Application Gateway?

### Answer

They operate at different architectural layers/concepts.

### Kubernetes Ingress

Defines Kubernetes HTTP/HTTPS routing rules.

### Application Gateway

Azure-managed Layer 7 application traffic service.

In AKS, Application Gateway can be integrated with Kubernetes ingress through supported Azure integration patterns such as Application Gateway for Containers or Application Gateway Ingress Controller depending on the architecture/version being used.

### Interview answer

> I would decide based on the organization's networking architecture, security requirements and whether Azure-managed Layer 7 capabilities need to be integrated directly with AKS.

---

# 141. What are Kubernetes ConfigMaps and Secrets?

### ConfigMap

Used for non-sensitive configuration.

Example:

```text id="z2w6p8"
LOG_LEVEL=INFO
APP_ENV=PROD
```

### Secret

Used for sensitive configuration such as:

```text id="k8m4q1"
Passwords
Tokens
Certificates
Keys
```

### Architecture

```text id="h6p9r3"
Deployment
   |
   +---- ConfigMap
   |
   +---- Secret
   |
   ↓
Container
```

### ⭐ Important Azure answer

For production AKS, don't automatically assume Kubernetes Secret is sufficient for every security requirement.

A common enterprise pattern is:

```text id="x4v7n2"
Azure Key Vault
       |
       ↓
AKS workload
```

using an appropriate identity and secret integration mechanism.

---

# 142. What is a Kubernetes Namespace?

### Answer

> A namespace provides logical isolation within a Kubernetes cluster.

Example:

```text id="r8k3w5"
AKS Cluster
 |
 +-- dev
 |
 +-- qa
 |
 +-- uat
 |
 +-- prod
```

Namespaces can help organize:

* Applications
* Teams
* Environments
* Resource quotas
* Access policies

### Important

A namespace is **not the same as a security boundary equivalent to a separate cluster**.

---

# 143. What are Kubernetes liveness and readiness probes?

### ⭐⭐⭐ Extremely important

### Liveness probe

Determines whether the container/application is alive.

If it repeatedly fails, Kubernetes may restart the container.

### Readiness probe

Determines whether the application is ready to receive traffic.

If it fails, the pod can be removed from Service endpoints while remaining running.

```text id="c4n7m1"
Pod
 |
 +-- Liveness
 |      ↓
 |   Restart if unhealthy
 |
 +-- Readiness
        ↓
     Receive traffic?
```

### Example scenario

Application starts in 30 seconds.

Without readiness:

```text id="x5r9v2"
Pod starts
   ↓
Traffic immediately
   ↓
Application not ready
   ↓
Errors
```

With readiness:

```text id="z8q3k6"
Pod starts
   ↓
Readiness = false
   ↓
No traffic
   ↓
Application ready
   ↓
Readiness = true
   ↓
Traffic
```

---

# 144. What is a rolling update?

### Answer

> A rolling update gradually replaces old pod replicas with new ones instead of stopping the entire application at once.

Example:

```text id="m2k8q5"
Version 1
Pod A
Pod B
Pod C

        ↓ Rolling Update

Version 1 + Version 2

A(old)
B(new)
C(old)

        ↓

A(new)
B(new)
C(new)
```

This helps reduce downtime.

---

# 145. How do you perform a Kubernetes rollback?

### Answer

First inspect deployment history:

```bash id="v5n8q2"
kubectl rollout history deployment/myapp
```

Then rollback:

```bash id="q4r7m1"
kubectl rollout undo deployment/myapp
```

Check status:

```bash id="w8p3k6"
kubectl rollout status deployment/myapp
```

### Senior-level answer

> Before rolling back, I confirm the failure is actually related to the new deployment. I also check application logs, events, health probes and metrics so that the rollback addresses the actual incident.

---

# 146. What is HPA?

### ⭐⭐⭐ Important

HPA = **Horizontal Pod Autoscaler**.

> HPA automatically adjusts the number of pod replicas based on metrics such as CPU or memory utilization and, depending on the setup, custom/external metrics.

Example:

```text id="e7p4x2"
Low Traffic
   ↓
3 Pods

High Traffic
   ↓
6 Pods
```

Example:

```yaml id="k8q2v5"
minReplicas: 2
maxReplicas: 10
```

### Important

HPA scales **pods**, not necessarily the underlying nodes.

---

# 147. What is Cluster Autoscaler?

### Answer

> Cluster Autoscaler adjusts the number of nodes in a cluster/node pool based on scheduling requirements and resource availability.

Relationship:

```text id="p6r9x3"
Traffic
  ↓
HPA
  ↓
More Pods
  ↓
Insufficient Node Capacity
  ↓
Cluster Autoscaler
  ↓
More Nodes
```

### Difference

```text id="w4m8n1"
HPA
 ↓
Pods

Cluster Autoscaler
 ↓
Nodes
```

This distinction is frequently tested.

---

# 148. HPA says replicas increased, but pods remain Pending. Why?

### ⭐⭐⭐ Troubleshooting scenario

Possible causes:

* Not enough CPU/memory on nodes
* Node pool capacity reached
* Resource requests too large
* Node selector/affinity restrictions
* Taints/tolerations mismatch
* Autoscaler limits
* Quota/capacity issues

Troubleshooting:

```bash id="n3k7v9"
kubectl get pods
kubectl describe pod <pod>
kubectl get nodes
kubectl describe node <node>
```

Look particularly at:

```text id="a9f4w2"
Events
```

### Architecture

```text id="r2m6x8"
HPA
 ↓
10 Pods requested
 ↓
Nodes only have capacity for 6
 ↓
4 Pods Pending
 ↓
Check Cluster Autoscaler
```

---

# 149. A pod is in CrashLoopBackOff. What do you do?

### ⭐⭐⭐⭐⭐ Very common

Don't immediately restart the pod repeatedly.

First:

```bash id="h6p2v9"
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
```

If the container restarted:

```bash id="x3r8m5"
kubectl logs <pod> --previous
```

Then investigate:

```text id="v5k9q1"
Application crash?
      |
Wrong command?
      |
Missing environment variable?
      |
Secret/config issue?
      |
Dependency unavailable?
      |
Health probe?
      |
OOMKilled?
```

### Example

If:

```text id="y8m3q6"
Reason: OOMKilled
```

then investigate memory requests/limits and actual application memory usage.

---

# 150. A pod is stuck in Pending. How do you troubleshoot?

### Answer

Start with:

```bash id="p9x4n7"
kubectl describe pod <pod>
```

Then inspect events.

Common reasons:

```text id="z6q2m8"
Insufficient CPU
Insufficient memory
Node selector mismatch
Affinity rules
Taints
Tolerations
PVC not available
Node capacity
Quota
```

Then:

```bash id="s4v8k2"
kubectl get nodes
kubectl describe nodes
```

### Senior-level approach

> I first use pod events because the scheduler often gives a direct reason for why a pod could not be scheduled.

---

# 151. What is a Kubernetes StatefulSet?

### Answer

> StatefulSet is used for applications that require stable identity, stable network identity and/or persistent storage characteristics across pod rescheduling.

Examples can include:

* Databases
* Kafka
* ZooKeeper-like workloads
* Other stateful distributed systems

Conceptually:

```text id="m7x2q9"
StatefulSet
 |
 +-- app-0
 +-- app-1
 +-- app-2
```

Unlike ordinary replicated stateless workloads, pod identity/order can be significant.

### Interview point

> I prefer stateless workloads in Kubernetes where possible and use StatefulSets when the application's architecture actually requires stateful behavior.

---

# 152. Deployment vs StatefulSet?

| Deployment               | StatefulSet                            |
| ------------------------ | -------------------------------------- |
| Stateless applications   | Stateful applications                  |
| Pods are interchangeable | Stable pod identity                    |
| Usually easier to scale  | Ordered/stable behavior                |
| Common for APIs/web apps | Common for databases/distributed state |

Example:

```text id="e3n7q5"
API
 ↓
Deployment
 ↓
Pods
```

versus:

```text id="x8p4m2"
Database Cluster
 ↓
StatefulSet
 ↓
db-0
db-1
db-2
```

---

# 153. How do you upgrade an AKS cluster?

### ⭐⭐⭐ Important

### Strong answer

> I treat an AKS upgrade as a controlled production change. First I check the supported upgrade path, Kubernetes/API compatibility, workload compatibility and Azure/AKS release guidance.
>
> I test the upgrade in a lower environment, validate critical workloads, review deprecated APIs and check node-pool compatibility.
>
> Then I schedule the production upgrade with appropriate monitoring and rollback/mitigation planning.

### Process

```text id="f7k2p5"
Check Current Version
        ↓
Check Target Version
        ↓
Check Deprecated APIs
        ↓
Test in Non-Prod
        ↓
Validate Applications
        ↓
Production Change Window
        ↓
Upgrade
        ↓
Monitor
        ↓
Validate Workloads
```

### Important

Don't say:

> "Upgrade directly to latest."

Kubernetes upgrades should follow supported upgrade paths and organizational change procedures.

---

# 154. How do you deploy an application to AKS through Azure DevOps?

### ⭐⭐⭐⭐⭐ Very important for your profile

### Interview Answer

> I separate image creation from deployment. The CI pipeline builds and tests the application, creates a Docker image, scans it and pushes an immutable image to ACR. The CD pipeline deploys that exact image to AKS using Kubernetes manifests, Helm or another approved deployment mechanism.

Architecture:

```text id="k3q9v6"
Developer
    ↓
Azure Repos
    ↓
CI Pipeline
    ↓
Build
    ↓
Docker Image
    ↓
Security Scan
    ↓
ACR
    ↓
CD Pipeline
    ↓
AKS
    ↓
Deployment
    ↓
Service
    ↓
Ingress
    ↓
Users
```

### Deployment configuration

```text id="n5x8r2"
Deployment
Service
ConfigMap
Secret
Ingress
HPA
```

---

# 155. Production AKS application is returning 502/503. How do you troubleshoot?

### ⭐⭐⭐⭐⭐ One of the most important scenarios

Don't immediately restart pods.

I use a layered approach.

```text id="u4p7k2"
User
 ↓
Ingress / Gateway
 ↓
Service
 ↓
Endpoints
 ↓
Pods
 ↓
Application
 ↓
Dependencies
```

### Step 1 — Check pods

```bash id="e6n2r8"
kubectl get pods
```

Look for:

```text id="j8q3m5"
CrashLoopBackOff
Pending
NotReady
OOMKilled
```

### Step 2 — Check Service

```bash id="w7x4p1"
kubectl get svc
kubectl describe svc <service>
```

### Step 3 — Check endpoints

```bash id="z5m9q2"
kubectl get endpoints
```

If the Service has no healthy endpoints, investigate pod labels and readiness.

### Step 4 — Check readiness

```text id="p3v8k6"
Pod Running
    ≠
Pod Ready
```

A pod can be running but not receiving traffic.

### Step 5 — Check ingress

```bash id="r2k7x5"
kubectl describe ingress <ingress>
```

Check:

* Host rules
* Path rules
* Backend service
* TLS
* Ingress controller

### Step 6 — Check application logs

```bash id="m8q4v1"
kubectl logs <pod>
```

### Step 7 — Check dependencies

```text id="x7n2p9"
Application
   |
   +-- Database
   +-- Redis
   +-- External API
   +-- Key Vault
```

### Strong senior-level statement

> **I troubleshoot the request path from the ingress layer to the service, endpoints, pod readiness and application dependencies instead of assuming that the pod itself is the problem.**

---

# 🔥 AKS Scenario — Application Works Inside Pod but Not Outside

Suppose:

```text
curl localhost:8080
```

works inside the container.

But:

```text
https://myapp.example.com
```

returns an error.

Check:

```text id="h3q7m5"
Application
     ↓
Container Port
     ↓
Service TargetPort
     ↓
Service Port
     ↓
Ingress
     ↓
Load Balancer / Gateway
     ↓
DNS
```

Common issues:

* Wrong `targetPort`
* Wrong Service selector
* No endpoints
* Readiness failure
* Incorrect ingress backend
* DNS issue
* TLS configuration
* Network/security rules

---

# 🔥 AKS Scenario — Pod Can’t Pull Image From ACR

Possible causes:

```text id="r5m8x3"
ACR reachable?
       ↓
Authentication?
       ↓
AKS identity permissions?
       ↓
Image name?
       ↓
Image tag?
       ↓
Registry network restrictions?
```

Check:

```bash id="v2n7q4"
kubectl describe pod <pod>
```

Look at Events.

Common error:

```text id="q9k3w6"
ImagePullBackOff
```

This often points toward image availability or registry authentication/connectivity issues.

---

# 🔥 AKS Scenario — Pods Are Getting OOMKilled

If:

```text id="p6x4r8"
Reason: OOMKilled
```

I would investigate:

1. Container memory usage
2. Memory limits
3. Memory requests
4. Application memory leak
5. Traffic increase
6. JVM/Node/Python runtime behavior
7. HPA behavior
8. Node capacity

Conceptually:

```text id="s8q2m5"
Application Memory
       ↓
Container Limit
       ↓
Limit exceeded
       ↓
OOMKilled
```

### Important

Simply increasing memory limits isn't always the correct fix.

First understand **why** the application is consuming more memory.

---

# ⭐ 10 AKS Questions You Must Master

For your interviews, prioritize:

1. **AKS architecture**
2. **Pod vs Deployment**
3. **Service types**
4. **Ingress**
5. **Liveness vs Readiness**
6. **HPA vs Cluster Autoscaler**
7. **CrashLoopBackOff**
8. **Pending pods**
9. **AKS upgrade**
10. **502/503 troubleshooting**

---

# 🧠 Senior-Level Kubernetes Troubleshooting Framework

Memorize this flow:

```text id="y8v3k2"
              User
                |
                ↓
          DNS / Gateway
                |
                ↓
             Ingress
                |
                ↓
             Service
                |
                ↓
           Endpoints
                |
                ↓
              Pods
                |
                ↓
         Application
                |
                ↓
          Dependencies
```

When something fails, walk through the request path **one layer at a time**.

And remember these three distinctions:

```text id="k5r7m9"
HPA
 ↓
Pods

Cluster Autoscaler
 ↓
Nodes

Readiness Probe
 ↓
Traffic eligibility

Liveness Probe
 ↓
Container health/restart
```

These are extremely common senior DevOps interview traps.

---

**Next: Part 9 — Azure DevOps CI/CD Pipelines, Questions 156–180.**

Great. This is probably the **highest-priority section for your profile** because you have 5 years of Azure DevOps experience. Expect EY, TCS and Coforge to ask scenario-based questions here rather than just definitions.

# Part 9 — Azure DevOps CI/CD Pipelines

## Questions 156–180 | Senior-Level Interview Answers

---

# 156. What is CI/CD?

### Interview Answer

> CI stands for Continuous Integration, where developers frequently integrate code changes and automated validation is performed.
>
> CD can mean Continuous Delivery or Continuous Deployment. Continuous Delivery means changes are kept in a deployable state and production deployment may require approval, while Continuous Deployment automatically deploys validated changes to production.

Typical flow:

```text id="c7r4m1"
Developer
   ↓
Git Commit
   ↓
Build
   ↓
Unit Test
   ↓
Code Quality
   ↓
Security Scan
   ↓
Artifact
   ↓
Deploy DEV
   ↓
QA/UAT
   ↓
Production Approval
   ↓
Production
```

---

# 157. What is Azure Pipelines?

### Answer

> Azure Pipelines is the CI/CD service within Azure DevOps used to automate software build, testing and deployment processes.

It can integrate with:

* Azure
* Kubernetes
* Docker
* ACR
* Terraform
* Git
* External platforms

Example:

```text id="a2x8q5"
Azure Repos
     ↓
Azure Pipeline
     ↓
Build
     ↓
Test
     ↓
Artifact
     ↓
Deploy
```

---

# 158. What is a pipeline trigger?

### Answer

A trigger determines when a pipeline starts automatically.

Examples:

```text id="k5p8m2"
Git Push
Pull Request
Schedule
Pipeline Completion
Manual Trigger
```

Example YAML:

```yaml id="h4v7x9"
trigger:
- main
```

This means pushes to `main` can trigger the pipeline.

### Senior point

Don't trigger production deployment simply because code was pushed to `main`.

A mature pipeline separates:

```text id="z7n3q2"
CI
 ↓
Validation

CD
 ↓
Deployment
 ↓
Approval
```

---

# 159. What is the difference between CI and CD pipelines?

### CI

Focuses on validating and packaging code.

```text id="p6r4k8"
Code
 ↓
Build
 ↓
Test
 ↓
Scan
 ↓
Artifact
```

### CD

Focuses on deploying the validated artifact.

```text id="x8m5q3"
Artifact
 ↓
DEV
 ↓
QA
 ↓
UAT
 ↓
PROD
```

### Senior answer

> I prefer producing an immutable artifact once during CI and promoting that same artifact through environments rather than rebuilding separately for each environment.

---

# 160. What is a YAML pipeline?

### Answer

> A YAML pipeline defines pipeline configuration as code. It can be version-controlled alongside the application or in a centralized repository.

Example:

```yaml id="v5q2m8"
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: npm install
- script: npm test
```

### Benefits

* Version control
* Code review
* Reusability
* Auditable changes
* Easier standardization

---

# 161. YAML vs Classic Release Pipeline?

### ⭐ Common interview question

### YAML

Pipeline configuration is stored as code.

Benefits:

* Version controlled
* Reviewable
* Reusable
* Easier to standardize

### Classic

Configured through the Azure DevOps UI.

### Interview answer

> For new implementations, I generally prefer YAML because pipeline configuration becomes version-controlled and can go through the same review process as application code. However, I can maintain existing classic pipelines when the organization still uses them.

---

# 162. What are stages, jobs and steps?

### ⭐ Very common

Azure Pipelines can be structured roughly as:

```text id="x4p8m6"
Pipeline
   |
   +-- Stage
        |
        +-- Job
             |
             +-- Step
             +-- Step
```

Example:

```yaml id="w6n2q9"
stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - script: echo Build
```

### Stage

Logical phase such as:

```text
Build
Deploy_DEV
Deploy_PROD
```

### Job

Collection of steps executed by an agent.

### Step

Individual task/script.

---

# 163. What is an Azure DevOps Agent?

### Answer

> An Azure Pipelines agent is the compute environment that executes pipeline jobs.

Types include:

```text id="g3r8w1"
Microsoft-hosted agent
Self-hosted agent
```

### Microsoft-hosted

Microsoft provides the VM for the job.

Advantages:

* Easy setup
* Fresh environment
* Managed infrastructure

### Self-hosted

Organization manages the agent.

Useful when:

* Private network access is required
* Custom software is needed
* Special tooling is required
* Internal systems must be accessed

---

# 164. Microsoft-hosted vs Self-hosted Agent?

| Microsoft-hosted         | Self-hosted                          |
| ------------------------ | ------------------------------------ |
| Managed by Microsoft     | Managed by organization              |
| Fresh VM per job pattern | Persistent agent infrastructure      |
| Easy maintenance         | Maintenance required                 |
| Limited customization    | High customization                   |
| Good for standard builds | Good for private/custom environments |

### Senior-level answer

> If the pipeline needs access to private Azure resources or internal systems that aren't publicly reachable, I may use self-hosted agents deployed within an appropriate network architecture.

---

# 165. What are pipeline variables?

### Answer

> Variables store values that can be reused throughout pipeline execution.

Example:

```yaml id="q7m4v2"
variables:
  environment: dev
  imageName: myapp
```

Then:

```yaml id="e3p8k5"
$(environment)
```

### Common uses

* Environment names
* Build numbers
* Resource names
* Configuration values

### Important

Don't store plaintext secrets as normal variables.

---

# 166. What are variable groups?

### Answer

> Variable groups provide a centralized way to share variables across pipelines.

Example:

```text id="w9x3k6"
Variable Group
     |
 +---+---+---+
 |   |   |   |
CI  DEV QA  PROD
```

They can also integrate with Azure Key Vault depending on the setup.

### Senior answer

> I use variable groups for reusable configuration and prefer Key Vault or another secure secret-management mechanism for sensitive values.

---

# 167. How do you handle secrets in Azure DevOps pipelines?

### ⭐⭐⭐⭐⭐ Extremely important

Never hardcode:

```text id="b6n4x8"
Password
API Key
Client Secret
Token
```

in YAML.

Preferred architecture:

```text id="t8q2m7"
Azure Key Vault
       ↓
Secure Pipeline Access
       ↓
Pipeline
       ↓
Application
```

Other controls:

* Secret variables
* Variable groups
* Managed identities where supported
* Azure service connections
* Secret scanning

### Strong answer

> I minimize the number of places where secrets exist, retrieve them only when needed, avoid printing them in logs and use managed identity or Key Vault-based approaches wherever possible.

---

# 168. What is an Azure DevOps Service Connection?

### Answer

> A service connection provides an authenticated connection from Azure DevOps to an external service such as an Azure subscription, container registry or Kubernetes cluster.

Conceptually:

```text id="r5k9p2"
Azure Pipeline
      |
      ↓
Service Connection
      |
      ↓
Azure
```

### Security principle

Use the minimum required permissions.

Don't give every pipeline:

```text id="k7x4m1"
Subscription Owner
```

if it only needs:

```text id="q2p8v5"
Specific deployment permissions
```

---

# 169. How do you design a production CI/CD pipeline?

### ⭐⭐⭐⭐⭐ Important

A good production pipeline might look like:

```text id="u5x8q2"
Developer
   ↓
Pull Request
   ↓
Code Review
   ↓
Build
   ↓
Unit Tests
   ↓
SAST / Dependency Scan
   ↓
Docker Build
   ↓
Image Scan
   ↓
Push to ACR
   ↓
Deploy DEV
   ↓
Automated Tests
   ↓
Deploy QA
   ↓
UAT
   ↓
Approval
   ↓
Production
   ↓
Smoke Test
   ↓
Monitoring
```

### Key principle

**Build once, promote the same artifact.**

---

# 170. What is an artifact?

### Answer

> An artifact is a versioned output produced by a build that can be consumed later by deployment processes.

Examples:

```text id="m4x7q9"
.NET application
Java JAR
ZIP package
Docker image
Helm package
Terraform plan/artifact
```

For containers:

```text id="p8n3r5"
Source
 ↓
Docker Build
 ↓
Image
 ↓
ACR
 ↓
Deployment
```

---

# 171. How do you promote the same artifact across environments?

### ⭐⭐⭐ Important

Suppose CI produces:

```text id="h6q2w8"
myapp:a84f92c
```

Then:

```text id="v4m7x1"
DEV
 ↓
myapp:a84f92c

QA
 ↓
myapp:a84f92c

UAT
 ↓
myapp:a84f92c

PROD
 ↓
myapp:a84f92c
```

Only environment-specific configuration changes.

The application image itself is not rebuilt.

### Why?

Because rebuilding can produce a different artifact.

---

# 172. What are deployment strategies?

Common strategies include:

```text id="k9x4m2"
Rolling
Blue-Green
Canary
Recreate
```

### Rolling

Gradually replace old instances.

```text id="a7p5q1"
Old Old Old
 ↓
New Old Old
 ↓
New New Old
 ↓
New New New
```

### Blue-Green

Two environments:

```text id="w3n8r6"
Blue  → Current
Green → New
```

Then traffic switches to Green.

### Canary

Release to a small percentage first:

```text id="f2m7x9"
95% → Old
5%  → New
```

Monitor before increasing.

---

# 173. How would you implement zero-downtime deployment?

### Answer

I would combine:

* Multiple application replicas
* Rolling deployment
* Readiness probes
* Proper health checks
* Graceful shutdown
* Backward-compatible changes
* Appropriate load balancing

For Kubernetes:

```text id="r8k5v2"
Users
  ↓
Service
  ↓
Pod A
Pod B
Pod C
```

During update:

```text id="n6q3w7"
A old
B old
C new
```

then:

```text id="p9x4m1"
A new
B old
C new
```

then:

```text id="z5q8k2"
A new
B new
C new
```

Traffic should only reach pods that pass readiness checks.

---

# 174. What are deployment approvals?

### Answer

> Approvals provide a controlled checkpoint before a deployment proceeds to a protected environment.

Example:

```text id="q8m3r5"
Build
 ↓
DEV
 ↓
QA
 ↓
Production Approval
 ↓
PROD
```

For production, approval may be required from:

* Application owner
* Business owner
* Change manager
* Operations team

depending on the organization's process.

---

# 175. How do you prevent unauthorized production deployment?

### ⭐ Important

I would use multiple controls:

```text id="v4n8p2"
Protected Branch
      +
PR Approval
      +
Build Validation
      +
Environment Permissions
      +
Deployment Approval
      +
RBAC
      +
Audit Logs
```

Also restrict who can:

* Modify production pipeline
* Approve production deployment
* Modify service connections
* Access production secrets

### Senior-level answer

> Production security should not depend on a single approval checkbox. I prefer defense in depth across source control, pipeline permissions, environment controls, identity and Azure RBAC.

---

# 176. How do you handle pipeline failure?

### Interview Answer

I first identify which stage failed:

```text id="k7q2x4"
Build?
Test?
Security?
Artifact?
Deployment?
Infrastructure?
Application?
```

Then inspect:

```text id="r5m8p1"
Logs
Variables
Agent
Permissions
Dependencies
Recent changes
```

For deployment failures, I compare:

```text id="x3n6q9"
Last successful deployment
        vs
Current deployment
```

### Important

I don't immediately rerun a failed production deployment without understanding the cause.

---

# 177. Pipeline works on one agent but fails on another. Why?

### Possible reasons

* Missing software
* Different runtime version
* Environment variables
* Permissions
* Network access
* File system assumptions
* Cached dependencies
* Tool version
* Agent OS differences

### Strong answer

> I prefer pipelines to be reproducible and avoid relying on state left behind by previous builds.

For example:

```text id="q2v7m5"
Build
 ↓
Fresh environment
 ↓
Install known versions
 ↓
Build
```

### For self-hosted agents

Check:

```text id="p8k4x1"
Agent version
Installed tools
Permissions
Disk space
Network
Service status
```

---

# 178. How do you make Azure Pipelines reusable?

### Answer

Use:

* YAML templates
* Parameters
* Variable groups
* Shared task templates
* Centralized pipeline templates

Example:

```text id="m5r8q2"
templates/
│
├── build.yml
├── security.yml
├── docker.yml
└── deploy.yml
```

Application pipeline:

```yaml id="x9k3v7"
- template: templates/build.yml
- template: templates/security.yml
- template: templates/docker.yml
```

### Benefit

Instead of maintaining 50 slightly different pipelines, common logic can be standardized.

---

# 179. How do you implement rollback in a CI/CD pipeline?

### Answer

Rollback depends on the deployment model.

For Kubernetes:

```text id="e8m4q2"
Current
v2
 ↓
Problem
 ↓
Rollback
 ↓
v1
```

For containers:

```text id="h7p3n9"
Current:
myapp:a84f92c

Rollback:
myapp:7d92ab1
```

For infrastructure:

> Infrastructure rollback is more complicated than application rollback. I would first determine whether reverting the IaC configuration is safe because some infrastructure changes are destructive or irreversible.

### ⭐ Senior-level point

Don't say:

> "Rollback means run the previous pipeline."

Sometimes that's unsafe.

---

# 180. How would you design an enterprise Azure DevOps pipeline for AKS?

### ⭐⭐⭐⭐⭐ Most important question in this section

### Strong Interview Answer

> I would separate CI and CD. CI validates the source code, builds the application, runs tests and security checks, creates the Docker image and pushes an immutable image to ACR.
>
> CD then deploys that exact image to AKS through controlled environment stages. Lower environments can deploy automatically, while production has appropriate approvals and permissions.
>
> I would use managed identities or secure service connections, Key Vault for secrets, branch policies for source protection, reusable YAML templates for standardization and monitoring after deployment.

### Architecture

```text id="y7q4m8"
                    Azure Repos
                         |
                         ↓
                    Pull Request
                         |
              +----------+----------+
              |                     |
        Code Review           Build Validation
              |                     |
              +----------+----------+
                         |
                         ↓
                       CI
                         |
          +--------------+--------------+
          |              |              |
        Build           Test         Security
          |              |              |
          +--------------+--------------+
                         |
                         ↓
                    Docker Build
                         |
                         ↓
                     Image Scan
                         |
                         ↓
                        ACR
                         |
            +------------+------------+
            |            |            |
           DEV          QA           UAT
            |            |            |
            +------------+------------+
                         |
                    Production
                     Approval
                         |
                         ↓
                       AKS
                         |
                  +------+------+
                  |             |
               Service       Ingress
                  |             |
                  +------+------+
                         |
                         ↓
                       Users
```

---

# 🔥 Production Scenario: Pipeline Deploys Successfully but Application Is Down

This is a **very realistic senior interview question**.

Don't answer:

> "Rollback."

First investigate.

```text id="w6p2n8"
Deployment Successful
        ↓
Check Pods
        ↓
Check Readiness
        ↓
Check Service
        ↓
Check Ingress
        ↓
Check Application Logs
        ↓
Check Dependencies
        ↓
Check Metrics
```

If the new release is clearly responsible:

```text id="n4k7x3"
Confirm impact
     ↓
Rollback / Mitigate
     ↓
Restore service
     ↓
Root cause analysis
     ↓
Fix
     ↓
Controlled redeployment
```

### Strong interview statement

> **My first priority in a production incident is restoring service safely, while simultaneously preserving enough information to determine the root cause.**

---

# 🔥 Scenario: Developer Says "Pipeline Passed but Application Is Not Updated"

Check:

```text id="q8m5r2"
Correct commit?
      ↓
Correct build?
      ↓
Correct artifact?
      ↓
Correct image tag?
      ↓
Correct ACR image?
      ↓
Correct deployment?
      ↓
Correct namespace?
      ↓
Correct pod?
      ↓
Image actually updated?
```

For Kubernetes:

```bash id="f4x7n9"
kubectl get deployment
kubectl describe deployment <deployment>
kubectl get pods
```

Then verify the actual image:

```text id="p6r2m8"
Deployment
   ↓
Pod
   ↓
Container Image
   ↓
Image Tag / Digest
```

This is much better than simply rerunning the pipeline.

---

# 🔥 Scenario: Production Pipeline Takes 45 Minutes. How Do You Optimize It?

Look at:

```text id="k3q8v5"
Build Time
Test Time
Dependency Download
Docker Build
Image Push
Deployment
```

Potential improvements:

### Build

* Dependency caching
* Parallel jobs
* Incremental builds where appropriate

### Docker

* Layer caching
* Better Dockerfile ordering
* Multi-stage builds

### Pipeline

* Parallel independent tests
* Reusable templates
* Avoid unnecessary tasks

### Deployment

* Reduce unnecessary environment waits
* Optimize rollout configuration
* Use appropriate deployment strategy

### Important

Don't sacrifice security and testing just to reduce pipeline duration.

---

# 🎯 10 Azure DevOps Pipeline Questions You Must Master

Prioritize:

1. **CI/CD**
2. **YAML pipelines**
3. **Stages/jobs/steps**
4. **Agents**
5. **Service connections**
6. **Secrets / Key Vault**
7. **Artifacts**
8. **Build once, deploy many**
9. **Deployment strategies**
10. **Production pipeline architecture**

---

# 🧠 Senior-Level Pipeline Mental Model

For your interviews, remember:

```text id="t7x3m8"
                 SOURCE
                    |
                    ↓
                VALIDATE
                    |
                    ↓
                  BUILD
                    |
                    ↓
                  TEST
                    |
                    ↓
                 SECURE
                    |
                    ↓
                PACKAGE
                    |
                    ↓
              IMMUTABLE ARTIFACT
                    |
                    ↓
              PROMOTE
             /    |    \
           DEV    QA    UAT
                    |
                    ↓
                 APPROVAL
                    |
                    ↓
                   PROD
                    |
                    ↓
                MONITOR
                    |
                    ↓
              ROLLBACK/MITIGATE
              if necessary
```

### The 5 principles I want you to remember

**1. Build once.**

**2. Promote the same artifact.**

**3. Never hardcode secrets.**

**4. Production needs controlled access.**

**5. A successful deployment does not necessarily mean a healthy application.**

That last point is especially important in senior DevOps interviews. A pipeline can return **green** while the application is returning 503s, failing readiness probes, or unable to connect to its database.

---

**Next: Part 10 — Monitoring, Logging, Security & DevSecOps, Questions 181–205.**

Absolutely. This section is also **very important for 8 years overall / 5 years Azure DevOps experience**, because senior interviews often test how you handle **production incidents, monitoring, security, vulnerabilities and DevSecOps**, not just pipeline creation.

# Part 10 — Monitoring, Logging, Security & DevSecOps

## Questions 181–205 | Senior-Level Interview Answers

---

# 181. What is Azure Monitor?

### Interview Answer

> Azure Monitor is Microsoft's monitoring platform for collecting and analyzing telemetry from Azure resources, applications and infrastructure.

It can collect:

```text
Metrics
Logs
Traces
Alerts
Application telemetry
```

Conceptually:

```text
Azure Resources
      |
      ↓
Azure Monitor
      |
 +----+----+----+
 |    |    |    |
Logs Metrics Alerts Dashboards
```

---

# 182. What is Log Analytics Workspace?

### Answer

> Log Analytics Workspace is a central Azure service where log data from different Azure resources and services can be collected, queried and analyzed using Kusto Query Language, or KQL.

Example:

```text
AKS
App Service
VM
Azure Firewall
Application
   |
   ↓
Log Analytics Workspace
   |
   ↓
KQL
   |
   ↓
Analysis / Alerts / Dashboards
```

---

# 183. What is KQL?

### ⭐ Important for Azure DevOps/Cloud roles

KQL = **Kusto Query Language**.

It is used to query telemetry and log data in services such as Azure Monitor and Log Analytics.

Example:

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| summarize count() by ResourceGroup
```

Another example:

```kusto
ContainerLogV2
| where TimeGenerated > ago(30m)
| where LogMessage contains "error"
| project TimeGenerated, Computer, LogMessage
```

### Interview point

You don't need to memorize hundreds of queries, but you should be comfortable with:

```text
where
project
summarize
count
avg
max
min
sort
extend
join
```

---

# 184. What is Application Insights?

### Answer

> Application Insights is an application performance monitoring capability within Azure Monitor that helps collect application telemetry such as requests, dependencies, exceptions and performance information.

Architecture:

```text
Application
    |
    ↓
Application Insights
    |
 +-- Requests
 +-- Exceptions
 +-- Dependencies
 +-- Performance
 +-- Traces
```

It helps answer questions like:

* Which API is slow?
* Which requests are failing?
* Which dependency is causing latency?
* Which exceptions are occurring?

---

# 185. What is the difference between metrics and logs?

### ⭐ Common question

### Metrics

Numerical measurements over time.

Examples:

```text
CPU = 75%
Memory = 80%
Request count = 10,000
Latency = 250ms
```

### Logs

Detailed event records.

Example:

```text
2026-08-10 10:32
Payment API failed
Database timeout
```

### Simple distinction

```text
Metric
 ↓
"What is happening?"

Log
 ↓
"Why did it happen?"
```

In real troubleshooting, you normally use both.

---

# 186. How would you monitor an AKS cluster?

### ⭐⭐⭐ Important

I would monitor multiple layers.

### Cluster

```text
Node CPU
Node Memory
Node availability
Disk
Network
```

### Kubernetes

```text
Pod status
Pod restarts
Pending pods
Deployment health
Replica count
```

### Application

```text
Request rate
Error rate
Latency
Exceptions
Dependencies
```

### Business

```text
Orders
Transactions
Payments
Successful requests
```

Architecture:

```text
                    AKS
                     |
        +------------+------------+
        |            |            |
      Nodes         Pods      Kubernetes
        |            |            |
        +------------+------------+
                     |
                     ↓
               Azure Monitor
                     |
          +----------+----------+
          |                     |
    Log Analytics       Application Insights
          |                     |
          +----------+----------+
                     |
                  Alerts
```

---

# 187. What alerts would you configure for production AKS?

### Answer

I would avoid alerting only on CPU.

Examples:

### Infrastructure

```text
Node CPU
Node Memory
Disk
Node availability
```

### Kubernetes

```text
Pod restart rate
Pending pods
CrashLoopBackOff
Deployment unavailable replicas
```

### Application

```text
HTTP 5xx
Latency
Error rate
Dependency failures
```

### Business

```text
Transaction failures
Payment failures
Order processing failures
```

### Senior-level point

> Alerts should be actionable. If an alert fires constantly but nobody needs to take action, it becomes noise and eventually leads to alert fatigue.

---

# 188. What is alert fatigue?

### Answer

> Alert fatigue occurs when teams receive too many low-value or repetitive alerts, making it difficult to identify genuine incidents.

Bad approach:

```text
CPU > 60%
 ↓
Alert
```

This may generate unnecessary notifications.

Better approach:

```text
CPU high
+
Sustained duration
+
Application impact
 ↓
Alert
```

### Goal

```text
Less Noise
   +
High Signal
   =
Useful Alerts
```

---

# 189. How do you troubleshoot high CPU in production?

### ⭐⭐⭐ Scenario question

First determine scope:

```text
One pod?
One node?
Entire cluster?
Entire application?
```

Then:

```text
Metrics
 ↓
Identify workload
 ↓
Check pod/node
 ↓
Check recent deployment
 ↓
Check traffic
 ↓
Check application behavior
```

For Kubernetes:

```bash
kubectl top pods
kubectl top nodes
```

if metrics are available.

Then inspect:

```bash
kubectl describe pod <pod>
kubectl logs <pod>
```

### Possible causes

* Traffic spike
* Application bug
* Infinite loop
* Memory/GC pressure
* Bad query
* Recent deployment
* Insufficient CPU allocation

---

# 190. Production API latency suddenly increases. How do you troubleshoot?

### ⭐⭐⭐⭐⭐ Very important

I would follow the request path:

```text
User
 ↓
DNS
 ↓
Gateway/Ingress
 ↓
Application
 ↓
Database
 ↓
External Dependencies
```

Check:

```text
Request latency
Error rate
CPU
Memory
Database latency
Dependency latency
Recent deployment
Traffic volume
```

### Example

Application latency:

```text
100ms → 2 seconds
```

But CPU is normal.

Then I investigate:

```text
Application
   ↓
Database query latency
   ↓
Database
```

or external API dependencies.

### Senior answer

> I don't assume infrastructure CPU is the cause of application latency. I correlate application telemetry with infrastructure and dependency telemetry.

---

# 191. What is DevSecOps?

### Answer

> DevSecOps means integrating security into the software delivery lifecycle rather than treating security as a final step before production.

Traditional:

```text
Develop
 ↓
Build
 ↓
Deploy
 ↓
Security
```

DevSecOps:

```text
Plan
 ↓
Code
 ↓
Build
 ↓
Test
 ↓
Security
 ↓
Deploy
 ↓
Monitor
```

Security becomes continuous.

---

# 192. What security checks would you include in a CI/CD pipeline?

### ⭐⭐⭐ Important

I would consider:

### Source code

```text
SAST
Secret scanning
```

### Dependencies

```text
Dependency vulnerability scanning
Software composition analysis
```

### Container

```text
Image vulnerability scanning
Base image scanning
```

### Infrastructure

```text
IaC scanning
Terraform security scanning
Kubernetes manifest scanning
```

Architecture:

```text
Code
 ↓
SAST
 ↓
Dependency Scan
 ↓
Build
 ↓
Container Scan
 ↓
IaC Scan
 ↓
Deploy
```

---

# 193. What is SAST?

### Answer

SAST = **Static Application Security Testing**.

It analyzes source code or compiled representations without executing the application.

It can detect potential issues such as:

* SQL injection patterns
* Unsafe code patterns
* Hardcoded secrets
* Security weaknesses

Example flow:

```text
Source Code
    ↓
SAST
    ↓
Security Report
```

---

# 194. What is DAST?

### Answer

DAST = **Dynamic Application Security Testing**.

It tests an application while it is running.

Conceptually:

```text
Running Application
       ↓
DAST Scanner
       ↓
Security Findings
```

### SAST vs DAST

| SAST                    | DAST                      |
| ----------------------- | ------------------------- |
| Tests source/code       | Tests running application |
| Earlier in SDLC         | Later in SDLC             |
| White-box style         | Black-box style           |
| Finds code-level issues | Finds runtime/web issues  |

---

# 195. How do you manage vulnerabilities found in a Docker image?

### Scenario

Suppose:

```text
Image Scan
 ↓
Critical vulnerability
```

I would:

1. Identify affected package.
2. Determine whether it is actually exploitable.
3. Check for a fixed version.
4. Update the dependency/base image.
5. Rebuild.
6. Rescan.
7. Promote only if it meets the organization's security policy.

Architecture:

```text
Image
 ↓
Scan
 ↓
Critical Finding
 ↓
Fix
 ↓
Rebuild
 ↓
Rescan
 ↓
ACR
```

### Important

Don't simply suppress every vulnerability to make the pipeline green.

---

# 196. What is the principle of least privilege?

### ⭐ Important

> Give an identity only the permissions required to perform its job and no more.

Bad:

```text
Pipeline
 ↓
Subscription Owner
```

Better:

```text
Pipeline
 ↓
Specific Identity
 ↓
Required Resource Permissions
```

Example:

A pipeline that only needs to push images to ACR shouldn't automatically receive broad subscription-wide administrative permissions.

---

# 197. Managed Identity vs Service Principal?

### Answer

### Managed Identity

Azure-managed identity associated with an Azure resource.

The application can authenticate to supported Azure services without storing credentials.

Example:

```text
AKS Workload
    ↓
Managed Identity
    ↓
Key Vault
```

### Service Principal

An application identity in Microsoft Entra ID commonly used for automation and application authentication.

### Senior answer

> When the workload runs on Azure and managed identity is supported by the architecture, I generally prefer managed identity because it reduces credential management.

---

# 198. How do you securely access Azure Key Vault from AKS?

### Answer

A common architecture is:

```text
AKS Workload
      ↓
Workload Identity
      ↓
Microsoft Entra ID
      ↓
Azure Key Vault
      ↓
Secret
```

The application/workload gets identity-based access rather than storing a long-lived client secret inside the container.

### Important

Access should be limited to the required secrets.

Don't give an application unrestricted Key Vault access.

---

# 199. How do you protect secrets in Kubernetes?

### Answer

I would avoid putting secrets directly into:

```text
Dockerfile
Git repository
Pipeline YAML
Application source code
```

For AKS, a stronger enterprise architecture can be:

```text
Azure Key Vault
       ↓
Workload Identity / Secret integration
       ↓
AKS
       ↓
Application
```

Also:

* Restrict RBAC
* Encrypt data appropriately
* Rotate secrets
* Audit access
* Avoid logging secret values

---

# 200. What is RBAC?

### Answer

RBAC = **Role-Based Access Control**.

It controls what identities can do on resources.

Example:

```text
Developer
 ↓
Read application resources

DevOps
 ↓
Deploy application

Security
 ↓
Security configuration

Admin
 ↓
Broader management
```

### Azure example

```text
User
 ↓
Microsoft Entra ID
 ↓
Azure RBAC
 ↓
Resource
```

### Kubernetes also has RBAC

```text
User/ServiceAccount
        ↓
Role / ClusterRole
        ↓
RoleBinding
        ↓
Kubernetes Resources
```

---

# 201. What is network security in AKS?

### Answer

I would consider multiple layers:

```text
Internet
   ↓
WAF / Gateway
   ↓
Azure Network
   ↓
AKS
   ↓
Network Policies
   ↓
Pods
```

Controls may include:

* NSGs where applicable
* Azure Firewall
* WAF
* Private endpoints
* Network policies
* Private AKS architecture
* Restricted outbound access
* Ingress controls

### Senior answer

> Network security should be layered. I wouldn't rely on a single firewall rule to protect an AKS workload.

---

# 202. What is a private AKS cluster?

### Answer

> In a private AKS architecture, the Kubernetes API server endpoint is accessed through private networking rather than exposing the API server publicly in the normal way.

Conceptually:

```text
Corporate Network
       |
 VPN / ExpressRoute
       |
       ↓
Private AKS API
       |
       ↓
AKS Cluster
```

### Benefits

* Reduced public exposure
* Better network isolation
* Enterprise security alignment

### Consideration

The build/deployment infrastructure must have appropriate network connectivity to the private cluster.

---

# 203. How would you respond to a production security incident?

### ⭐⭐⭐⭐⭐ Very important

I would follow the organization's incident response process.

High-level approach:

```text
Detect
 ↓
Validate
 ↓
Contain
 ↓
Investigate
 ↓
Eradicate
 ↓
Recover
 ↓
Monitor
 ↓
Post-Incident Review
```

### Example

If a compromised credential is suspected:

```text
Identify credential
       ↓
Disable/rotate credential
       ↓
Assess usage
       ↓
Review logs
       ↓
Identify affected resources
       ↓
Contain impact
       ↓
Restore secure state
```

### Important

Don't delete evidence or randomly change resources before understanding the incident.

---

# 204. What is a good production monitoring strategy?

### ⭐⭐⭐⭐⭐ Senior-level question

I would use four layers.

### 1. Infrastructure

```text
CPU
Memory
Disk
Network
Nodes
```

### 2. Platform

```text
AKS
Pods
Deployments
Services
Ingress
```

### 3. Application

```text
Requests
Latency
Errors
Exceptions
Dependencies
```

### 4. Business

```text
Transactions
Orders
Payments
Successful operations
```

Architecture:

```text
              Production
                  |
      +-----------+-----------+
      |           |           |
Infrastructure Platform   Application
      |           |           |
      +-----------+-----------+
                  |
                  ↓
            Azure Monitor
                  |
        +---------+---------+
        |                   |
      Logs                Metrics
        |                   |
        +---------+---------+
                  |
                Alerts
                  |
                  ↓
               Incident
```

---

# 205. Explain your complete DevSecOps strategy for Azure DevOps + AKS.

### ⭐⭐⭐⭐⭐⭐⭐ Most important question

This is the type of question where you can demonstrate that you're a **senior engineer rather than someone who only knows individual tools**.

### Strong Interview Answer

> I would integrate security across the complete software delivery lifecycle. At the source level, I would use branch policies, pull-request reviews, secret scanning and static analysis. During CI, I would perform dependency and security scanning, build the Docker image and scan the image before pushing it to ACR.
>
> For deployment, I would use secure service connections or workload identities, avoid hardcoded credentials, retrieve secrets from Key Vault and enforce RBAC and environment approvals.
>
> In AKS, I would apply least privilege, network controls, workload identity, image security and appropriate pod security controls. After deployment, I would use Azure Monitor, Log Analytics and Application Insights to monitor infrastructure and application health and create actionable alerts.

### Complete architecture

```text
                         DEVELOPER
                             |
                             ↓
                       Azure Repos
                             |
                             ↓
                        Pull Request
                             |
                    +--------+--------+
                    |                 |
               Code Review       Branch Policy
                    |                 |
                    +--------+--------+
                             |
                             ↓
                            CI
                             |
             +---------------+---------------+
             |               |               |
            SAST        Dependency Scan   Secret Scan
             |               |               |
             +---------------+---------------+
                             |
                             ↓
                       Build Application
                             |
                             ↓
                       Docker Build
                             |
                             ↓
                        Image Scan
                             |
                             ↓
                            ACR
                             |
                             ↓
                    Controlled Promotion
                             |
                +------------+------------+
                |            |            |
               DEV          QA          UAT
                |            |            |
                +------------+------------+
                             |
                       PROD APPROVAL
                             |
                             ↓
                            AKS
                             |
              +--------------+--------------+
              |              |              |
          Workload       Network          RBAC
          Identity       Security
              |              |              |
              +--------------+--------------+
                             |
                             ↓
                        Key Vault
                             |
                             ↓
                        Application
                             |
                             ↓
                    Azure Monitor
                             |
                 +-----------+-----------+
                 |                       |
             Log Analytics       Application Insights
                 |                       |
                 +-----------+-----------+
                             |
                           Alerts
                             |
                             ↓
                        Operations
```

---

# 🔥 Senior Scenario: "Production is down. What do you check first?"

This is one of the questions I would **definitely practice aloud**.

Don't start listing 20 tools.

Start with **impact and scope**:

```text
1. Is the application completely down?
2. Which users/environments are affected?
3. When did it start?
4. Was there a recent deployment/change?
5. What do monitoring/alerts show?
```

Then:

```text
DNS
 ↓
Gateway / Ingress
 ↓
Service
 ↓
Pods
 ↓
Application
 ↓
Dependencies
 ↓
Database / External Services
```

If there was a recent deployment:

```text
Recent Change
      ↓
Is it causing impact?
      ↓
Mitigate
      ↓
Rollback if appropriate
      ↓
Restore service
      ↓
Root Cause Analysis
```

### Strong senior statement

> **During a production incident, I prioritize customer impact and service restoration first, then perform root-cause analysis and preventive actions.**

---

# 🔥 Scenario: Security Scan Fails the Pipeline

Suppose the pipeline reports:

```text
CRITICAL vulnerability
```

Don't say:

> "I'll ignore it."

Instead:

```text
Identify vulnerability
       ↓
Affected component?
       ↓
Fixed version available?
       ↓
Upgrade dependency/base image
       ↓
Rebuild
       ↓
Rescan
       ↓
Pass security gate
       ↓
Continue deployment
```

If there's no fix:

```text
No Fix Available
       ↓
Risk Assessment
       ↓
Security Exception
       ↓
Compensating Controls
       ↓
Documented Approval
```

---

# 🔥 Scenario: Someone Accidentally Exposed a Secret in Git

Your response should be:

```text
1. Assume secret is compromised
2. Revoke/rotate it immediately
3. Determine where it was exposed
4. Check access/audit logs
5. Remove it from active code/history where appropriate
6. Replace with Key Vault/secure secret mechanism
7. Scan repository for similar secrets
8. Add preventive controls
```

### Important

Deleting the line from the latest commit **doesn't necessarily mean the secret is no longer exposed** if it exists in Git history or other systems.

---

# 🎯 10 Monitoring & DevSecOps Questions You Must Master

Prioritize:

1. **Azure Monitor**
2. **Log Analytics**
3. **KQL**
4. **Application Insights**
5. **AKS monitoring**
6. **DevSecOps**
7. **SAST/DAST**
8. **Key Vault + Workload Identity**
9. **RBAC / Least Privilege**
10. **Production incident response**

---

# 🧠 Senior-Level Mental Model

For your interviews, remember this:

```text
                 SECURE
                   |
                   ↓
CODE → BUILD → TEST → SCAN → PACKAGE
                   |
                   ↓
                 DEPLOY
                   |
                   ↓
                  AKS
                   |
                   ↓
                MONITOR
                   |
                   ↓
                 ALERT
                   |
                   ↓
              RESPOND
                   |
                   ↓
             IMPROVE
```

The key difference between a **mid-level DevOps answer** and a **senior DevOps answer** is that you should connect:

**Security + Automation + Reliability + Monitoring + Incident Response**

rather than answering each tool independently.

---

## ⭐ One answer you should memorize for EY/TCS/Coforge

If they ask:

> **"As a senior Azure DevOps engineer, how do you ensure a production application is secure and reliable?"**

Your answer can be:

> **"I focus on security and reliability throughout the complete lifecycle. I start with source-control policies and code scanning, then use automated testing, dependency and container vulnerability scanning in CI. I build immutable artifacts and promote the same artifact across environments. For AKS, I use least-privilege RBAC, workload identity, Key Vault integration, network controls and appropriate health probes. After deployment, I monitor infrastructure, Kubernetes and application telemetry using Azure Monitor, Log Analytics and Application Insights, with actionable alerts. For production incidents, I prioritize service restoration, then perform root-cause analysis and implement preventive improvements."**

That answer demonstrates **architecture thinking**, not just tool knowledge.

Absolutely. Let's finish the remaining **32 questions (206–237)** so you have the complete preparation set.

# Part 11 — Advanced Azure, Terraform, Production Scenarios & Senior-Level Questions

## Questions 206–237

---

# 206. What is Infrastructure as Code (IaC)?

### Answer

> Infrastructure as Code means defining and managing infrastructure through code instead of manually creating resources through a portal.

Examples:

```text
Terraform
Bicep
ARM Templates
Ansible
```

Instead of:

```text
Portal → Create VM → Configure Network → Create Storage
```

we define:

```text
Code
 ↓
Plan
 ↓
Apply
 ↓
Infrastructure
```

### Benefits

* Repeatability
* Version control
* Automation
* Consistency
* Reviewability
* Disaster recovery

---

# 207. Why do you prefer Terraform over ARM templates?

### Answer

> Terraform provides a declarative, provider-based approach and works across multiple cloud platforms and services. It also has a mature module ecosystem and a state-management model that works well for infrastructure automation.

However, I wouldn't say Terraform is always better.

For an Azure-only organization, **Bicep** can also be an excellent choice because it integrates closely with Azure Resource Manager.

### Senior answer

> I choose based on organizational standards, cloud strategy, team expertise and the resources that need to be managed.

---

# 208. What is Terraform state?

### ⭐⭐⭐ Important

> Terraform state records the relationship between Terraform configuration and the real infrastructure Terraform manages.

Conceptually:

```text
Terraform Code
      |
      ↓
Terraform State
      |
      ↓
Azure Resources
```

Example:

```text
main.tf
terraform.tfstate
Azure Resources
```

Terraform uses state to determine what needs to be created, changed or destroyed.

---

# 209. Why should Terraform state be stored remotely?

### Answer

For a team environment, local state is not ideal.

A common Azure architecture is:

```text
Azure Storage Account
        |
        ↓
Terraform State
        |
 +------+------+
 |             |
DevOps        DevOps
Engineer      Engineer
```

Benefits:

* Centralized state
* Team collaboration
* State locking where supported/configured
* Better durability
* Access control
* Recovery

### Important

The state file can contain sensitive information, so it must be protected.

---

# 210. What is Terraform plan vs apply?

### `terraform plan`

Shows what Terraform intends to change.

```text
Configuration
      ↓
terraform plan
      ↓
Proposed Changes
```

### `terraform apply`

Actually applies the changes.

```text
Plan
 ↓
Apply
 ↓
Azure Infrastructure
```

### Senior approach

I prefer:

```text
Pull Request
 ↓
terraform fmt
 ↓
terraform validate
 ↓
terraform plan
 ↓
Review
 ↓
Approval
 ↓
terraform apply
```

---

# 211. What is Terraform drift?

### ⭐ Important

> Drift occurs when infrastructure is changed outside Terraform and the real environment no longer matches Terraform's configuration/state expectations.

Example:

```text
Terraform
CPU = 2
```

Someone manually changes Azure:

```text
CPU = 4
```

Now:

```text
Terraform Configuration
        ≠
Actual Infrastructure
```

### Detection

```bash
terraform plan
```

Terraform can identify differences between the desired configuration/state and infrastructure.

### Best practice

Avoid manual production changes where possible and manage infrastructure through IaC.

---

# 212. How do you structure Terraform for multiple environments?

### Common approach

```text
terraform/
│
├── modules/
│   ├── network/
│   ├── aks/
│   └── storage/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   ├── uat/
│   └── prod/
```

Each environment can have different configuration while reusing common modules.

Conceptually:

```text
                 Modules
                   |
        +----------+----------+
        |          |          |
       DEV        QA         PROD
```

### Important

Avoid copying the entire Terraform codebase for every environment.

---

# 213. What is a Terraform module?

### Answer

> A Terraform module is a reusable collection of Terraform resources and configuration.

Example:

```text
modules/
   |
   +-- aks/
   +-- networking/
   +-- keyvault/
```

Then:

```hcl
module "aks" {
  source = "../../modules/aks"
}
```

### Benefits

* Reusability
* Standardization
* Easier maintenance
* Reduced duplication

---

# 214. How would you implement Terraform through Azure DevOps?

### ⭐⭐⭐⭐⭐ Important

A typical pipeline:

```text
Git
 ↓
Pull Request
 ↓
terraform fmt
 ↓
terraform validate
 ↓
terraform plan
 ↓
Review
 ↓
Approval
 ↓
terraform apply
```

Example:

```yaml
steps:
- script: terraform init
- script: terraform validate
- script: terraform plan
- script: terraform apply -auto-approve
```

For production, I would **not blindly use `-auto-approve`** without an appropriate approval/control model.

### Strong answer

> I separate plan and apply, publish the plan as an artifact where appropriate, require review/approval for production, use remote state and authenticate securely using Azure identity mechanisms.

---

# 215. What is Azure Virtual Network?

### Answer

> Azure Virtual Network, or VNet, provides private networking for Azure resources.

Conceptually:

```text
Azure VNet
 |
 +-- Subnet 1
 |     |
 |    VM
 |
 +-- Subnet 2
 |     |
 |    AKS
 |
 +-- Subnet 3
       |
      Private Endpoint
```

It provides:

* IP addressing
* Subnets
* Routing
* Network security
* Connectivity to other networks

---

# 216. What is an NSG?

### Answer

NSG = **Network Security Group**.

It controls network traffic using rules.

Example:

```text
Internet
   |
   ↓
NSG
   |
   +-- Allow HTTPS
   +-- Deny unwanted traffic
```

Rules can control traffic based on:

* Source
* Destination
* Port
* Protocol
* Direction

### Important

NSG is not the same as Azure Firewall.

---

# 217. Azure Firewall vs NSG?

| NSG                            | Azure Firewall                   |
| ------------------------------ | -------------------------------- |
| Network-level filtering        | Managed firewall service         |
| Usually subnet/NIC association | Centralized network security     |
| Basic allow/deny rules         | More advanced filtering          |
| Lower-level control            | Enterprise firewall capabilities |

### Senior answer

> NSGs are useful for controlling traffic at subnet/NIC boundaries, while Azure Firewall can provide centralized network security and more advanced traffic inspection and policy capabilities.

---

# 218. What is a private endpoint?

### Answer

> A private endpoint provides private network connectivity from a VNet to an Azure service using a private IP address.

Example:

```text
AKS
 |
VNet
 |
Private Endpoint
 |
Azure Key Vault
```

Instead of:

```text
AKS → Public Internet → Key Vault
```

you can have:

```text
AKS → Private Network → Key Vault
```

This can significantly reduce public exposure.

---

# 219. What is Azure Load Balancer vs Application Gateway?

### Azure Load Balancer

Layer 4 load balancing.

```text
TCP / UDP
```

### Application Gateway

Layer 7 application traffic management.

```text
HTTP
HTTPS
Host
Path
TLS
```

Conceptually:

```text
Load Balancer
     ↓
L4
     ↓
TCP/UDP
```

versus:

```text
Application Gateway
     ↓
L7
     ↓
HTTP/HTTPS
```

---

# 220. What is Azure Front Door?

### Answer

> Azure Front Door is a global application delivery service that can provide global HTTP/HTTPS routing, acceleration, health-based routing and WAF capabilities.

Architecture:

```text
User
  |
  ↓
Azure Front Door
  |
  +---- Region 1
  |
  +---- Region 2
  |
  +---- Region 3
```

It is useful for globally distributed applications.

---

# 221. How would you design a highly available application on Azure?

### ⭐⭐⭐⭐⭐ Important

I would avoid single points of failure.

Example:

```text
                 Users
                   |
                   ↓
              Front Door
                   |
             +-----+-----+
             |           |
          Region 1    Region 2
             |           |
            AKS         AKS
             |           |
          Database / Data Layer
```

Within each region:

```text
Multiple Nodes
     ↓
Multiple Pods
     ↓
Load Balancing
```

Also consider:

* Availability zones
* Zone-redundant services
* Database HA
* Backup
* Disaster recovery
* Monitoring
* Automated deployment

---

# 222. What is RTO and RPO?

### ⭐ Important

### RTO — Recovery Time Objective

How quickly the service needs to be restored.

Example:

```text
RTO = 1 hour
```

Means the recovery target is within one hour.

### RPO — Recovery Point Objective

How much data loss is acceptable.

Example:

```text
RPO = 15 minutes
```

Means the organization can tolerate losing up to approximately 15 minutes of data, depending on the recovery design.

### Simple memory trick

```text
RTO = How fast?
RPO = How much data?
```

---

# 223. What is Disaster Recovery?

### Answer

> Disaster recovery is the strategy and technical capability for restoring services after a major failure.

Example:

```text
Primary Region
      |
      X
   Failure
      |
      ↓
Secondary Region
      |
      ↓
Application Recovery
```

It can involve:

* Backups
* Replication
* Secondary region
* Infrastructure as Code
* Database recovery
* DNS/traffic failover
* Runbooks
* DR testing

### Senior point

> A DR design isn't complete until it has been tested.

---

# 224. How would you handle a production deployment failure?

### ⭐⭐⭐⭐⭐

My approach:

```text
Detect
 ↓
Assess Impact
 ↓
Stop Further Change
 ↓
Identify Cause
 ↓
Mitigate
 ↓
Rollback if Appropriate
 ↓
Validate Service
 ↓
Root Cause Analysis
 ↓
Prevent Recurrence
```

I would check:

```text
Deployment
Pods
Logs
Metrics
Dependencies
Recent changes
```

### Important

The first priority is:

> **Restore service safely.**

Root-cause analysis follows once the immediate impact is controlled.

---

# 225. How do you perform root cause analysis?

### Answer

I avoid simply identifying the person or last change.

I investigate:

```text
What happened?
When did it happen?
What changed?
Why wasn't it detected?
Why wasn't it prevented?
What was the customer impact?
```

Then:

```text
Immediate Fix
     ↓
Root Cause
     ↓
Corrective Action
     ↓
Preventive Action
```

Example:

```text
Application crashed
       ↓
Memory leak
       ↓
No memory alert
       ↓
Monitoring gap
       ↓
Add alert + fix application
```

---

# 226. What is Blue-Green deployment?

### Answer

Two production-like environments:

```text
Blue
 ↓
Current Production

Green
 ↓
New Version
```

After validation:

```text
Traffic
 ↓
Green
```

If there is a problem:

```text
Traffic
 ↓
Blue
```

### Benefits

* Fast rollback
* Reduced deployment risk
* Easy validation

### Challenge

It may require additional infrastructure capacity.

---

# 227. What is Canary deployment?

### Answer

> Canary deployment releases a new version to a small percentage of traffic before gradually increasing the rollout.

Example:

```text
100% traffic
     |
     ↓
95% Old
5% New
     |
     ↓
80% Old
20% New
     |
     ↓
50% Old
50% New
     |
     ↓
100% New
```

Monitor:

```text
Error rate
Latency
CPU
Business metrics
```

If the canary performs badly:

```text
Stop rollout
 ↓
Route traffic back
```

---

# 228. How do you reduce deployment risk?

### Answer

I would use:

```text
Small releases
+
Automated testing
+
Security scanning
+
Immutable artifacts
+
Approval gates
+
Canary/rolling deployment
+
Health checks
+
Monitoring
+
Rollback strategy
```

### Senior principle

> The safest deployment is not necessarily the one with the most manual approvals; it is the one with strong automated validation and controlled failure boundaries.

---

# 229. How do you handle database changes during deployments?

### ⭐⭐⭐ Important scenario

This is often overlooked.

Suppose version 1 uses:

```text
column A
```

Version 2 needs:

```text
column B
```

If you immediately remove A, rollback may fail.

I prefer backward-compatible migrations:

```text
Version 1
   ↓
Add new structure
   ↓
Deploy application supporting both
   ↓
Migrate data
   ↓
Switch application
   ↓
Remove old structure later
```

This is often called an **expand-and-contract** approach.

---

# 230. What is your approach to production secrets rotation?

### Answer

I prefer automated rotation where supported.

Architecture:

```text
Secret Store
     |
     ↓
Rotation
     |
     ↓
Application
```

Process:

```text
Generate New Secret
       ↓
Update Secret Store
       ↓
Application Picks Up New Value
       ↓
Validate
       ↓
Revoke Old Secret
```

### Important

Don't rotate a credential blindly without considering applications that still depend on the old value.

---

# 231. How do you improve the reliability of a DevOps platform?

### Answer

I would focus on:

### Pipeline reliability

```text
Reusable templates
Versioned tooling
Reliable agents
Caching
Clear logs
```

### Deployment reliability

```text
Immutable artifacts
Automated validation
Health checks
Rollback
```

### Infrastructure

```text
IaC
HA
Backup
DR
Monitoring
```

### Security

```text
Least privilege
Secret management
Scanning
RBAC
```

---

# 232. How do you manage multiple Azure DevOps projects/teams?

### Answer

I would standardize common practices.

```text
                    Organization
                         |
          +--------------+--------------+
          |              |              |
       Project A      Project B      Project C
          |              |              |
       Pipeline        Pipeline        Pipeline
          |              |              |
          +--------------+--------------+
                         |
                  Shared Templates
```

I would establish:

* Naming standards
* Branch policies
* Pipeline templates
* Security standards
* Service connection standards
* Environment approvals
* Monitoring standards

### Benefit

Teams get autonomy without creating completely different DevOps practices everywhere.

---

# 233. How do you mentor junior DevOps engineers?

### Answer

I don't just give them commands to execute.

I explain:

```text
Why
 ↓
How
 ↓
What can fail
 ↓
How to troubleshoot
```

For example, instead of:

> "Run this kubectl command."

I explain:

> "First identify whether the problem is scheduling, networking or application health, then use the appropriate Kubernetes command."

I also encourage:

* Documentation
* Code reviews
* Incident learning
* Automation
* Knowledge sharing

---

# 234. How do you handle disagreement with a developer?

### Answer

> I focus on technical facts and the shared objective rather than making it personal.

Example:

```text
Developer:
"Deployment is fine."

DevOps:
"Let's check metrics, logs and deployment history."
```

Then:

```text
Evidence
 ↓
Discussion
 ↓
Decision
```

### Strong answer

> If there is still disagreement, I involve the appropriate technical owner and use measurable evidence to reach a decision.

---

# 235. Tell me about a challenging DevOps incident you handled.

### ⭐⭐⭐⭐⭐ Very likely behavioral question

Use the **STAR** format.

```text
S — Situation
T — Task
A — Action
R — Result
```

### Example structure

> **Situation:** A production application started returning a high number of 5xx errors shortly after deployment.
>
> **Task:** I was responsible for identifying the issue and restoring service.
>
> **Action:** I checked the deployment history, Kubernetes pod status, readiness probes, application logs and monitoring metrics. I identified that the new version was failing to connect to a required dependency. I rolled back to the last known-good version, restored service, and then worked with the development team to fix the configuration issue. We subsequently added automated validation to detect the problem before production deployment.
>
> **Result:** Service was restored quickly, and the additional validation reduced the chance of the same configuration issue reaching production again.

### Important

For your real interview, replace this with **your actual incident**. Don't claim an incident you didn't experience.

---

# 236. Why should we hire you as a Senior Azure DevOps Engineer?

### ⭐⭐⭐⭐⭐ Very important

For your experience level, avoid saying only:

> "I know Azure DevOps, Docker and Kubernetes."

A stronger answer:

> **"I bring a combination of hands-on Azure DevOps experience, cloud infrastructure knowledge and production troubleshooting. My experience includes CI/CD automation, Azure infrastructure, Docker, Kubernetes/AKS, Terraform, monitoring and security. At the senior level, I focus not only on implementing pipelines but also on making deployments reliable, secure and repeatable. I also understand production troubleshooting, incident response and collaboration with development and infrastructure teams."**

Then add **one or two real achievements from your career**.

For example:

```text
Reduced deployment time from X → Y
Automated X manual processes
Managed X applications
Reduced deployment failures by X%
Migrated workloads from X → Azure
Implemented AKS/Terraform
```

Use your actual numbers.

---

# 237. Explain your overall Azure DevOps architecture.

### ⭐⭐⭐⭐⭐⭐⭐ Final question

This is the **one architecture answer I strongly recommend practicing aloud**.

### Interview Answer

> **"My typical architecture starts with source control and pull-request-based development. Azure DevOps pipelines perform build, testing, code-quality and security validation. For containerized applications, the pipeline builds a Docker image, scans it and pushes an immutable image to Azure Container Registry.**
>
> **For infrastructure, I use Terraform or the organization's approved IaC tooling and keep infrastructure changes version-controlled and reviewed.**
>
> **For deployment, I use controlled CI/CD stages to promote the same artifact through environments such as DEV, QA, UAT and production. For AKS workloads, Kubernetes deployments, services, ingress and autoscaling are managed through the deployment process. Secrets are managed through Key Vault and identity-based access wherever possible.**
>
> **For production operations, I use Azure Monitor, Log Analytics and Application Insights for infrastructure and application monitoring. Alerts are configured for actionable conditions, and production deployments have appropriate approval, rollback and incident-response processes."**

### Architecture

```text id="m5q9x2"
                         DEVELOPERS
                             |
                             ↓
                       Azure Repos
                             |
                             ↓
                        Pull Request
                             |
                    Branch Policies
                             |
                             ↓
                         CI Pipeline
                             |
        +--------------------+--------------------+
        |                    |                    |
      Build                Test               Security
        |                    |                    |
        +--------------------+--------------------+
                             |
                             ↓
                       Docker Build
                             |
                             ↓
                       Image Scanning
                             |
                             ↓
                            ACR
                             |
                             ↓
                    CD / Release Pipeline
                             |
              +--------------+--------------+
              |              |              |
             DEV            QA             UAT
              |              |              |
              +--------------+--------------+
                             |
                    Production Approval
                             |
                             ↓
                            AKS
                             |
              +--------------+--------------+
              |              |              |
         Deployment       Service        Ingress
              |              |              |
              +--------------+--------------+
                             |
                             ↓
                       Application
                             |
              +--------------+--------------+
              |                             |
          Key Vault                    Dependencies
              |
        Workload Identity
              |
              ↓
        Secure Configuration

                             ↓
                       Azure Monitor
                             |
              +--------------+--------------+
              |              |              |
        Log Analytics   App Insights     Metrics
              |              |              |
              +--------------+--------------+
                             |
                             ↓
                           Alerts
                             |
                             ↓
                     Incident Response
                             |
                             ↓
                       RCA / Improvement
```

---

# 🎯 Final 32 — What You Must Really Remember

You don't need to memorize every sentence of Questions 206–237.

For senior interviews, remember these **core concepts**:

| Area        | Must Know                               |
| ----------- | --------------------------------------- |
| Terraform   | State, modules, plan/apply, drift       |
| IaC         | Automation + repeatability              |
| Networking  | VNet, NSG, Firewall, Private Endpoint   |
| Azure       | Load Balancer, App Gateway, Front Door  |
| HA          | Zones, regions, redundancy              |
| DR          | RTO + RPO                               |
| Deployment  | Rolling, Blue-Green, Canary             |
| Database    | Backward-compatible migrations          |
| Security    | Least privilege + identity              |
| Secrets     | Key Vault + rotation                    |
| Production  | Incident response + RCA                 |
| Leadership  | Mentoring + conflict resolution         |
| Senior role | Architecture + reliability + automation |

---

# 🏆 Your Complete Preparation Set

You now have the full **237-question preparation sequence**:

```text
1–110
Azure + DevOps + Git + Terraform/IaC + Core Concepts
                ↓
111–130
Docker & Containers
                ↓
131–155
Kubernetes & AKS
                ↓
156–180
Azure DevOps CI/CD
                ↓
181–205
Monitoring + Logging + Security + DevSecOps
                ↓
206–237
Advanced Azure + Terraform + Networking
+ Production Scenarios + Architecture + Leadership
```

### For EY / TCS / Coforge, I would now stop adding more theory.

The next important step is **mock interview preparation**.

You should practice answering the questions **without looking at these notes**, especially the scenario questions. The interviewer is likely to interrupt with follow-ups such as:

> "Why?"

> "How did you implement it?"

> "What was the problem?"

> "What did you do when it failed?"

> "Show me the YAML."

> "How did you troubleshoot it?"

> "What would you do differently?"

Those follow-ups are where an **8-year candidate is differentiated from a 3–4 year candidate**.
