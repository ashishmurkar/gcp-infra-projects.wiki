<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1><h2>Objective of this Lab</h2><p>This lab explains <strong>how and why</strong> to safeguard the Terraform provider file, configure environment variables, and use variables while working with <strong>Google Cloud Platform (GCP)</strong>. These practices are critical for <strong>security, scalability, automation, and enterprise Terraform usage</strong>.</p><hr><h2>1️⃣ Safeguarding the Provider File (Google Provider)</h2><h3>What is the Provider File?</h3><p>The provider file (<code inline="">provider.tf</code>) defines <strong>how Terraform authenticates and communicates with GCP</strong>.</p><p>Example provider block:</p><pre><code class="language-hcl">provider "google" {
  project = var.project_id
  region  = var.region
}
</code></pre><p>Authentication details are <strong>never hardcoded</strong> in this file.</p><hr><h3>Why Safeguard the Provider File?</h3><p>GCP authentication uses sensitive data such as:</p><ul><li><p>Service account credentials</p></li><li><p>Project access permissions</p></li><li><p>API scopes</p></li></ul><p>If exposed:</p><ul><li><p>Resources can be created, modified, or deleted</p></li><li><p>Billing misuse can occur</p></li><li><p>Security posture is compromised</p></li></ul><hr><h3>Purpose</h3><blockquote><p>Safeguarding the provider file ensures Terraform code is safe to store in Git repositories and compliant with security best practices.</p></blockquote><hr><h2>2️⃣ Environment File Setup (<code inline="">.env</code>)</h2><h3>What is an Environment File?</h3><p>An environment file stores <strong>GCP authentication values as environment variables</strong>, separated from Terraform code.</p><p>Terraform automatically reads GCP credentials from environment variables.</p><hr><h3>GCP Environment Variable Used by Terraform</h3><pre><code class="language-text">GOOGLE_APPLICATION_CREDENTIALS
</code></pre><p>This variable points to a <strong>service account key JSON file</strong>.</p><hr><h3>Purpose</h3><blockquote><p>Environment files separate secrets from infrastructure code and enable secure local execution and CI/CD automation.</p></blockquote><hr><h2>3️⃣ Concept of Variables in Terraform</h2><h3>What Are Variables?</h3><p>Terraform variables allow infrastructure code to be:</p><ul><li><p>Reusable</p></li><li><p>Configurable</p></li><li><p>Environment-independent</p></li></ul><p>They are commonly used for:</p><ul><li><p>Project IDs</p></li><li><p>Regions</p></li><li><p>Network CIDRs</p></li><li><p>Resource names</p></li></ul><hr><h3>Variable Declaration (<code inline="">variables.tf</code>)</h3><pre><code class="language-hcl">variable "project_id" {
  description = "GCP project ID"
  type        = string
}

variable "region" {
  description = "GCP region"
  type        = string
}
</code></pre><hr><h3>Variable Usage Example</h3><pre><code class="language-hcl">project = var.project_id
region  = var.region
</code></pre><hr><h3>Purpose</h3><blockquote><p>Variables enable the same Terraform codebase to be reused across multiple GCP projects and environments (Dev, QA, Prod).</p></blockquote><hr><h2>4️⃣ Step-by-Step: Secure Terraform Setup in GCP</h2><h3>Step 1: Create a GCP Service Account</h3><ul><li><p>Create a service account in GCP</p></li><li><p>Assign required IAM roles (e.g., Compute Network Admin)</p></li><li><p>Generate a JSON key file</p></li></ul><p>Store the key securely, for example:</p><pre><code class="language-text">~/.gcp/terraform-sa.json
</code></pre><hr><h3>Step 2: Create <code inline="">.env</code> File</h3><pre><code class="language-env">GOOGLE_APPLICATION_CREDENTIALS=/home/user/.gcp/terraform-sa.json
</code></pre><hr><h3>Step 3: Load Environment Variables</h3><pre><code class="language-bash">export $(grep -v '^#' .env | xargs)
</code></pre><hr><h3>Step 4: Create <code inline="">provider.tf</code></h3><pre><code class="language-hcl">provider "google" {
  project = var.project_id
  region  = var.region
}
</code></pre><hr><h3>Step 5: Declare Variables (<code inline="">variables.tf</code>)</h3><pre><code class="language-hcl">variable "project_id" {
  type = string
}

variable "region" {
  type    = string
  default = "us-east1"
}
</code></pre><hr><h3>Step 6: Use Variables in Resources</h3><pre><code class="language-hcl">resource "google_compute_network" "vpc" {
  name                    = "demo-vpc"
  auto_create_subnetworks = false
}
</code></pre><hr><h3>Step 7: Secure Files Using <code inline="">.gitignore</code></h3><pre><code class="language-gitignore">.env
*.json
.terraform/
*.tfstate
*.tfstate.backup
</code></pre><hr><h2>5️⃣ Final Outcome</h2><ul><li><p>GCP credentials are securely managed using environment variables</p></li><li><p>Provider file contains no secrets</p></li><li><p>Terraform code is reusable, scalable, and CI/CD-ready</p></li></ul><hr><h2>✅ Summary Table</h2>
Component | Purpose
-- | --
provider.tf | Secure connection between Terraform & GCP
.env | Stores GCP credentials securely
variables.tf | Enables reusable infrastructure code
.gitignore | Prevents secret leakage

<hr></body></html><!--EndFragment-->
</body>
</html>

## Screenshots

<img width="1766" height="552" alt="image" src="https://github.com/user-attachments/assets/3ad409dd-2499-44ee-b500-c478de88f4b0" />

<img width="1712" height="577" alt="image" src="https://github.com/user-attachments/assets/4ece7898-458c-4ec6-ac78-702ac7753ef6" />

<img width="1713" height="920" alt="image" src="https://github.com/user-attachments/assets/2894097c-57e7-46d0-8615-5f7a2edd09b2" />

<img width="1415" height="503" alt="image" src="https://github.com/user-attachments/assets/b3e43de9-4e77-4ec8-adc2-45e2effb04b5" />

<img width="1332" height="827" alt="image" src="https://github.com/user-attachments/assets/c4d44236-6878-494a-8c7e-0ecea66ce987" />
