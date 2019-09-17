## Azure Front Door Service

Azure Front Door Service enables you to define, manage, and monitor the global routing for your web traffic

- Layer 7 Load Balancer
- Routes Web traffic (HTTP/HTTPS)
- Multi Region Support
- uses **ANYCAST** protocol with split TCP, this ensures **Fastest and highly available route is selected.
- Health Probe helps increased availability and smart failover
- Application Security with WAF
- URL-based Routing
- Multi Site Hosting
- SSL Termination
- Session Affinity
- URL Redirection (HTTP to HTTPS) and Rewrite support
- HTTP/2 and IPv6 support
- Supports Azure Backend and Non Azure Backends
- Large static files are cached at Front Door this helps reduce latency (if Cache is enabled)
- Supports File Compression
- Geo Filtering (you may want to restrict access to your web applications by country/region)

## Routing Methods

### Latency

- Traffic is routed to a route with lowest latency (closest set of backends with respect to latency)

## Priority

- Traffic is routed to Primary Route(with high priority)
- When primary route fails, traffic is sent to the next available backup route

## Weighted

- Every route has a weight assigned
- Route with higher weight gets more chance to serve

## Session Affinity

- You can configure session affinity for your frontend hosts or domains when you want that subsequent requests from a user are sent to the same backend as long as the user session is still active and the backend instance still reports healthy based on health probes







