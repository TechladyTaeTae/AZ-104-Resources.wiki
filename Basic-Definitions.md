All of these definitions are covered on AZ-900, and each of these definitions are sourced from Microsoft’s Learning Modules. If you find that any of these definitions could be made more clear, please send me a note. 



***
**Availability Zones** - these are physically separate datacenters within an Azure region.
 
**Azure** - Azure is a cloud computing platform run by Microsoft. It offers access, management, and the development of applications and services through global data centers.
 
**Azure Arc** - Azure Arc is a set of technologies that helps manage your cloud environment. Azure Arc can help manage your cloud environment, whether it&#39;s a public cloud solely on Azure, a private cloud in your datacenter, a hybrid configuration, or even a multi-cloud environment running on multiple cloud
providers at once.
 
**Azure PowerShell** - Azure PowerShell is a module that you can add to Windows PowerShell or
PowerShell Core to enable you to connect to your Azure subscription and manage resources.
 
**Azure Vmware Solution** - Azure VMware Solution lets you run your VMware workloads in Azure with seamless integration and scalability.
 
**Azure Blob Storage (containers)** - optimized for storing massive amounts of unstructured data, like text or binary data. It’s ideal for:
* a. Serving images or documents directly to a browser
* b. Storing files for distributed access
* c. Streaming audio and video
* d. Storing data for backup and restore, disaster recovery, or archiving
* e. Storing data for analysis by an on-premises or Azure hosted service
* i. Blob can be accessed anywhere in the world via browser (HTTP or HTTPS), or the NFS
* (Network File System) protocol (port 2049)

**Azure CLI** - Azure CLI is a command-line program to connect to Azure and execute administrative
commands on Azure resources.

**Azure Portal** – Azure portal lets you build, manage, and monitor everything from simple web apps to complex cloud applications in a single, unified console.
• Through the portal, you can:
• Monitor your subscriptions
• Receive notifications
• Access Cloud Shell
• Look up documentation
• Create another organization
• And more

**Azure Powershell** - a set of cmdlets for managing Azure resources directly from the PowerShell command line.
• You can access Azure PowerShell:
• Inside a browser via the Azure Cloud Shell
• Or with a local installation on Linux, macOS, or Windows OS.
• Whichever method you use to access Azure PowerShell, you can run it using two modes:
• Interactive mode, which you manually issue one command at a time.
• Scripting mode, where you execute a script that consists of multiple commands.

**Azure Virtual Machine (AVM)** - AVM (Azure Virtual Machines) are the basis of the Azure IaaS
(infrastructure as a Service) model
 
**Capital expenditure (CapEx) **- typically a one-time, up-front expenditure to purchase or secure tangible resources. This could include a new building, a datacenter, the purchase of devices, and more.
 
**Cloud computing **- Cloud computing is the delivery of computing services over the internet. It includes common IT infrastructure such as VMs, databases, networking, and storage.

**Conditional Access** - Conditional Access is a tool that Entra ID uses to allow (or deny)
access to resources based on identity signals.

These signals include who the user is, where the user is, and what device the user is requesting access from.
• During sign-in, Conditional Access collects signals from the user, makes decisions based on those signals, and then enforces that decision by allowing or denying the access request or challenging for a multifactor authentication response.
• Based on these signals, the decision might be to allow full access if the user is signing in
from their usual location.
• If the user is signing in from an unusual location or a location that's marked as high risk, then access might be blocked entirely or possibly granted after the user provides a second form of authentication.

**Data Centers** - Data Centers are facilities with resources arranged in racks, with dedicated power, cooling, and networking infrastructure.
 
**Declarative Syntax** - Syntax that lets you state “Here is what I intend to create” without having to write the sequence of programming commands to create it. The Resource Manager template is an example of declarative syntax. In the file, you define the properties for the infrastructure to deploy to Azure.
 
**Entra ID** - Entra ID is Microsoft’s multi tenant, cloud-based directory and identity management service. It supports user access to resources and applications like:
 
