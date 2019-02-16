### Virtual Machine Basics
- IaaS offering
- provides on-demand, scalable computing resources
- more control over the environment
- **you are responsible for** - configuring, patching, installing software, backups etc.

### Design consideration before creating a VM
- application resource names
- location
- VM Size (memory, cpu, storage)
- VM Count and scability requirements(current limit is 20 per subscription)
- OS
- Startup configuration
- related resources
- Network security strategy??
- Software/tools configuration, installation and patching strategy??

### Related Resources
- **a VM needs:**
- Resource Group **(required)**
- Storage Account(to store OS and Data disk) **(required)**
- Virtual Network **(required)**
- Subnet **(required)**
- Virtual Network Interface Card **(required)**
- Public Address
- Data disks 

### Availability
- to ensure 99.95 availability, you need to have two or more instance inside an **availability set**. This ensures your vm instances are distributed acrosss mulltiple **FAULT and UPDATE domains**



