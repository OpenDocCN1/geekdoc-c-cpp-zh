
## XCopy

- Installs the application by copying the folder for the application to the user's hard drive.
- Allows the user to start the application by double-clicking on the exe file for the application. You can also create a shortcut for this file after you install the application.
- Allows the user to remove the application by deleting the folder for the application.
- Works as long as all files required by the application are included in the folder for the application.
- Is adequate for some simple applications with just a few users.

## ClickOnce

- Allows users to install the application by clicking a link from a web page.
- Creates a shortcut for the application in the Start menu.
- Allows the application to be uninstalled using the Uninstall or Change a Program window (Windows 8, Windows 7, and Windows Vista) or the Add or Remove Programs window (Windows XP) that can be accessed from the Control Panel.
- Provides a way to automatically check for and install any files needed by the application.
- Provides a way to automatically distribute updates to the application.
- Is adequate for many types of applications with multiple users.

## Setup program

- Allows users to install the application by running a Windows Setup program.
- Allows users to specify the installation directory.
- Can create an icon for the application in the Start menu and on the desktop.
- Allows the application to be uninstalled using the Uninstall or Change a Program window (Windows 8, Windows 7, and Windows Vista) or the Add or Remove Programs window (Windows XP) that can be accessed from the Control Panel.
- Provides a way to restrict an application from being installed on certain operating systems.
- Provides a way to automatically check for and install any files needed by the application.
- Can be used to modify the registry.
- Is adequate for all but the most complex applications.

## Note

- In Visual Studio 2012, you create a Setup program using a product developed by Flexera Software called InstallShield Limited Edition.

## How to use XCopy

You can use XCopy deployment to install an application just by copying its folder onto the user's hard drive. Then, if the files for all assemblies needed by the application are stored in that folder, the application should run correctly. The advantage of this approach is that no configuration or registration is required.

## How to create a release build

Figure 25-2 shows how to use XCopy deployment to deploy an application. Before you begin copying files, you should choose whether you want to create a debug or release version of the application. Because the debug version contains symbolic debugging information that you don't typically need in a production application, and because this version isn't optimized, you'll usually create a release version.

To create a release build, you can select the Release option from the Solution Configurations combo box that's available from the Standard toolbar. In addition, you'll want to remove the check mark from the Enable the Visual Studio Hosting Process option on the Debug page of the Project Properties window so files that improve the performance of the debugger aren't generated. Then, when you build the application, the output is stored in the bin\Release subfolder of the project folder unless you change this folder on the Build page of the Project Properties window.

## How to copy the release build to the client machine

Once you've created the Release folder, you can use the XCopy command to copy that folder to the user's hard drive. In this figure, for example, the XCopy command is used to copy all files in the bin\Release folder to a folder on the user's computer named FutureValueV1.0. Here, the first path specifies the source folder, the second path specifies the target folder, and the /S switch indicates that all files in the folders and subfolders of the source folder should be copied to the target location.

If you need to deploy the application to multiple users, you can create a DOS batch file for the XCopy command to automate the deployment. Then, you can run the batch file any time you make changes to the application and want to deploy the updated code. However, even with a batch file, this process isn't as automatic as you would like it to be.

For example, unlike ClickOnce deployment or Setup programs, XCopy deployment doesn't automatically check for dependencies. As a result, if the user's computer doesn't have all of the files required by the application, the application won't be able to run properly. If, for example, the user's computer doesn't have the .NET Framework 4.5 installed on it and the application uses features of this Framework, the application won't be able to run until you install the Framework.

## The Debug page of the Project Properties window

![](img/02fb839fef7d0d6dbcc9389ed7c298da_782_0.png)

## A procedure for using XCopy deployment

- 1. Select the Release option from the Solution Configurations combo box that's available from the Standard toolbar.
- 2. Remove the check mark from the Enable the Visual Studio Hosting Process option on the Debug page of the Project Properties window.
- 3. Build or run the project to create the bin\Release folder.
- 4. Use the XCopy command to copy the Release folder to the user's hard drive.

## An example of the XCopy command

```
C:\>xcopy "C:\C# 2012\FutureValue\FutureValue\bin\Release\*.*"
"M:\Murach\FutureValueV1.0\" /S
C:\C# 2012\FutureValue\FutureValue\bin\Release\FutureValue.exe
C:\C# 2012\FutureValue\FutureValue\bin\Release\FutureValue.exe.config
C:\C# 2012\FutureValue\FutureValue\bin\Release\FutureValue.pdb
3 File(s) copied
```

## Description

- If the files for all of the assemblies needed by the application are stored in the Release folder, the application should run correctly. No configuration or registration is required.
- If the application uses features of version 4.5 of the .NET Framework, you need to install that Framework before the user can run the application.
- To automate the deployment, you can create a DOS batch file for the XCopy command. Then, you can run the batch file any time you make changes to the application and want to deploy the updated code.

## How to use ClickOnce

ClickOnce is a feature of Visual Studio that lets you deploy a Windows Forms application to a directory on a network server or to a web site that's accessible over an intranet or the Internet. Then, users can install the application using a web page that's created when the application is deployed. In addition, users can be notified if the application changes so they can update it. Because ClickOnce is flexible and easy to use, you can use it to deploy most of the applications you develop.

## How to publish an application

When you use ClickOnce to deploy an application, you publish the application to a location that's accessible to the users of the application. Before you publish an application, you can set a variety of options that control how the application is deployed. You access these options from the Publish page of the Project Properties window as shown in figure 25-3.

To start, you must specify the location where you want to publish the application. In this figure, for example, the application is being published to a directory on a network server named MMASBS. However, it's also common to publish an application to a web site on a remote server. To do that, you can enter the location in the text box or click the button with the ellipsis on it to select the location. Note that for this to work with a remote web server, FrontPage Server Extensions must be installed on the web server. You can also publish an application to a directory on your hard disk or to a directory on an FTP server, but that's not common.

If you publish an application to a remote web site, you may also need to specify an installation URL. That's the case if you publish the application to one server, such as a staging server, and the application is then moved to a web server. Then, the installation URL specifies the location where users go to install the application.

The two options in the Install Mode and Settings section of the Publish page let you specify whether the application will be available offline. By default, it is available offline. That means that the application will be installed on the user's hard drive, a shortcut will be added to the Start menu, and the application can be uninstalled using the Uninstall or Change a Program window (Windows 8, Windows 7, and Windows Vista) or the Add or Remove Programs window (Windows XP) that's available from the Control Panel.

However, it's also possible to create an application that's only available online. In that case, the user runs the application from the server where it's published. For this to work, of course, the user must be able to establish a connection to the server to run the application. In addition, because the application is downloaded from the server each time it's run, it will start more slowly than an application that's available offline.

The four buttons in this section of the Publish page display dialog boxes that let you set various options. You'll see these dialog boxes in the next three figures.
