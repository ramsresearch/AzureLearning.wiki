# App Service

## Why App Service?
- PaaS
- Http based
- Cross Platform - Windows and Linux
- Global Scane and high availability
- Service for Hosting Web Apps, Rest APIs and Mobile Backends
- Multiple Langue support: .NET, Java, PHP, Python, Node.js and Ruby
- DevOps Optimisation: CI/CD integration with Github, BitBucket, Docker Hub, ACR and Azure DevOps
- Deployments : FTP, local Git, GitHub and Bitbucket
- SLOT Support : Staging and Production environments
- Many Saas Connectors
- ISO, SOC and PCI compliant

## Negatives
- No support for VNET
- App service on Linux is not supported in Free/Shared tier.
- You cannot create Web App for Container in an App Service Plan already hosting non-Linux Web Apps

## App Service Alternatives
- Virtual Machines(with IIS)
- Web App for Containers, AKS, Service Fabric and Azure Container Instances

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



