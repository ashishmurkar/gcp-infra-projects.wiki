# Steps to do cost calculation in GCP

✅ 1. Go to GCP Billing Dashboard

Open Google Cloud Console

Left side menu → Billing

Select your Billing Account

✅ 2. Open "Cost Table" OR "Cost Breakdown"

You have three main tools:

👉 Cost Table

(Shows cost of each resource, similar to Azure "Cost by Resource")

👉 Cost Breakdown

(Shows cost by service: Compute Engine, Cloud Storage, Networking, etc.)

👉 Cost Trend / Forecast

(Predicts month-end cost)

✅ 3. Set the Date Range

Top right corner:

Last 7 days

Last 30 days

This month

Last month

Custom date

✅ 4. Use Filters (VERY IMPORTANT)

Click Filters and choose:

Common Filters:

Project

Service (Compute Engine, Cloud Storage, VPC, VPN, Cloud SQL)

SKU (granular cost items)

Region

Label (if using labels for cost control)

For example:

Service = Compute Engine
Region = asia-south1 (Mumbai)

✅ 5. View Cost by Resource / Service
Cost by Service (most useful):

Compute Engine

Cloud Storage

Cloud SQL

VPC Networking (ingress/egress)

Cost by SKU (deep breakdown example):

N1 Standard Instance Core running

Persistent Disk SSD (per GB month)

External IP address (per hour)

Network Egress (per GB)

## Screenshots

<img width="1924" height="931" alt="image" src="https://github.com/user-attachments/assets/a99cd697-8b07-47ca-9b83-fad10455c8f2" />

<img width="1949" height="911" alt="image" src="https://github.com/user-attachments/assets/e0828412-1eb9-414e-b27d-c05f73e8f8e6" />
