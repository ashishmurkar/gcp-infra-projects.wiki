# Lab Objective

The purpose of this lab is to create a Spoke VPC network in Google Cloud Platform (GCP) using Terraform.
This spoke network is designed to host application workloads and will later connect to a central Hub VPC for shared services such as firewall, VPN, or Interconnect.

## 🎯 Purpose of Spoke Network

> A Spoke Network is used to:

> Isolate application workloads

> Improve security boundaries

> Simplify network governance

> Enable scalable Hub-and-Spoke architecture

## Terraform Resource Blocks
1️⃣ Create Folder
resource "google_folder" "flip_fldr" {
  display_name = "Flip_fldr"
  parent       = "organizations/123456789012"
}


📌 Purpose:
Acts as a container similar to an OCI compartment.

2️⃣ Create Network Project
resource "google_project" "flip_network_prj" {
  name       = "Flip_network_prj"
  project_id = "flip-network-prj-001"
  folder_id = google_folder.flip_fldr.name
}


📌 Purpose:
Dedicated project to own VPC and networking components.

3️⃣ Create Compute & Storage Project
resource "google_project" "flip_compute_prj" {
  name       = "Flip_computeandstorage_prj"
  project_id = "flip-compute-prj-001"
  folder_id  = google_folder.flip_fldr.name
}


📌 Purpose:
Hosts application VMs, disks, and services.

4️⃣ Create Spoke VPC
resource "google_compute_network" "flip_vpc" {
  name                    = "Flip_VPC"
  auto_create_subnetworks = false
  routing_mode            = "REGIONAL"
  project                 = google_project.flip_network_prj.project_id
}


📌 CIDR: 198.168.2.0/24

5️⃣ Create Private Subnet (App_Sub)
resource "google_compute_subnetwork" "app_sub" {
  name          = "App_Sub"
  ip_cidr_range = "198.168.2.0/29"
  region        = "asia-south1"
  network       = google_compute_network.flip_vpc.id
  project       = google_project.flip_network_prj.project_id

  private_ip_google_access = true
}

📌 Type: Private
📌 No public IPs allowed

## screenshots

<img width="1288" height="463" alt="image" src="https://github.com/user-attachments/assets/5369c5cb-b67f-4a52-b71e-ee57ab592754" />

<img width="1817" height="626" alt="image" src="https://github.com/user-attachments/assets/036af346-6638-4222-b508-7cf28bb0520e" />

<img width="1716" height="938" alt="image" src="https://github.com/user-attachments/assets/030a429b-454c-4d96-82f2-51dd30f1647d" />

<img width="1645" height="756" alt="image" src="https://github.com/user-attachments/assets/543d8e1a-f3b7-4d78-b969-7eb50b0f99f2" />

<img width="1745" height="973" alt="image" src="https://github.com/user-attachments/assets/1ad28b05-7fd2-4265-9ced-b8093c169477" />

<img width="1277" height="433" alt="image" src="https://github.com/user-attachments/assets/29cd8275-c605-456e-ac2a-79de7c2ce6d7" />

<img width="1900" height="812" alt="image" src="https://github.com/user-attachments/assets/ef0a7de9-a7e3-4bf8-a4aa-1c84ea7fe86c" />

<img width="1802" height="968" alt="image" src="https://github.com/user-attachments/assets/3752058b-9811-47c0-8890-ca7d0ef5c375" />

<img width="1807" height="971" alt="image" src="https://github.com/user-attachments/assets/3c8a15b6-4748-4398-9909-f15ac92b00c9" />

<img width="1922" height="642" alt="image" src="https://github.com/user-attachments/assets/c40e5af3-155a-4845-ae02-96547e48200d" />

<img width="1812" height="1018" alt="image" src="https://github.com/user-attachments/assets/dca83e7a-e096-4943-b2fb-0e9fd0e0bc53" />

<img width="1417" height="412" alt="image" src="https://github.com/user-attachments/assets/9c4ef378-f85b-4302-aab9-1acc6768760c" />

<img width="1603" height="692" alt="image" src="https://github.com/user-attachments/assets/3b7ab5a6-d0e5-4712-a203-b3d92b104a7f" />

<img width="1792" height="1002" alt="image" src="https://github.com/user-attachments/assets/6b7b4722-b51a-4238-9d0a-c0cf9ee23cd4" />

<img width="1913" height="817" alt="image" src="https://github.com/user-attachments/assets/5a5cc302-c4ee-4d00-810c-d063d8663af4" />

<img width="1822" height="982" alt="image" src="https://github.com/user-attachments/assets/a45908d9-b58a-4dc3-9ac7-a6cd14c68998" />

<img width="1513" height="270" alt="image" src="https://github.com/user-attachments/assets/c52c4f3f-9d08-4e98-ae0f-97f1590fa372" />

<img width="1886" height="641" alt="image" src="https://github.com/user-attachments/assets/c4f9d737-ec60-48e2-a634-1c2d18776e8d" />

<img width="1777" height="995" alt="image" src="https://github.com/user-attachments/assets/7e107d5b-0b82-4504-bb77-732eff6bb995" />

<img width="1562" height="713" alt="image" src="https://github.com/user-attachments/assets/9ccef2c8-b485-487d-8a97-41553b4816aa" />

<img width="1254" height="610" alt="image" src="https://github.com/user-attachments/assets/d65759e5-358e-47c0-9e5b-f36b10378513" />
