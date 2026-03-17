# 🚀 Terraform Commands — Professional README

A concise, professional reference of **core Terraform commands**, including workflow, state management, and best practices. Ideal for DevOps learners, projects, and interviews.

---

## 📌 Overview

Terraform is an **Infrastructure as Code (IaC)** tool used to provision and manage cloud resources (AWS, Azure, GCP) using declarative configuration files.

---

# 🔹 Core Workflow Commands

## Initialize

```bash
terraform init
```

* Downloads provider plugins
* Initializes backend and modules

## Validate

```bash
terraform validate
```

* Validates syntax and configuration

## Format

```bash
terraform fmt
```

* Formats `.tf` files to standard style

## Plan

```bash
terraform plan
```

* Shows what Terraform will **create/change/destroy**
* No changes are applied

## Apply

```bash
terraform apply
```

* Creates or updates infrastructure

### Auto approve

```bash
terraform apply -auto-approve
```

## Destroy

```bash
terraform destroy
```

* Deletes all resources created by Terraform

### Auto approve destroy

```bash
terraform destroy -auto-approve
```

---

# 🔹 Inspect & Outputs

## Show state

```bash
terraform show
```

* Displays Terraform state information

## Output values

```bash
terraform output
```

* Shows output variables

---

# 🔹 Recreate / Repair Resources

## Replace (Recommended)

```bash
terraform apply -replace="aws_instance.ec2"
```

* Forces recreation of a specific resource

## Taint (Deprecated)

```bash
terraform taint <resource_type.resource_name>
```

* Marks a resource as damaged (recreated on next apply)

---

# 🔹 Targeted Operations (Use Carefully)

## Destroy specific resource

```bash
terraform destroy -target=aws_instance.ec2
```

* Deletes only the targeted resource
* Not recommended for frequent use (can bypass dependencies)

---

# 🔹 State File Commands (Very Important)

## List resources

```bash
terraform state list
```

* Lists all resources in state

## Show resource details

```bash
terraform state show aws_instance.ec2
```

* Prints detailed information about a resource

## Move / rename resource

```bash
terraform state mv SOURCE DESTINATION
```

* Renames or moves resources in state

## Remove from state

```bash
terraform state rm aws_instance.ec2
```

* Removes resource from Terraform tracking (not deleted in cloud)

## Pull state file

```bash
terraform state pull
```

* Prints full state file (JSON)

## Push state file (advanced)

```bash
terraform state push terraform.tfstate
```

* Uploads a state file (use with caution)

## Replace provider in state

```bash
terraform state replace-provider OLD_PROVIDER NEW_PROVIDER
```

---

# 🔹 Import Existing Resources

```bash
terraform import aws_instance.ec2 i-1234567890
```

* Brings existing cloud resources under Terraform management

---

