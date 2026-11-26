rather the data is being accessed directly from the client's machine through a client run time. This client run time also can be configured to leverage a client cache to improve performance.

+   > Secure Store Service: This is the successor to SharePoint 2007's Single Sign On feature. The Secure Store allows you to map individuals or groups to a single set of credentials, simplifying the login process to external data sources.

# BCS ADMINISTRATION

Several tools are available to help administrators configure and maintain BCS. The first two you learn about are familiar to farm administrators and the third option speaks to the flexibility of BCS from a development perspective.

# SharePoint Central Administration

In SharePoint 2007, the Business Data Catalog was managed as part of SharePoint's Shared Services model. A Shared Service Provider management web application was provisioned, and from there administrators could manage shared services like the BDC and search. With the release of SharePoint 2010, the Shared Services model has changed to Service Application model. A number of service applications can be created and mapped to web applications, allowing for a more scalable configuration. All the service applications are managed from the Central Administration website.

One of the service applications is the Business Data Connectivity Service, which is accessible from the Application Management section of the Central Administration website (Figure 10-17). Using the management screens, administrators can configure components of BCS including permissions for ECTs, creating Profile pages, and managing BCS actions.

![](bbox=[0.05, 0.64, 0.7, 0.86])

FIGURE 10-17