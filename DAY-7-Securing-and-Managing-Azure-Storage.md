# Day 7: Securing and Managing Azure Storage

## 1. Why secure Azure Storage?

Storage can contain important business data, backups, documents, and application files. We should control:
- Who can access the storage account.
- What actions a user or application can perform.
- How data is protected.
- How old data is stored or deleted.
- Which networks can connect.

## 2. Three ways to provide access

| Method | Meaning | Best use |
|---|---|---|
| Access keys | Two account-level secret keys | Applications that require shared-key authentication |
| SAS | Limited-time token with selected permissions | Temporary or limited access |
| RBAC | Azure role-based access control | Give users or identities specific permissions |

**Easy example:**
- Access key = master key for the storage account.
- SAS = temporary pass with selected permissions and expiry.
- RBAC = give a person a role such as Reader or Contributor.

## 3. Access keys

A storage account has two keys: key1 and key2.

Important:
- Anyone with an account key may get broad access to storage data.
- Never paste keys into public GitHub repositories, screenshots, or source code.
- Use Azure Key Vault or another secure secret store when an application must use a key.
- Rotate keys carefully. Update applications before disabling the old key.

### View keys in Azure CLI

This command displays secrets. Run it only in a trusted terminal and do not share the output.

```bash
az storage account keys list \
  --resource-group rg-storage-demo \
  --account-name mystudentstore12345 \
  --output table
```

Do not use account keys in student notes, scripts committed to GitHub, or public demonstrations.

## 4. Shared Access Signature (SAS)

A SAS is a signed token that grants limited access to a storage resource.

A SAS can control:
- Permissions: read, write, create, delete, list.
- Start and expiry time.
- Allowed protocol (HTTPS is recommended).
- Resource scope.

### SAS types

| SAS type | Meaning |
|---|---|
| User delegation SAS | Signed using Microsoft Entra credentials; recommended for Blob Storage when supported |
| Service SAS | Access to a specific storage service resource; signed using an account key |
| Account SAS | Access to one or more storage services and resource types; signed using an account key |

**Security rule:** Give only the permissions required and use a short expiry. Prefer user delegation SAS for Blob Storage rather than account-key-signed SAS where possible.

### Demo: Create a short-lived user delegation SAS for a blob

Prerequisites:
- Azure CLI logged in using `az login`.
- The signed-in identity has the required Blob data permissions and permission to request a user delegation key.
- A blob named `sample.txt` exists in container `studentfiles`.

Run in Bash:

```bash
EXPIRY=$(date -u -d '1 hour' '+%Y-%m-%dT%H:%MZ')

az storage blob generate-sas \
  --account-name mystudentstore12345 \
  --container-name studentfiles \
  --name sample.txt \
  --permissions r \
  --expiry "$EXPIRY" \
  --auth-mode login \
  --as-user \
  --https-only \
  --output tsv
```

The output is a secret SAS token. Do not post it publicly or commit it to GitHub. It allows read access to that blob until it expires. For Windows PowerShell, create the expiry with:

```powershell
$expiry = (Get-Date).ToUniversalTime().AddHours(1).ToString("yyyy-MM-ddTHH:mmZ")
```

Then use `$expiry` in the Azure CLI command (run the command in PowerShell syntax).

## 5. RBAC (Role-Based Access Control)

RBAC controls which users, groups, or managed identities can perform actions.

Common storage roles:

| Role | What it allows |
|---|---|
| Reader | View Azure resource settings; does not automatically read blob contents |
| Contributor | Manage the Azure resource; does not automatically grant data access |
| Storage Blob Data Reader | Read and list blob data |
| Storage Blob Data Contributor | Read, write, and delete blob data |
| Storage Blob Data Owner | Full control over blob data and access control |

**Important:** Management-plane roles and data-plane roles are different. For example, Reader does not automatically allow someone to download blobs.

### Portal demo: Assign Blob Reader

1. Open the storage account in Azure Portal.
2. Select **Access Control (IAM)**.
3. Select **Add → Add role assignment**.
4. Search for **Storage Blob Data Reader**.
5. Select the role and click **Next**.
6. Select **User, group, or service principal**.
7. Choose a test user and review the assignment.
8. Click **Review + assign**.

The selected user can read blob data within the assignment scope. Use the smallest scope and permissions required.

## 6. Storage encryption

Encryption protects data so it cannot be understood without the correct key.

