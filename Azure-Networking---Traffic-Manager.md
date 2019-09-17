## Azure Traffic Manager

**Azure Traffic Manager is a DNS-based traffic load balancer that distribute traffic to services across global Azure regions**

- Uses DNS to direct requests to the most appropriate service endpoint ased on a **traffic-routing method** and the **health of the endpoint**
- **Increased Availability** : Traffic Manager delivers high availability  by monitoring endpoint health and providing automatic failover
- **Improved Performance** : Directing traffic to the endpoint with the lowest network latency.
- Supports External Endpoints

## Routing Methods

- Priority: When you want to use Primary endpoint to all traffic and provide backup in case of primary failure(there can be more than one backend points. Order is primary, first backup, second backup , etc)
- Weighted: When you want to distrubute traffic across a set of endpoint either evenly or based on weights
- Performance: When you want to use multi region endpoints and want to redirect user to the closest endpoint based on LATENCY
- Geographic: When yoou have multi region endpoints and want to direct user to the regional endpoint. **Data soverignty, Localized Content are main use cases**
- Multivalue: When Traffic Manager profile can have only IPV4/IPV6 endpoints. **All the endpoints are returned to the client(so multivalue)**
- Subnet: When you want to map sets of users to specific endpoints

## Notes

- **Single Traffic Manager profile can use only one Routing method**
- **Routing method can be changed anytime**
- **Routing methods can be combined using nested Traffic Manager Profiles**







