# Creating Installers

Creating installation packages for client applications or for web applications is not that difficult. One of the first tasks is to identify all the external resources your application requires, including configuration files, COM components, third-party libraries, and controls and images. Including a list of dependencies in the project documentation was discussed earlier. This is where having that documentation can prove to be very useful. Visual Studio 2010 can do a reasonable job of interrogating an assembly and retrieving the dependencies for it, but you still have to audit the findings to make sure that nothing is missing.

Another concern for me is when in the overall process the install package is created. If you have an automated build process set up, you can include the building of the installation package upon a successful build of the application. Automating the process greatly reduces the chance for errors in what can be a time-consuming and complicated process for large projects.

What you can do is to include the deployment project with the project solution. The Solution Property Pages dialog box has a setting for Configuration Properties. You can use this setting to select the projects that will be included for your various build configurations. If you select the Build check box under Release builds but not for the Debug builds, the installation package will be created only when you are creating a release build. This is the process used in the following examples. Figure 17-1 shows the Solution Property Pages dialog box of the ClientMDI setup solution. Notice that the Debug configuration is displayed and that the Build check box is unchecked for the setup project.

![](bbox=[0.156, 0.416, 0.703, 0.696])

# Simple Client Application

In the following example, you create an installer for the ClientWinForms solution (which is included in the sample download, together with the completed installer projects). This will show how having the installer project in a separate solution works. Later we’ll take a look at the ClientWPF which has the installer project in the same solution.

Before you get started creating the deployment project, make sure that you have a release build of the application that will be deployed.

Next, create a new project in Visual Studio 2010. In the New Project dialog box, select Setup and Deployment Projects on the left. On the right, select Setup Project and assign it a name of your choice (for example, ClientWinFormsSetup).