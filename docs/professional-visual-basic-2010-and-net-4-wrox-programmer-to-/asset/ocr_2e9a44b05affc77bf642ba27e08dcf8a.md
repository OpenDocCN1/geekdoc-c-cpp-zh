# APPLICATION DEPLOYMENT

In the context of this chapter, application deployment includes two principal functions:

+   > The process of taking an application, packaging it up, and installing it on another machine

+   > The process of updating an already installed application with new or changed functionality

Deployment can, in some cases, also include placing the .NET Framework itself on a particular machine. This chapter assumes that the .NET Framework is installed on any machines in question. During the discussion of creating deployment projects, you will learn what to do if the .NET Framework is not available on a system.

# Why Deployment Is Straightforward in .NET

As covered in the Chapter 31, assemblies in .NET are self-describing. All the information needed to execute an assembly is normally contained in the assembly itself. There is no need to place any information in the Windows registry. If the CLR can find an assembly needed by an application (the process of location was discussed in the previous chapter), then the assembly can be run.

The previous chapter also discussed side-by-side execution of .NET assemblies. Multiple versions of an assembly can be executed by .NET, even if they have exact the same interface and nominal version number. The implication for deployment is that each application can deploy the assemblies it needs and be assured that there will be no conflict with assemblies needed by other applications.

These .NET capabilities provide a range of deployment possibilities, from simple to complex. The following section looks at the simplest method of deployment, which harkens back to the days of DOS XCOPY deployment.

# XCOPY Deployment

The term XCOPY deployment was coined to describe an ideal deployment scenario. Its name derives from the DOS xcopy command. XCOPY deployment means that the only thing you need to do in order to deploy an application is copy the directory (including all child directories) to the computer on which you want to run the program.

XCOPY deployment is fine for very simple applications, but most business applications require other dependencies (such as databases and message queues) to be created on the new computer. .NET cannot help with those, so applications that have them need more sophisticated deployment.

# Using the Windows Installer

All the operations systems that support .NET Framework 4 also have the Windows Installer service available. It was specifically created for installing applications onto a Windows system.

The Windows Installer service uses a file, called a Windows Installer package file, to install an application. Such files have an extension of .msi, an abbreviation derived from “Microsoft Installer.” The files that make up a product can be packaged inside the .msi file, or externally in a number of cabinet files.

When the user requests that a particular application be installed, he or she can just double-click the .msi file. The Windows Installer service reads the file and determines what needs to be done to install the application (such as which files need to be copied and where). All the installation rules are implemented centrally by the service and do not need to be distributed as part of a setup executable. The Windows Installer package file contains a list of actions (such as copy file mfc40.dll to the Windows system folder) and what rules need to be applied to these actions.

The Windows Installer service also has a rollback method to handle failed installations. If the installation fails for some reason, the Windows Installer service will roll back the computer to its original state.