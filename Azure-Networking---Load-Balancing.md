## Azure Load Balancing Services

* reference: [Load Balancing References](https://docs.microsoft.com/en-us/azure/traffic-manager/traffic-manager-load-balancing-azure?toc=%2fazure%2fnetworking%2ftoc.json)

Azure provides multiple global and regional services.

### Global

- Azure Traffic Manager (DNS Level)
- Azure Front Door Services (Layer 7)

### Regional

- Application Gateway (Layer 7)
- Load Balancer (Layer 4)

## Notes

- Global load balancer route traffic across Azure (Azure, other coulds, Hybrid Cloud, on-premises)
- Regional Load Balancers route traffic within a Azure region

## Choosing a Global Load Balancer (Traffic Manager and Front Door Service)

### Similarities(Supported by both)

- Multi-Geo redundance
- Closest region routing

### Differences

- Traffic Manager supports ANY PROTOCOL(HTTP, TCP, UDP), Front Door Supports HTTP
- Traffic doesn't flow through Traffic Manager, It does in Front Door Service
- Front Door supports Dynamic Web Accelaration but not Traffic Manager
- Front Door supports Path based Routing but Traffic Manager is not
- Front Door has WAF support but not Traffic Manager

## Choosing a Regional Load Balancer

- Choose Load Balancer to balance traffic beteen VMs or Service endpoints, for all other solutions choose Application Gateway as it has many more supports


## Traffic Manager

* Global DNS Load Balancing
* Uses health proble to send traffic to healthy endpoint
* Client directly connects to the endpoint

### Traffic Manager Routing Methods

* Performance : Routed to closest endpoint in terms of LATENCY
* Priority : Directs all traffic to one endpoint with other endpoints as backup
* Weighted Round Robin: Directs traffic based on weighting
* Geography-Based: Directs traffic based on region
* Subnet based Routing: Directs traffic based on the user's subnet
* Multi Value Routing:

## Application Gateway

* Routes HTTP Traffic
* Limited to a Region
* Layer 7 Loadbalancing
* SSL Termination
* HTTP/2 Support
* HTTP Redirects and Rewrites
* URL based Routing
* WAF support
* Multi-Site Hosting

## Load Balancer

* Layer 4 Load Balancer services for TCP and UDP protocol
* Two Types Public and Internal

## Any combination of the above can be used in Load balancing solution
