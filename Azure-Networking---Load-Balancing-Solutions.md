## Load Balancing Services

Azure provides multiple global and regional services. They are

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


 






