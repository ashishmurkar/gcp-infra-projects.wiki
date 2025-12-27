# Steps to create custom image in GCP

**Stop the VM**

> Go to Compute Engine → VM instances

> Select the VM

> Click Stop

⚠️ Best practice: Image should be created from a stopped VM

**Create Custom Image**

> Go to Compute Engine → Images

> Click Create Image

> Select:

> Source: Disk

> Source disk: VM’s boot disk

> Image name (use versioning, e.g., custom-ubuntu-v1)

> Click Create

**Verify Image Creation**

> Check image status → READY

> Confirm image appears in Images list

**Launch New VM Using Custom Image**

> Go to VM instances → Create Instance

> In Boot disk, select:

> Custom images

> Choose your newly created image

> Create the VM

**Validate Custom Image**

> SSH into new VM

> Verify installed packages/configurations exist

## Screenshots

<img width="1642" height="817" alt="image" src="https://github.com/user-attachments/assets/181c9ba2-4e19-4757-a8e4-3e363c14379d" />

<img width="1620" height="197" alt="image" src="https://github.com/user-attachments/assets/774c78e2-b1bb-40fa-8000-3ebf309a01ba" />

<img width="557" height="907" alt="image" src="https://github.com/user-attachments/assets/048eb9a3-9efd-4e94-9f49-84e09b5e7dde" />

<img width="1897" height="962" alt="image" src="https://github.com/user-attachments/assets/433c895b-2e00-4abf-b1ec-cb05620c6079" />

<img width="850" height="837" alt="image" src="https://github.com/user-attachments/assets/45ddef89-f386-440a-8934-8c3877722319" />

<img width="1278" height="856" alt="image" src="https://github.com/user-attachments/assets/187701de-aff6-427e-9b1a-954ce16aaf84" />
