# Day 6: Exploring Azure Storage Services

## 1. What is Azure Storage?

Azure Storage is a cloud service used to store files, images, videos, backups, logs, and application data.

**Example:** A website can store product images in Blob Storage instead of saving them on its web server.

## 2. Understanding a Storage Account

A storage account is the main resource that provides access to Azure Storage services. We create a storage account first, then create containers or file shares inside it.

Important points:
- The account name must be globally unique.
- Use lowercase letters and numbers only.
- Select a suitable Azure region.
- Select redundancy based on availability and recovery needs.
- For beginner labs, choose **Standard** performance and **StorageV2 (general-purpose v2)**.

### Storage account performance options

| Option | Use |
|---|---|
| Standard | General-purpose storage for most workloads |
| Premium | High-performance storage for supported workloads |

**Remember:** Standard/Premium are performance options. Hot, Cool, Cold, and Archive are Blob access tiers.

## 3. Azure Storage Services (Storage Types)

| Service | What it stores | Example |
|---|---|---|
| Blob Storage | Unstructured object data | Images, videos, backups |
| Azure Files | Managed file shares | Shared office folder |
| Queue Storage | Messages | Background job messages |
| Table Storage | NoSQL key/attribute data | Application records |
| Data Lake Storage Gen2 | Big data and analytics files | Analytics data |
| Managed Disks | VM block storage | Operating system/data disks |

## 4. Blob Storage: Containers and Blobs

- **Storage account:** Main storage resource.
- **Container:** A group that stores blobs.
- **Blob:** The actual file or object.

Example:

```text
Storage Account
└── images (container)
    ├── logo.png
    └── product.jpg
```

### Blob Access Tiers

| Tier | Best for | Simple meaning |
|---|---|---|
| Hot | Frequently accessed data | Used regularly |
| Cool | Infrequently accessed data | Used occasionally |
| Cold | Rarely accessed data | Used very rarely |
| Archive | Long-term storage | Offline storage; restore/rehydrate before reading |

Important:
- Hot, Cool, and Cold are online tiers.
- Archive is offline and must be rehydrated before normal access.
- Early deletion charges may apply to Cool, Cold, and Archive.
- Premium is a performance option, not an access tier.
- Tier availability depends on account type and redundancy configuration.

## 5. Static Website Hosting

Azure Storage can host static websites containing:
- HTML
- CSS
- JavaScript
- Images

The website files are stored in a special container named **$web**.

Example:
- `index.html` = home page
- `error.html` = error page

Static website hosting does not run server-side code such as PHP, Python, or Node.js.

## 6. Azure Files

Azure Files provides managed file shares in Azure.

- **SMB:** Commonly used by Windows computers; supports mapped network drives.
- **NFS:** Available for supported configurations, commonly used by Linux workloads.
- Access can be configured using identity-based authentication or storage credentials, depending on the setup.
- Network access can be restricted using networking settings and private endpoints.

## 7. Storage Redundancy Types

Redundancy keeps copies of data to protect against hardware or datacenter failures.

| Type | Full name | Meaning |
|---|---|---|
| LRS | Locally-redundant storage | Copies kept in one datacenter |
| ZRS | Zone-redundant storage | Copies across availability zones in one region |
| GRS | Geo-redundant storage | Copies replicated to a secondary region |
| RA-GRS | Read-access geo-redundant storage | GRS with read access to the secondary region |
| GZRS | Geo-zone-redundant storage | ZRS in primary region plus replication to a secondary region |
| RA-GZRS | Read-access geo-zone-redundant storage | GZRS with read access to the secondary region |

Easy memory trick:
- **L** = Local
- **Z** = Availability Zones
- **G** = Geo / secondary region
- **RA** = Read Access to the secondary region

The secondary copy in GRS/GZRS is not normally readable unless read access is enabled (RA option). Availability depends on the region and storage account type.

---

# Practical: Azure Storage Using Azure Portal (No CLI)

All practical activities below are performed through the **Azure Portal**. No command-line commands are required.

## Demo 1: Create a Storage Account

