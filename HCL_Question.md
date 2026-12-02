# HCL DevOps Interview Questions (Final Master List)
https://github.com/sibaram-srs/azure-devops-interview-guide/blob/main/O_Interview-15.md
---

# 1. Introduction & Project Experience

1. Introduce yourself.
2. Explain your current project and your responsibilities.
3. Explain the end-to-end CI/CD pipeline you have worked on.
4. Describe a recent Terraform template or module upgrade you performed.
5. Which tools have you used in your DevOps project?
6. Have you worked with Bash or PowerShell scripting?

---

# 2. Terraform

## Terraform Basics

1. What is Terraform?
2. How do you set up Terraform from scratch?
3. What are Providers in Terraform?
4. What is a Resource Block?
5. What is a Data Block?
6. Does a Data Block become part of the Terraform state file?
7. What is a Null Resource?
8. What are Terraform Functions?
9. What are Type Constraints in Terraform?
10. What data types are supported in Terraform?
11. What is the difference between a Resource and a Data Source?

---

## Variables

12. What is a Variable in Terraform?
13. What is the difference between `variable.tf`, `variables.tf`, and `terraform.tfvars`?
14. How do you assign a default value to a variable?
15. What is a Sensitive Variable?
16. If a variable is marked as sensitive, how can you view its value?

---

## Modules

17. What are Terraform Modules?
18. What is the difference between a Root Module and a Child Module?
19. What is the difference between a Pattern Module and a Standard Module?
20. What is a Resource Module?
21. Write Terraform code using Modules and `for_each`.

---

## State Management

22. What is a Terraform State File?
23. When is the Terraform State File created?
24. Where should the Terraform State File be stored?
25. What backend types are supported in Terraform?
26. How do you secure or encrypt the State File?
27. How can sensitive data be protected in the State File?
28. What is State Locking?
29. Why is the `.terraform.lock.hcl` file created?

---

## Dependencies

30. What are Terraform Dependencies?
31. Explain Implicit Dependencies with an example.
32. Explain Explicit Dependencies using `depends_on`.
33. Write the syntax for an Explicit Dependency.

---

## Provisioners

34. What are Terraform Provisioners?
35. What are the different types of Provisioners?
36. What is a File Provisioner?
37. What is the difference between a Provider and a Provisioner?
38. Which Provisioner would you use to run a PowerShell script after VM creation?

---

## Lifecycle

39. What is the Lifecycle Block?
40. Explain the following Lifecycle arguments:
    - `create_before_destroy`
    - `prevent_destroy`
    - `ignore_changes`
    - `replace_triggered_by`
41. Give a practical use case of the Lifecycle Block.

---

## Count & for_each

42. What is the difference between `count` and `for_each`?
43. Why is deleting resources more difficult with `count`?
44. Is `count` limited to integer values?
45. Which approach would you use to create 10 Storage Accounts?

---

## Workspaces

46. What are Terraform Workspaces?
47. Why do we use Terraform Workspaces?

---

## Moved Block

48. What is the `moved` block in Terraform?
49. Give an example of using a `moved` block.
50. Does using a `moved` block impact existing infrastructure?

---

## Terraform Commands

51. What does `terraform init` do?
52. During which stage does Terraform download Providers and Modules?
53. After which command is the State File created?
54. Explain the following commands:
    - `terraform plan`
    - `terraform apply`
    - `terraform destroy`
55. What does `terraform show` do?
56. How do you generate Terraform output in JSON format?
57. What does `terraform fmt` do?
58. What logging levels are supported by Terraform?
59. What is TFLint?
60. What is Terraform Linting?

---

## Scenario-Based Questions

61. If you install Microsoft Office manually on a VM created by Terraform and run `terraform apply` again, what will happen?
62. If a VM is created using a custom image and the image is later updated, what happens after running `terraform apply`?
63. How would you deploy 10 Storage Accounts across 10 Azure subscriptions using a single Azure DevOps pipeline?
64. How would you manage 1,500 Azure subscriptions using Azure DevOps?
65. If a team member accidentally commits a password to Git, how would you remove it completely from the repository?
66. As a Solution Architect, how would you design infrastructure deployment for a new customer?

