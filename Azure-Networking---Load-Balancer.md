
## Load Balancer

- Load Balancer distributes inbound flows to backend pool instances, according to rules and health probes

- No SSL Offloading
- Layer 4 Load Balancer
- Supprts TCP and UDP
- Types: Public and Internal

## Why use Load Balancer?

- **Public Load Balancer** : Load balance incoming traffic to VMs 
- **Internal Load Balancer**: Load balance traffic across VMS **inside a virtual network and from on-premises network**
- **Port Forward** traffic to a specific port on specific VM with inbound NAT rules
- Public Load Balancer can provide **outbound connection** from virtual machines in your VNET by translating their PRIVATE IPs to Public IP
-SKUs: Basic and Standard

## Load Balancer has

- a front end
- a rule
- a health probe
- a backend pool

## Fundamental Features

### Load balancing

- Load Balancer uses a hash-based algorithm for distribution of inbound flows and rewrites the headers of flows to backend pool instances accordingly
- Load Balancer uses **5-tuple** hash composed of **Source IP, Source PORT, Destination IP, Destination PORT and Protocol** to map flows
- You can create affinity to specific source IP by opting into 2- or 3-tuple hash

### Port Forwarding

- You can create an inbound NAT rule to port forward traffic from a specific port of a specific frontend IP address to a specific port of a specific backend instance inside the virtual network


### Application agnostic and transparent

- Load Balancer does not terminate or originate flows, interact with the payload of the flow, provides no application layer gateway function
- Protocol handshakes always occur directly between the client and the backend pool instance.
- A response to an inbound flow is always a response from a virtual machine
- No SSL Offloading (it is layer 7 feature)

### Healh Probles

- Maintain the health of backend pool by using health probes
- Supports HTTP, HTTPS and TCP health probes

### Outbound connectios (SNAT)

- All outbound flows from private IP addresses inside your virtual network to public IP addresses on the internet can be translated to a frontend IP address of the Load Balancer.

### Public Load Balancer

- Maps Public IP and Port of incoming traffic to Prive IP and Port of a VM and vice versa
- A Web App deployed in 3 VMS(for high availability) can be opened to the public via a Public Load Balancer
- Session Affinity can be configured

### Internal Load Balancer

- Distributes traffic only to resources inside a VNET or that use a VPN.
- Load Balancer front end IP and VNETs are never exposed to the internet in this scenario

#### Internal Load Balancer use cases
- Within a virtual network
- Cross Premises VNET
- Multi-Tier Applications

## Notes

- Non-zonal frontends become zone-redundant by default when deployed in a region with Availability Zones. A zone-redundant frontend survives zone failure and is served by dedicated infrastructure in all of the zones simultaneously.
- Additionally, you can guarantee a frontend to a specific zone. A zonal frontend shares fate with the respective zone and is served only by dedicated infrastructure in a single zone.

### High Availability Ports


https://docs.microsoft.com/en-gb/azure/load-balancer/load-balancer-multivip-overview


