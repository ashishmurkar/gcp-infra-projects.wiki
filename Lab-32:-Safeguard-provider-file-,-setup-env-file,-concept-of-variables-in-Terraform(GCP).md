# Purpose of Safeguarding Provider File in Terraform 

In Terraform, the GCP provider file defines how Terraform connects to Google Cloud. This file is sensitive because it is linked to project context, authentication, and permissions.

Safeguarding the provider file is important to prevent exposing service account details and project information. If these values are hard-coded, they can be accidentally shared through repositories or logs.

By safeguarding the provider file, we ensure that Terraform configurations remain secure and reusable, and that authentication details are managed outside the code. This approach is expected in real-world and production environments.

## Purpose of Setting Up an (.env) File (GCP)

An .env file is used to store environment-specific and sensitive information separately from Terraform code.

In GCP, this typically includes values related to:

> Project context

> Region or location

> Authentication credentials

Using an .env file ensures that:

> Sensitive values are not exposed in Terraform files

> The same Terraform code can be reused across different environments

> Secrets are not committed to version control systems


## Concept of Variables in Terraform (GCP)

Variables in Terraform are used to make infrastructure code flexible, reusable, and easy to maintain.

In GCP, values such as project IDs, regions, network names, and CIDR ranges vary between environments. Variables allow these values to be supplied externally without changing the Terraform logic.

Using variables helps:

> Avoid hard-coded values

> Reduce configuration errors

> Improve readability and clarity of Terraform code

Variables also make it easier to review and understand infrastructure designs, especially when working in teams.
## Screenshots

<img width="1766" height="552" alt="image" src="https://github.com/user-attachments/assets/3ad409dd-2499-44ee-b500-c478de88f4b0" />

<img width="1712" height="577" alt="image" src="https://github.com/user-attachments/assets/4ece7898-458c-4ec6-ac78-702ac7753ef6" />

<img width="1713" height="920" alt="image" src="https://github.com/user-attachments/assets/2894097c-57e7-46d0-8615-5f7a2edd09b2" />

<img width="1415" height="503" alt="image" src="https://github.com/user-attachments/assets/b3e43de9-4e77-4ec8-adc2-45e2effb04b5" />

<img width="1332" height="827" alt="image" src="https://github.com/user-attachments/assets/c4d44236-6878-494a-8c7e-0ecea66ce987" />
