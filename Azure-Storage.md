## Azure Storage

* Azure Storage is a Microsoft-managed service providing cloud storage


## Advantages 

### Durable, Highly Available and Reduntant
* Redundancy ensures that your data is safe in the event of transient hardware failures
* You can opt to replicate data across datacenters or geographical regions 

### Scalable
* Massively scalable

### Secure
* All data written to Azure Storage is encrypted by the service
* Storage provides you with fine-grained control over accessibility

### Managed Service
* Microsoft manages hardware maintenance and updates


## Storage Services

### Blob 
* object store for text and binary data - images, documents, videos, audios etc
* store for analytics data, backup, disaster recovery and archiving
* can be accessed over HTTP and HTTPS
* Blobs can be accessed using URL, storage REST API, Azure CLI, Azure PowerShell and Client libraries

### Files 
* network file shares for cloud and on premises deployments
* accessed using Server Message Block(SMB) protocol so multiple VMs can share files with read and write access
* private assets can be accessed with a SAS token
* diagnostics logs and metrics are some example usages

### Queues 
* storage for reliable messaging
* upto 64 KB in size

### Tables 
* NoSQL store structured data
* key/value store
* storage accout has limitation to number of tables
* data can be accessed using OData, LINQ and WCF.
* now cosmos db has another table storage with high throughput

### Disk Storage
* azre managed disk is a virtual hard disk - VHD.
* stored as page blobs
* managed(backups etc) are done by azure


## Data lake Gen2


## Types of Storage Accounts

* all storage accounts(following) are encrypted using SSE(storage service encrypted) for data **at rest**

### General Purpose V2
* storage acct for blobs, files, queues and tables
* recommended for most scenarios
* standard and premium tiers
* hot, cool and archieve tiers
* LRS, GRS, RA-GRS, ZRS, GZRS, RA-GZRS

### General Purpose V1
* **legacy** accts for blobs, files, queues and tables
* standard and premium tiers
* LRS, GRS and RA-GRS

### Block Blob Storage
* **blob-only** with **PREMIUM performance**
* good for high transaction objects using smaller size objects which require **low latency**
* premium only tier
* LRS

### File Storage
* **files-only** with PREMIUM performance
* premium only tier
* LRS

### Blob Storage
* **legacy blob-only** storage
* standard only tier
* hot, cool and archieve tiers
* LRS, GRS and RA-GRS

## Securing access to storage accts

### Azure AD integration for blob and queue data
### Azure AD authorization over SMB for files
### Shared Key for Blob, Queue, Tables and Files
### Shared Access Signatures(SAS)
### Anonymous access to Containers and Blobs