# 🔹 Workspaces (Environments)

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace delete dev
```

* Manage multiple environments (dev, test, prod)

---

# 🔹 Providers & Version

```bash
terraform providers
terraform version
```

---

# 🔹 Dependency Graph

```bash
terraform graph
```

* Visualizes resource dependencies

---

# 🔥 Full Lifecycle Summary

1. `terraform init` → Initialize project
2. `terraform fmt` → Format code
3. `terraform validate` → Validate config
4. `terraform plan` → Preview changes
5. `terraform apply` → Create/update resources
6. `terraform apply -replace` → Recreate specific resource
7. `terraform destroy` → Remove infrastructure

---

# 💡 Best Practices

* Always run `terraform plan` before `apply`
* Prefer `-replace` over `taint`
* Avoid frequent use of `-target`
* Store state remotely (S3 + locking)
* Secure state file (contains sensitive data)

---

# 🎯 Interview Answer (Short)

"Terraform is an Infrastructure as Code tool used to automate cloud provisioning. The main workflow includes init, plan, apply, and destroy. State commands help manage infrastructure, and replace is used to recreate resources safely."

---
# 🚀 Terraform Commands — Professional README

A concise, professional reference of **core Terraform commands**, including workflow, state management, and best practices. Ideal for DevOps learners, projects, and interviews.

---

## 📌 Overview

Terraform is an **Infrastructure as Code (IaC)** tool used to provision and manage cloud resources (AWS, Azure, GCP) using declarative configuration files.

---

# 🔹 Core Workflow Commands

## Initialize

```bash
terraform init
```

* Downloads provider plugins
* Initializes backend and modules

## Validate

```bash
terraform validate
```

* Validates syntax and configuration

## Format

```bash
terraform fmt
```

* Formats `.tf` files to standard style

## Plan

```bash
terraform plan
```

* Shows what Terraform will **create/change/destroy**
* No changes are applied

## Apply

```bash
terraform apply
```

* Creates or updates infrastructure

### Auto approve

```bash
terraform apply -auto-approve
```

## Destroy

```bash
terraform destroy
```

* Deletes all resources created by Terraform

### Auto approve destroy

```bash
terraform destroy -auto-approve
```

---

# 🔹 Inspect & Outputs

## Show state

```bash
terraform show
```

* Displays Terraform state information

## Output values

```bash
terraform output
```

* Shows output variables

---

# 🔹 Recreate / Repair Resources

## Replace (Recommended)

```bash
terraform apply -replace="aws_instance.ec2"
```

* Forces recreation of a specific resource

## Taint (Deprecated)

```bash
terraform taint <resource_type.resource_name>
```

* Marks a resource as damaged (recreated on next apply)

---

# 🔹 Targeted Operations (Use Carefully)

## Destroy specific resource

```bash
terraform destroy -target=aws_instance.ec2
```

* Deletes only the targeted resource
* Not recommended for frequent use (can bypass dependencies)

---

# 🔹 State File Commands (Very Important)

## List resources

```bash
terraform state list
```

* Lists all resources in state

## Show resource details

```bash
terraform state show aws_instance.ec2
```

* Prints detailed information about a resource

## Move / rename resource

```bash
terraform state mv SOURCE DESTINATION
```

* Renames or moves resources in state

## Remove from state

```bash
terraform state rm aws_instance.ec2
```

* Removes resource from Terraform tracking (not deleted in cloud)

## Pull state file

```bash
terraform state pull
```

* Prints full state file (JSON)

## Push state file (advanced)

```bash
terraform state push terraform.tfstate
```

* Uploads a state file (use with caution)

## Replace provider in state

```bash
terraform state replace-provider OLD_PROVIDER NEW_PROVIDER
```

---

# 🔹 Import Existing Resources

```bash
terraform import aws_instance.ec2 i-1234567890
```

* Brings existing cloud resources under Terraform management

---

# 🔹 Workspaces (Environments)

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace delete dev
```

* Manage multiple environments (dev, test, prod)

---

# 🔹 Providers & Version

```bash
terraform providers
terraform version
```

---

# 🔹 Dependency Graph

```bash
terraform graph
```

* Visualizes resource dependencies

---

# 🔥 Full Lifecycle Summary

1. `terraform init` → Initialize project
2. `terraform fmt` → Format code
3. `terraform validate` → Validate config
4. `terraform plan` → Preview changes
5. `terraform apply` → Create/update resources
6. `terraform apply -replace` → Recreate specific resource
7. `terraform destroy` → Remove infrastructure

---

# 💡 Best Practices

* Always run `terraform plan` before `apply`
* Prefer `-replace` over `taint`
* Avoid frequent use of `-target`
* Store state remotely (S3 + locking)
* Secure state file (contains sensitive data)

---

# 🎯 Interview Answer (Short)

"Terraform is an Infrastructure as Code tool used to automate cloud provisioning. The main workflow includes init, plan, apply, and destroy. State commands help manage infrastructure, and replace is used to recreate resources safely."

---

## ⭐ Keep Learning DevOps 🚀



