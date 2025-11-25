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