* 1. Corporate and enterprise apps for internal resources
* 2. External resources like Microsoft 365, Azure online portal, and SaaS applications
* 3. Cloud apps

**External identities** - An external identity is a person, device, service, etc. that is outside your organization.

**Fault Domain (FD)** - A fault domain is a group of nodes that represent a physical unit of failure. Almost like nodes that belong to the same physical rack. It defines a group of VMs that share a common set of hardware (or switches) with a single point of failure. Like a server rack serviced by a set of power or networking switches.
 
**High availability** - High availability focuses on ensuring maximum availability, regardless of disruptions or events that may occur.
 
**Horizontal scaling** - Horizontal scaling is adding or subtracting the number of resources.
 
**Hybrid cloud** - A hybrid cloud is a computing environment that uses both public and private clouds in an interconnected environment. A hybrid cloud environment can be used to allow a private cloud to surge for increased, temporary demand by deploying public cloud resources.
 
**Infrastructure as a Service (Iaas)** - IaaS is a form of cloud computing that delivers fundamental computer, network, and storage resources to consumers on-demand, over the internet, and on a pay-as-you-go basis.
 
**Identity** - An identity is an object that can be authenticated. The identity can be a user with a username and password. Identities can also be applications or other servers that require authentication by using secret keys or certificates.
 
**Lifecycle** - a lifecycle is the length of time software or resource is available before the next update or sunset (or when they stop making that software or resource).
 
**Load Balancing** - distributes traffic across instances in Azure VM scale sets. It does not alter the number or performance of VMs within Azure VM scale sets.
 
**Locally redundant storage (LRS)** - copies your data synchronously three times within a single physical location in the primary region (or wherever your business is located). It&#39;s the least expensive Azure replication option, and is not recommended for applications needing high availability or durability.
 
**Management groups** - it’s a way of efficiently managing access, policies, and compliance for your multiple Azure subscriptions. You organize subscriptions into management groups.
 
**Microsoft Azure Recovery Services (MARS) agent **- is a full-featured agent that allows you to back up file or folder and system state data to Azure Recovery Services vault. This data is encrypted using a passphrase provided during the installation and registration of the MARS agent.
 
**Module** - A module is an open-source component available on GitHub
 
**Multi-cloud** - When a user deals with two (or more) public cloud providers and manage resources and security in both environments.

**Multi Factor Authentication** - MFA in Entra ID works by requiring two or more of the following authentication methods.
* Something you know (pin or password)
* Something you have (trusted device)
* Something you are (biometric/Face ID)

**_SMS is a weak second authentication method and is not suggested for use by Microsoft. This is why Microsoft suggests the Authenticator App, Software OATH or Hardware OATH tokens._**
 
**Oath Token** - (Open Authentication, often called OAuth) – is an open standard that specifies how time-based, one-time password (TOTP) codes are generated.

**Operational expenditure (OpEx)** - spending money on services or products over time. This could include renting a convention center for a meeting, leasing a company vehicle, or signing up for cloud services.
 
**Outbound data** - data transferred from a Recovery Services vault during a restore operation.

**Private cloud** - It’s a cloud (delivering IT services over the internet) that’s used by a single entity. Private clouds provides great control for the company and IT department, but costs a lot and has fewer benefits than a public cloud.

**Public cloud** - A public cloud is built, controlled, and maintained by a third-party cloud provider. Anyone that wants to purchase cloud services can access public cloud resources.

**Recovery Services vault** - it is a storage entity in Azure that stores data. It make it easier to organize your backup data, while minimizing management overhead.
 
**Resource Group** - A container that holds related resources for an Azure solution. Used to group resources that shares a common resource lifecycle. 
 
**Regions** - this is a geographical area on the planet that contains at least one or multiple datacenters that are nearby and networked together with a low-latency network.
 
