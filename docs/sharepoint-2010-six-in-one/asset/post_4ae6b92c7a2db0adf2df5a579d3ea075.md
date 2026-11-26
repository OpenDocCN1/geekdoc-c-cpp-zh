
Developers can also choose to include additional assemblies in the solution, whether the assemblies are part of the Visual Studio solution, or exist on the file system.

Finally, developers can choose to modify the package template file in much the same way that they can modify a feature template file. The changes made to the package template file are merged with the Package Designer to create the final solution manifest file that is included with the solution.

![](img/39df14430831d855c0b5afca90612649_189_0.png)

### FIGURE 7-7

When viewing a Package Designer file, it's possible to view additional properties of the solution by examining the Properties window for the solution, as shown in Figure 7-7.

Visual Studio also provides a tool called the Packaging Explorer. This tool provides a visual tree-view of the contents of a solution, much the way the Visual Studio Solution Explorer provides a tree-view containing the contents of a Visual Studio project. The following tasks can be carried out with the Packaging Explorer:

- Opening SharePoint project items and files
- Dragging and dropping SharePoint project items from one feature to another
- Dragging and dropping SharePoint project items and features from one package to another
- Adding a new feature to a package
- Opening a feature in Feature Designer
- Validating features and packages

You can find this list on MSDN at http://msdn.microsoft.com/en-us/library/ee231544.aspx.

In many cases it becomes necessary to deploy files (such as site definitions, resource files, configuration files, application pages, and so on) to various locations within the /14 directory on the server. As you learned earlier in this chapter, it's possible to indicate where a file should be deployed on the server, by adding TemplateFile or RootFile elements to the solution manifest. However, it can be cumbersome to add these instructions manually to the solution manifest. Instead, Visual Studio enables you to add a mapped folder to your project, allowing you to manually browse the SharePoint root and select which folder you want to deploy one or more files to. When the SharePoint solution is being compiled, Visual Studio will find your mapped folders and convert their contents into the appropriate elements in the solution manifest.

For instance, if you wanted to deploy your feature icon to the IMAGES directory on the server, you could simply add a mapped folder to your Visual Studio project that points to the IMAGES directory in the SharePoint root, then add your feature icon file to that mapped folder. When the solution gets compiled, a TemplateFile node will automatically be added to the solution manifest, telling SharePoint to deploy your feature icon file to the IMAGES directory on the server.

![](img/39df14430831d855c0b5afca90612649_190_0.png)

### FIGURE 7-8

A mapped folder can be added to a project by right-clicking the project and selecting Add and then selecting SharePoint Mapped Folder from the fly-out menu. Selecting this item produces a pop-up window displaying the contents of the ~/14 directory in a tree view. Selecting a folder from the tree view (as shown in Figure 7-8) and clicking the OK button adds that mapped folder to the project.

## Deploying, Retracting, and Debugging Solutions in Visual Studio 2010

The Visual Studio product team has enabled developers to carry out various activities regarding solutions and features directly from the Visual Studio IDE. These activities include deploying and retracting solutions, activating and deactivating features, and debugging code running in the context of a SharePoint site's IIS worker process.

![](img/39df14430831d855c0b5afca90612649_190_1.png)

### FIGURE 7-9

## The Build Menu

When working with a SharePoint project, the Build menu in the Visual Studio toolbar includes additional commands for working with solutions. Figure 7-9 shows the Build menu for SharePoint projects.

Although some commands are familiar to Visual Studio users, some new commands are available only for SharePoint projects:

- Deploy: Executes another set of commands, which usually includes deploying the solution to the server URL that was specified when the project was configured. The set of commands to execute are configured on the SharePoint tab on the project Properties page.
- Package: Builds a new solution file based on the contents of the project.
- Retract: Similar to the Deploy command, this also carries out a specific set of actions that have been defined in the SharePoint tab on the project Properties page. The actions usually revolve around removing a solution from the server.

## The SharePoint Project Property Page

Right-clicking a Visual Studio project brings up the project properties. SharePoint projects have an additional tab, labeled appropriately SharePoint. The SharePoint tab is shown in Figure 7-10.

![](img/39df14430831d855c0b5afca90612649_191_0.png)

### FIGURE 7-10

The configuration and platform settings do not impact the SharePoint settings that can be configured on this page, so their menus are inactive.

At the top of the page are two textboxes, labeled Pre-Deployment Command Line and Post-Deployment Command Line, respectively. Each textbox is used for entering a command line argument, in case a developer would like an action to be completed before or after deployment, such as executing a batch file.

At the bottom of the page are two checkboxes. The first says Enable Silverlight Debugging (instead of Script Debugging). If a project includes Silverlight functionality, selecting this box facilitates the debugging of the Silverlight code. The second checkbox says Auto-Retract after Debugging. When debugging starts, the solution that's being tested is typically deployed to the server. Checking this checkbox ensures that when the debugging process has been terminated, the solution will be automatically retracted from the server or site that it was deployed to.

A drop-down menu can be found in the middle of the page. It can be used to select an Active Deployment Configuration. This menu is populated with items from the list box below it, titled Edit Configurations. A developer can choose to create a new configuration, or to view, modify, or delete an existing configuration (with the exception of the Default and No Action configurations, which cannot be modified or deleted) by clicking the appropriate button below the list box.

The purpose for various configurations is to allow developers to choose which actions should take place when the “deploy” and “retract” commands are issued, and in which order. Out of the box, Visual Studio comes with a set of six commands that can be issued:

- Run Pre-Deployment Command
- Run Post-Deployment Command
- Recycle IIS Application Pool
- Retract Solution
- Add Solution
- Activate Features

When creating a new configuration or editing an existing one, a pop-up window appears, which provides an interface where a developer can choose which of these actions should happen when the Deploy command is issued, and in which order. The developer can also go through the same selection process for determining what should take place when the Retract command is issued. For example, the Default configuration is set up so that the following actions happen in the following order when the Deploy command is issued:

- Run Pre-Deployment Command
- Recycle IIS Application Pool
- Retract Solution
- Add Solution
- Activate Features
- Run Post-Deployment Command

When the Retract command is issued, the following two actions are executed:

- Recycle IIS Application Pool
- Retract Solution

## Example: Creating a Feature and Solution Using Visual Studio 2010

Now that you’ve gotten an overview of features and solutions in SharePoint Foundation 2010, it’s time to try building a feature and solution yourself. This section takes you step by step through the process of creating a Visual Web Part, creating and activating a SharePoint feature, and creating and deploying a solution. You will need a SharePoint Foundation development site for this exercise.
