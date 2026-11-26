
- 1. Open Visual Studio 2010 and select New > Project from the File menu.

- 2. On the left side of the New Project window, find the heading titled Installed Templates. Under the heading, expand the item titled Visual C#, then expand the item titled SharePoint. Select the 2010 item to see the available SharePoint 2010 project templates.

- 3. Choose the project template titled Empty SharePoint Project from the list of project templates.

- 4. In the Name textbox at the bottom of the window, type “MyVisualWPSolution.” This should populate the Solution Name textbox with the text MyVisualWPSolution as well. Click the OK button.

- 5. When the SharePoint Customization Wizard window appears, pass in the URL of a SharePoint Foundation 2010 website that you can use for development. Select the radio button next to Deploy as a Farm Solution. Click the Finish button.

- 6. Right-click the project and select Add > New Item.

- 7. Select Visual Web Part from the list of items. Give the Web Part a name of MyVisualWP. Click the Add button.

- 8. MyVisualWebPartUserControl.ascx should open up in Visual Studio. (If not, right-click the file and select View Markup to edit it.) Below the last line of text, type “Hello, World!” Save your change.

- 9. Find the folder called Features in the root of your Visual Studio project. In this folder, look for an item called Feature1. Right-click Feature1 and select Rename from the menu. Rename the feature MyVisualWPFeature. This should rename the feature, the Feature Designer file, and the manifest template file.

- 10. Double-click the feature to open up the Feature Designer. In the Title textbox at the top of the page, type “My Visual Web Part Feature.” In the Description textbox, type “This feature deploys a Web Part to the Web Part gallery.” Save your changes. The Scope drop-down menu should be set to Site.

- 11. Click the Build menu in the Visual Studio toolbar, and select Deploy MyVisualWPSolution.

- 12. Open up a browser window and navigate to the website to which you deployed your solution.

- 13. Click the Edit icon in the Ribbon to edit the site homepage.

- 14. Find a Web Part zone and click it. A tab, called Insert, should appear in the Ribbon. Click the tab, then click the Web Part button in the Web Parts section of the Insert Ribbon.

- 15. You should see a section at the top of the page for managing Web Parts. On the left side of the page, you should see a column titled Categories, followed by folders with names. Click the folder called Custom.

- 16. After clicking the Custom folder, MyVisualWP should appear in the list of Web Parts in the column titled Web Parts, which sits to the right of the Categories column. Select MyVisualWP and click the Add button. You should now see a Web Part that says “Hello, World!” in your page.

- 17. If you navigate to the Web Part gallery of your site collection, you should see MyVisualWP.webpart listed. If you navigate to the list of site-collection features for your site collection, you should see the My Visual Web Part feature listed.

## SUMMARY

In this chapter, you learned that a SharePoint feature is a unit of functionality that can be reused at its given scope. Features can be installed, activated, deactivated, uninstalled, and upgraded. Each of these events can be handled using a feature event receiver. Features can be configured by modifying their manifest file, which is an XML file defining the properties of the feature. When older features are upgraded, it’s possible to execute certain actions to bring them into a consistent state with the newer version being deployed.

You also learned that solution files are cabinet files with a .wsp extension used by SharePoint to deploy assets to a single server or load balanced servers in a SharePoint farm. A solution contains a solution manifest file, which is an XML file providing SharePoint with information about where to place files on the file system as well as which assembly types should be marked as safe in the web.config. Solutions must first be added to the solution store before they can be deployed. Solutions can be deployed globally, which means the solution is available to the whole farm, or they can be deployed to a particular web application.

Finally, you learned how to install the Microsoft SharePoint Development Tools in Visual Studio 2010 and create a Visual Studio project using a SharePoint project item template. You learned how to use the Feature Designer and Solution Package Explorer to create a feature, Feature event receiver, and solution. You learned how to configure deployment using the SharePoint project Property page, how to package and deploy a solution using the Build menu, and how to debug a SharePoint solution from Visual Studio.

## Introduction to SharePoint Development

### WHAT'S IN THIS CHAPTER?

- How to use the server-side object model
- How to use Collaborative Application Markup Language (CAML) to provision items and retrieve information
- How to use LINQ to SharePoint
- What a Web Part is and how to build one
- Understanding the REST interface
- How to use the client-side object model
- How to use the SharePoint web services

It is true to say that SharePoint is a product, in the sense that you can order, buy, and install it, as you would other software products. However, SharePoint is so flexible and extensible, it’s also reasonable to talk about SharePoint as a platform or a framework. SharePoint’s breadth of functionality can be the platform upon which you build other applications, and SharePoint’s functionality can provide the supporting structure for your custom applications.

For example, imagine that you work for a company that has offices abroad. Before you can travel to another country, you must fill out an online form requesting permission to go. If your manager approves the trip, you must add an entry to the company calendar. Upon return, you must fill out an expense report, detailing expenses for the trip. Your manager must approve the expense request, at which point someone from the accounting department is notified of the expense report and reimburses you.

To build the functionality described in this scenario using SharePoint, you would probably take advantage of some of the fundamental components found in SharePoint, like InfoPath forms, workflows, and lists. However, the end result of combining these features would be the creation of a true application — that is, software that helps users execute a specific set of tasks.

Many times, the available functionality in SharePoint is not enough to achieve the kind of application you want; it may be necessary to create a custom form, define a custom workflow, or create a custom list definition. Luckily, a number of ways exist to interact with SharePoint programmatically, whether that means extending the core functionality of the product itself, or accessing and manipulating the data stored within SharePoint.

This chapter gives you an overview of how you can use the server object model and Collaborative Application Markup Language (CAML) to access and manipulate data stored in SharePoint. You learn how to simplify the process of accessing information in SharePoint using LINQ to SharePoint. This chapter introduces you to compiled and visual Web Parts, which you can use to create a custom user experience. In addition, this chapter helps you understand how you can access data stored in SharePoint from an external location using the client-side object model, SharePoint’s REST interface, and SharePoint web services.

Developers can modify and extend the SharePoint environment in myriad ways. This chapter is by no means exhaustive, but is meant to give you a brief overview of some of the kinds of SharePoint 2010 development you can do. To dive deeper into developing SharePoint 2010 solutions, consider reading Wrox’s other books, Beginning SharePoint 2010 Development and Professional SharePoint 2010 Development.

### CUSTOMIZATION VS. DEVELOPMENT

In the SharePoint world, customization often refers to changes that are made to a SharePoint environment using the browser interface or a tool like SharePoint Designer. Customizations are changes that get stored in a SharePoint content database and have no relationship to a file on the filesystem. Development usually refers to the creation of solution packages and features that deploy assemblies and/or other files to the SharePoint server(s) in your farm. These files might add content to a content database, but they originate as files on the filesystem. Development is often done using a tool like Visual Studio.

### AN INTRODUCTION TO THE SHAREPOINT SERVER-SIDE OBJECT MODEL

There are many times when the code you write to manipulate SharePoint will run directly on your SharePoint server. In these cases, your custom code will interact with the assemblies, which were installed as a part of the SharePoint product. In this kind of scenario, your code is interacting with