**Region Pairs** - Most Azure regions are paired with another region within the same geography at least 300 miles away. It allows for replication of resources across a geography that helps reduce the likelihood of interruptions because of events such as natural disasters, civil unrest, power outages, or physical network outages that impact an entire region.
 
**Reliability** - Reliability is the ability of a system to recover from failures and continue to function. It’s also one of the pillars of the Microsoft Azure Well-Architected Framework.
 
**Resource** - Anything you can create, provision, deploy, etc., is a resource. This includes virtual machines (VMs), databases, software, etc.
 
**Resource group** - A container that holds related resources for an Azure solution. The resource group can include all the resources for the solution, or only those resources that you want to manage as a group.

You decide how you want to allocate resources to resource groups based on what makes the most sense for your organization.

**Resource Locks** - A resource lock prevents resources from being accidentally deleted or changed.
Resource locks can be applied to:
* Individual resources
* Resource groups
* Entire subscriptions

Resource locks are inherited, meaning that if you place a resource lock on a resource group, all resources within the resource group will also have the resource lock applied.

 
**Resource provider** - A service that supplies the resources you can deploy and manage through Resource Manager. Each resource provider offers operations for working with the resources that are deployed.

Some common resource providers are Microsoft.Compute, which supplies the virtual machine resource, Microsoft.Storage, which supplies the storage account resource, and Microsoft.Web, which supplies resources related to web apps.
 
**Role definition** - role definition is a collection of permissions that lists the operations the role can perform, such as read, write, delete.
 
**Scalability** - Scalability refers to the ability to adjust resources to meet demand. If you suddenly
experience peak traffic and your systems are overwhelmed, the ability to scale means you can add more resources to better handle the increased demand.
 
**Scheduled events** - You can implement auto scaling and schedule events to automatically increase or decrease the capacity of your VMs at fixed times.
 
**Shared Responsibility Model** - The shared responsibility model is a working framework followed by Cloud Service Providers that details the responsibility over an entire cloud environment from infrastructure, to hardware, data, identities, workloads, network, settings, and more. Responsibility is divided between the CSP and the customers.
 
**Sovereign Regions** - These are instances of Azure that are isolated from the main instance of Azure. You may need it for compliance or legal purposes. They include:
* a. US DoD Central, US Gov Virginia, US Gov Iowa, and more.
* > i. They are data centers operated by screened US personnel and included additional compliance certifications.
* b. China East, China North, and more: These regions are available through a unique partnership between Microsoft and 21Vianet, by Microsoft does not directly maintain the data centers.
 
**Structured data** - also known as QUANTITATIVE DATA, this is data that has a standardized format for efficient access by software and humans alike (Amazon). SQL is an example of structured data

**Subscription** - A subscription in Azure is both a billing entity and a security boundary. Subscriptions include:
* Virtual Machines
* Websites
* Databases
* Cloud software
* And more
 
A subscription is associated with a single Microsoft entity. A directory can have multiple subscriptions,but a subscription can only trust one directory.

**Tags** - Tags are name/value pairs of text data that you can apply to resources and resource groups.
It’s a good organization strategy that helps you understand your cloud usage and manage costs.

**IMPORTANT**
You can apply tags to your Azure resources, resource groups, and subscriptions, but not to management groups.
Tags apply to the group, and not the resources inside the group. It’s like a label for a box, but not the contents in the box. 
The resources within the group can also have tags. This is an advantage, especially if you are using tags to associate resources with regions, certain expenses in a resource group, expenses and annual reports, etc. 

**Zero-Trust** - Zero Trust security is an IT security model that requires strict identity verification for every person and device trying to access resources on a private network, regardless of whether they are sitting within or outside of the network perimeter. 

**THREE FOUNDATIONAL PRINCIPLES OF ZERO TRUST**
1. Verify explicitly – always authenticate and authorize based on all available data
2. Use least privilege access – limit user access with Just-In-Time (JIT) and Just-Enough-Access (JEA), risk-based adaptive policies, and data protection.
3. Assume breach – segment access to minimize the blast radius.

