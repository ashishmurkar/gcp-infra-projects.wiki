# Steps to Add Rules in GCP Firewall

1. Navigate to Firewall Rules

Open Google Cloud Console

Click Navigation Menu (≡)

Select VPC Network

Click Firewall

2. Create a New Firewall Rule 

Click Create Firewall Rule

3. Add Firewall Rule Details 
A. Name & Network

Name → e.g., allow-ssh

Network → Choose the VPC

B. Direction 

Select Ingress → Incoming traffic

Select Egress → Outgoing traffic

C. Targets (which resource the rule applies to)

GCP uses:

All instances in the network

Selected target tags

Service accounts

D. Source / Destination 

For Ingress:

Source IP ranges → e.g., 0.0.0.0/0, 10.0.0.0/24

For Egress:

Destination IP ranges

E. Protocols & Ports 

Choose:

All
or

TCP

UDP

ICMP

Specific ports:

tcp:22 (SSH)

tcp:80 (HTTP)

tcp:443 (HTTPS)

tcp:1521 (DB)

custom → tcp:8080

Exactly like adding port rules in OCI.

4. Click Create

Scroll down → Create

Now the rule is active.

## Screenshots

<img width="687" height="905" alt="image" src="https://github.com/user-attachments/assets/c689de4c-85ca-40e4-838f-41f580762f9e" />

<img width="407" height="702" alt="image" src="https://github.com/user-attachments/assets/086f7bd4-ae7d-4ff0-bd1a-5aa0c7450bc6" />

<img width="1915" height="913" alt="image" src="https://github.com/user-attachments/assets/27cc73eb-7423-4071-b76f-1385e28136f7" />

<img width="711" height="879" alt="image" src="https://github.com/user-attachments/assets/d8e637fa-463e-40ec-84a4-9a970a6874a6" />

<img width="726" height="641" alt="image" src="https://github.com/user-attachments/assets/e88dbca9-1405-4eb0-be08-e412d3f28839" />

<img width="1423" height="877" alt="image" src="https://github.com/user-attachments/assets/13cc04ca-cd39-4d3a-99bd-6a4aa533ef4e" />


