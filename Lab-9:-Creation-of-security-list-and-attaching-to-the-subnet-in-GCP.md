# Step-by-Step Navigation: Create Firewall Rule in GCP
1️⃣ Open the GCP Console

Go to: console.cloud.google.com

2️⃣ Open the Navigation Menu (Burger Menu)

Click the ☰ (burger menu) in the top-left corner.

3️⃣ Go to VPC Network

Scroll down to “Networking”

Click VPC Network

4️⃣ Select Firewall

Under VPC Network, click Firewall
(This is where you create rules similar to NSGs/Security Lists)

5️⃣ Click on “Create Firewall Rule”

Top bar → Create Firewall Rule

6️⃣ Enter Basic Details

Name: e.g., allow-subnet-traffic

Network: Select the VPC containing your subnet

7️⃣ Select “Targets”

You choose which resources the rule applies to:

All instances in the network
or

Specified target tags (recommended for subnet-level control)

If you want it for one specific subnet, use target tags and apply tags to VM instances in that subnet.

8️⃣ Source Filter

Choose:

IP ranges → enter the source CIDR (e.g., 10.0.0.0/24)

For allowing all: 0.0.0.0/0

9️⃣ Choose Direction

Ingress → incoming traffic

Egress → outgoing traffic

🔟 Protocols & Ports

Select Specified protocols & ports

Example:

tcp:80

tcp:22

udp:53

For all ports: tcp:0-65535

1️⃣1️⃣ Priority

Lower value = higher priority
(e.g., 1000)

1️⃣2️⃣ Click “Create”

Firewall rule is created and automatically applied.

## GCP firewall rule creation flow diagram

<img width="432" height="643" alt="image" src="https://github.com/user-attachments/assets/058bd8a7-064e-435d-a3a7-e54861b39914" />

## Screenshots

<img width="615" height="918" alt="image" src="https://github.com/user-attachments/assets/39477b2d-5e30-4e75-84ee-b67c99f66a58" />

<img width="1907" height="922" alt="image" src="https://github.com/user-attachments/assets/1f571053-fe2d-4bb7-aa1e-cdb46794cb3c" />

<img width="1921" height="882" alt="image" src="https://github.com/user-attachments/assets/28f71018-f308-475b-aae5-d0ea4991f01f" />

<img width="1907" height="927" alt="image" src="https://github.com/user-attachments/assets/c974abe0-ceae-45ad-9329-bae25715fa96" />

<img width="782" height="872" alt="image" src="https://github.com/user-attachments/assets/e913e8eb-4809-48d8-b9db-92413c96626f" />

<img width="749" height="622" alt="image" src="https://github.com/user-attachments/assets/e0fd2527-7abc-4226-bc04-a576119bc9a9" />

<img width="1521" height="802" alt="image" src="https://github.com/user-attachments/assets/b0ea63d2-8f8a-4df3-baef-65f51a96d762" />

