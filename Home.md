ARM Template: Components
	Template driven, Declarative (declare the resources), Multi Service can be used for most of the services, Multi region
	Components : Schema (location of JSON schema that defines the version of template language)
				Without Schema, intelisense will not work. JSON will not be able to identify wrong parameters/ Syntax
				Intelisense (helps in code completion, content assist, code hint)
				Content version: version of template
				Resources: Type of services deployed
				Parameters
				Variables
				Output
		
		/* Default empty template
		
	

Azure AD
	Azure AD Domain Services
		When adding new Domain name, need to verify by updating TXT and MS at Domain naming registrar


Azure AD Connect (Sync Service, Metaverse )
	
	Import-->Sync-->Export
		Import on Local AD Connect-->so On Prem data image/replica is created in Connector space of AD
		Import on Azure AD Connector
		Sync: Since no existing 
	

	To achieve hybrid identity, one of three authentication methods can be used
	Password hash synchronization (PHS).  Hash generated using Algorithm.  It will be copied to AD Connect server with some encryption. (decrypts, converts to 8 bit binary to 64 bit binary, 10 byte salt added.  User when logs into Azure AD, his pwd hash is compared against stored in Server
	Pass-through authentication (PTA)  (Authentication Agents)
	Federation
	
	AD connect to be installed on min 2008R2 to enable pwd writeback
	Can be a DC or a domain joined server. Custome install on Standalone supported
	AD Connect Installation uses Express settings
	https://docs.microsoft.com/en-us/azure/active-directory/hybrid/tutorial-federation
		
	
	

	Azure AD Connect High Availability
		Can be achieved by deploying Staging server  (HA, Test & Deploy new Config changes and replace old sync server)
		Server in Staging Mode will be active for import and synchronization but will not export
	
	AD Sync https://www.youtube.com/watch?v=t1yHJ8DVO4Y
		Data repositories synchronized by sync engine are called connected data sources or connected directories (CD)
		Connector : Module translates required operation into format understandable by CD. Uses API call to exchange identigy info (R/W)
			Data can flow only in one direction at a time
			Object types to be selected first for synchronize and then the attributes that are to be synched
		Connector space : Contains representations of designated objects from CD.
			Sync engine determies what changes are done in CD and stages incoming changes.
			Outgoing changes for exporting to CD are also staged
			Each connector has a distinct connector space
		Metaverse : Contains aggregated identity info from multiple connected Data sources.
		
		Placeholders:  Sync engine uses flat name space to preserve hierarchy from AD uses placeholders
			Eg: An OU of an object.
			Also Placeholders are used to fill the gap for lacking informaiton (Info/Data yet to be imported)
			Eg: Object Anil is imported but his mangers object is yet to be imported, placeholder will be used
	
	
	
	 Topologies
		Single Forest-->Multiple Sync servers-->One Azure AD Tenant  (NOT SUPPORTED)
		Multiple Forests-->Single Synce Server-->One Azure AD Connect   (Sync server may not be part of any domain.
			All forests should be able to reach Sync server
		Multiple Forests-->Multiple Sync Servers-->One Azure AD tenant (NOT SUPPORTED)
		
	
	
	


ADFS:
	https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/deploying-a-federation-server-farm
	Topology
		Can have ADFS server /Farm with WID (Windows integrated Database) or SQL DB
		Can have a proxy server in DMZ for prod workload

	ADFS Proxy :  https://blogs.technet.microsoft.com/askds/2012/01/05/understanding-the-ad-fs-2-0-proxy/
		Claims aware apps are in DMZ zone.  
			Internal users reach App server-->302 redirect to ADFS-->ADFS authenticates users and HTTP posts to App for user to gain access
			External users reach App Server in DMZ--> 302 redirect to ADFS Proxy-->ADFS proxy forwards to ADFS Farm-->ADFS Farm authenticates-->ADFS proxy HTTP Posts to App server for user access
			
	Azure ADFS
		AD FS provides simplified, secured identity federation and Web single sign-on (SSO) capabilities.
		https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/how-to-connect-fed-azure-adfs
		Create ILB for ADFS servers and External LB for WAP Only port 443 is allowed between WAP and ADFS
		External LB will have a DNS name as contosofs.westus.cloudapp.azure.com
		Create DNS Cname at external DNS servers to route company domain name to this Azure DNS FQDN
		
		
		



ADFS
Office 365 :
	Office 365 subscription includes a free Azure 
	SaaS Offering : Office 365
	https://www.youtube.com/watch?v=BFO_u146cBA
	
Identity Providers : ADDS/Azure AD B2C/

	Service principal = Service account

Migrate
	Assessment
	Create Plan-->work with stake holders-->Calculate TCO-->
	Migration Assessment (tools : Azure Migrate / turbonomic/Cloudmize/Corent)
	(Data Migration Assistant/ Azure Database Migration Guide/ Azure App Service Migration Assessment)
	
	Migrate
	Rehost/Refactor/Rearchitect/Rebuild
	(to azureVM/ App services/ Kubernetes/LogicApps-Functions)
	ASR/CloudEndure/Zerto
	
	Optimize
	Manage/Offers (reserved instances /Hybrid benefits)/
	Azure Monitor/Log Analytics
	
	Secure&Manage
	Security Center/Azure Monitor/Azure backup
	

ASR Process
	Site Recovery configuration server
	The configuration server is an on-premises machine that runs Site Recovery components, including the configuration server, process server, and master target server. For VMware replication you set the configuration server up with all requirements, using an OVF template to create a VMware VM. For physical server replication, you set the configuration server machine up manually.
	
	From <https://docs.microsoft.com/en-us/azure/site-recovery/vmware-physical-azure-support-matrix#replication-scenario> 
	
	Supported OS : 2008 SP2 (32, 64) migration only, rest all family after this
	CentOS/RHEL: 5/6/7, Ubuntu  14/16, SUSE
	
	Configuration Server: Coordinates communications between on-premises VMware servers and Azure, Installed on on-premises VMware servers
	
	Process Server: Installed by default on the configuration server. It receives replication data; optimizes it with caching, compression, and encryption; and sends it to Azure Storage. As your deployment grows, you can add additional, separate process servers to handle larger volumes of replication traffic.
	
	Mobility Server: Coordinates replication between on-premises VMware servers/physical servers and Azure/secondary site
	Installed on VMware VM or physical servers you want to replicate
	
	RTO : Recovery Time Objective
	RPO: Recovery Point Objective
	
	ASR : 30 seconds 
	
	ASR Config Server will take the Vmware vmdk file and saves it into Azure as vhd
	
	Protected Item-->Failover/Test Failover-->Select Recovery point
	Recovery Plan-->Automation for LB, Custom setting, Boot order
	Test failover-->No public IP, appends -temp
	
	

ASR vs Double Take
What will be your process to migrate customer workload to Azure
Tools used to migrate
How would Carbonite work
Fall back from DC to Azure

WebApp
Service Plans
	In App Service, an app runs in an App Service plan. An App Service plan defines a set of compute resources for a web app to run
	
	
	
	
	
Microservices and Monlithic
Webapp in Azure for IIS
Can we do HA for Webapps



NSG : Default rules in NSG
	What is Stateful/Stateless
	Where does NSG works in TCP layer ?
	Default subnet for vnet
	Azure Stack
	Backup 
	Diff Managed/Unmanaged disks
	Migration from Onpremises to Azure

Identity in VM : Keyvaults
Widely used PaaS: Office365

Containers/Dockers/Kubernetes

VPN v/s Direct Connect
Direct Connect advantages (scenarios)
vNET Design requirement (check address space not to overlap, subnet for Default gateway)
IP Addressing 
Subnetting
LoadBalancer v/s Application Gateway
Traffic Manager
DNS priorities for multiple records
VM's in multiple regions (how to get HA) if entire region goes down
Ipsec VPN
Security in VPN
What are security features in Azure (network virtual appliances)
WAF

SQL PaaS DR, Backup, SKU
SQL High availability in IaaS
SQL PaaS advantages/Disadvantages
Calculate SQL requirement (DTU
Advantages of SQL PaaS
How do you transfer DB to Azure

	SQL Database automatically creates database backups that are kept between 7 and 35 days, and uses Azure read-access geo-redundant storage (RA-GRS) to ensure that they preserved even if data center is unavailable
	SKU: DTU based/Vcore based
		DTU: Basic/Stad/Premium
		Storag/Max DTU/long term retention/Active geo replication
	DB Restore:  Alternate location/Overwrite DB
	Log based Point in Time/Full-Differential
	
	Use Auto failover Groups for single DB or DB group
		Auto Failover (Read write/Read Only listener endpoints
	
	DTU calculation:
		• Processor - % Processor Time
		• Logical Disk - Disk Reads/sec
		• Logical Disk - Disk Writes/sec
		• Database - Log Bytes Flushed/sec
		
		Script is available cmd line/ powershell, upload CSV 
		https://dtucalculator.azurewebsites.net
		
		RTO:Recovery Time Objective : How much time we have to bring back
		RPO: How much data we can forgo

SQL Migrate
	Migration:
	DMA : Database Migration Assistant
	https://docs.microsoft.com/en-us/azure/sql-database/sql-database-migrate-your-sql-server-database
	
	BacPac

Storage Account-->Container-->Blob
Storage Type: 


	Azure Blob storage is Microsoft's object storage solution for the cloud. Blob storage is optimized for storing massive amounts of unstructured data, such as text or binary data.
		Block blobs store text and binary data, up to about 4.7 TB.
		Append blobs are made up of blocks like block blobs, but are optimized for append operations. Logging
		Page blobs store random access files up to 8 TB in size. Page blobs store the virtual hard drive (VHD) files serve as disks for Azure virtual machines.
		
	Azure Files enables you to set up highly available network file shares that can be accessed by using the standard Server Message Block (SMB) protocol
	
	The Azure Queue service is used to store and retrieve messages. Queue messages can be up to 64 KB in size, and a queue can contain millions of messages. Queues are generally used to store lists of messages to be processed asynchronously.

Azure Table storage is now part of Azure Cosmos DB


CosMos DB: 
As a globally distributed, multi-model database service, Azure Cosmos DB makes it easy to build scalable, highly responsive applications at global scale:

NoSQL, which stand for "not only SQL," is an alternative to traditional relational databases in which data is placed in tables and data schema is carefully designed before the database is built

Non Relational Databases: Mongo DB


ASR: Reprotect
Master Target server




Azure Migrate
Create Project: Project ID, Project Key, Collector appliance
Agent less inventory
Application Group
Detailed assessment: dependency/Cost
Export assessment data

BGP:  Border Gateway Protocol: Uses Best Path algorithim
Each nodes learns its neighours and advertises it to its neighbours.
AS (Autonomous System) prepends BGP routes to act as Tiebreaker and avoid looping
Every Autonomous system has its number, appending it with an AS number will make the BGP router feel it’s a longer distance