1. Sign in to the [Azure Portal](https://portal.azure.com).
2. Search for **Storage accounts**.
3. Click **Create**.
4. Select your subscription.
5. Create a resource group named `rg-storage-demo` (or use an existing lab resource group).
6. Enter a globally unique storage account name, for example `mystudentstore12345`. If unavailable, choose another name.
7. Select a region, such as **Central India**.
8. Under Performance, select **Standard**.
9. Under Redundancy, select **Locally-redundant storage (LRS)** for this basic demo.
10. Click **Review**, then **Create**.
11. Wait for deployment to finish and open the storage account.

**What students learn:** A storage account is the starting point for using Azure Storage.

## Demo 2: Create a Blob Container and Upload a File

1. Open the storage account.
2. Under **Data storage**, select **Containers**.
3. Click **+ Container**.
4. Enter the name `studentfiles`.
5. Keep the public access level as **Private (no anonymous access)**.
6. Click **Create**.
7. Open the `studentfiles` container.
8. Click **Upload**.
9. Select a small image or text file from your computer.
10. Click **Upload**.

**Verify:** The uploaded file should appear in the container.

Students should understand:
- Container = group of files/blobs.
- Blob = uploaded file.
- Private container = anonymous users cannot access its contents.

## Demo 3: Understand Blob Access Tiers

1. Open the `studentfiles` container.
2. Select an uploaded blob.
3. Open its properties or details.
4. Find the **Access tier** setting.
5. Observe the current tier.
6. If the account and blob support it, use **Change tier** to explore Hot, Cool, Cold, or Archive.
7. For this basic demo, leave the file in Hot unless you specifically need to demonstrate a tier change.

**Explain:** Hot is for frequent access. Cool and Cold are for less frequent access. Archive is offline and requires rehydration before reading. Changing tiers can cause charges, so do not change important data just for practice.

## Demo 4: Create an Azure File Share

1. Return to the storage account.
2. Under **Data storage**, select **File shares**.
3. Click **+ File share**.
4. Enter the name `studentshare`.
5. Select a small quota, such as 5 GiB, if the portal asks for one.
6. Click **Create**.
7. Open the file share.
8. Click **Upload** and select a small sample file.
9. Observe the file inside the share.

**Explain:** Azure Files provides a shared folder in the cloud. SMB is commonly used to connect Windows computers to a file share. Actual mounting requires the appropriate network access and authentication configuration.

## Demo 5: Enable Static Website Hosting

First create two files on your computer.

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
  <body>
    <h1>Page not found</h1>
  </body>
</html>
```

Now use the Azure Portal:

1. Open your storage account.
2. Under **Data management**, select **Static website**.
3. Select **Enabled**.
4. Enter `index.html` as the Index document name.
5. Enter `error.html` as the Error document path.
6. Click **Save**.
7. Azure creates the special **$web** container.
8. Open **Containers**, then open **$web**.
9. Click **Upload** and upload both HTML files.
10. Return to **Static website**.
11. Copy the **Primary endpoint** and open it in a browser.

**Expected result:** Your welcome page should appear in the browser.

**Important:** The static website endpoint is publicly accessible. Never upload confidential or private files into the website container.

## Demo 6: Understand Redundancy in the Portal

1. Open the storage account.
2. Select **Data management → Redundancy** (the menu wording may vary).
3. Observe the current redundancy option, such as LRS.
4. Explain the difference between LRS, ZRS, GRS, RA-GRS, GZRS, and RA-GZRS.
5. Do not change redundancy on a production account for a classroom demonstration.

## Quick Revision

- Storage account = main storage resource.
- Blob = object/file; container = group of blobs.
- Azure Files = shared folders using SMB/NFS.
- Queue = messages.
- Table = NoSQL data.
- Hot/Cool/Cold/Archive = Blob access tiers.
- LRS/ZRS/GRS/RA-GRS/GZRS/RA-GZRS = redundancy choices.
- Static website = HTML/CSS/JavaScript hosted from the `$web` container.

## Student Practice

1. Create a storage account using Azure Portal.
2. Create a private container named `studentfiles`.
3. Upload an image or text file.
4. Identify the blob's access tier.
5. Create an Azure file share named `studentshare`.
6. Enable static website hosting and open the website endpoint.
7. Explain the difference between Hot and Archive.
8. Explain the difference between LRS and GRS.

## Cleanup

After the practical, delete only the demo resource group if it is no longer needed.

1. Search for **Resource groups** in Azure Portal.
2. Open `rg-storage-demo`.
3. Confirm it contains only the resources created for this lab.
4. Select **Delete resource group** and confirm.

Deleting a resource group deletes all resources inside it. Do not delete a group that contains resources you want to keep.
