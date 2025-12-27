# Step-by-Step: Create Boot Disk Backup Policy (Snapshot Schedule)

1️⃣ Go to Snapshot Schedules

GCP Console → Compute Engine

Click Snapshots

Go to Snapshot schedules

Click Create schedule

2️⃣ Define Snapshot Policy Settings

Name: boot-disk-backup-policy

Region: Same as VM disk

Frequency:

Hourly / Daily / Weekly

Start time: Choose low-usage time

3️⃣ Set Retention Policy

Number of snapshots to retain (e.g., 7, 14, 30)

Older snapshots auto-deleted

Helps control cost

4️⃣ (Optional) Set Snapshot Storage Location

Multi-region (recommended)

Or single region for cost saving

5️⃣ Create Snapshot Schedule

Click Create

✅ Backup policy is now ready.

## Screenshots

<img width="584" height="961" alt="image" src="https://github.com/user-attachments/assets/0b6482d7-62c8-4613-b88f-243398aa1ee4" />

<img width="1630" height="930" alt="image" src="https://github.com/user-attachments/assets/095869ad-998d-4a58-b9a7-bde6d4bed44c" />

<img width="951" height="822" alt="image" src="https://github.com/user-attachments/assets/042d22b4-4015-442f-8db0-a0b48edc0b23" />

<img width="889" height="771" alt="image" src="https://github.com/user-attachments/assets/107c2370-d469-4bd9-9735-c22eda1d1f30" />

<img width="1666" height="672" alt="image" src="https://github.com/user-attachments/assets/15f77d25-7ee8-4722-8443-d8a50baf0dbf" />
