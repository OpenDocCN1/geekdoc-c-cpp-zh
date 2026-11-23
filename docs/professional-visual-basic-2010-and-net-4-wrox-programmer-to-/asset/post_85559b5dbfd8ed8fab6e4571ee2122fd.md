
Dependencies can also be excluded by selecting the particular dependency and using the Properties window to set the Exclude property to True. The listed dependencies are refreshed whenever a .NET file is added to or removed from the setup project, taking into account any files that have already been excluded.

You can select an item in the setup project in the Solution Explorer and that particular item's properties will be displayed in the Properties window. Because there are too many properties to discuss them all, we will take a look at the properties from the root setup node and each of the two different project items. First, however, ensure that the root setup node is selected, and take some time to browse the list of available properties.

The root setup node represents the output from this deployment project type: a Windows Installer package (.msi). Therefore, the Properties window contains properties that affect the resulting .msi file that is produced.

## Important Properties of the Root Setup Node

The ProductName property is used to set the text name of the product that this Windows Installer package is installing. By default, it is set to the name of the setup project (in this case, Setup1). The value of this property is used throughout the steps of the resulting setup. For instance, it is used for the text of the title bar when the resulting .msi file is run. The property is used along with the Manufacturer property to construct the default installation directory: C:\Program Files\<Manufacturer>\<ProductName>. The ProductName property is also used within the Control Panel by the Add/Remove Programs applet to show that the application is installed.

The AddRemoveProgramsIcon property enables you to set the icon that appears in the applet of the Control Panel that is used to add and remove programs to a system. (The applet is named Add/Remove Programs in Windows XP and Programs and Features in Windows Vista and Windows 7.) The default of (None) means that the default icon will be used. You can select an icon with the (Browse) option. The icon can be a standalone icon file or you can select an executable or DLL that contains an icon you want to use.

The Title property is used to set the textual title of the application that is installed. By default, this property has the same name as the setup project.

In addition, you may need to set several additional properties of the root node. The remaining properties for the root setup node are for various advanced options and are not discussed in this walk-through.

## Properties of the Primary Output Project Item

Previously, you added the primary output from the SampleForDeployment Windows Forms project to your deployment project. It should now appear as an item in that project. Primary Output project items also have several important properties that you should know about, including the ones shown in Table 34-1.

TABLE 34-1: Primary Output Project Item Properties

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Condition | This enables you to enter a condition that will be evaluated when the installation is run. If the condition evaluates to True, then the file is installed; if the condition evaluates to False, then the file is not installed. If you only want a particular file to be installed and the installation is being run on Microsoft Windows Vista or later, you could enter the following for the condition: `VersionNT >= 600` |
| Dependencies | Selecting this property displays a window showing all the dependencies of the selected project output. |
| Exclude | You can use this property to indicate whether you want the project output to be excluded from the resulting Windows Installer package. |
| Folder | This property enables you to select the target folder for the project outputs. |
| KeyOutput | This property expands to provide information about the main file that makes up the project output. In your code, it will show information about the SampleForDeployment.exe file. |
| Outputs | Selecting this property displays a window listing all files that are part of the project output, and indicates where these files are located on the development machine. |
| Permanent | This property is used to indicate whether the files that make up the project output should be removed when the application is uninstalled (False) or left behind (True). It is advisable to remove all the files installed by an application when the application is uninstalled. Therefore, this property should be set to False, which is the default. |
| ReadOnly | This property is used to set the read-only file attribute of all the files that make up the project output. As the name suggests, this makes the file read-only on the target machine. |
| Register | This property enables you to instruct the Windows Installer to register the files contained within the project output as COM objects. This only applies to projects (e.g., the Class Library project template) that have been compiled with the Register for COM interop project property set. |
| Vital | This property is used to indicate that the files contained within the project output are vital to the installation — if the installation of these files fails, then the installation as a whole should fail. The default value is True. |

