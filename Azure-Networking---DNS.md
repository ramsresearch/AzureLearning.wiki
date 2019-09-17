### Azure DNS

Reference: https://docs.microsoft.com/en-gb/azure/dns/dns-overview

**Azure DNS is a hosting service for DNS domains that provides name resolution by using Microsoft Azure infrastructure.**
- NOTE: You can't use Azure DNS to buy a domain name.
- Reliablity and Performance: Azure DNS are hosted on Azure's global network of DNS name servers. Azure DNS uses **anycast** networking. Each DNS query is answered by the closest available DNS server
- *Azure DNS also supports private DNS domains. With this feature you can use your own custom domain names in your private virtual networks*.
- Azure DNS supports alias record sets. You can use an alias record set to refer to an Azure resource, such as an Azure public IP address or an Azure Traffic Manager profile. If the IP address of the underlying resource changes, the alias record set **seamlessly** updates itself during DNS resolution.
-  you can now point your apex or naked domain to a Traffic Manager profile by using an alias record.