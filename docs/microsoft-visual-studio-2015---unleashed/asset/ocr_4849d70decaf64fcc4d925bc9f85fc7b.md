> **Note**
> 
> Project types are dependent on a specific version of the .NET Framework. Changing the selected entry in the framework version drop-down that you see at the top of Figure 4.11 will filter the list of project types accordingly.

As outlined previously, creating a new project also creates a new containing solution. However, if you are creating a project and you already have a solution loaded in the IDE, the New Project dialog box offers you the opportunity to add the new project to the existing solution. Compare Figure 4.11 with Figure 4.2; notice that there is a new option in the form of a drop-down box that allows you to indicate whether Visual Studio should create a new solution or add the project to the current solution.

# Website Projects

Developers have two different ways to create web projects within Visual Studio 2015. Web application projects are created using the New Project dialog that we just discussed. Website projects are created in a slightly different fashion. Instead of selecting File, New, Project, you select File, New, Web Site. This launches the New Web Site dialog box (see Figure 4.12).

![](bbox=[0.123, 0.443, 0.883, 0.753])

As with other project types, you initiate website projects by selecting one of the predefined templates. In addition to the template, you select a target source language and the location for the website. The location can be the file system, an HTTP site, or an FTP site. Unlike other project types, websites are not typically created within the physical folder tree that houses your solution. By default, even selecting the file system object places the resulting source files in a Web Sites folder under the Visual Studio 2015 projects folder.