
However, the Profile pages also play a key role in search, so care should be taken when customizing the pages. One other item of note is that when you create a Profile page, a new BCS action is created for the ECT called View Profile, which links to the Profile page.

## Search

One of the most powerful features of the BCS is the ability to surface line-of-business data in enterprise search results. Administrators can create content sources that will index external data as shown in Figure 10-8. Once a crawl has run, the items in your external system will be visible in search results pages.

![](img/39df14430831d855c0b5afca90612649_302_0.png)

### FIGURE 10-8

Figure 10-9 shows a sample of search results for business data items. The links for items returned in the search results point to the Profile page that was created for the entity. Both the Profile page and the Search Results page can be customized to provide a richer user experience; however, the out-of-the-box experience surfaces your external data in search results with very little effort and is often an easy win for SharePoint deployments.

![](img/39df14430831d855c0b5afca90612649_302_1.png)

### FIGURE 10-9

## BCS Actions

BCS actions allow you to interact with your external data. BCS actions are parameterized URLs that are dynamically populated with business data before the links are displayed to end users. Each entity can have multiple actions defined as well as a default action, which is typically a link to view the Profile page for the item.

An example of a URL that can be parameterized is a link to Bing Maps:

```
http://www.bing.com/maps/?v=2&where=Seattle,WA
```

The URL can be broken up into several parts:

| SERVER BEING ACCESSED | APPLICATION ADDRESS | SETTINGS | PARAMETERS |
| :--- | :--- | :--- | :--- |
| http://www.bing.com | /maps/ | ?v=2 | &where=Seattle,WA |

The administration screen for creating BCS actions requests a URL and explains how to configure parameters. This example creates a Map Location action which has two parameters, one for city and one for state:

```
http://www.bing.com/maps/?v=2&where=(0),(1)
```

Two URL parameters are then added, linking the parameter properties as shown in Figure 10-10.

![](img/39df14430831d855c0b5afca90612649_303_0.png)

### FIGURE 10-10

The Map Location action allows end users to click an action link wherever it is displayed and have it open a new browser window that displays a map for the current business data item.

## BCS SOLUTION TYPES AND TARGETS

BCS solutions are sometimes grouped into three types: simple, intermediate, and advanced. Each of these types has a set of tools and target audiences in mind, and each type can be used to create a different kind of solution.

### Simple Solutions

These solutions are typically built by users. External Content Types for simple solutions either already exist or are created by an Information worker with SharePoint Designer. Once the ECT exists, the user assembles a solution using external lists, external columns, and/or the many BCS Web Parts discussed earlier. These simple solutions are the “killer apps” of BCS because they can be built quickly by non-developers to respond to business needs.

### Intermediate Solutions

These solutions are typically built by Information workers and developers. Intermediate solutions build upon simple solutions and add additional functionality, such as SharePoint Designer workflows and custom forms designed with InfoPath. One unique solution type in this category is called a Declarative Outlook solution. These declarative solutions don’t require any development per se, but usually do require someone familiar with development techniques. They are created by assembling a collection of assets including XML files and other supporting files. Once assembled and customized, the assets are packaged and deployed to Outlook. The resulting solution allows you to view and interact with BCS entities via customized task panes within Outlook.

### Advanced Solutions

These solutions are typically built by enterprise developers. Advanced solutions focus on creating reusable components that can be used in simple and intermediate solutions. The reusable components could be advanced BCS models developed in Visual Studio, custom workflow activities, custom Web Parts, or any other reusable component. Types of solutions are shown in Table 10-2.

### TABLE 10-2: Solution Types

| | SIMPLE | INTERMEDIATE | ADVANCED |
|---|---|---|---|
| Creator | User | Information Worker/Developer | Enterprise Developer |
| Tools | SharePoint Designer | SharePoint SDK | Visual Studio |
| Types of Solutions | Out-of-the-box with configuration | Customization | Development |

### Solution Targets

BCS solutions are usually deployed and surfaced within SharePoint but that does not have to be the case. SharePoint 2010 supports BCS solutions that can be hosted in the Office client as well as in custom applications, as follows:

- SharePoint: The building blocks discussed earlier can all be used to create solutions within SharePoint. Those solutions can be search solutions or dashboards with Business Data Web Parts or even just a normal SharePoint list or library that contains a business data column to provide meaningful metadata. Because of SharePoint’s role in many organizations as a portal, SharePoint is a natural target for surfacing BCS solutions.

- Office client: BCS solutions can also be surfaced within two products in the Office Suite: Office 2010 and Word 2010. Outlook has the deepest integration, allowing you to browse external data as Outlook items, including appointments, tasks, or contacts. We also talked about creating intermediate declarative solutions for Outlook. Word includes support for a BCS Entity Picker control, which can be surfaced using Quick Parts, allowing end users to specify metadata within the document's content. You see examples of BCS solutions created for Office in Chapter 11.

- Custom client: BCS solutions aren't limited to SharePoint and the Office Suite. Because of SharePoint's support for web services and the new Client Object model, external lists can be remotely accessed and used in custom applications. This means we can leverage your BCS framework in custom Silverlight applications or desktop applications, allowing you to manage the details of your external connections in SharePoint while still allowing developers access to line-of-business data.

## TOOLS FOR BCS SOLUTIONS

One of the major pain points of the Business Data Catalog included in Microsoft Office SharePoint Server 2007 was the lack of tool support for building solutions with the Business Data Catalog. With Microsoft SharePoint 2010, the tool support for building BCS solutions has been dramatically improved.

Microsoft has provided two main tools for use in building BCS solutions: SharePoint Designer 2010 and Visual Studio 2010. Although both tools allow you to build BCS solutions, each has a specific audience in mind — SharePoint Designer targets users and information workers whereas Visual Studio targets enterprise developers.

### Introducing SharePoint Designer 2010 for BCS

SharePoint Designer is a powerful tool for building SharePoint applications including BCS solutions. The 2010 release includes some major user experience enhancements including the Ribbon and an all-new navigation scheme. In addition to the updated user experience, SharePoint Designer 2010 also now supports building and managing External Content Types.

Although including the Ribbon is new with 2010, most users familiar with the 2007 release of Office will be comfortable with it almost immediately. The bigger user experience change, if you were familiar with the 2007 release of SharePoint Designer, is the new navigation scheme. In 2007 (and earlier with FrontPage) the navigation came in the form of a file and directory structure. With SharePoint Designer 2010, the navigation is based instead on site objects as shown in Figure 10-11.

![](img/39df14430831d855c0b5afca90612649_305_0.png)

### FIGURE 10-11

Most of your BCS solution configuration will take place in the External Content Types navigation element. From there you can view all your ECTs that have been defined as well as create new External Content Types. Clicking an existing ECT brings up the summary view for the External Content Type as shown in Figure 10-12. The summary view provides a great overview of all the properties related to the ECT.

As Figure 10-13 shows, the Operations Design View (available on the Ribbon) is a screen that gives the ability to edit existing operations and add additional ones. This view is also where you can create new connections to an external data source. Chapter 11 walks you through creating a simple solution using SharePoint Designer 2010 where you can see how each of these components is created.
