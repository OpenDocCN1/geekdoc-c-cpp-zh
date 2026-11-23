
## The SharePoint Development Environment

To effectively do SharePoint development you need an isolated environment in which to work — in other words, a single machine with both SharePoint and Visual Studio installed. The development process requires files to be added and removed from common areas of the file system, the Web server to be reset regularly, and functionality to be added and removed from SharePoint sites and site collections. Trying to do this on a shared SharePoint Web application in a team environment can easily cause havoc.

It is a common practice in the SharePoint community to do your work in a virtualized environment using products like Virtual PC, Hyper-V, VMware, or VirtualBox. One of the main reasons for this practice had been that SharePoint would only run on Windows Server. This changes with SharePoint 2010, which can be run on 64-bit versions of Windows 7 or Windows Vista SP1 for development purposes. This doesn't mean that developers will stop running a virtualized environment, it just removes one of the motivating factors. If you plan to go the virtualized route, make sure you give your environment at least 1GB of RAM and 40GB of disk space.

You can find additional details about setting up a development environment for SharePoint 2010 in Setting Up the Development Environment for SharePoint Server (http://msdn.microsoft.com/en-us/library/ee554868(office.14).aspx).

In addition to SharePoint and Visual Studio, you will want to have Microsoft SharePoint Designer 2010 installed on your development machine. This free tool is mostly used by power users and designers to customize SharePoint sites. It is quite powerful and can do many of the tasks designers can do with Visual Studio. The key difference is that the customizations made with SharePoint Designer are meant to be done on the live site and are not meant to be reusable. The big benefit of SharePoint Designer is the immediate results. Since you are working on the live site you see your changes as soon as you save them. This makes SharePoint Designer an excellent prototyping tool for markup and styles that you will ultimately copy into your Visual Studio solutions.

## FEATURES AND THE SOLUTIONS FRAMEWORK

Visual Studio 2010 includes tooling that aids you when doing SharePoint development. These tools automatically generate and manage the documents required to properly componentize, package, and deploy your customizations. This is great for experienced SharePoint developers, as it reduces their workload. It's not so great for those new to SharePoint development, as it hides or obfuscates some of the very important tasks being performed. The following sections should help to provide you with a clear understanding of the foundational topics of Features and the Solutions Framework, without which you will not be able to effectively work with the tools and designers available in Visual Studio.

## Features

Features are, in effect, the component model in SharePoint. They enable you to define a set of functionality as a logical group of elements. The elements may include menu items, pages, event handlers, Web Parts, list definitions, and more. For example, you could create a feature that creates and populates a list, provisions a page to show data from the list, and adds a link to the page somewhere in the site.

Once a Feature has been installed, it needs to be activated in order for the elements to be used. Features can be activated at four different scopes: site, site collection, Web application, or farm. End users interact with Features scoped only to the site or site collection level; the other two scopes are the domain of the administrator. Features may also be deactivated. This will generally remove elements added at activation, although that is not always the case.

## Creating a Site Collection

To explore how to work with Features, we'll create a site collection to use for testing. Creating a site collection can be done in several ways: using SharePoint 2010 Central Administration, using the stsadm.exe command-line utility, or using the new PowerShell administration commands (also known as cmdlets). The Stsadm utility has been around for several versions of SharePoint and will be familiar to those who have done SharePoint development in the past. However, it won’t be long before the PowerShell cmdlets become the standard for command-line administration of SharePoint (just as PowerShell is becoming the standard administration tool for other Microsoft server products); thus, examples in this chapter will use them in favor of the other options.

To create the site collection and its root site, select All Programs > Microsoft SharePoint 2010 Products > SharePoint 2010 Management Shell from the Start menu. When the command window opens, enter the following command, replacing the placeholder with your full user name (see Figure 24-1):

```
New-SPSite http://localhost/sites/demo -Name "Demo" -OwnerAlias "<Machine Name>\<User Name>" -Template "STS#0"
```

![](img/855329d412afe94041d9d66af91073f1_853_0.png)

FIGURE 24-1

For more information on this or any of the other available PowerShell cmdlets, use the Get-Help command—for example:

```
Get-Help New-SPSite
```

You should now be able to navigate to http://localhost/sites/demo and see a page similar to that shown in Figure 24-2.

![](img/855329d412afe94041d9d66af91073f1_853_1.png)

FIGURE 24-2

## Building a Feature

With the site and site collection in place, you can move on to building a Feature. At the core of a Feature are XML documents that define the Feature and its elements. In fact, simple Features can be created with the XML documents alone.

You'll create just such a Feature, one that does the following: creates a list of contacts and populates it with some data, provisions a page that displays the contacts in the list, and adds a link to the page to the containing site. Using Windows Explorer, create a folder named SimpleFeature. This folder will contain the files that define the Feature, along with the page that displays the list of contacts. The first document you'll create is known as the Feature manifest. Using any text or XML editor you like, create a new file named feature.xml and save it into the SimpleFeature folder created earlier. Add the following Collaborative Application Markup Language to the file:

```
<Feature
    xmlns="http://schemas.microsoft.com/sharepoint/*"
    Id="BEAR3CD0-EFIF-4341-87C4-6B83C59D2162"
    Title="Simple Feature"
    Description="No Visual Studio here"
    Scope="Web"
    Hidden="FALSE">
    <ElementManifests>
    <ElementManifest Location="elements.xml" />
    <ElementFile Location="Contacts.aspx" />
    </ElementManifests>
</Feature>
```

Code snippet from feature.xml

## COLLABORATIVE APPLICATION MARKUP LANGUAGE (CAML)

Collaborative Application Markup Language is XML that conforms to specific schemas defined by SharePoint. It is used in configuration files and code to define features and elements, to query data contained in lists, to define how data is rendered to the browser, and much more. We'll explore several uses of CAML in this chapter. More information is available in this article from the SharePoint Foundation SDK: http://msdn.microsoft.com/en-us/library/ms426449(office.14).aspx

When copying a sample like the one above, it is considered a best practice to replace any GUIDs you find. In this case, replace the ID attribute of the Feature with a freshly generated GUID. This eliminates the chance that you will have multiple Features with the same unique identifier in your farm. You can generate a GUID using the guidgen.exe command-line utility from the Windows SDK (see Figure 24-3). You can also access this utility from Visual Studio by selecting Tools > Create GUID from the main menu.

Several aspects of the Feature are defined by the attributes of the Feature XML element. The Title and Description are the text displayed on the page where the Feature will be activated or deactivated, and the Scope determines the level at which the Feature will be activated.

![](img/855329d412afe94041d9d66af91073f1_854_0.png)

FIGURE 24-3
