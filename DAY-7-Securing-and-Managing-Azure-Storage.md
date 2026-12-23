# Day 7: Securing and Managing Azure Storage

## 1. Why Secure Azure Storage?

Azure Storage can contain business files, backups, documents, and application data. We must control:
- Who can access the storage account.
- What actions a user can perform.
- How data is protected.
- How old data is stored or deleted.
- Which networks can connect.

## 2. Three Ways to Provide Access

| Method | Meaning | Best use |
|---|---|---|
| Access Keys | Two account-level secret keys | Applications that use shared-key authentication |
| SAS | Limited-time token with selected permissions | Temporary access to a resource |
| RBAC | Role-Based Access Control | Give users or identities specific permissions |

Easy example:
- **Access key** = master key for the storage account.
- **SAS** = temporary pass with selected permissions and expiry.
- **RBAC** = give a person a role such as Blob Data Reader.

## 3. Storage Account Access Keys

A storage account has two keys: **key1** and **key2**.

Important points:
- Anyone with an account key may get broad access to storage data.
- Never share keys in screenshots, public GitHub repositories, or source code.
- Store application secrets securely, for example in Azure Key Vault.
- Rotate keys carefully so applications are updated before the old key is disabled.

### Portal Demo: View Access Keys (Do Not Share Them)

1. Open **Azure Portal**.
2. Search for **Storage accounts**.
3. Open your demo storage account.
4. Under **Security + networking**, select **Access keys**.
5. Observe that Azure provides key1 and key2.
6. Do not copy, display, or share the key values during the class.
7. Explain that applications can use these keys for authentication.

## 4. Shared Access Signature (SAS)

A SAS is a signed token that provides limited access to a storage resource.

A SAS can control:
- **Permissions:** Read, write, create, delete, or list.
- **Start and expiry time:** When access begins and ends.
- **Allowed protocol:** HTTPS is recommended.
- **Resource scope:** Which resource the token can access.

### SAS Types

| SAS type | Meaning |
|---|---|
| User delegation SAS | Signed using Microsoft Entra credentials; recommended for Blob Storage where supported |
| Service SAS | Access to a specific service resource; signed using an account key |
| Account SAS | Access to selected storage services and resource types; signed using an account key |

**Security rule:** Give only the required permissions and use a short expiry. Prefer user delegation SAS for Blob Storage where possible.

### Portal Demo: Generate a SAS for a Blob

1. Open your storage account in Azure Portal.
2. Select **Data storage → Containers**.
3. Open the `studentfiles` container.
4. Select a sample blob (file).
5. Look for **Generate SAS** or **Generate SAS token** in the blob actions.
6. Select only **Read** permission for this demonstration.
7. Set a short expiry time, such as one hour.
8. Select HTTPS-only if the option is available.
9. Generate the SAS.
10. Explain that the generated URL/token is a secret. Do not paste it into public chats, screenshots, or GitHub.

**Note:** Portal options can differ by resource and account configuration. If the blob-level SAS option is not available, explain the SAS settings without generating a token. Do not enable public anonymous access as a workaround.

## 5. RBAC (Role-Based Access Control)

RBAC controls which users, groups, or managed identities can perform actions on Azure resources and data.

Common roles:

| Role | What it allows |
|---|---|
| Reader | View Azure resource settings; does not automatically read blob contents |
| Contributor | Manage Azure resources; does not automatically grant data access |
| Storage Blob Data Reader | Read and list blob data |
| Storage Blob Data Contributor | Read, write, and delete blob data |
| Storage Blob Data Owner | Full control over blob data and data permissions |

**Important:** Management roles and data roles are different. For example, the general Reader role does not automatically allow someone to download blobs.

### Portal Demo: Assign Storage Blob Data Reader

1. Open the storage account in Azure Portal.
2. Select **Access Control (IAM)**.
3. Select **Add → Add role assignment**.
4. Search for **Storage Blob Data Reader**.
5. Select the role and click **Next**.
6. Choose **User, group, or service principal**.
7. Select a test user.
8. Click **Review + assign**.
9. Explain that the selected user can read blob data within the assigned scope.

Use a test account and the smallest required scope. You need permission to assign roles. Remove the temporary assignment after the demonstration if it is no longer required.

## 6. Storage Encryption

Encryption protects data so it cannot be understood without the correct key.

Azure Storage encrypts data at rest by default.

### Main Encryption Options

