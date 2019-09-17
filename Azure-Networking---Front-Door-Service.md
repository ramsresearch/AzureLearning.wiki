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
- Priority can be set from 1-5

## Weighted

- Every route has a weight assigned
- Route with higher weight gets more chance to serve
- Default weight is 50
- Round Robin mechanism is used to distrubute traffic among the available backends


## Session Affinity

- You can configure session affinity for your frontend hosts or domains when you want that subsequent requests from a user are sent to the same backend as long as the user session is still active and the backend instance still reports healthy based on health probes


## WAF in Front Door Service

- Protects services from DDoS, SQL Injection, Cross Site Scripting and other common threads

- WAF in Front Door helps centralized protection that are globally delivered

- A centralized web application firewall helps make security management much simpler and gives better assurance to application administrators against threats or intrusions

## WAF Modes
- **Detection Mode**: WAF does not take any other actions other than monitors and logs the request and its matched WAF rule to WAF logs

- Prevention Mode: WAF takes the specified action if a request matches a rule and if a match is found, no further rules with lower priority are evaluated. Any matched requests are also logged in the WAF logs.

read further: https://docs.microsoft.com/en-gb/azure/frontdoor/waf-overview







