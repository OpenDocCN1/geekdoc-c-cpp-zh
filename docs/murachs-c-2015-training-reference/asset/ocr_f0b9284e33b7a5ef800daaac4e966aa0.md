# How to use ClickOnce

ClickOnce is a feature of Visual Studio that lets you deploy a Windows Forms application to a directory on a network server or to a website that’s accessible over an intranet or the Internet. Then, users can install the application using a setup.exe file or a web page that’s created when the application is deployed. In addition, users can be notified if the application changes so they can update it. Because ClickOnce is flexible and easy to use, you can use it to deploy most of the applications you develop.

# How to publish an application

When you use ClickOnce to deploy an application, you publish the application to a location that’s accessible to the users of the application. Before you publish an application, you can set a variety of options that control how the application is deployed. You access these options from the Publish page of the Project Properties window as shown in figure 26-3.

To start, you must specify the location where you want to publish the application. In this figure, for example, the application is being published to a directory on a network server named MMAS SBS. You can also publish an application to a directory on your hard disk or to a directory on an FTP server.

If you publish an application to an FTP server, you may also need to specify an installation URL. That’s the case if you publish the application to one server, such as a staging server, and the application is then moved to a web server. Then, the installation URL specifies the location where users go to install the application.

The two options in the Install Mode and Settings section of the Publish page let you specify whether the application will be available offline. By default, it is available offline. That means that the application will be installed on the user’s hard drive, a shortcut will be added to the Start menu, and the application can be uninstalled using the Control Panel.

However, it’s also possible to create an application that’s only available online. In that case, the user runs the application from the server where it’s published. For this to work, of course, the user must be able to establish a connection to the server to run the application. In addition, because the application is downloaded from the server each time it’s run, it will start more slowly than an application that’s available offline.

The four buttons in this section of the Publish page display dialog boxes that let you set various options. You’ll see these dialog boxes in the next three figures.

The options in the Publish Version section let you specify the version of the application that’s published. Initially, the version is set as shown in this figure. Then, each time the application is published again, the revision number is incremented by one. However, you can also change the version number manually, and you can remove the check mark from the Automatically Increment Version option so the version isn’t incremented automatically. Note that when an application is published with a new version number, it’s treated as an update. You’ll learn more about updating an application using ClickOnce later in this chapter.