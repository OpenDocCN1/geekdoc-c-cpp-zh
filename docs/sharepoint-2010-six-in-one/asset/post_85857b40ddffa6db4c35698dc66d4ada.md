
![](img/39df14430831d855c0b5afca90612649_306_0.png)

FIGURE 10-12

![](img/39df14430831d855c0b5afca90612649_306_1.png)

FIGURE 10-13

The External Content Types navigation element also presents options in the Ribbon to manage advanced connection properties as shown in Figure 10-14. The Ribbon also gives the option to create Profile pages and external lists. Again, you walk through each of these options in detail in Chapter 11.

## Introducing Visual Studio 2010 for BCS

Visual Studio 2010 has also been greatly improved from the prior release. As it relates to BCS, the biggest improvement is the inclusion of a project template called the Business Data Connectivity model (Figure 10-15). This template provides a visual designer for your BCS model and a fully functional sample entry. Though you can still edit your XML model file by hand, the visual designer is powerful enough that this is rarely necessary.

![](img/39df14430831d855c0b5afca90612649_307_0.png)

FIGURE 10-14

![](img/39df14430831d855c0b5afca90612649_307_1.png)

FIGURE 10-15

Another improvement in Visual Studio 2010 is support for building sandboxed solutions, the details of which were discussed in Chapter 7. When you create a new SharePoint 2010 Visual Studio project, you are prompted to choose your deployment method. BCS solutions cannot be deployed as sandboxed solutions, so when you are prompted (Figure 10-16) you will have the ability to deploy only as a farm solution.

![](img/39df14430831d855c0b5afca90612649_308_0.png)

FIGURE 10-16

### Additional Tools

Microsoft provides some additional tools, including the BCS Solution Packaging tool, which allows you to package and deploy declarative solutions. The BCS Artifact Generator is also available. Both tools are referenced in the Microsoft SharePoint Server 2010 Software Development Kit (SDK). The SDK itself is an invaluable tool and contains a wealth of documentation, sample code, and examples.

## BEHIND-THE-SCENES COMPONENTS OF BCS

An architect needs to understand a number of components to plan and create a successful BCS solution. Although a deep dive into each of these topics is outside the scope of this chapter, a brief explanation of each follows:

- Business Data Connectivity Service: Although the previous version of the BCS was called the Business Data Catalog (BDC), this specific feature set within BCS is also referred to as BDC, though the acronym has a different meaning. This service is the framework for building BCS solutions. The BDC facilitates connectivity between the data source and the various building blocks that consume business data (including Web Parts, external lists, search, and so on).

- Metadata Store: The Metadata Store is a database provisioned by the service application to store metadata regarding the various BCS entities that are defined. It does not store any external data or cached data from line-of-business systems.

- BCS connectors: These are the components that actually talk to line-of-business data sources. Out-of-the-box SharePoint 2010 ships with connectors for talking to databases, WCF web services, and .NET assemblies. Third-party vendors can also build and distribute additional connectors for their systems.

- BCS client run time: Whenever external data is being accessed on the client through Office applications, the line-of-business data is not actually traveling through SharePoint; rather the data is being accessed directly from the client's machine through a client run time. This client run time also can be configured to leverage a client cache to improve performance.

- Secure Store Service: This is the successor to SharePoint 2007's Single Sign On feature. The Secure Store allows you to map individuals or groups to a single set of credentials, simplifying the login process to external data sources.

## BCS ADMINISTRATION

Several tools are available to help administrators configure and maintain BCS. The first two you learn about are familiar to farm administrators and the third option speaks to the flexibility of BCS from a development perspective.

### SharePoint Central Administration

In SharePoint 2007, the Business Data Catalog was managed as part of SharePoint's Shared Services model. A Shared Service Provider management web application was provisioned, and from there administrators could manage shared services like the BDC and search. With the release of SharePoint 2010, the Shared Services model has changed to Service Application model. A number of service applications can be created and mapped to web applications, allowing for a more scalable configuration. All the service applications are managed from the Central Administration website.

One of the service applications is the Business Data Connectivity Service, which is accessible from the Application Management section of the Central Administration website (Figure 10-17). Using the management screens, administrators can configure components of BCS including permissions for ECTs, creating Profile pages, and managing BCS actions.

![](img/39df14430831d855c0b5afca90612649_309_0.png)

FIGURE 10-17

One of the first things an administrator will want to do is to configure the permissions for the Metadata Store, which can be found on the Ribbon of the Service Application Information screen (Figure 10-18). External Content Types created in SharePoint Designer will inherit the permission settings on the Metadata Store, so it's important that these settings are configured before creating your first ECT.

![](img/39df14430831d855c0b5afca90612649_310_0.png)

FIGURE 10-18

One of the other powerful options surfaced in Central Administration is the ability to export and import BCS model files. In simple applications your BCS model is created for you in SharePoint Designer and remains behind the scenes unless you go looking for it. If you have a multi-region environment, your process might be:

- 1. Create your BCS model using SharePoint Designer in your development region.
- 2. Export the BCS model file (which is XML but has a .bdcml file extension).
- 3. Edit the contents of the file and make any region-specific configuration changes to the external system.
- 4. Import the BCS model file into your test/stage/production region.

By using this approach you can ensure the consistent creation of your BCS models from one region to another. Another benefit of this approach is the ability to store your BCS models in source control in between Steps 2 and 3 in the foregoing list.

### PowerShell and STSADM

Two command line administration tools are available in SharePoint 2010:

- STSADM: This is a deprecated tool that was the core command line tool available in earlier versions of SharePoint.

- SharePoint 2010 Management Shell: This is a customized Windows PowerShell console that includes SharePoint-related snap-ins.

Because the STSADM tool has been deprecated, administrators should use the SharePoint 2010 Management Shell whenever possible. A number of cmdlets (Table 10-3) are available for working with BCS, but they will likely only be needed in advanced scenarios when automation is required.

TABLE 10-3: Example BCS cmdlets

| COMMAND | DESCRIPTION |
|---|---|
| Disable-SPBusinessDataCatalogEntity | Disables an External Content Type |
| Import-SPBusinessDataCatalogModel | Imports a BCS model file |
| Grant-SPBusinessDataCatalogMetadataObject | Gives permissions to an object in the Metadata Store |
| Set-SPBusinessDataCatalogMetadataObject | Sets a property for an object in the Metadata Store |

### BCS Administration Object Model

Another resource that is available for advanced scenarios is a rich Administration Object model that is made available for developers. The model exists in the form of a DLL that can be referenced in custom-developed .NET applications. The namespace Microsoft.SharePoint.BusinessData.Administration contains a number of classes that allow developers to interact with the Metadata Store programmatically.

## FEATURE DIFFERENCES BY PRODUCT

In SharePoint 2007, the Business Data Catalog was only available with the enterprise license. With the 2010 release, the core Business Connectivity Services are available with all editions of SharePoint (Foundation, Server, and Server Enterprise). Details follow on what is supported with each edition:

- SharePoint Foundation 2010: The core framework for the BCS is included with SharePoint Foundation. This framework supports the creation of models, entities, and External Content Types. Using SharePoint Foundation you also have access to create external lists and external data columns.
