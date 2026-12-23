# Day 6: Exploring Azure Storage Services

## 1. What is Azure Storage?

Azure Storage is a cloud service used to store files, images, videos, backups, logs, and application data.

**Simple example:** A website can store its product images in Blob Storage instead of storing them on the web server.

## 2. Storage account

A storage account is the main container for Azure Storage services. You create a storage account first, then create services such as containers or file shares inside it.

Important points:
- Account name must be globally unique.
- Use lowercase letters and numbers only.
- Choose a region close to your users.
- Choose redundancy based on availability and disaster-recovery needs.
- General-purpose v2 (StorageV2) is the normal choice for most learning and general workloads.

### Main Azure Storage account / performance options

| Account or performance option | Used for |
|---|---|
| Standard general-purpose v2 | Blob, Files, Queue, Table |
| Premium block blob | High-performance blob workloads |
| Premium file shares | High-performance Azure Files |
| Premium page blobs | Page blob workloads, including scenarios that use unmanaged disks |

**Remember:** Standard/Premium describes performance/account options. Hot, Cool, Cold, and Archive are Blob access tiers.

## 3. Azure Storage services (storage types)

| Service | What it stores | Simple example |
|---|---|---|
| Blob Storage | Unstructured object data | Images, videos, backups |
| Azure Files | Managed file shares using SMB/NFS | Shared office folder |
| Queue Storage | Messages | Background job messages |
| Table Storage | NoSQL key/attribute data | Simple application records |
| Azure Data Lake Storage Gen2 | Big data analytics storage built on Blob Storage | Analytics data lake |
| Managed Disks | Block storage for Azure virtual machines | VM operating system/data disk |

## 4. Blob Storage: containers and blobs

- **Storage account:** Main storage resource.
- **Container:** Folder-like grouping for blobs.
- **Blob:** The actual object/file.

Example structure:

```text
mystorageaccount
└── images (container)
    ├── logo.png
    └── product.jpg
```

### Blob access tiers

| Tier | Best for | Important point |
|---|---|---|
| Hot | Data accessed frequently | Higher storage cost, lower access cost |
| Cool | Data accessed occasionally | Lower storage cost; retrieval costs apply |
| Cold | Data accessed rarely | Lower storage cost than Cool; retrieval costs apply |
| Archive | Long-term data rarely accessed | Offline; rehydration is required before reading |

Notes:
- Hot, Cool, and Cold are online tiers.
- Archive data is offline. It must be rehydrated to an online tier before normal reading.
- Early deletion charges may apply to Cool, Cold, and Archive.
- Premium is a performance tier, not an access tier.
- Availability of tiers depends on the storage account and redundancy configuration.

## 5. Static Website Hosting

Static website hosting serves HTML, CSS, JavaScript, and images directly from a storage account.

Example:
- `index.html` = home page
- `error.html` = error page
- Files are stored in the special `$web` container.

It is suitable for static websites. It does not run server-side code such as PHP, Python, or Node.js.

## 6. Azure Files

Azure Files provides managed file shares in Azure.

- SMB: commonly used by Windows and supports mapped network drives.
- NFS: available for supported configurations, commonly Linux workloads.
- Access options include identity-based authentication, storage account keys, and a SAS where supported by the operation/tool.
- Network access can be restricted using storage networking settings and private endpoints.

### Azure Files demo using Azure CLI

Run these commands in Azure Cloud Shell (Bash) or a terminal with Azure CLI logged in. Replace the storage account name with a globally unique lowercase name.

```bash
az login

az group create --name rg-storage-demo --location centralindia

az storage account create \
  --name mystudentstore12345 \
  --resource-group rg-storage-demo \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2

az storage share-rm create \
  --resource-group rg-storage-demo \
  --storage-account mystudentstore12345 \
  --name studentshare \
  --quota 5
```

Upload a sample file (first create or upload `sample.txt` in your current folder):

```bash
az storage file upload \
  --account-name mystudentstore12345 \
  --share-name studentshare \
  --source sample.txt \
  --path sample.txt \
  --auth-mode login
```

List files:

```bash
az storage file list \
  --account-name mystudentstore12345 \
  --share-name studentshare \
  --auth-mode login \
  --output table
```

If login-based data access is denied, an administrator must grant an appropriate Azure Files data role or configure the required authentication. Do not make the storage account public just to fix an access error.

## 7. Storage redundancy types

Redundancy keeps copies of data to help protect against hardware or datacenter failures.

