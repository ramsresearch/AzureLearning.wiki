
## Load Balancer

- Load Balancer distributes inbound flows to backend pool instances, according to rules and health probes

- Layer 4 Load Balancer
- Supprts TCP and UDP
- Types: Public and Internal

## Why use Load Balancer?

- **Public Load Balancer** : Load balance incoming traffic to VMS 
- **Internal Load Balancer**: Load balance traffic across VMS **inside a virtual network and from on-premises network**
- **Port Forward** traffic to a specific port on specific VM with inbound NAT rules
- Public Load Balancer can provide outbound connecction from virtual machines in your VNET by translating their PRIVATE IPs to Public IP
-SKUs: Basic and Standard,
