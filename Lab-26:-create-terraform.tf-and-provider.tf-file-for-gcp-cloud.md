# File 1: terraform.tf

**Purpose**

> Defines Terraform version

> Declares Google provider

> Locks provider version

**✅ terraform.tf**
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# File 2: provider.tf

**Purpose**

> Authenticates Terraform to GCP

> Sets project & region

✅ provider.tf (Service Account key file – common for labs)
provider "google" {
  project     = var.gcp_project_id
  region      = var.gcp_region
  credentials = file(var.gcp_credentials_file)
}

## screenshots

<img width="1788" height="575" alt="image" src="https://github.com/user-attachments/assets/003639c9-b837-47e4-9782-608c46b647ab" />

<img width="1807" height="778" alt="image" src="https://github.com/user-attachments/assets/649093a8-538a-42dd-b937-741500a940fc" />

## creation of service account in gcp

this we require to give access this project to create resources in gcp cloud

<img width="618" height="926" alt="image" src="https://github.com/user-attachments/assets/8262d7c9-8388-4e35-ba5c-ad5e0f0f7063" />

<img width="917" height="855" alt="image" src="https://github.com/user-attachments/assets/9769e319-5dd4-4112-9508-eeccd8569881" />

<img width="1030" height="852" alt="image" src="https://github.com/user-attachments/assets/29c5c3ec-9c52-4fd3-a123-6247d46ec3db" />

<img width="818" height="667" alt="image" src="https://github.com/user-attachments/assets/a6c36b4d-638d-4684-b05d-11e5b85b4291" />

<img width="1678" height="701" alt="image" src="https://github.com/user-attachments/assets/8ba60a09-6752-40ef-98fe-79cafaf14c51" />

## creation of json format key for giving access to service user

<img width="1562" height="703" alt="image" src="https://github.com/user-attachments/assets/9b4b6898-0ccf-4cf6-bac4-b197c78187dc" />

<img width="1146" height="562" alt="image" src="https://github.com/user-attachments/assets/477a29a1-5c61-40ef-a165-332cd6d08cc6" />

**key saved in designated folder in our laptop**
<img width="1137" height="248" alt="image" src="https://github.com/user-attachments/assets/47a5460a-347d-4d0c-a4e4-96b59e5c881c" />

<img width="1792" height="340" alt="image" src="https://github.com/user-attachments/assets/9a7e0545-071f-44c5-9e47-5c8b6b79f643" />

**enabling the api for granting access to the service user**
this will give permission to project to create resources in gcp cloud

<img width="296" height="930" alt="image" src="https://github.com/user-attachments/assets/a84515a9-ac08-4738-a9a1-355239283189" />

<img width="1713" height="913" alt="image" src="https://github.com/user-attachments/assets/21e7c799-2d4a-4295-998d-361252c19d93" />

<img width="1900" height="685" alt="image" src="https://github.com/user-attachments/assets/7232dca8-890a-4f2e-9c7d-71c1514bb02f" />

<img width="1551" height="837" alt="image" src="https://github.com/user-attachments/assets/30f882e1-6a34-4e03-a477-2a99fddc33fc" />

**assigning the role at organisation level**

<img width="1903" height="959" alt="image" src="https://github.com/user-attachments/assets/d927c373-f59c-428a-96d1-df578437368e" />

<img width="1198" height="487" alt="image" src="https://github.com/user-attachments/assets/587ef053-c195-442b-ab8e-52775244fd41" />

<img width="1767" height="992" alt="image" src="https://github.com/user-attachments/assets/014e679b-8079-48fa-889b-d383eeff33fd" />

<img width="1637" height="847" alt="image" src="https://github.com/user-attachments/assets/f2f48246-5def-402c-9f70-6dc3b56fe5eb" />

<img width="1765" height="780" alt="image" src="https://github.com/user-attachments/assets/2a722902-9435-44c6-a411-6b37dcc0369e" />

