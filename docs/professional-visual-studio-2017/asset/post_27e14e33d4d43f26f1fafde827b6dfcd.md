
built. However, as it currently stands, the variable is unrecognized. To change that, you need to add a reference to the WpfSampleApp project to the WiX project. Right-click on the WiX project in Solution Explorer and select Add Reference. In the Add Reference dialog that appears, select the Project tab and double-click on the WpfSampleApp. Then click OK to complete the process.

Now the project can be built. The output from the build process (that is, the .msi file) can be found in the bin\Debug directory. If you execute this file (by double-clicking on it in Windows Explorer, for example), you’ll see a standard set of installation screens. And the result will be a file placed into your Program Files directory named WpfSampleApp.Setup. To remove this, you need to use the Programs and Features application within Control Panel to uninstall the application. In other words, you have created a full-fledged installation of your application.

As you might expect, a large number of customizations can be done to the installation, both in terms of its functionality and its appearance. If you are interested in the details and capabilities, visit the WiX home page at http://wixtoolset.org. There, you can find not only the full documentation, but also links to tutorials and even the complete source code.

## The Service Installer

You can create an installer for a Windows Service the same way you would create an installer for a Windows application. However, a Windows Service installer not only needs to install the files into the appropriate location, but it also needs to register the service so it appears in the services list.
The WiX Toolset provides a mechanism for doing this. It is the ServiceInstall and ServiceControl elements that describe what you want to happen when the service is installed. The XML related to these components can be seen next:

```
<Component Id='ServiceExeComponent',
Guid='YOURGUID-D752-4C4F-942A-657B02AE8325',
SharedDllRefCount='no' KeyPath='no'
NeverOverwrite='no' Permanent='no' Transitive='no'
Win64='no' Location='either'>
<File Id='ServiceExeFile' Name='ServiceExe.exe'
Source='ServiceExe.exe'
ReadOnly='no' Compressed='yes' KeyPath='yes' Vital='yes'
Hidden='no' System='no'
Checksum='no' PatchAdded='no'/>
<ServiceInstall Id='MyServiceInstall' DisplayName='My Test
Service'
Name='MyServiceExeName' ErrorControl='normal'
Start='auto'
Account='Local System' Type='ownProcess'
Vital='yes' Interactive='no'/>
<ServiceControl Id='MyServiceControl'
Name='MyServiceExeName'
Start='install' Stop='uninstall' Remove='uninstall'/>
</Component>
```

The File element is similar in purpose to the WiX fragments illustrated in Figure 35-6. In this case, it identifies that file that implements the service that is being installed. The most important element is KeyPath. It needs to be set to yes, whereas the KeyPath in the Component needs to be set to no.

The ServiceInstall element contains information about the service. This includes the name that appears in the service control applet (DisplayName) and the “real” name of the service (the Name attribute). If you have created installers for services in earlier versions of Visual Studio, you might be recasting the Account and Interactive attributes as being related to the account under which the service will run and whether the service will interact with the desktop.

The ServiceControl element describes what should happen to the service when it is installed. The three attributes in ServiceControl that matter are Start, Stop, and Remove. The values of these attributes determine what should happen when the service is installed or removed. The values previously shown would have the service start when it is installed, and both stopped and removed when the service is uninstalled.

## CLICKONCE

Using a Windows installer is a sensible approach for any application development. However, deploying an installer to thousands of machines, and then potentially having to update them, is a daunting task. Although management products help reduce the burden associated with application deployment, web applications often replace rich Windows applications because they can be dynamically updated, affecting all users of the system. ClickOnce enables you to build self-updating Windows applications. This section shows you how to use Visual Studio 2017 to build applications that can be deployed and updated using ClickOnce.

### One Click to Deploy

To demonstrate the functionality of ClickOnce deployment, this section uses the same application used to build the Windows Installer, WpfSampleApp, which simply displays an empty form. To deploy this application using ClickOnce, select the Publish option from the right-click context menu of the project. This opens the Publish Wizard, which guides you through the initial configuration of ClickOnce for your project.

The first step in the Publish Wizard enables you to select a location to deploy to. You can choose to deploy to a local website, an FTP location, a file share, or even a local folder on your machine. Clicking Browse opens the Open Web Site dialog, which assists you in specifying the publishing location.

The next step asks you to specify where the users are expecting to install the application from. The default option is for users to install from a CD or DVD-ROM disc. More commonly, you want to install from a file share on a corporate intranet or a website on the Internet. Note that the location you publish to and the location the users install from can be different. This can be useful while testing new releases.

The contents of the final step can change depending on the installation option selected. If your application is installed from a CD or DVD-ROM, this step asks if the application should automatically check for updates. If this option is enabled, you must provide a location for the application to check. In the case that your users will be installing from a file share or website, it is assumed that the application will update from the location that it was originally installed from. Instead, the final question relates to whether the application will be available offline. If the offline option is selected, an application shortcut is added to the Start menu, and the application can be removed in the Add/Remove Programs dialog in the operating system. The user can run the application even if the original installation location is no longer available. If the application is only available online, no shortcut is created, and the users must visit the install location every time they want to run the application.

The last screen in the wizard enables you to verify the configuration before publishing the application. After the application has been published, you can run the Setup.exe bootstrap file that is produced to install the application. If you install from a website, you get a publish.htm file generated as well. This file, shown in Figure 35-7, uses some JavaScript to detect a few dependencies and provides a Run button that launches the Setup.exe.

![](img/4b094f2fedf2a850ca45ab75a3c83389_1003_0.png)

FIGURE 35-7

Clicking the Run button at this location displays a dialog prompting you to run or save Setup.exe. Selecting Run (or running Setup.exe from a different kind of install) shows the Launching Application dialog, as shown in Figure 35-8, while components of your application are retrieved from the installation location.

![](img/4b094f2fedf2a850ca45ab75a3c83389_1004_0.png)

After information about the application has been downloaded, a security warning launches, as shown in Figure 35-9. In this case, the security warning is raised because although the deployment manifest has been signed, it has been signed with a certificate that is not known on the machine on which it is installed.

![](img/4b094f2fedf2a850ca45ab75a3c83389_1004_1.png)

**NOTE**

The deployment manifest of a ClickOnce application is an XML file that describes the application to be deployed along with a reference to the current version. Although it is not required, each deployment manifest can be signed by the publisher to provide the manifest with a strong name. This prevents the manifest from being tampered with after it is deployed.

Three options are available for signing the deployment manifest. By default, Visual Studio 2017 creates a test certificate to sign the manifest, which has the format `application_name_TemporaryKey.pfx` and is automatically added to the solution. (This happens when the application is first published using the Publish Now button.) Though this certificate can be used during development, it is not recommended for deployment. The other alternatives are to purchase a third-party certificate, from a company such as VeriSign, or to use the certificate server within Windows Server to create an internal certificate.

The advantage of getting a certificate from a well-known certificate authority is that it can automatically be verified by any machine. Using either the test certificate or an internal certificate requires installation of that certificate in the appropriate certificate store. Figure 35-10 shows the Signing tab of the Project Properties window, where you can see that the ClickOnce manifest is signed with a certificate that has been generated on the local computer. An existing certificate can be used by selecting it from the store or from a file. Alternatively, another test certificate can be created.
