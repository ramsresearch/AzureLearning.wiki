## App Service Environments(ASE)
- The Azure App Service Environment is an Azure App Service feature that provides a **fully isolated and dedicated environment for securely running App Service apps** at high scale.
- one Availability Zone(AZ) can host one or more ASE(s)

## Enables you to host
- Windows and Linux web apps
- Docker Containers
- Mobile backends
- Functions

## ASEs are appropriate for apps that require
- very high scale 
- isolation and secure network access 
- Hig memory utilization

## ASE Isolation
- **ASEs are isolated to run only a single customer's app**
- always deployed into a **Virtual Network**
- Customer can have more control over inbound and outbound traffic
- **Can establish secure connection over VPNs to on premises resources**
- **ASE V2 supports deployed to your own subnet**

## ASE limits
- Dedicated to **a single subscription**
- Can run 100 app service plans
- ** An ASE is composed of frontend and worker**
- frontend is responsible for HTTP/HTTPS termination and automatic load balancing
- frontend and workers are automatically added / managed

### Read about Layer Security Architecture

https://docs.microsoft.com/en-gb/azure/app-service/environment/app-service-app-service-environment-layered-security



