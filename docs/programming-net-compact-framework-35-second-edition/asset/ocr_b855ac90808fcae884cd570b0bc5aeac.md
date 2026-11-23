The fact that this dialog is presented as part of adding a new Local Data Cache item to the Data Synchronization Services project hides the fact that the data set will be added to the client project, not to the Data Synchronization Services project. Always remember, a Local Data Cache item consists of both service components and client components.

We'll accept the offer of a typed data set in our device client application and dismiss the dialog. A look at the Solution Explorer window, shown in Figure 8.22, reveals that much has been added to our projects.

On the client side, references to two Microsoft Synchronization libraries have been added. The SynchProvider and SynchAgent classes (more on these in a minute) have been added into CustCache.Client.sync. Also added to the client project is the SQL Server CE database file and the ADO.NET typed data set. What has not been added is the proxy code necessary for calling the service. This cannot be done at this time because we have not yet finished developing the service; therefore, a Web reference to the service cannot be set, and therefore the proxy cannot be generated.

The SynchProvider and SynchAgent classes that are defined in the newly added CustCache.Client.Designer.cs file know how the data is to be synchronized and where it is located on the device, for we provided that information to the wizard. What they do not know is what Data Synchronization Service will be used. That will not be known until we have completed the service project, run it, and set a client project Web reference to it. In other words, the SynchProvider and SynchAgent classes will work in conjunction

![](bbox=[0.38, 0.62, 0.62, 0.88])

FIGURE 8.22: Viewing the Designer-Added Components