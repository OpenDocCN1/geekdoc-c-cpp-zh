application. In this case, each project might be grouped under a single solution. Figure 2.14 shows an example of the New Project dialog box. Notice that a Visual C# ASP.NET Web Application is being created, along with a new solution to house the project. For more information on solutions, see Chapter 4, “Solutions and Projects.”

![](bbox=[0.12, 0.16, 0.88, 0.47])

FIGURE 2.14 Creating a new project as a C# web application.

# Targeting Your Environment

Many of us work in environments that include applications built on various versions of the .NET Framework. You might be building your new applications on .NET 4.6 but still need to support one or more .NET 3.5 applications. Of course, this becomes even more prevalent as more versions of the framework are released. You do not, however, want to have to keep multiple versions of Visual Studio on your machine. Instead, you should be able to target the version of the Framework for which the application is written. This way you can work in a single IDE and take advantage of the latest productivity enhancements.

Visual Studio 2015 supports the ability to target a specific version of the .NET Framework for an application. This means you can use a single tool to develop against many applications built on various .NET Framework flavors. Setting the .NET Framework version of an application appropriately sets the toolbox, project types, available references, and even IntelliSense inside the IDE to be in sync with the chosen .NET Framework version. Figure 2.15 shows the New Project dialog box again; this time, the .NET Framework version selection (top center) has been highlighted.