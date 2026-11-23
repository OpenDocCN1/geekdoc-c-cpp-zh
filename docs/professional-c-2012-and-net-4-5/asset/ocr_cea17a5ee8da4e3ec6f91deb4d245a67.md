# xcopy and Web Applications

xcopy deployment can also work with web applications, with the exception of the folder structure. You must establish the virtual directory of your web application and configure the proper user rights. This process is generally accomplished with the IIS administration tool.

After the virtual directory is set up, the web application files can be copied to the virtual directory. Copying a web application's files can be a bit tricky. A couple of configuration files, as well as any images that the pages might be using, need to be accounted for.

# Windows Installer

ClickOnce is Microsoft's preferred technology for installing Windows applications; it is discussed later in more depth. However, ClickOnce has some restrictions. ClickOnce installation doesn't require administrator rights and installs applications in a directory where the user has rights. If multiple users are working on one system, the application needs to be installed for all users. Also, it is not possible to install shared COM components and configure them in the registry, install assemblies to the GAC, and register Windows services. All these tasks require administrative privileges.

> NOTE For information about installing assemblies to the GAC, read Chapter 19, "Assemblies."

To do these administrative tasks, you need to create a Windows installer package. Installer packages are MSI files (which can be started from setup.exe) that make use of the Windows Installer technology.

Creating Windows installer packages is no longer part of Visual Studio 2012 (it was part of Visual Studio 2010). You can use InstallShield Limited Edition, which is free, with Visual Studio 2012. A project template includes information for the download and registration with Flexera Software.

InstallShield Limited Edition offers a simple wizard to create an installation package based on application information (name, website, version number); installation requirements (supported operating systems and prerequisite software before the installation can start); application files and their shortcuts on the Start menu and the desktop; and, settings for the registry. You can optionally prompt the user for a license agreement.

If this is all that you need, and you don't need to add custom dialogs to the installation experience, InstallShield Limited Edition can provide an adequate deployment solution. Otherwise, you need to install another product such as the full version of InstallShield (www.flexerasoftware.com/products/installshield.htm), or the free WiX toolset (http://wix.codeplex.com).

ClickOnce, Web Deploy packages, and deployment of Windows 8 apps are discussed in detail later in this chapter.

# CLICKONCE

ClickOnce is a deployment technology that enables applications to be self-updating. Applications are published to a file share, website, or media such as a CD. When published, ClickOnce apps can be automatically updated with minimal user input.