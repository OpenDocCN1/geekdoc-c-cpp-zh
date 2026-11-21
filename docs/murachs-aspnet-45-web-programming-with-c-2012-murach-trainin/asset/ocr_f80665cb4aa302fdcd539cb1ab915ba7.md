# # Perspective

As you develop a web application, you'll probably find yourself using the Web Site Administration Tool to configure the application. Before you deploy an application, you may also need to use this tool to change configuration settings so they're appropriate for production. When you're ready to deploy an application, you'll need to decide which of the techniques you learned about in this chapter will work the best. Then, if you decide that you want to use a Setup program for deployment, you should keep in mind that InstallShield Limited Edition is just one option for creating this type of program. You can also purchase other editions of InstallShield that provide more functionality, or you can use one of several other third-party products.

# ## Terms

| deployment | Setup program |
| XCopy deployment | publish profile |
| one-click deployment | setup project |
| one-click publish | InstallShield |

# ## Summary

+   - You can use the Web Site Administration Tool to configure a web application before you deploy it. That includes configuring users, roles, and access rules; creating custom application settings; configuring SMTP email support, and controlling debugging settings; and configuring membership and role providers.
+   - Visual Studio provides for three basic types of deployment: XCopy deployment, one-click deployment, and Setup program deployment.
+   - XCopy deployment lets you copy the files of a web application from one location, such as a local server, to another location, such as a production server.
+   - One-click deployment lets you create one or more publish profiles that specify deployment options. A publish profile specifies where the application will be deployed, what files will be deployed, whether the application will be precompiled, and what connection string will be used for any databases used by the application.
+   - InstallShield lets you create a setup project that compiles to a Setup program. Then, you can run the Setup program on a server to install the application.
+   - You can use the InstallShield Project Assistant to set the basic options for the setup project. For a web application, you also need to specify the web site and IIS application where the files will be deployed.