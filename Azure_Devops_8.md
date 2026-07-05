# Senior DevOps Engineer Interview Answers

## 1. Can you explain how you deploy applications on Kubernetes?

**Answer:**

Yes. In my current project, the complete deployment process is automated through CI/CD pipelines.

The workflow is:

- Developer raises a Pull Request.
- After approval, the CI pipeline builds the application.
- Docker image is created and pushed to **Azure Container Registry (ACR)**.
- Image is scanned using security tools (Trivy/Defender/Snyk depending on the organization).
- CD pipeline updates the Kubernetes manifests or Helm chart image tag.
- Deployment is performed to **Azure Kubernetes Service (AKS)** using Helm.
- Kubernetes performs a **Rolling Update** with zero or minimal downtime.
- Health checks (Readiness & Liveness Probes) ensure only healthy pods receive traffic.
- Monitoring is done through **Azure Monitor, Prometheus, and Grafana**.
- If deployment fails, Helm rollback or pipeline rollback is triggered.

**Tools Used**
- Azure DevOps / GitHub Actions
- AKS
- Helm
- ACR
- kubectl
- Azure Monitor
- Prometheus
- Grafana

---

# 2. Have you implemented a Blue-Green deployment strategy? If yes, explain the process.

**Answer:**

Yes.

I have implemented Blue-Green deployment for production workloads to achieve zero downtime and quick rollback.

The process is:

1. Current production environment is **Blue**.
2. Deploy the new version into the **Green** environment.
3. Verify:
   - Application health
   - Database connectivity
   - API responses
   - Smoke testing
4. After successful validation, update the Kubernetes Service or Ingress to redirect traffic from Blue to Green.
5. Monitor production metrics.
6. If any issue occurs, immediately switch traffic back to Blue.
7. Once Green is stable, Blue becomes the standby environment for the next release.

**Benefits**

- Zero downtime
- Instant rollback
- Safe production deployment
- Easy testing before traffic switch

---

# 3. Was the deployment performed using Terraform or manually?

**Answer:**

Infrastructure provisioning is fully automated using **Terraform**.

Terraform provisions:

- Azure Resource Groups
- Virtual Networks
- Subnets
- AKS Clusters
- Azure Container Registry
- Key Vault
- Managed Identity
- Storage Accounts
- Load Balancers
- Azure SQL
- Monitoring resources

Application deployment is handled separately through CI/CD pipelines using Helm.

Manual changes in production are strictly avoided to prevent configuration drift.

---

# 4. Where do you maintain the Terraform state file?

**Answer:**

We use a **remote backend**.

In Azure, the Terraform state file is stored in an **Azure Storage Account** inside a Blob Container.

Example:

- Storage Account
- Blob Container
- tfstate file

Advantages:

- Centralized state management
- Team collaboration
- Version history
- Secure access through RBAC
- Backup support

Example backend:

```terraform
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform"
    storage_account_name = "tfstateprod001"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

---

# 5. How do you implement the Terraform state locking mechanism?

**Answer:**

Terraform automatically implements state locking when using the Azure Storage backend.

When an engineer runs:

```bash
terraform apply
```

Terraform acquires a **Blob Lease** on the state file.

While the lock exists:

- No other user can execute another Terraform apply.
- Other executions fail with a state lock error.

Once the operation completes successfully, the lock is released automatically.

If a process crashes unexpectedly, we can safely remove the lock using:

```bash
terraform force-unlock <LOCK_ID>
```

This prevents state corruption.

---

# 6. How do you ensure that two engineers cannot perform Terraform deployments simultaneously and avoid infrastructure drift?

**Answer:**

We follow multiple best practices.

### 1. Remote Backend

Terraform state is stored centrally in Azure Storage.

### 2. State Locking

Blob lease prevents concurrent Terraform operations.

### 3. CI/CD Only

Infrastructure changes are executed only through Azure DevOps pipelines.

Direct local Terraform apply is restricted.

### 4. Branch Protection

Infrastructure code changes require:

- Pull Request
- Code Review
- Approval

### 5. RBAC

Only DevOps engineers have permission to execute infrastructure pipelines.

### 6. No Manual Changes

Azure Portal modifications are not allowed in production.

Everything must go through Terraform.

### 7. Drift Detection

Regular execution of:

```bash
terraform plan
```

detects any infrastructure drift.

This approach keeps the infrastructure fully consistent and reproducible.

---

# 7. How many Kubernetes projects have you worked on?

**Answer:**

I have worked on multiple Kubernetes-based production environments.

Overall:

- 4–6 enterprise Kubernetes projects (adjust based on your experience)
- Managed production AKS clusters
- Helm-based deployments
- Ingress Controller configuration
- Horizontal Pod Autoscaler (HPA)
- Secrets management using Azure Key Vault
- ConfigMaps
- Rolling Updates
- Blue-Green deployments
- Monitoring using Prometheus and Grafana
- Troubleshooting pod, node, networking, and storage issues

My responsibilities included cluster administration, deployment automation, scaling, security, and production support.

---

# 8. Can you explain how you implemented and configured Azure PIM (Privileged Identity Management)?

**Answer:**

Yes.

Azure PIM is used to provide **Just-In-Time (JIT)** privileged access.

Implementation steps:

1. Enable Azure PIM in Microsoft Entra ID.
2. Identify privileged roles:
   - Owner
   - Contributor
   - User Access Administrator
   - AKS Cluster Admin
3. Convert permanent assignments into **Eligible Assignments**.
4. Configure activation policies:
   - MFA required
   - Approval workflow
   - Justification mandatory
   - Activation duration (for example 2 hours)
5. Configure notifications.
6. Enable audit logs.
7. Regularly perform access reviews to remove unused permissions.

Benefits:

- Least Privilege Access
- Reduced security risk
- Full audit trail
- Temporary elevated permissions

---

# 9. What are your day-to-day roles and responsibilities?

**Answer:**

As a Senior DevOps Engineer, my daily responsibilities include:

- Managing Azure cloud infrastructure
- Maintaining AKS clusters
- Managing CI/CD pipelines
- Writing and maintaining Terraform code
- Monitoring infrastructure health
- Troubleshooting production issues
- Managing Azure PIM and RBAC
- Supporting application deployments
- Docker image management
- Helm chart maintenance
- Kubernetes troubleshooting
- Log analysis using Azure Monitor and Grafana
- Secret management through Azure Key Vault
- Infrastructure cost optimization
- Performance tuning
- Disaster recovery planning
- Incident response
- Collaborating with developers, QA, security, and infrastructure teams
- Reviewing Pull Requests
- Automating repetitive operational tasks

---

# 10. Approximately how many CI/CD pipelines do you manage in your project?

**Answer:**

In my current project, I manage approximately **40–60 CI/CD pipelines** (adjust according to your experience).

These include:

- Application build pipelines
- Docker image pipelines
- Kubernetes deployment pipelines
- Terraform infrastructure pipelines
- Helm deployment pipelines
- Scheduled maintenance pipelines
- Security scanning pipelines
- Release pipelines for Dev, QA, UAT, and Production

My responsibilities include:

- Creating new pipelines
- Pipeline optimization
- Troubleshooting failures
- Secret management
- YAML template maintenance
- Approval gates
- Environment promotion
- Release automation
- Pipeline monitoring and maintenance

I also work on improving deployment speed, security, and reliability through automation and best DevOps practices.
