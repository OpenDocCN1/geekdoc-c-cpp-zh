# Enable Tagging and Ratings

With SharePoint 2010, when you tag items or assign a rating to a document, this is then attached to your profile. That’s how SharePoint organizes the information; it is tightly synchronized with your profile. The SharePoint profile is dependent on the User Profile Service application. Some of you might be familiar with profiles from MOSS (Microsoft Office SharePoint Server) 2007 and the SSP (Shared Service Provider). In 2010, the SSP was replaced with new service architecture. After configuring the User Profile Service application, a few new databases will appear in your database server:

+   - User Profile Service application_ProfileDB
+   - User Profile Service application_SocialDB
+   - User Profile Service application_SyncDB

Open up the SocialDB in SQL Server Management Studio, and you will see the following tables: dbo.SocialRatings, dbo.SocialTags, and so on. (Microsoft warns you not to query or make any changes to the database schema for any SharePoint databases. However, viewing this information certainly adds to your basic understanding of how the service application runs and what is being done behind the scenes.)

Regardless of whether your SharePoint 2010 farm is already running or whether you just finished running the configuration wizard, the easiest method to get the User Profile Service to run is with the Farm Configuration Wizard. It is also possible to start or configure services by using PowerShell.

You can start the Farm Configuration Wizard by clicking Configuration Wizards in the Central Administration application located in the left-hand menu navigation. While inside the wizard, make sure that you select the User Profile Service application.

![](bbox=[0.49, 0.54, 0.92, 0.73])

The preceding process will create the aforementioned databases and start up the User Profile Service application. You can confirm that this service is running by looking at the Manage Service Applications link in Central Administration. In the Central Administration application, click Application Management and then click Manage Service Applications in the Service Applications section (Figure 13-9).

A complete list of all the service applications will be displayed. As you move your mouse over the services, each line will be highlighted showing context. Click the row that contains User Profile Service application so that the entire row is highlighted. Once the row is highlighted, the Ribbon (Figure 13-10) will

![](bbox=[0.51, 0.77, 0.92, 0.87])