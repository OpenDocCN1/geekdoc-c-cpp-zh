# # VISUAL STUDIO 2010 SETUP AND DEPLOYMENT PROJECTS

Xcopy deployment can be easy to use, but there are times when the lack of functionality becomes an issue. To overcome this shortcoming, Visual Studio 2010 has six installer project types. Four of these options are based on the Windows Installer technology. The following table lists the project types.

| PROJECT TYPE | DESCRIPTION |
|---|---|
| Setup Project | Used for the installation of client applications, middle-tier applications, and applications that run as a Windows Service. |
| Web Setup Project | Used for the installation of web-based applications. |
| Merge Module Project | Creates .msm merge modules that can be used with other Windows Installer-based setup applications. |
| CAB Project | Creates .cab files for distribution through older deployment technologies. |
| Setup Wizard | Aids in the creation of a deployment project. |
| Smart Device CAB Project | CAB project for Pocket PC, Smartphone, and other CE-based applications. |

Setup and Web Setup Projects are very similar. The key difference is that with Web Setup the project is deployed to a virtual directory on a web server, whereas with Setup Project it is deployed to a folder structure. Both project types are based on Windows Installer and have all the features of a Windows Installer-based setup program.

Merge Module Project is generally used when you have created a component or library of functionality that is included in a number of deployment projects. By creating a merge module, you can set any configuration items specific to the component and without having to worry about them in the creation of the main deployment project.

The Cab Project type simply creates .cab files for the application. .cab files are used by older installation technologies as well as some web-based installation processes. The Setup Wizard project type steps through the process of creating a deployment project, asking specific questions along the way.

The following sections discuss how to create each of these deployment projects, what settings and properties can be changed, and what customization you can add.

# ## What is Windows Installer?

Windows Installer is a service that manages the installation, update, repair, and removal of applications on most Windows operating systems. It is part of Windows ME, Windows 2000, Windows XP, Windows Vista, and Windows 7, and is available for Windows 95, Windows 98, and Windows NT 4.0. The current version of Windows Installer is 4.5.

Windows Installer tracks the installation of applications in a database. When an application has to be uninstalled, you can easily track and remove the registry settings that were added, the files that were copied to the hard drive, and the desktop and Start menu icons that were added. If a particular file is still referenced by another application, the installer leaves it on the hard drive so that the other application doesn't break. The database also makes it possible to perform repairs. If a registry setting or a DLL shared by multiple applications is accidentally removed or deleted, Windows Installer can repair the installation. During a repair, the installer reads the database from the last install and replicates that installation.

The deployment projects in Visual Studio 2010 give you the ability to create a Windows Installation package. The deployment projects give you access to most of what you will need to do to install a given application. However, if you need even more control, check out the Windows Installer SDK, which is part the Platform SDK – it contains documentation on creating custom installation packages for your application. The following sections deal with creating these installation packages using the Visual Studio 2010 deployment projects.