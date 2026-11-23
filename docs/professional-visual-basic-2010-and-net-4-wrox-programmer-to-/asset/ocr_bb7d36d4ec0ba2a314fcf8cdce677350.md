# Deploying an Application That Is Available Offline

In the second screen of the Publish Wizard, if you select the first option, then the installation process has some differences:

+   - The Web page that ClickOnce generates to test the deployment has an Install button instead of a Run button.
+   - When the button is pressed, a shortcut to the application is added to the user's Start > Programs menu. The shortcut is in the program folder named for the company name that was entered when Visual Studio was installed.
+   - The application is launched at the end of the install process, as it was with an online application, but subsequent launches can be accomplished with the same URL or via the shortcut in the Start menu.

# Files and Directories Produced by ClickOnce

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

# Signing the Manifest

Because the manifest controls the update process, it is essential that ClickOnce be assured that the manifest is valid. This is done by signing the manifest, using a public-private key pair. As long as a third party does not have the key pair, that party cannot “spoof” a manifest, preventing any malicious interference in the ClickOnce deployment process.

A key pair is automatically generated when you publish with ClickOnce. However, you can supply your own key pair if you like. Options for signing the application are discussed later in the section “ClickOnce Configuration Options.”

Note that your application assemblies do not need to be signed in order for them to be used in a ClickOnce deployment. Only the manifest must be signed. The manifest contains hash codes of all the assemblies involved, and those hash codes are checked before assemblies are used. This prevents malicious third parties from inserting their own versions of your assemblies.