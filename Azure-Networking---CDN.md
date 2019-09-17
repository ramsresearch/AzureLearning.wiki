## Azure CDN

Reference : https://docs.microsoft.com/en-gb/azure/cdn/cdn-overview

A CDN is a distributed network of servers that  deliver web content to users. CDNs store cached content on edge servers in point-of-presence (POP) locations close to end users, to minimize latency

- You can **cache static objects** loaded from Blob storage, a web app or any public web server, by using the closest point of presence (POP) server
- **Azure CDN can also accelerate dynamic content, which cannot be cached, by leveraging various network and routing optimizations**

## Benefits
- Low Latency(served from closest edge)
- Fast (objects are cached)

## How it works?
- User requests a resource (image for example)
- Request is sent to the POP Edge server, if the Edge has the resource, it is served from the closest edge, if it is not cached in any EDGE then the request is sent to origin server
- Origin Server sends the file to POP server where it is **CACHED** and then returned to the user
- **Resource remain cached until the Time to Live(TTL) specified by its HTTP Headers Expires. If there is TTL specified then it is 7 days**

- **You need at least one CDN PROFILE which is collection of endpoints) to use CDN**
- You can use more than one CDN to better organisation resources
- A single CDN profile with endpoint can be used with more than one APP
- A App Service Can have its own CDN(to create this => App Service -> Networking -> CDN -> configure CDN)

## Benefits
- Dynamic Site Accelaration (for optimized dynamic content)
- Caching Rules
- HTTPS and Custom Domain support
- File Compression 
- GEO filtering

