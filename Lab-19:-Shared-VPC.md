# Step-by-Step: Shared VPC Setup in GCP

✅ Step 1: Choose / Create Host Project

This project will:

Own the VPC

Own subnets

Control firewall rules


✅ Step 2: Enable Shared VPC on Host Project
Via Console

Go to VPC Network → Shared VPC

Click Enable Shared VPC

Select the host project

📌 Requires Organization Admin permission.


✅ Step 3: Attach Service Projects

In Host Project:

Shared VPC page

Click Add Service Project

Select project(s)


✅ Step 4: Grant IAM Permissions (CRITICAL)

In Host Project, grant roles to service project identities:

Required Role
roles/compute.networkUser


Granted to:

Service project project number

OR specific service accounts

📌 Without this → VM creation fails ❌

✅ Step 5: Create Resources in Service Project

Now go to Service Project:

Create VM / GKE / MIG

Select:

Network: Shared VPC

Subnet from Host Project

✅ Resources deploy successfully
✅ Network controlled centrally

Important Rules (Interview Favorite)

✔ Subnets belong to host project
✔ VMs belong to service project
✔ Firewall rules are managed in host project
✔ Billing is from service project

Common Use Cases

Enterprise environments

Multi-team organizations

Secure production networks

GKE multi-tenant clusters

## Screenshots