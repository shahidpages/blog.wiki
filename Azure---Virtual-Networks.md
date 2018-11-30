# Azure Networking Components

![](https://msdnshared.blob.core.windows.net/media/TNBlogsFS/prod.evol.blogs.technet.com/CommunityServer.Blogs.Components.WeblogFiles/00/00/00/94/09/metablogapi/image_thumb_5502A3BB.png)
***
	
## Virtual Networks(vNet)
-Network overlays in Azure used to configure and control connectivity between Azure resources
	
## IP Addresses - 
### Private
-assigned dynamically or statically from defined scope in vnet. Used by VMs in the virtual network to communicate with other VMs in the same virtual network connected VNets/networks through a gateway/ExpressRoute connection.

### Public
-to communicate with external clients. Assigned directly at VM's vnic or the LB.
	
## Subnets - subdivide vnet address space.
	
## NIC
-Virtual NICs configure VMs with private and optional public IP address. VMs can have more than one NIC for different network configurations
	
## DNS-
	
## Azure Load Balancer (LB)
### Public LB 
-maps public ip and port of incoming traffic to private ip and port of the vm and vice versa for reverse traffic.

Internal LB 
	
## Application Gateway (AG) - 
-based on http protocol.
-Uses routing rules as application-level policies that can offload SSL processing from load-balanced VMs		
- can be used for a cookie-based session affinity scenario.
	
## Traffic Manager
- load balance between endpoints (Azure VMs, websites)  located in different Azure regions, at hosted providers, or in on-premises DCs.
-can support priority or user connect to endpoints that is close them for faster response.
	
## Network Security Group (NSG)
can provide network isolation for resources and allow/deny specific traffic to individual VMs or subnets.
NSG rule applied on subnet causes the rule to be applied on all VMS within that subnet
	
## UDR -  control network traffic by defining routes that specify next hop of the traffic flow. Can assign UDR to subnets.
	
## Forced Tunneling
-can redirect inbound traffic back to company's on-premises infrastrcture. Scenario - implement packet inspection or corporate audit.

## Regional Virtual Networks (RVN)
-Vnets are bound to subscriptions and multiple subscriptions cannot use the same Vnet.

-All new vnets are RVNs, meaning they can span a complete Azure region or a DC.

-For communication between different subscriptions, we need to either create separate vnets in each subscription and then use S2S or expressroute to connect them.
![Virtual Network](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=imgres&cd=&cad=rja&uact=8&ved=2ahUKEwjNgZvTx_veAhXJTLwKHc-4BmsQjRx6BAgBEAU&url=https%3A%2F%2Fartofshell.com%2F2016%2F06%2Fprovision-azure-virtual-network-vnet-powershell%2F&psig=AOvVaw3wVXas31civW-8cJHowKB0&ust=1543648139456335)Legacy implementation of virtual networks, were restricted to a single affinity group,allowing you to co-locate virtual networks, storage accounts, and services in the physical proximity to each other within the same area of a single datacenter.

## Cross-premises network connectivity
Possible to extend on-premises networks to cloud.
Create a VPN between on-prem computers (P2S) or network (S2S) and Azure VNET
Else, use private ExpressRoute connection (does not cross the internet)