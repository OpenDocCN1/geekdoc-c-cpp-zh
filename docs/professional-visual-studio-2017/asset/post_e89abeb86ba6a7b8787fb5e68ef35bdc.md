
to optimize the use of breakpoints to reduce the amount of time spent locating the issue. You also saw how to use tracepoints to generate output (for those cases when breakpoints impact your application's flow). Visual Studio provides other tools to ease the debugging process in the book's online archive examines how to work with data tips and utilize custom proxy types and visualizers while in a debugging session. As always, the goal is to reduce the time spent wading through unnecessary lines of code.

## PART X
## Build And Deployment

- **CHAPTER 32**: Upgrading with Visual Studio 2017
- **CHAPTER 33**: Build Customization
- **CHAPTER 34**: Obfuscation, Application Monitoring, and Management
- **CHAPTER 35**: Packaging and Deployment
- **CHAPTER 36**: Web Application Deployment
- **CHAPTER 37**: Continuous Deployment

## 32 Upgrading with Visual Studio 2017

### WHAT’S IN THIS CHAPTER?

- Taking advantage of the IDE when working on older projects
- Updating projects to use the latest run time and libraries

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter can be found at www.wrox.com by searching for this book's ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

The days of needing to migrate every developer to the latest version of Visual Studio before the first person can use it are now, more or less, behind us. There are two reasons for this. The first is multitargeting, which is a geeky way of saying that you can compile applications in Visual Studio 2017 so that they can run on a wide range of .NET Frameworks, including older versions. Also, Microsoft has stabilized on a solution and project file format, so opening a solution in Visual Studio 2017 does not (usually) keep it from being opened by earlier versions of Visual Studio. This goes as far back as even Visual Studio 2013 or 2012. As the "usually" suggests, there are exceptions to this. But now the main roadblock to upgrading is not so much about Visual Studio as it is the tooling that comes with it. Many projects upgrade just fine. But some tools, such as SQL Server Data Tools, are automatically upgraded with the installation, and compatibility with earlier versions is not guaranteed.

In this chapter, you see how easy it is to migrate existing .NET applications into Visual Studio 2017. This is done in two parts: upgrading to Visual Studio 2017 and then upgrading the .NET Framework version the application makes use of to 4.6.2.

### UPGRADING FROM RECENT VISUAL STUDIO VERSIONS

The process of upgrading projects from Visual Studio 2015 to 2017 is as simple as an upgrade process can be. And in some cases, you can even upgrade your projects from Visual Studio 2013, 2012, and 2010 SP1 with little effort. For most types of projects, there is little to no upgrade process. You can simply open your project using Visual Studio 2017 and start using the IDE. And saving the project from within Visual Studio 2017 does not keep people using these older versions from being able to open and work the projects as before. In other words, by all appearances, there doesn't seem to actually be an upgrade process for many projects.

Still, as seamless as the upgrade process might seem most of the time, not every single project fits into that category. As a result, when a project from Visual Studio 2015 is opened in Visual Studio 2017, it is placed into one of three categories:

- Changes required — Some modifications of the project and assets are required to open the project in Visual Studio 2017. After the changes have been made, the project can still be opened in earlier versions of Visual Studio (that is, 2015, 2013, and 2012).

- Update required — Some modifications of the projects and assets are required. After the changes have been made, the project may not be opened from Visual Studio 2015 or earlier.

- Unsupported projects — Projects that fall into this category cannot be opened from Visual Studio 2017.

With most projects (Table 32-1 outlines the exceptions), round-trip compatibility is a reality. You can create projects in Visual Studio 2015, open the projects in Visual Studio 2017, and then open them again in Visual Studio 2015 or even Visual Studio 2013. Of course, there are some limitations to this process. For example, the changes that you make to your project can't use features specific to Visual Studio 2017, for example, changing your project to target .NET 4.6.2. But beyond that fairly reasonable sort of restriction, backward compatibility exists. And, in many cases, it's exactly the same with Visual Studio 2012 or Visual Studio 2010 SP1 — with the caveat that each of the opened projects will fall into the categories mentioned earlier.

### TABLE 32-1: Compatible Project Types

| PROJECT TYPE | COMPATIBILITY ISSUES |
| :--- | :--- |
| .NET Core Projects | .NET Core projects created in Visual Studio 2015 used a preview version of the tooling that included an .xproj file. Opening the project in Visual Studio 2017 creates a .csproj file (you are prompted to upgrade). While the .xproj file remains, it is not updated if you add files to your project in Visual Studio 2017. And since Visual Studio 2015 doesn't support .csproj files, you won't be able to open the updated project in that version. |
| ASP.NET MVC 5, ASP.NET MVC 4 | If the project uses Application Insights, you will be required to authenticate once for each version of Visual Studio. But after the credentials have been provided, you won't be required to log in again. And you cannot create MVC 4 projects in Visual Studio 2017. |
| ASP.NET MVC 3 | Visual Studio 2017 does not support ASP.NET MVC 3. To open the project in Visual Studio 2017, you need to convert your project to ASP.NET MVC 4. |
| ASP.NET MVC 2 | Visual Studio 2017 doesn't support ASP.NET MVC 2. To open the project in Visual Studio 2017, you need to convert your project to ASP.NET MVC 4. This is actually a two-step process that involves first converting to ASP.NET MVC 3 and then converting to ASP.NET MVC 4. By using these two steps, you can take advantage of the automatic conversion tools that are available. |
| ASP.NET Web Forms | None |
| BizTalk | BizTalk projects (either 2010 or 2013) are not supported out-of-the-box in Visual Studio 2017. |
| Blend | None |
| Coded UI Test | None |
| F# | None. However, to enable F# features in Visual Studio 2017, you need to upgrade your application to version 4.1 of F#. |
| LightSwitch | LightSwitch is not supported in Visual Studio 2017. |
| Modeling | None. However, there are some differences in the menus. Modeling projects are now referred to as Dependency Validation projects. And UML diagrams are no longer supported. When you edit the files, they are opened as XML files. |
| Office 2007 VSTO | This requires a one-way upgrade to Visual Studio 2017. |
| Office 2010 VSTO | None, as long as the project targets .NET Framework 4 or later. Otherwise, it requires a one-way upgrade. |
| Rich Internet Applications | None, although the templates used to create these projects have been removed. However, you can open and modify existing applications. |
| SharePoint 2007 | The project must be upgraded to SharePoint 2013 or SharePoint 2016 before it can be opened in Visual Studio 2017. |
| SharePoint 2010 | The project must be upgraded to SharePoint 2013 or SharePoint 2016 before it can be opened in Visual Studio 2017. |
| SharePoint 2013 | None |
| SharePoint 2016 | SharePoint Add-In projects created using the Office Developer Tools Preview 2 cannot be opened in Visual Studio 2017. The workaround is to open the .csproj or .vbproj files and change MinimumVisualStudioVersion from 12.0 to 12.2. |
| Silverlight 5, 4, or 3 | Silverlight projects are not supported in Visual Studio 2017. |
| SQL Server Express LocalDB | The database file must be upgraded to SQL Server 2012. Database files that are not upgraded cannot be accessed through the LocalDB functionality but are still available through SQL Server Express. |
| SQL Server 2008 R2 Express | None |
| SQL Server Report Project | You need to install the Microsoft Report Projects for Visual Studio extension from the Visual Studio Gallery. |
| Visual C++ | Projects created in Visual Studio 2015 will open with no problem, but if the project was created in earlier versions of Visual Studio, it's possible that an upgrade of the project or targeting a more recent toolset might be required. |
| WCF | None |
| Windows Azure Tools | Start by installing the Azure SDK for .NET. Then, if your project requires updating, it will be done automatically when you open it. |
| Windows Forms | None |
| Windows Phone 7.1, 8, 8.1 | These projects are not supported in Visual Studio 2017. |
| Windows Store 8, 8.1 | These projects are not supported in Visual Studio 2017. |
| Windows Workflow | None |
| WPF | None |

To start with, let's go through the various project types that are backward compatible. This would be projects that fit into the first two categories previously listed. One of the assumptions made with this compatibility is that Visual Studio is allowed to automatically upgrade
