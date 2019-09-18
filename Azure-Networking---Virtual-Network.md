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

- **Through VNET**: All the resources(VMs, [etc](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-for-azure-services)) deployed to a VNET can talk to each other.

- **Through a VNET Service Endpoint**: VNET's private IP and Identity can be extended to Azure Services like Storage, SQL Databases. Service endpoints allow you to secure resources to **ONLY a VNET**

- **Through VNET Peering**: You can connect virtual networks to each other, enabling resources in either virtual network to communicate with each other

## Communicate with On-Premises

- **Point to Site VPN**: Established between a virtual network and a single computer. **Communication is encrypted**.

- **Site to Site VPN**: Established between your on-premises VPN device and an Azure VPN Gateway.**Communication is encrypted**

- **Express Route**:Established between your network and Azure, **through an ExpressRoute partner. Connection is PRIVATE. Traffic does not go over the internet**

## Filter Network Traffic

- ** NSG and ASG can contain Inbound and Outbound security rules
- **Network Virtual Appliances** - A VM that performs a network function, such as a firewall, WAN optimization, or other network function.

## Route Network Traffic

By default traffic is routed between VNETs, On-Premises network and Internet. But you can override it with

- **Route tables**: custom rules with routes for each **Subnet**
- **Border Gateway Protocol(BGP) Routes**: You can propagate your on-premises BGP routes to your virtual networks.

## Security Groups

- filter network traffic to and from Azure resources
- **Security Rules** filter network to and from Azure resources.

### Security Rules

- Contains  zero or mores rules
- Each rules has a **Name, Priority(100 and 4096), Source or Destination, Protocol, Direction, Port Range, Action**
- **Lower number have higher priority**
- Once traffic matches a rule, processing stops.

- Source and Destination can be **Any, IP, CIDR block, Service Tag, ASG.
- use **Private Address of the Resource. Network security groups are processed after Azure translates a public IP address to a private IP address for inbound traffic, and before Azure translates a private IP address to a public IP address for outbound traffic**.
- You can add **augmented security rule** too.
- **Protocol** : TCP, UDP, ICMP or Any
- **Direction**: Inbound, Outbound
- **Port Range** : 80 or 100000-10005
- **Action** : Allow or Deny



Reference: https://docs.microsoft.com/en-us/azure/virtual-network/security-overview