## Properties of the Detected Dependencies Items

Items that reside in the DetectedDependencies folder have some of the preceding properties, and they also have some read-only properties that provide you with detailed information about the item. This chapter does not include a detailed discussion of those informational properties.

This has been only a brief look at the Setup Project template. It uses all the project defaults and provides a standard set of steps to users when they run the Windows Installer package. Of course, a real application needs more than a single application file and its dependencies. You can customize the setup project extensively to meet those additional needs.

Besides adding more files to the deployment project, you may need to create shortcuts, directories, registry entries, and so on. These customizations and more can be accomplished using the set of built-in editors, which are covered in the section “Modifying the Deployment Project.”

## Creating a Deployment Project for an ASP.NET Web Application

You can also create a deployment project for an ASP.NET Web application. Such a deployment project can then publish a web site, including such tasks as creating a virtual directory. However, Web deployment projects are less commonly used in Visual Studio 2010 than in earlier versions. As mentioned earlier in the chapter, a newer option is available in Visual Studio 2010 for deployment of web projects called the IIS Web Deployment Tool. It’s also sometimes referred to as one-click deployment.

This new deployment option is preferred in most cases because it relieves you of the need to create a separate deployment project. The section below, entitled IIS Web Deployment Tool, covers the basics of using this option for web application deployment.

However, you still have the option of creating a setup and deployment project for Web applications. You might choose to do that if you need certain advanced options of a dedicated deployment project, such as putting up dialogs to guide the user through deployment.

In that case, the template to use is the Web Setup Project template. There is one major difference between this template and the previously described Setup Project template: The Web Setup Project will, by default, deploy the application to a virtual directory of the Web server on which the setup is run, whereas a Setup Project deploys the application to the Program Files folder on the target machine by default.

There are substantial similarities between producing a deployment project for this scenario and producing a Windows Application deployment project as shown in the walk-through. They both produce a Windows Installer package and have the same set of project properties discussed earlier.

As in the previous walk-through, you need to add the output of the Web application to the deployment project. This is accomplished in much the same way as earlier, by right-clicking on a Web Setup project and selecting Add -> Project Output. There is one key difference: When you add the project representing the website, the only option you have for the type of files to add is Content Files, which encompasses the files that make up the website.

As before, if you build such a project, the result is an .msi file, which can be used in this case to deploy a website.

## MODIFYING THE DEPLOYMENT PROJECT

In the walk-through, you created a default Windows Installer package for a particular project template. You didn't customize the steps or actions that were performed when the package was run. What if you want to add a step to the installation process in order to display a ReadMe file to the user? Or what if you need to create registry entries on the installation computer?

This section focuses on additional capabilities for deployment projects. Most of these capabilities are accessed by using a series of “editors” to change parts of the deployment project. You can use six editors to customize a Windows Installer–based deployment project:

- File System Editor
- Registry Editor
- File Types Editor
- User Interface Editor
- Custom Actions Editor
- Launch Conditions Editor

The editors are accessible through the View -> Editor menu option or by using the corresponding buttons at the top of the Solution Explorer.

You can also modify the resulting Windows Installer package through the project’s Properties window. This section takes a brief look at each of the six editors and the project properties, and describes how you can use them to modify the resulting Windows Installer package. You will use the project previously created in the Windows application walk-through.

## Project Properties

The first step to take in customizing the Windows Installer package is to use the project’s property pages. The Property Pages dialog is accessed by right-clicking the root of the setup project in the Solution Explorer and selecting Properties from the pop-up menu. You can also select the Properties item from the Project menu when the setup project is the active project. Both of these methods will bring up the dialog shown in Figure 34-4.

## The Build Page

The only page available from the Property Pages dialog is the Build page. The options on this page can be used to affect the way that the resulting Windows Installer package is built.

![](img/855329d412afe94041d9d66af91073f1_1152_0.png)

FIGURE 34-4