---

# 3. Azure DevOps

## Basics

67. What is Azure DevOps?
68. What are the main services available in Azure DevOps?
69. What is a Stakeholder in Azure DevOps?

---

## Azure Boards

70. What Agile methodology do you follow?
71. What is a Sprint?
72. What is a Work Item?
73. What is the difference between a Sprint and a Work Item?

---

## Pipelines

74. Explain the complete end-to-end YAML Pipeline flow.
75. Which Pipeline type have you worked on?
76. What is a Deployment Group?
77. What is a Task Group?
78. What is an Agent Pool?
79. Is macOS supported as an Azure DevOps Agent?
80. What are Deployment Gates?
81. What are the security best practices for Azure DevOps Pipelines?
82. Which tools have you integrated into your CI/CD pipeline?

---

## Service Connections

83. What is a Service Connection?
84. What information is required to create a Service Connection?
85. How does Workload Identity Federation work in Azure DevOps?
86. Which authentication method would you use to integrate Snowflake with Azure DevOps?

---

## Pipeline Scenarios

87. A multi-stage pipeline has no dependencies, but only one stage executes. How would you troubleshoot the issue?
88. How would you configure automatic Pull Request creation in Azure DevOps?
89. How would you restrict a user so they can access only Repositories and Pipelines, but not Azure Boards?

---

# 4. Git & GitHub

90. What is the difference between Git Commit and Git Push?
91. What is the difference between Git Fetch and Git Pull?
92. Explain the Pull Request (PR) workflow.
93. What are GitHub Actions?
94. What is a Workflow Dispatch event?
95. Explain the basic syntax of a GitHub Actions workflow.

---

# 5. Microsoft Azure

96. What is the difference between a Virtual Machine (VM) and a Virtual Machine Scale Set (VMSS)?
97. When would you choose a VM over a VMSS?
98. What is the difference between an Availability Set and an Availability Zone?
99. What is Virtual Network Peering?
100. How can you block all outbound traffic from an Azure VM without using an NSG?

---

# 6. Kubernetes

101. What is the difference between Stateless and Stateful applications?
102. How would you troubleshoot a Pod stuck in the **Pending** state?
103. What is a Persistent Volume (PV)?
104. What is a Kubernetes Service Account?
105. What is a ClusterRoleBinding?
106. Write and explain a Kubernetes YAML manifest.
107. How do you upgrade a Kubernetes cluster?
108. How do you maintain a Kubernetes cluster?

---

# 7. Docker

109. What is Docker?
110. Where are Docker Images stored?
111. What is a Docker Volume?

---

# 8. Azure Architecture & Design

112. How would you manage multiple Azure subscriptions?
113. If you need to deploy two Virtual Machines and two Databases, which architecture would you choose?
114. Explain your approach to designing enterprise-scale Azure infrastructure.

---

# 9. Miscellaneous

115. What is Linting?
116. What is TFLint?
117. What is an Output Block in Terraform?
118. How can Terraform Outputs be passed to an Azure DevOps Pipeline?
119. Which command displays Terraform Outputs in JSON format?
120. What are Terraform Slugs?

---

# 🔥 Top 20 Most Frequently Asked HCL Questions

1. Terraform State File
2. State Locking
3. Service Connection
4. Terraform `moved` Block
5. Terraform Provisioners
6. Terraform Modules
7. Root Module vs Child Module
8. Pattern Module
9. Lifecycle Block
10. Implicit vs Explicit Dependencies
11. `variable.tf` vs `terraform.tfvars`
12. `count` vs `for_each`
13. Terraform Workspaces
14. Sensitive Variables & State File Security
15. Azure DevOps YAML Pipeline
16. Task Group vs Deployment Group
17. Deployment Gates
18. Git Commit vs Push vs Fetch vs Pull
19. VM vs VMSS
20. Kubernetes Pod Pending Troubleshooting