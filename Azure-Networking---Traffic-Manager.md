## Azure Traffic Manager

Links:

[Overview](https://docs.microsoft.com/en-us/azure/traffic-manager/)

[How Traffic Manager Works](https://docs.microsoft.com/en-us/azure/traffic-manager/traffic-manager-how-it-works)



**Azure Traffic Manager is a DNS-based traffic load balancer that distribute traffic to services across global Azure regions**

- Uses DNS to direct requests to the most appropriate service endpoint ased on a **traffic-routing method** and the **health of the endpoint**

- **Increased Availability** : Traffic Manager delivers high availability  by monitoring endpoint health and providing automatic failover

- **Improved Performance** : Directing traffic to the endpoint with the lowest network latency.

- Supports External Endpoints

## Routing Methods

### Priority

- When you want to use Primary endpoint to all traffic and provide backup in case of primary failure. 

- You can provide multiple endpoints. **First healthy endpoint based on PRIORITY (1..1000) is selected*

### Weighted

- When you want to distrubute traffic across a set of endpoint either evenly or based on weights

- A weight(1..1000) is assigned to every route.

- If no weight is assigned, it is defaulted to 1

- ** Traffic Manager randomly chooses endpoint based on weight.** 

- **If same weight is used for all routes, the traffic is evenly distrubuted otherwise route with higher weight gets more traffic**

- **Use Cases:  Gradual App upgrade(allow selected traffic to a new endpoint), Migration to Azure(percentage of traffic to azure and the rest to old endpoint), Cloud-Bursting for additional capacity(Quickly expand an on-premises deployment into the cloud by putting it behind a Traffic Manager profile)


### Performance

- When you want to use multi region endpoints and want to redirect user to the closest endpoint based on LATENCY

- **Determines the closest endpoint by measuring network latency**

- When recursive DNS service is used, IP address used to determine the 'CLOSEST' endpoint is resursive DNS IP not the CLIENT IP

- Performance varies based on real-time variations in load across the Internet. Performance traffic-routing **does not monitor load on a given service endpoint**

- If your profile contains multiple endpoints in the same Azure region, then Traffic Manager distributes traffic evenly across the available endpoints in that region.

- If all enabled endpoints in the closest Azure region are degraded, Traffic Manager moves traffic to the endpoints in the next closest Azure region

## Geographic

- When yoou have multi region endpoints and want to direct user to the regional endpoint. **Data soverignty, Localized Content are main use cases**

- **Since a region can be mapped only to one endpoint, Traffic Manager returns it regardless of whether the endpoint is healthy or not**

-  Lookup starts at the lowest granularity level (State/Province where it is supported, else at the Country/Region level) and goes all the way up to the highest level, which is **World**

- A geographic region can be mapped only to one endpoint in a Traffic Manager profile when the routing type is Geographic Routing

- **If a user’s region comes under two different endpoints’ geographic mapping, Traffic Manager selects the endpoint with the lowest granularity and does not consider routing requests from that region to the other endpoint**




### Multivalue

- When Traffic Manager profile can have only IPV4/IPV6 endpoints. **All the endpoints are returned to the client(so multivalue)**

- This method returns multiple healthy endpoint, this enables the caller to do client side retries



### Subnet

- When you want to map sets of users to specific endpoints

## Notes

- **It is important to understand that DNS responses are cached by clients and by the recursive DNS servers that the clients use to resolve DNS names. This caching can have an impact on weighted traffic distributions. DNS cache can be cleared if this is a problem**
- **Single Traffic Manager profile can use only one Routing method**
- **Routing method can be changed anytime**
- **Routing methods can be combined using nested Traffic Manager Profiles**







