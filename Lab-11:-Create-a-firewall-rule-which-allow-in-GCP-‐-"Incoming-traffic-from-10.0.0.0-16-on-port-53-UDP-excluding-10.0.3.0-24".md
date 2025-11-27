# Allowing incoming traffic from 10.0.0.0/16 on port 53/UDP excluding 10.0.3.0/24

**Requirement**

Allow incoming traffic from:

10.0.0.0/16

Port 53 / UDP

Except 10.0.3.0/24 (must be blocked)

**GCP Firewall Rule Logic**

GCP processes firewall rules in this order:

1️⃣ Highest priority = smallest number
2️⃣ Deny rule must come first
3️⃣ Then allow the bigger CIDR

## Step-by-step GCP navigation

> Login Open https://console.cloud.google.com and sign in.

> Navigation menu (≡) → VPC network → Firewall

> Create the DENY rule (higher priority)

* **Click Create firewall rule**

* **Fill fields:**

* **Name: deny-port-53**

* **Network: select your VPC (e.g., default or my-vpc)**

* **Priority: 100**

* **Direction of traffic: Ingress**

* **Action on match: Deny**

* **Targets: choose scope (e.g., All instances in the network or Specified target tags / Service accounts).**

* **Source filter: IP ranges**

* **Source IP ranges: 10.0.3.0/24**

* **Protocols and ports: check Specified protocols and ports, enter udp:53**

* **Click Create**

> Create the ALLOW rule (lower priority)

* **Click Create firewall rule**

* **Fill fields:**

* **Name: allow-port-53**

* **Network: same VPC**

* **Priority: 200**

* **Direction of traffic: Ingress**

* **Action on match: Allow**

* **Targets: same scope you used for DENY (important to be consistent)**

* **Source filter: IP ranges**

* **Source IP ranges: 10.0.0.0/16**

* **Protocols and ports: udp:53**

* **Click Create**

## Screenshots for better understanding

<img width="1926" height="942" alt="image" src="https://github.com/user-attachments/assets/55d9888d-97bf-49ca-8945-a238d92466bf" />

<img width="1930" height="838" alt="image" src="https://github.com/user-attachments/assets/dc9108da-6896-4880-b661-a15c12658a1e" />

<img width="1918" height="925" alt="image" src="https://github.com/user-attachments/assets/78f51639-7d39-4f2c-b68f-63c9a738f09a" />

<img width="849" height="863" alt="image" src="https://github.com/user-attachments/assets/37887454-0982-47f9-a5e1-5e596261fcf2" />

<img width="844" height="775" alt="image" src="https://github.com/user-attachments/assets/62ca16e3-8ad3-4e66-a770-968b75722af9" />

<img width="652" height="871" alt="image" src="https://github.com/user-attachments/assets/69e19129-789b-4f0a-8340-dc18293dcf7f" />

<img width="730" height="782" alt="image" src="https://github.com/user-attachments/assets/3a149ff5-73f7-48bb-81a9-4eaf1592322f" />

<img width="1432" height="873" alt="image" src="https://github.com/user-attachments/assets/b27bea4c-9f69-4948-9a2f-3a1cb9b3b0a7" />
