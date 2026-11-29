# Creating the WCF Service

Note that a WCF service contains the following:

+   - A Service class
+   - A hosting environment
+   - One or more endpoints

The Service class is written using a language targeted at the managed environment of the .NET CLR. The hosting environment is the environment inside the context of which the WCF service would execute. The endpoints enable the clients or the service consumers to access the WCF service.

WCF services can be hosted in a couple of different ways — via Internet Information Services (IIS), similar to that of ASMX services, or as individual process hosts within a standard executable.

There are two templates that you can choose from to create WCF services: the Visual Studio WCF Service Library template and the Visual Studio Service Application template.

Let's first use the Visual Studio WCF Service Library template to create a WCF Service. To do this, follow these steps:

+   1. Open Visual Studio 2010.
+   2. Click on File ➤ New ➤ Project.
+   3. Select WCF Service Application from the list of the templates displayed, as shown in Figure 9-3.
+   4. Provide a name for your project and click OK to save.

![](bbox=[0.09, 0.595, 0.72, 0.905])

FIGURE 9-3: Creating the WCF Service Application