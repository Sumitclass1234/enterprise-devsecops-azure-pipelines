# Enterprise DevSecOps Azure Pipelines

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-CI%2FCD-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/en-us/products/devops)

Azure DevOps CI/CD pipeline connecting the Landing Zone Terraform repo with **security scanning**, **cost checks**, and **approval gates**.

```mermaid
flowchart LR
    A[Validate] --> B[Security Scan]
    B --> C[Cost Check]
    C --> D{Approval}
    D --> E[Terraform Apply]
```