| Option | Meaning |
|---|---|
| Microsoft-managed keys | Azure manages the encryption keys; simplest default option |
| Customer-managed keys (CMK) | Organization controls keys using Azure Key Vault or Managed HSM |
| Infrastructure encryption | Additional encryption layer where supported |
| Encryption scopes | Apply different encryption settings to blobs within a storage account |

### Encryption in Transit

- Use HTTPS to protect data while it travels between a client and Azure.
- Enable **Secure transfer required** on the storage account.

### Portal Demo: Check Encryption

1. Open your storage account.
2. Select **Security + networking → Encryption**.
3. Review the encryption type and key management setting.
4. For this beginner lab, keep Microsoft-managed keys.
5. Find the **Secure transfer required** setting under the storage account configuration.
6. Confirm that secure transfer is enabled.

Do not change production encryption keys during a classroom demo.

## 7. Lifecycle Management Rules

Lifecycle management automatically moves or deletes eligible blobs based on their age or last-access conditions.

Example:
- After 30 days, move a blob from Hot to Cool.
- After 90 days, move it to Archive.
- After 365 days, delete it.

### Portal Demo: Create a Lifecycle Management Rule

1. Open your storage account.
2. Under **Data management**, select **Lifecycle management**.
3. Select **Add a rule**.
4. Enter the rule name: `student-lifecycle-rule`.
5. Choose the rule scope. For the demo, apply it only to the `studentfiles` container if the portal offers that filter.
6. Under the **Base blobs** actions, explore the options to move blobs to Cool or Archive.
7. Explore the option to delete blobs.
8. Review the conditions, such as days after last modification.
9. For a safe classroom demonstration, review the actions but do not enable an automatic delete action on files you need.
10. Review and save only if you are using a dedicated demo account and understand the policy.

**Important:** Lifecycle policies run in the background; changes are not immediate. Archive blobs are offline and must be rehydrated before normal reading. Rules and available actions depend on the account and blob configuration. Never test automatic deletion on important data.

## 8. Azure Storage Explorer

Azure Storage Explorer is a desktop application used to view and manage Azure Storage.

You can use it to:
- Connect to an Azure account.
- Browse storage accounts.
- Open Blob containers and upload/download files.
- Browse Azure Files shares.
- View Queue and Table data.
- Manage storage resources according to your permissions.

### Easy Demo: Azure Storage Explorer

1. Install **Microsoft Azure Storage Explorer** from the official Microsoft website.
2. Open Storage Explorer.
3. Select **Sign in with Azure**.
4. Sign in with your Azure account.
5. Expand **Storage Accounts**.
6. Open your storage account.
7. Open **Blob Containers → studentfiles**.
8. Upload a small text file.
9. Download the same file.
10. Open **File Shares → studentshare** and view the share.

Storage Explorer uses the permissions and authentication method of the signed-in identity. If access is denied, check RBAC data roles and network restrictions. Do not share account keys or SAS tokens with students.

## 9. Practical Classroom Checklist

| Task | What students should do |
|---|---|
| Access Keys | Find the Access keys page and identify key1/key2 without revealing values |
| SAS | Understand read permission and expiry |
| RBAC | Assign or observe the Storage Blob Data Reader role |
| Encryption | Find the Encryption page and identify the key type |
| Lifecycle | Explore a rule and understand its age conditions |
| Storage Explorer | Sign in, browse a container, upload and download a file |

## 10. Cleanup

After the demonstration:
1. Remove any temporary RBAC role assignment that is no longer needed.
2. Remove or disable any test SAS access if applicable; otherwise allow the short expiry to pass.
3. Review and remove any lifecycle rule created only for the demo.
4. Delete the demo resource group only if it contains no resources you want to keep.

To delete a resource group, open **Resource groups** in Azure Portal, select the demo group, choose **Delete resource group**, and confirm. This deletes every resource inside it.

## Quick Revision

- **Access key** = account-level secret.
- **SAS** = limited permissions and expiry.
- **RBAC** = assign roles to users, groups, and identities.
- **Encryption at rest** = protects stored data.
- **HTTPS** = protects data in transit.
- **Lifecycle management** = automatically moves or deletes eligible blobs.
- **Storage Explorer** = desktop GUI to manage Azure Storage.

## Student Practice

1. Explain the difference between Access Key, SAS, and RBAC.
2. Why should a SAS token have an expiry time?
3. Does the Azure Reader role automatically allow downloading blobs?
4. What is the difference between Microsoft-managed and customer-managed keys?
5. What does a lifecycle rule do?
6. Upload and download a blob using Storage Explorer.
7. Why should we never share storage account keys publicly?
