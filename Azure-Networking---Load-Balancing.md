## Azure Load Balancing Service Offerings
* reference: [Load Balancing References](https://docs.microsoft.com/en-us/azure/traffic-manager/traffic-manager-load-balancing-azure?toc=%2fazure%2fnetworking%2ftoc.json)

* Traffic Manager
* Front Door Service
* Application Gateway
* Load Balancer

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
