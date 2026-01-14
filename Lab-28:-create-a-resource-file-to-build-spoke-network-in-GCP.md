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


