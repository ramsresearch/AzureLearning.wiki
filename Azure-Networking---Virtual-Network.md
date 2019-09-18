## Virtual Network (VNET)

VNET is the fundamental building block for your private network in Azure. It enables many resources to securely communicate with each other, to the internet and the on-premises networks.

### Address Space

When creating a VNet, you must specify a custom private IP address space using public and private (RFC 1918) addresses

### Subnets

Subnets enable you to segment the VNET into one or more sub-networks and allocate a portion of the VNET's address space to each subnet.

**You can secure resources within subnets using Network Security Groups**

### Regions

**VNet is scoped to a single region/location**

### Subscription

**VNET is scoped to a subscription**

## Best Practice

- Ensure non-overlapping address space
- Subnet should not cover the entire address space
- Better to fewer larger VNETS than more small VNETs
- **Secure VNET with NSG**

## Communicate with INTERNET

- VNET can communicate outbound to the internet by default with public IP or public load balancer IP.

## Communicate between Azure Resources

- **Through VNET**: All the resources(VMs, [etc](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-for-azure-services)) deployed to a VNET can talk to each other



