Select one of the two types of ClickOnce applications discussed earlier. Because this example is for an online application, click the second option to make the application available online only, as shown in Figure 34-16.

Click Next to see a summary of your selections, and then click Finish. The ClickOnce deployment process will begin. A new item will be added to your project called “SimpleApp_TemporaryKey.pfx,” a complete build will be done, a new virtual directory will be created for the application on the Web server, and the files needed to deploy the application will be copied to that virtual directory. (The new item is discussed later in the section “Signing the Manifest.”)

![](bbox=[0.47, 0.08, 0.88, 0.34])

# FIGURE 34-16

> If your publish operation fails, look in the Output window for Visual Studio to determine the reason. Usually, either Internet Information Server (IIS) is not running or you don’t have the appropriate permissions to publish to a website. IIS is not installed by default on recent versions of Windows. Under Vista and Windows 7, you need to ensure that the account in which you are developing with Visual Studio has appropriate security permissions to create new websites under IIS.

When the process is complete, a Web page will be generated that contains the link needed to deploy the application. The Web page has a Run button that activates the link. If you click this button, the application will be deployed by ClickOnce. (You may wish to view the source for this Web page to obtain the HTML needed to launch the application from your own Web pages.)

First, the prerequisites for the application are verified. In this case, that just means the .NET Framework. If the website is remote, then you will see a Security Warning dialog much like you would get if you attempted to download a file, and you’ll need to select the Run option.

Next, an Application Run - Security Warning dialog is displayed, asking if it is acceptable to run the application, as shown in Figure 34-17. You can run the application by selecting Run button, or select Don’t Run, which aborts the process. For now, select Run, and after a short delay you will see the application’s form appear.

![](bbox=[0.47, 0.59, 0.88, 0.79])

# FIGURE 34-17

If you now make any changes to the SimpleApp application, you must publish the application again to make the changes available via ClickOnce. You can do that by stepping through the Publish Wizard again. More details about automatic updating of ClickOnce applications are provided later in this chapter in the section “The Update Process.”