## App Service
- PaaS
- enables us to build Web Apps, Rest APIs and mobile backend
- languages supported : .NET, Java, PHP, Python, Node.js and Ruby
- supports Windows and Linux machines
- supports to Githu and Azure DevOps, Docker Hub and other sources
- Staging and Production environments
- Deployments : FTP, local Git, GitHub and Bitbucket

## Negatives
- No support for VNET
- App service on Linux is not supported in Free/Shared tier.
- You cannot create Web App for Container in an App Service Plan already hosting non-Linux Web Apps

## Why App Serice
- language of your choice
- cross platform
- Global Scane and high availability
- Many Saas Connectors
- Devops support and optimization
- ISO, SOC and PCI compliant

## App Service Alternatives
- Virtual Machines(with IIS)
- Service Fabric/AKS/Azure Containers (for micro service)

## App Service Plan
- defines a set of compute resources for a web app to run.
- one or more apps can be configured to use the same plan.
- app service plan defines: region, size(small, medium and large), pricing tier (free,standard, etc) and No. of VMs

## Types of Pricing Tiers
### Free and Shared Compute
- Resources are shared between apps
- They cannot scale out
- As the resource is shared with other customers, there is a possibility for noisy neighbour
### Dedicated Compute
- Basic, Standard, Premium and PremiunV2 runs on dedicated VMs
- run on dedicated azure VMs
- not recommended for production
### Isolated
- Runs dedicated VMs on dedicated VNET
- provides maximum scale-out capabilities
### Comsumption
- This is available only for function apps
- scaling happens dynamically



