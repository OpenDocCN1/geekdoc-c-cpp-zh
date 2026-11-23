The features found in ASP.NET today that require advanced state management include the following:

+   > Membership
+   > Role management
+   > Site navigation
+   > Personalization
+   > Health-monitoring Web events
+   > Web parts personalization
+   > Configuration file protection

For each of the features one or more providers are available by default to define the way the state of that system is recorded. Figure 22-12 illustrates these providers.

![](bbox=[0.1, 0.3, 0.8, 0.71])

The next section describes how to set up SQL Server to work with several of the providers presented in this chapter. You can use SQL Server 7.0, 2000, 2005, or 2008 for the back-end data store for many of the providers presented (although not all of them).

# Creating an Application Services Database

The instructions in this section and the next assume you have a SQL Server 2005 or 2008 Express instance named SqlExpress. If you have differently named instances available, you will need to modify the connection strings accordingly. If you do not have SQL Server at all, the easiest way to get the Express version is to use Microsoft's Web Platform Installer (www.microsoft.com/web/downloads/platform.aspx).

There are two mechanisms you can use to create an application services database. Let Visual Studio or another .NET framework tool do it for you, or do it yourself.