There are substantial similarities between producing a deployment project for this scenario and producing a Windows Application deployment project as shown in the walk-through. They both produce a Windows Installer package and have the same set of project properties discussed earlier.

As in the previous walk-through, you need to add the output of the Web application to the deployment project. This is accomplished in much the same way as earlier, by right-clicking on a Web Setup project and selecting Add  Project Output. There is one key difference: When you add the project representing the website, the only option you have for the type of files to add is Content Files, which encompasses the files that make up the website.

As before, if you build such a project, the result is an .msi file, which can be used in this case to deploy a website.

# MODIFYING THE DEPLOYMENT PROJECT

In the walk-through, you created a default Windows Installer package for a particular project template. You didn't customize the steps or actions that were performed when the package was run. What if you want to add a step to the installation process in order to display a ReadMe file to the user? Or what if you need to create registry entries on the installation computer?

This section focuses on additional capabilities for deployment projects. Most of these capabilities are accessed by using a series of “editors” to change parts of the deployment project. You can use six editors to customize a Windows Installer–based deployment project:

+   - File System Editor
+   - Registry Editor
+   - File Types Editor
+   - User Interface Editor
+   - Custom Actions Editor
+   - Launch Conditions Editor

The editors are accessible through the View  Editor menu option or by using the corresponding buttons at the top of the Solution Explorer.

You can also modify the resulting Windows Installer package through the project’s Properties window. This section takes a brief look at each of the six editors and the project properties, and describes how you can use them to modify the resulting Windows Installer package. You will use the project previously created in the Windows application walk-through.

# Project Properties

The first step to take in customizing the Windows Installer package is to use the project’s property pages. The Property Pages dialog is accessed by right-clicking the root of the setup project in the Solution Explorer and selecting Properties from the pop-up menu. You can also select the Properties item from the Project menu when the setup project is the active project. Both of these methods will bring up the dialog shown in Figure 34-4.

# The Build Page

The only page available from the Property Pages dialog is the Build page. The options on this page can be used to affect the way that the resulting Windows Installer package is built.

![](bbox=[0.523, 0.673, 0.93, 0.903])

FIGURE 34-4