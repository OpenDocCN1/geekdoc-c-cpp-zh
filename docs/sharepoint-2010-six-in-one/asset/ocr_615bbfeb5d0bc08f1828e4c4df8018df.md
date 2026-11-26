# # Intermediate Solutions

These solutions are typically built by Information workers and developers. Intermediate solutions build upon simple solutions and add additional functionality, such as SharePoint Designer workflows and custom forms designed with InfoPath. One unique solution type in this category is called a Declarative Outlook solution. These declarative solutions don’t require any development per se, but usually do require someone familiar with development techniques. They are created by assembling a collection of assets including XML files and other supporting files. Once assembled and customized, the assets are packaged and deployed to Outlook. The resulting solution allows you to view and interact with BCS entities via customized task panes within Outlook.

# # Advanced Solutions

These solutions are typically built by enterprise developers. Advanced solutions focus on creating reusable components that can be used in simple and intermediate solutions. The reusable components could be advanced BCS models developed in Visual Studio, custom workflow activities, custom Web Parts, or any other reusable component. Types of solutions are shown in Table 10-2.

TABLE 10-2: Solution Types

| | SIMPLE | INTERMEDIATE | ADVANCED |
|---|---|---|---|
| Creator | User | Information Worker/Developer | Enterprise Developer |
| Tools | SharePoint Designer | SharePoint SDK | Visual Studio |
| Types of Solutions | Out-the-box with configuration | Customization | Development |

# # Solution Targets

BCS solutions are usually deployed and surfaced within SharePoint but that does not have to be the case. SharePoint 2010 supports BCS solutions that can be hosted in the Office client as well as in custom applications, as follows:

+   > SharePoint: The building blocks discussed earlier can all be used to create solutions within SharePoint. Those solutions can be search solutions or dashboards with Business Data Web Parts or even just a normal SharePoint list or library that contains a business data column to provide meaningful metadata. Because of SharePoint’s role in many organizations as a portal, SharePoint is a natural target for surfacing BCS solutions.

+   > Office client: BCS solutions can also be surfaced within two products in the Office Suite: Office 2010 and Word 2010. Outlook has the deepest integration, allowing you to browse external data as Outlook items, including appointments, tasks, or contacts. We also talked about creating intermediate declarative solutions for Outlook. Word includes support for a