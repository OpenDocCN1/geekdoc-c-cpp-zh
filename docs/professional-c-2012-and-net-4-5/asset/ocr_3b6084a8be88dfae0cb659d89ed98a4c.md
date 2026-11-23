In this case, you can see that the drop-down list enables you to target the .NET Frameworks 2.0, 3.0, 3.5, 4, and 4.5. You can also install other versions of the .NET Framework by clicking the More Frameworks link. This link opens a web site from which you can download other versions of the .NET Framework, e.g., 4.0.1, 4.0.2, and 4.0.3.

When you use the Upgrade dialog to upgrade a Visual Studio 2010 solution to Visual Studio 2012, it is important to understand that you are only upgrading the solution to _use_ Visual Studio 2012; you are not upgrading your project to the .NET Framework 4.5. Your project will stay on the framework version you were using, but now you will be able to use the new Visual Studio 2012 to work on your project.

If you want to change the version of the framework the solution is using, right-click the project and select the properties of the solution. If you are working with an ASP.NET project, you will see the dialog shown in Figure 17-6.

![](bbox=[0.14, 0.3, 0.86, 0.67])

FIGURE 17-6

From this dialog, the Application tab enables you to change the version of the framework that the application is using.

# ## Selecting a Project Type

To create a new project, select File ➤ New Project from the Visual Studio menu. The New Project dialog will appear (see Figure 17-7)—giving you your first inkling of the variety of different projects you can create.