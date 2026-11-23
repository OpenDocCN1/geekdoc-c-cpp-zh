
Select one of the two types of ClickOnce applications discussed earlier. Because this example is for an online application, click the second option to make the application available online only, as shown in Figure 34-16.

Click Next to see a summary of your selections, and then click Finish. The ClickOnce deployment process will begin. A new item will be added to your project called “SimpleApp_TemporaryKey.pfx,” a complete build will be done, a new virtual directory will be created for the application on the Web server, and the files needed to deploy the application will be copied to that virtual directory. (The new item is discussed later in the section “Signing the Manifest.”)

![](img/855329d412afe94041d9d66af91073f1_1171_0.png)

### FIGURE 34-16

> If your publish operation fails, look in the Output window for Visual Studio to determine the reason. Usually, either Internet Information Server (IIS) is not running or you don’t have the appropriate permissions to publish to a website. IIS is not installed by default on recent versions of Windows. Under Vista and Windows 7, you need to ensure that the account in which you are developing with Visual Studio has appropriate security permissions to create new websites under IIS.

When the process is complete, a Web page will be generated that contains the link needed to deploy the application. The Web page has a Run button that activates the link. If you click this button, the application will be deployed by ClickOnce. (You may wish to view the source for this Web page to obtain the HTML needed to launch the application from your own Web pages.)

First, the prerequisites for the application are verified. In this case, that just means the .NET Framework. If the website is remote, then you will see a Security Warning dialog much like you would get if you attempted to download a file, and you’ll need to select the Run option.

Next, an Application Run - Security Warning dialog is displayed, asking if it is acceptable to run the application, as shown in Figure 34-17. You can run the application by selecting Run button, or select Don’t Run, which aborts the process. For now, select Run, and after a short delay you will see the application’s form appear.

![](img/855329d412afe94041d9d66af91073f1_1171_1.png)

### FIGURE 34-17

If you now make any changes to the SimpleApp application, you must publish the application again to make the changes available via ClickOnce. You can do that by stepping through the Publish Wizard again. More details about automatic updating of ClickOnce applications are provided later in this chapter in the section “The Update Process.”

## Deploying an Application That Is Available Offline

In the second screen of the Publish Wizard, if you select the first option, then the installation process has some differences:

- The Web page that ClickOnce generates to test the deployment has an Install button instead of a Run button.
- When the button is pressed, a shortcut to the application is added to the user's Start > Programs menu. The shortcut is in the program folder named for the company name that was entered when Visual Studio was installed.
- The application is launched at the end of the install process, as it was with an online application, but subsequent launches can be accomplished with the same URL or via the shortcut in the Start menu.

## Files and Directories Produced by ClickOnce

The virtual directory used by ClickOnce to deploy your application contains a number of files for different aspects of the deployment. Figure 34-18 shows what the directory for SimpleApp looks like after ClickOnce has finished copying all the necessary files.

| Name | Size |
| :--- | :--- |
| Application Files | |
| publish.htm | 9 KB |
| setup.exe | 412 KB |
| SimpleApp.application | 6 KB |

FIGURE 34-18

The virtual directory contains a folder for the first version of SimpleApp, which by default is version 1.0.0.0. It also contains the Web page that was displayed after ClickOnce finished, which is named publish.htm.

The next file is Setup.exe. This is an executable that does not need the .NET Framework to run. It is used during the ClickOnce process for all the activities that must take place before the application is launched. This includes activities such as checking for the presence of the .NET Framework. It is discussed further later in the chapter in the section “The Bootstrapper.”

The next file is SimpleApp.application. The “.application” extension is specific to ClickOnce, and indicates the special file called a manifest, introduced in Chapter 31. This is an XML-based file that contains all the information needed to deploy the application, such as what files are needed and what options have been chosen. There is also a file named SimpleApp_1_0_0_0.application, which is the manifest specifically associated with version 1.0.0.0.

Each version of the application has its own manifest, and the one named SimpleApp.application (with no embedded version number) is typically the currently active one. (Thus, the link to the application does not need to change when the version number changes.)

Other files associated with a version are in the folder for that version.

## Signing the Manifest

Because the manifest controls the update process, it is essential that ClickOnce be assured that the manifest is valid. This is done by signing the manifest, using a public-private key pair. As long as a third party does not have the key pair, that party cannot “spoof” a manifest, preventing any malicious interference in the ClickOnce deployment process.

A key pair is automatically generated when you publish with ClickOnce. However, you can supply your own key pair if you like. Options for signing the application are discussed later in the section “ClickOnce Configuration Options.”

Note that your application assemblies do not need to be signed in order for them to be used in a ClickOnce deployment. Only the manifest must be signed. The manifest contains hash codes of all the assemblies involved, and those hash codes are checked before assemblies are used. This prevents malicious third parties from inserting their own versions of your assemblies.

## The Update Process

By default, all ClickOnce applications check for updates each time the application is launched. This is done by getting the current version of the manifest and checking whether any changes were made since the last time the application was launched. This process is automatic, so there’s nothing you need to do to make it happen, but it’s helpful for you to understand the steps that are taken.

For an online application, if a change is detected, then it is immediately applied by downloading any changed files. Then the application is launched. This is conceptually similar to a browser-based application because the user has no option to use an older version.

For an application available offline, if changes are detected, then the user is asked whether the update should be made. The user can choose to decline the update. A configuration option enables you to specify a minimum version number, which forces a user to accept an update. You will look at ClickOnce configuration options later.

If an update is made for an offline application, then the previous version is kept. The user can then roll back to that version using the Add/Remove Programs option in the Control Panel. A user can also uninstall ClickOnce-deployed application from that same location.

Only one previous version is kept. Older versions are removed when a new version is installed, so the only versions available at any point in time are the current version and the one immediately before it. A rollback can be made to the immediately preceding version, but not to any earlier versions.

You can control the update process by including code in your application that detects when changes have been made and applies the changes as necessary. As previously mentioned, this chapter does not cover writing such logic. You can find samples in the MSDN documentation for this capability.

## ClickOnce Configuration Options

In Visual Studio 2010, the properties for a Windows Application project include several pages that affect ClickOnce. (You can access the properties for a project by right-clicking on it in the Solution Explorer and selecting Properties.)

The Signing tab includes options for signing the ClickOnce manifest. There are buttons to select a particular certificate from a store or a file, or to generate a new test certificate for signing. This page also contains an option to sign the assembly that is compiled from the project, but as mentioned previously, this is not necessary for ClickOnce to operate.

The Security tab provides settings related to the code access security permissions needed by the application to run. Because the application is being deployed from a source other than the local machine, if you use ClickOnce, code access security limitations are in effect, as described in Chapter 32. A typical example of the Security tab is shown in Figure 34-19.

Using the options on the Security tab, you can arrange to test your application against a particular set of permissions. To do that, change the default option “This is a full trust application” to the option immediately below it, “This is a partial trust application.” Then select the zone from which the application will be installed. When the application is run by Visual Studio, permission for that zone will be enforced.

All of the other ClickOnce configuration options are on the Publish tab, shown in Figure 34-20.
