
Reference: [Azure networking](https://docs.microsoft.com/en-us/azure/networking/networking-overview#connect)
Networking services in Azure provide a variety of networking capabilities

### Connectivity Services
### Application Protection Services
### Application Delivery Serices
### Network Monitoring Services

## Connectivity Services

* VNET -Enables Azure resources to securely communicate with each other, the internet, and on-premises networks

* ExpressRoute - Extends your on-premises networks into the Microsoft cloud over a private connection facilitated by a connectivity provider

* VPN Gateway -Sends encrypted traffic between VNET and On-Premises location over PUBLIC NETWORK

* Azure DNS - DNS using Azure Infrastructure
* Virtuall WAN
* Azure Bastion - Configure secure and seemless RDP/SSH to your VMs over SSL

## Virtual Network
* Azure Virtual Network (VNet) is the fundamental building block for your private network in Azure

* Communicate between Azure resources: You can deploy VMs, and several other types of Azure resources to a virtual network. 
Comlete Reference: [Virtual network integration for Azure services](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-for-azure-services)

* Communication between each Other: VNET Peering
* Communication to the Internet : Outbound is by default. Inbound via Public IP OR Load Balancers
* Commnuication with On-Premises: VPN Gateway andd Express Route

