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

<img width="1941" height="762" alt="image" src="https://github.com/user-attachments/assets/41c77c8b-d032-42aa-b863-dd6b6d528556" />

<img width="1572" height="615" alt="image" src="https://github.com/user-attachments/assets/b5411ae8-51d5-4691-b964-e6f278fb7207" />

<img width="678" height="931" alt="image" src="https://github.com/user-attachments/assets/1c241257-9913-497d-9795-4e0dda1d2e08" />

<img width="1311" height="697" alt="image" src="https://github.com/user-attachments/assets/7da52a20-9d9f-4f07-9436-ad6980fcac13" />

<img width="801" height="888" alt="image" src="https://github.com/user-attachments/assets/b860a248-2334-40ed-8cf6-03d0f3a6441e" />

<img width="1902" height="888" alt="image" src="https://github.com/user-attachments/assets/a435340d-fc40-4157-8945-53f02b3d85f5" />

<img width="1912" height="890" alt="image" src="https://github.com/user-attachments/assets/9e1529ac-f9d1-4ee3-9b58-34ae2a3a5dcb" />

<img width="1917" height="908" alt="image" src="https://github.com/user-attachments/assets/197ee195-a556-4a8a-8ae9-ea771e61e39d" />

