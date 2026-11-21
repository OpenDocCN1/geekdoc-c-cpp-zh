
## XCopy deployment

- To manually copy the files of an ASP.NET web site to a server, you can use the XCopy command from a command prompt. Then, you can use the IIS Management Console to create an IIS application that’s mapped to the directory that you copied the web site to.
- To automate the deployment, you can create a batch file for the XCopy command. Then, you can run the batch file any time you make changes to the application and want to deploy the updated code.
- You can also do XCopy deployment from Visual Studio by using the Copy Web Site command (see figure 21-3).

## One-click deployment

- Lets you create one or more profiles that specify deployment options.
- Lets you deploy precompiled assemblies to the specified server with or without the source files.
- Can be done from within Visual Studio using the Publish Web Site command (see figures 21-4 and 21-5).

## Setup program deployment

- Uses a setup project to build a Windows Setup program that can be run to deploy a web application to a server (see figures 21-6 through 21-9).
- Useful if you want to distribute a web application to multiple servers.
- An application that’s installed by a Setup program can be removed by using the Uninstall or Change a Program window that can be accessed from the Control Panel.
- In Visual Studio 2012, you create a Setup program using a product developed by Flexera Software called InstallShield Limited Edition.

## Description

- Visual Studio 2012 provides three general methods for deploying ASP.NET applications: XCopy deployment, one-click deployment, and Setup program deployment.
- The method you use for deployment depends on how often the application will need to be deployed and whether you want to include the source code with the deployed application.

## Notes

- The deployment features are installed by default but are optional and can be disabled. Additionally, some features were not included in Visual Studio 2012 and Visual Studio Express 2012 for Web when they were originally released.
- If you find that the feature you want to use isn’t available, you can install the Web Publish Update. You can find this update by doing an Internet search for “Visual Studio Web Publish Update”.

## How to use XCopy deployment

To implement XCopy deployment from within Visual Studio, you use the Copy Web Site command shown in figure 21-3. This command lets you copy a web site to a file system, local IIS, FTP, or remote IIS web site. In addition, it lets you copy all of the files in the web site or just selected files, and you can use it to synchronize web sites so that both sites have the most recently updated versions of each file.

To use this command, open the web site you want to copy and start the Copy Web Site command to display the window shown in this figure. Here, the Source Web Site section lists the files in the current web site. Next, click the Connect button to display an Open Web Site dialog box that lets you pick the location where you want to copy the web site. If you're copying to a local or remote IIS server, you can also use this dialog box to create a new IIS application on the server if the application doesn't already exist.

Once you select the remote web site, its files will appear in the Remote Web Site section of the dialog box. You can then select the files you want to copy in the Source Web Site list and click the right-arrow button that appears between the lists to copy files from the source web site to the remote web site. You can use the other buttons to copy files from the remote web site to the source web site, to synchronize files in the web sites, or to stop a lengthy copy operation.

## The Copy Web Site window

![](img/5851b0288f4f8850a77a096ee3768af3_706_0.png)

## How to use the Copy Web Site command

- 1. In Visual Studio, open the web site you want to deploy and choose the WEBSITE->Copy Web Site command.
- 2. Click the Connect button to display an Open Web Site dialog box that lets you choose the destination for the copy operation.
- 3. Select the files you want to copy. (Press Ctrl+A to select all of the site's files.)
- 4. Click the -> button to copy the files from the source web site to the remote web site.

## Description

- You can use the Copy Web Site command to deploy an ASP.NET application with XCopy deployment.

## How to use one-click deployment

To use one-click deployment, you start by using the Publish Web dialog box to create a profile that contains the deployment options you want to use. Then, you can use that profile each time you deploy the application.

## How to create a publish profile

To create a publish profile, you use the Profile tab of the Publish Web dialog box as shown in figure 21-4. Here, you can see that the <New Profile...> option is being selected from the drop-down list. When you select this option, the New Profile dialog box is displayed. Then, you can enter a name for the profile and click the OK button.

You can also create a profile by importing a .publishsettings file. This is often the case when you use a hosting provider, and it can simplify the process of creating a publish profile.

Once you create one or more profiles, you can use the Manage Profiles button to manage them. The dialog box that's displayed when you click this button lets you rename or remove profiles.

## How to define the connection

To define the connection for a profile, you use the Connection tab of the Publish Web dialog box. This tab is also shown in figure 21-4.

To start, you select a publish method. Here, you can see that I selected Web Deploy. This is the recommended method because it's the most versatile. If it doesn't provide the deployment options you want, though, you can choose one of the other deployment methods. They include File System, FTP, FPSE, and Web Deploy Package.

Next, you enter the name of the server where the application will be deployed, along with the name of the site. In this case, I entered localhost for the server so the application will be deployed to the server on the local computer. You can also deploy to a server on your network or to a hosting company on the Internet.

For the site name, you enter the name of the IIS web site, the path to the IIS application, and the name of the application. In this example, the application will be deployed to the aspnet45 directory of the default web site. (Here, Default Web Site is the actual name of the web site.) Note that the web site you specify must already exist. However, the directory and path will be created if they don't exist.

If a user name and password are required to deploy to the server, you can enter that information as well. In addition, if you want to display the application in your default browser after it's deployed, you can enter the URL in the Destination URL text box. Finally, you can make sure that the settings on the Connection tab are valid by clicking the Validate Connection button.

## The Profile and Connection tabs of the Publish Web dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_708_0.png)

## Description

- Select the BUILD→Publish Web Site command to display the Publish Web dialog box. In the Profile tab, select <New Profile...> from the drop-down list, and then enter a name for the profile in the New Profile dialog box.
- In the Connection tab, select a method from the Publish Method drop-down list and then enter the options for that method. For the Web Deploy method, you must enter a server and a site name. You can also enter a destination URL to display the web site when it’s deployed. To be sure the connection is valid, click the Validate Connection button.
- The other publish methods let you deploy a web site using FTP or FPSE; deploy a web site to a folder that you specify so you can use your own FTP tool; and deploy a .zip file for the web site that can later be installed on the target server.
