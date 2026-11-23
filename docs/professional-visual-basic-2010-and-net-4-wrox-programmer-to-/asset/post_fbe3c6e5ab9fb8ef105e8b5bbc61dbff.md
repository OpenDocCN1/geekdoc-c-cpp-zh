
## Project Templates

The deployment project templates available within Visual Studio 2010 can be created by the same means as any other project type, by using the New Project dialog, shown in Figure 34-2.

![](img/855329d412afe94041d9d66af91073f1_1147_0.png)

FIGURE 34-2

As shown in the figure, you first select the Other Project Types node, then the Setup and Deployment node, and finally the Visual Studio Installer node from the tree view of project types on the left side of the dialog. Of the five available project templates, four are actual project templates:

- CAB Project
- Merge Module Project
- Setup Project
- Web Setup Project

The fifth is a wizard (called the Setup Wizard) that can be used to help create any of the project templates listed.

### The CAB Project Template

The CAB Project template is used to create a cabinet file. A cabinet file (.cab) can contain any number of files. It is often used to package a set of related components in an application.

Controls hosted within Internet Explorer are often packaged into a cabinet file, with a reference added to the file in the Web page that uses the control. When Internet Explorer encounters this reference, it confirms that the control isn't already installed on the user's computer, at which point it downloads the cabinet file, extracts the control, and installs it to a protected part of the user's computer.

You can compress cabinet files to reduce their size and consequently the amount of time it takes to download them.

### The Merge Module Project Template

The Merge Module Project template is used to create a _merge module_, which is similar to a cabinet file in that it can be used to package a group of files. The difference is that a merge module file (.msm) cannot be used by itself to install the files that it contains. The merge module file created by this project template can only be used within another setup project.

Merge modules were introduced as part of the Microsoft Windows Installer technology to enable a set of files to be packaged in an easy-to-use file that could be reused and shared between Windows Installer–based setup programs. The idea is to package all the files and any other resources (e.g., registry entries, bitmaps, and so on) that are dependent on each other into the merge module.

This type of project can be very useful for packaging a component and all its dependencies. The resulting merge file can then be used in the setup program of each application that uses the component. This enables applications, such as Crystal Reports, to have a prepackaged deployment set that can be integrated into the deployment of other applications.

### The Setup Project Template

The Setup Project template is used to create a standard Windows Installer setup for an application, which is normally installed in the Program Files directory of a user’s computer.

### The Web Setup Project Template

The Web Setup Project template is used to create a Windows Installer setup program that can be used to install a project into a virtual directory of a Web server. Its intended use is to create a setup program for a Web application, which may contain ASP.NET Web Forms or Web services.

To a large degree, the functionality in this template has been superseded by a new tool, the IIS Web Deployment Tool, also known as _MSDeploy.exe_. A brief introduction to this tool is included in the section below entitled The IIS Web Deployment Tool.

### The Setup Wizard

You can use the Setup Wizard to help guide you through the creation of any of the previous setup and deployment project templates.

## Creating a Deployment Project

A deployment project can be created in exactly the same way as any other project in Visual Studio 2010. It can be standalone, or it can be part of a solution that contains other projects.

To illustrate a typical deployment project, the following section contains a simple walk-through of one of the most commonly used templates for a deployment project — the Setup Project, which is used to deploy a Windows application. The walk-through will assume a Windows Forms application, though the process is almost identical for a WPF application.

### Walk-through

First, create an application that will serve as the desktop application you want to deploy. Create a new project and choose Windows Forms Application from the list of available Visual Basic project templates. Name the project _SampleForDeployment_ and don’t add any code to it yet.

Next, add a new project to the solution and choose Setup Project from the list of available Setup and Deployment templates. You now have a Visual Studio solution containing two projects.

When created, the deployment project does not contain any files. It has a folder called Detected Dependencies, which is discussed later. You will need to add the executable file from your Windows application SampleForDeployment to the deployment project.

You add files to a setup deployment project using the Add function, which is available in two places: You can select the deployment project in the Solution Explorer and use the Add option from the Project menu, or you can right-click the setup project file in the Solution Explorer and choose Add from the pop-up menu. Both methods enable you to choose from one of four options:

- > If you select File from the submenu, you are presented with a dialog that enables you to browse for and select a particular file to add to the setup project. This method is suitable if a file needed by the application is not output from another project within the solution.
- > The Merge Module option enables you to include a merge module in the deployment project. Third-party vendors can supply merge modules or you can create your own with Visual Studio.
- > The Assembly option can be used to select a .NET component (assembly) to be included in a deployment project.
- > If the deployment project is part of a solution (as in this walkthrough), you can use the Project + Add + Project Output submenu item. This enables you to add the output from any of the projects in the solution to the setup project.

Add the output of the Windows Forms Application project to the setup project. Select the Project Output menu item to bring up the dialog shown in Figure 34-3.

![](img/855329d412afe94041d9d66af91073f1_1149_0.png)

FIGURE 34-3

The Add Project Output Group dialog is divided into several parts:

- > The combo box at the top contains a list of names of all the nondeployment projects in the current solution. In your case, there is only one project: SampleForDeployment.
- > Below the combo box is a list box containing all the possible outputs from the selected project. You are interested in the Primary output, so make sure that this is selected. (Other options for output are described in the MSDN for Visual Studio help files.)
- > Below the list of possible outputs is a combo box from which you can select the configuration to use for the selected project. You will use the (Active) option here, because this uses whatever configuration is in effect when the project is built.

Click OK to return to the solution.

At this point, not only has the output from the Windows application been added to the Setup project, but the Detected Dependencies folder also contains an entry.

Whenever you add a .NET component to this deployment project, its dependencies are added to this folder. Any dependencies of the dependencies are also added, and so on until all the required files have been added. The files listed in the Detected Dependencies folder are included in the resulting setup, and, by default, are installed into the application’s directory as application-private assemblies. This default behavior helps reduce the possible effects of DLL hell by making the application use its own copies of dependent files.

If you don’t want a particular deployment file to be included in the resulting setup, you can exclude it by right-clicking the file entry under Detected Dependencies and selecting Exclude from the pop-up menu. For example, you may decide that you want to exclude a detected dependency from the setup of an application because you know that the dependency is already installed on the target computer. The deployment will then have a small “circle and slash” icon before its name to indicate that it has been excluded.
