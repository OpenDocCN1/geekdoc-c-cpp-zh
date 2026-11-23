# Manual Editing of ClickOnce Manifests

Sometimes an application manifest created by ClickOnce needs to be manually changed. For example, if the application contains dynamically loaded .NET DLLs (as discussed in Chapter 31), then such DLLs are not automatically included in a ClickOnce manifest.

In creating a manifest for an installation, ClickOnce relies on the compile-time references for the application being deployed. It will place any application assemblies that have compile-time references into the manifest.

However, dynamically loaded assemblies do not have a compile-time reference, which means ClickOnce can't put them in the manifest automatically. If you have dynamically loaded assemblies in your Windows Forms application, then you must add them to the manifest manually.

ClickOnce includes a tool for manually editing the manifest. Named `MAGE.exe`, it can be started by selecting Microsoft Visual Studio 2010 > Microsoft Windows SDK Tools > Manifest Generation and Editing Tool. It offers a UI to open a manifest and perform various manual operations on it. `MAGE.exe` can also be used from the command line, so you can create batch files or PowerShell scripts to automate insertion of files in a ClickOnce manifest.

How to use `MAGE.exe` is beyond the scope of this chapter, but the help files for `MAGE.exe` are extensive, and you can find MSDN samples that demonstrate how to use it.

# Rolling Back or Uninstalling ClickOnce Applications

In addition to deploying an application for use, ClickOnce also provides the capability to uninstall or roll back applications that are deployed with the offline option. Such applications will have an entry in the section of the Control Panel for adding and removing programs (called Add/Remove Programs in Windows XP and Programs and Features in Windows Vista and Windows 7). That entry will offer an uninstall option — and if a rollback version is present, an option to roll back the last update.

Only one level of rollback is available. If multiple updates have occurred, then the user can only roll back to the most recent one. Once a rollback is done, no further rollback is possible until another update has been deployed.

# ClickOnce versus Other Deployment Technologies

ClickOnce is a complete replacement for no-touch deployment. However, in some deployment scenarios ClickOnce may not be the ideal solution. For example, ClickOnce can deploy only a per-user installation. It cannot install an application once to be used by all users on the system.

ClickOnce may be used in combination with technologies such as the Windows Installer. If you create `.msi` files, as discussed earlier in the chapter, you may include them as part of ClickOnce's bootstrapper process. This is an advanced technique not discussed in this book, but you can learn more about this capability in the MSDN documentation.

For scenarios in which ClickOnce is not appropriate, you may wish to use more customized deployment technologies, including commercial products such as InstallShield.

# IIS WEB DEPLOYMENT TOOL

As a part of the development of Internet Information Server 7 (IIS7), Microsoft developed a tool named MSDeploy.exe to assist in moving projects from previous versions of IIS into IIS7. If you are using IIS as your web server technology, you can use this tool to deploy your Visual Studio 2010 web applications.

Visual Studio 2010 integrates with the IIS Web Deployment Tool through a special tab on the Properties page for a web project. The tab is labeled Package/Publish Web. Figure 34-21 shows the tab.