Azure Storage encrypts data at rest by default.

Main options:
- **Microsoft-managed keys:** Azure manages the encryption keys. This is the default and simplest option.
- **Customer-managed keys (CMK):** Your organization controls the key in Azure Key Vault or Managed HSM.
- **Infrastructure encryption:** An additional layer of encryption at the infrastructure level, where supported.
- **Encryption scopes:** Apply different encryption settings to blobs within a storage account.

Encryption in transit:
- Use HTTPS to protect data while it moves between a client and Azure.
- Prefer secure transfer required on the storage account.

### Portal demo: Check encryption

1. Open the storage account.
2. Select **Security + networking → Encryption**.
3. Review encryption type and key management.
4. Keep Microsoft-managed keys for this beginner lab.
5. Check that **Secure transfer required** is enabled under the account configuration.

Do not change production encryption keys during a classroom demo.

## 7. Lifecycle management rules

Lifecycle management automatically moves or deletes blobs based on their age or last-access conditions.

Example:
- After 30 days, move a blob from Hot to Cool.
- After 90 days, move it to Archive.
- After 365 days, delete it.

Rules can reduce storage costs, but test them carefully. Archive data is offline and must be rehydrated before normal access. Lifecycle actions depend on account type, blob type, and tier support.

### Demo: Create a lifecycle policy

Create a file named `lifecycle.json` with this content:

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "studentBlobLifecycle",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["studentfiles/"]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        }
      }
    }
  ]
}
```

Apply the policy:

```bash
az storage account management-policy create \
  --account-name mystudentstore12345 \
  --resource-group rg-storage-demo \
  --policy @lifecycle.json
```

View the policy:

```bash
az storage account management-policy show \
  --account-name mystudentstore12345 \
  --resource-group rg-storage-demo
```

**Important for the lab:** These are real automatic actions. Use a demo storage account and test with non-important files. Lifecycle rules run in the background; do not expect a blob to move tiers immediately after creating the rule. Do not use short test ages on a storage account containing important data.

## 8. Azure Storage Explorer

Azure Storage Explorer is a desktop application for viewing and managing Azure Storage.

You can use it to:
- Connect to an Azure account.
- Browse storage accounts.
- Open Blob containers and upload/download files.
- Browse Azure Files shares.
- View Queue and Table data.
- Manage blobs and file shares based on your permissions.

### Easy demo

1. Install **Microsoft Azure Storage Explorer** from the official Microsoft website.
2. Open Storage Explorer.
3. Select **Sign in with Azure**.
4. Sign in using your Azure account.
5. Expand **Storage Accounts**.
6. Open your storage account.
7. Open **Blob Containers → studentfiles**.
8. Upload a small text file.
9. Download the same file.
10. Open **File Shares → studentshare** and view the share.

Storage Explorer uses the permissions and authentication method of the signed-in identity. If access is denied, check RBAC data roles and network restrictions. Do not share account keys or SAS tokens with students.

## 9. Practical classroom checklist

| Task | What students should do |
|---|---|
| Access keys | Find the Access keys page; do not reveal or share the values |
| SAS | Explain expiry and read-only permission |
| RBAC | Identify Storage Blob Data Reader role |
| Encryption | Find the Encryption page and identify the key type |
| Lifecycle | Read the example policy and explain the age conditions |
| Storage Explorer | Sign in, browse a container, upload and download a file |

## 10. Cleanup

If the Day 6 and Day 7 lab resources are no longer needed:

```bash
az group delete --name rg-storage-demo --yes --no-wait
```

This deletes all resources in that resource group. Check the resource group first and do not run this command if it contains anything you want to keep.

## Quick revision

- Access key = account-level secret.
- SAS = limited permissions and expiry.
- RBAC = assign roles to users, groups, and identities.
- Encryption at rest = protects stored data.
- HTTPS = protects data in transit.
- Lifecycle = automatically moves or deletes eligible blobs.
- Storage Explorer = desktop GUI to manage Azure Storage.

## Student practice

1. Explain the difference between Access Key, SAS, and RBAC.
2. Why should a SAS token have an expiry time?
3. Does the Azure Reader role automatically allow downloading blobs?
4. What is the difference between Microsoft-managed and customer-managed keys?
5. Create a lifecycle rule on a demo account and explain its actions.
6. Upload and download a blob using Storage Explorer.
