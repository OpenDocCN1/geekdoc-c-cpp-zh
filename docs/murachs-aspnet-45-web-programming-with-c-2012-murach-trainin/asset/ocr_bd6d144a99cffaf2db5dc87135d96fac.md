# How to create and use a Setup program

Another way to deploy a web application is to develop a setup project that creates a standard Windows Setup program that you can use to install the web application on an IIS server. To illustrate the use of a Setup program, the topics that follow use a free product called InstallShield Limited Edition that comes with Visual Studio.

# How to create a setup project using InstallShield

To create an InstallShield project for a web application, you start by opening the solution that contains the web project you want to deploy. Then, you add an InstallShield project to the solution as described in figure 21-6. In this example, you can see an InstallShield project named Ch14ProductListSetup that’s been added to the solution for the Ch14ProductList application.

Before I go on, you should realize that InstallShield isn’t automatically installed with Visual Studio. Because of that, you’ll have to download and install it separately. To do that, select the Enable InstallShield Limited Edition option that’s displayed in the Add New Project dialog box in place of the InstallShield project template, and click the OK button. Then, follow the instructions on the web site that’s displayed.

The easiest way to configure a setup project with InstallShield is to use the Project Assistant shown in this figure. This assistant consists of the seven pages summarized in the table. To display these pages, you can click the links at the bottom of the window, or you can click the right and left arrow buttons to move to the next and previous pages.

The Application Information page lets you specify general information like the company, application name, and application version. The Installation Requirements page lets you specify what operating systems the application to be installed on and any software that must be installed for the application to work correctly. If the application uses features of .NET Framework 4.5, for example, you can select it as a prerequisite. Note, however, that the only version of SQL Server that you can currently include as a prerequisite is SQL Server 2008 Express SP1. That’s because SQL Server 2008 Express R2 and SQL Server 2012 Express can’t be installed from a Setup program.

The Application Files pages lets you specify what files you want to deploy. You’ll learn more about using this page in just a minute. The Application Shortcuts page lets you create shortcuts for the application, and the Application Registry page lets you specify entries to be added to the Windows Registry. You’re not likely to use these pages for a web application, though.

Finally, the Installation Interview page lets you specify what dialog boxes are displayed when the application is installed. For example, you can display a dialog box with a license agreement, and you can display a dialog box that lets the user enter their name and company. You can also set an option that causes the application to be launched when the installation is complete.