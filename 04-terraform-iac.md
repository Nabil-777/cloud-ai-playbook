# 04 - Terraform (IaC) Cheat-Sheet

## Core Workflow
```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform destroy
```

## State & Modules Best Practices
- Remote state backend (S3 + state locking)
- Never commit `*.tfstate` or `.tfvars` with secrets
- Split reusable infrastructure into `modules/` (`network`, `compute`, `database`)

## Personal Notes & Gotchas
- *(Add module patterns, `for_each` vs `count`, and troubleshooting notes here)*
