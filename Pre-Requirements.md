The following is a list of the requirements to run the tool:

System Center Configuration Manager/Microsoft Endpoint Configuration Manager:
* SCCM 2012 SP2 or newer, SCCM Current Branch, version 1702 or newer
* Stand Alone primary site with or without any child secondary site

Tool machine:
* Computer running Windows 7 or later, or Windows Server 2012 or later
* Minimum: 8GB RAM, 2Ghz dual-core processor, 10 GB of free disk space plus at least 7 GB for every 100,000 objects in the assessed environment during data collection.
* Joined to one of the same domain where the SCCM server is or another domain in the same forest which has two-way trust relationship with all domains.
* .Net Framework 4.6.2 or alter
* PowerShell 5 or later
* SCCM console (Please make sure you can connect from this console to the Primary Site)

Accounts:
* Single User account with Admin access to every server (Site System) in the SCCM environment
* At least read-only analyst rights to all the SCCM objects
* Unrestricted network access to every server (Site System) in the SCCM environment.
* Administrator permissions to all SQL servers used by the SCCM environment
* VIEW SERVER STATE permission to all SQL Instances used by SCCM environment

Remote Access (The user account running the tool should have the following remote access rights on the SCCM Servers)
* Remote Registry (https://support.microsoft.com/en-us/help/314837/how-to-manage-remote-access-to-the-registry)
* Remote WMI Access (https://docs.microsoft.com/en-us/windows/desktop/WmiSdk/connecting-to-wmi-remotely-starting-with-vista)
* Access to Admin Shares (https://support.microsoft.com/en-us/help/842715/overview-of-problems-that-may-occur-when-administrative-shares-are-mis)

Exporting
* When exporting to Word, Install the DocX PowerShell Module - https://www.nuget.org/packages/DocX
* When Exporting to Excel, Install the Microsoft.IO.RecyclableMemoryStream (https://www.nuget.org/packages/Microsoft.IO.RecyclableMemoryStream/) and EPPlus library (https://www.nuget.org/packages/epplus) PowerShell modules

**Configuration Manager servers spanned across multiple forests without two-way trust is not supported. **