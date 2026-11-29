# Cab Project

Use the Cab Project when you need to compress files. You can distribute these files as part of an installation program, or simply use this project to pull all of the files associated with another project into an easy-to-transfer package. In short, the Cab Project is similar to a ZIP archive.

When you create this project, you'll see the familiar Cab file icon in the Solution Explorer, along with the name of your project. Right-click the project and choose Add | File. You'll see an Add Files dialog. Choose the files you want to add to the Cab, then click Open. Visual Studio will add the files to the project. You can add as many files as needed to complete the package.

You have several options when it comes to building your project. The Build | Build command will create a Cab file for you in one of the output directories of your project. Use the Build | Deploy command if you want to deploy the Cab file to another location. Selecting this second command will start the Deploy Wizard, which we'll explore next.

# Deploy Wizard

The Deploy Wizard project provides a step-by-step approach to creating an application package. Other project types call on the Project Deployment Wizard when you choose to deploy, rather than simply build, the project. You can also run this wizard by itself, which is what we'll talk about in this section.

Deploying an application means placing it on a remote machine instead of keeping it on the local machine. For example, you might need to send the current version of your word processor to the server so that everyone will get the upgrade. Contrast this with a setup program that Visual Studio will create locally for later installation on a machine.

You begin this project as you would any other in Visual Studio.NET. Select a project name and directory. Click Install. You'll see a Deployment Project Wizard (1 of 5) dialog box. The following steps will lead you through the process of using this wizard.

+   1. Click Next. The Deployment Project Wizard will ask you to select a project type, as shown here. You can deploy either Web applications or a rich client application to a remote machine. The example will use a rich client application.

![](bbox=[0.27, 0.64, 0.64, 0.86])