| Type | Full name | What it protects against |
|---|---|---|
| LRS | Locally-redundant storage | Keeps multiple copies in one datacenter |
| ZRS | Zone-redundant storage | Copies data across availability zones in one region |
| GRS | Geo-redundant storage | Copies data to a secondary region |
| RA-GRS | Read-access geo-redundant storage | GRS plus read access to the secondary region |
| GZRS | Geo-zone-redundant storage | ZRS in primary region plus replication to secondary region |
| RA-GZRS | Read-access geo-zone-redundant storage | GZRS plus read access to the secondary region |

**Easy memory trick:**
- L = Local
- Z = Availability Zones
- G = Geo / secondary region
- RA = Read Access to secondary region

The secondary copy in GRS/GZRS is normally not readable unless read access is enabled (RA option). Redundancy availability depends on region and account type.

## 8. Practical demo: Create a Blob container and upload a file

### Step 1: Create a storage account

Use the account created earlier, or create one:

```bash
az storage account create \
  --name mystudentstore12345 \
  --resource-group rg-storage-demo \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

### Step 2: Create a private container

```bash
az storage container create \
  --name studentfiles \
  --account-name mystudentstore12345 \
  --auth-mode login
```

### Step 3: Upload a file

Create a file named `sample.txt` in your current directory, then run:

```bash
az storage blob upload \
  --account-name mystudentstore12345 \
  --container-name studentfiles \
  --name sample.txt \
  --file sample.txt \
  --auth-mode login
```

### Step 4: List blobs

```bash
az storage blob list \
  --account-name mystudentstore12345 \
  --container-name studentfiles \
  --auth-mode login \
  --output table
```

### Step 5: Download the blob

```bash
az storage blob download \
  --account-name mystudentstore12345 \
  --container-name studentfiles \
  --name sample.txt \
  --file downloaded-sample.txt \
  --auth-mode login
```

## 9. Static website hosting demo

Create two simple files in your current directory.

**index.html**
```html
<html>
  <body>
    <h1>Welcome to Azure Static Website</h1>
    <p>My first website hosted using Azure Storage.</p>
  </body>
</html>
```

**error.html**
```html
<html>
  <body><h1>Page not found</h1></body>
</html>
```

Enable static website hosting:

```bash
az storage blob service-properties update \
  --account-name mystudentstore12345 \
  --static-website \
  --index-document index.html \
  --404-document error.html \
  --auth-mode login
```

Upload the website files to the special `$web` container:

```bash
az storage blob upload \
  --account-name mystudentstore12345 \
  --container-name '$web' \
  --name index.html \
  --file index.html \
  --auth-mode login \
  --overwrite

az storage blob upload \
  --account-name mystudentstore12345 \
  --container-name '$web' \
  --name error.html \
  --file error.html \
  --auth-mode login \
  --overwrite
```

Get the website endpoint:

```bash
az storage account show \
  --name mystudentstore12345 \
  --resource-group rg-storage-demo \
  --query "primaryEndpoints.web" \
  --output tsv
```

Open the returned endpoint in a browser. Static website hosting makes the website endpoint public to visitors; do not upload private files into `$web`.

## 10. Azure Portal demo

1. Open **Storage accounts** in the Azure Portal.
2. Select your storage account.
3. Open **Data storage → Containers**.
4. Create a container named `studentfiles`.
5. Upload a small text or image file.
6. Open **Data storage → File shares** and create a share named `studentshare`.
7. Open **Static website** and enable it.
8. Note the primary endpoint.

## 11. Cleanup (avoid unnecessary charges)

After the demo, delete the complete demo resource group if it is not being used for another lab:

```bash
az group delete --name rg-storage-demo --yes --no-wait
```

This deletes all resources inside that resource group.

## Quick revision

- Storage account = main storage resource.
- Blob = object/file; container = group of blobs.
- Azure Files = shared folders using SMB/NFS.
- Queue = messages; Table = NoSQL data.
- Hot/Cool/Cold/Archive = Blob access tiers.
- LRS/ZRS/GRS/RA-GRS/GZRS/RA-GZRS = redundancy choices.
- Static website = HTML/CSS/JavaScript hosted from the `$web` container.

## Student practice

1. Create a storage account.
2. Create a private blob container.
3. Upload and download a text file.
4. Create an Azure file share.
5. Enable static website hosting and open the website endpoint.
6. Explain the difference between Hot and Archive tiers.
7. Explain the difference between LRS and GRS.
