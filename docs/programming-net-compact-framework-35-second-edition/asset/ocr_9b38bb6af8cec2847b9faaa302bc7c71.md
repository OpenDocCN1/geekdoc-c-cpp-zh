**NOTE Required Software**

Before starting development of a Data Synchronization Service and its consuming Smart Device client application, ensure that you have the necessary software on your development machine. You’ll need Visual Studio 2008 SP1 or later for development. You will also need Microsoft Synchronization Services SP1 (Devices) or later. (Support for desktop clients comes with Visual Studio 2008, but for .NET Compact Framework clients you will need this separate download.) For the server-side data store, SQL Server 2005 or later is needed; SQL Server 2008 makes life easier; an Express version of either will do just fine. And lastly, for the client-side data store you’ll need SQL Server CE 3.5 SP1 or later.

# ### 8.6.2.1 Beginning Development of Both Projects

We begin the actual development by creating a solution, named Data-SyncDemo, containing two projects: a Visual C# / WCF / WCF Service Library project named SyncCnt and a Visual C# / Smart Device / Smart Device Project / Device Application named SyncServ. Figure 8.17 shows the resulting Solution Explorer window.

As we can see from Figure 8.17, we have a device application with a default form defined and a service application with a default WCF Service and contract defined. These last two are of no use to us, and we will delete them shortly. What we want is not a WCF Service but rather a Data Synchronization Service. To have Visual Studio generate the starter code for us, we need to invoke the Configure Data Synchronization Wizard. To do that, we need to add a Local Data Cache item to our project.

“Which project?” you ask. Normally, it would not matter which project, for the wizard will generate code into both projects, which is why we

![](bbox=[0.38, 0.72, 0.61, 0.85])

**FIGURE 8.17:** Server and Client Projects in the Same Solution