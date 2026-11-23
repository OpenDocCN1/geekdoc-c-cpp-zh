

![](img/855329d412afe94041d9d66af91073f1_56_0.png)

## FIGURE 1-3

Not only can you choose to target a specific version of the framework when creating a new project, but this window has a new feature that you’ll find all over the place in Visual Studio 2010. In the upper-right corner, there is a control that enables you to search for a specific template. As you work through more of the windows associated with Visual Studio, you’ll find that a context-specific search capability has often been added to the new user interface.

Expanding the top level of the Visual Basic tree in Figure 1-3 shows that a project type can be further separated into a series of categories:

- Windows — These are projects used to create applications that run on the local computer within the CLR. Because such projects can run on any operating system (OS) hosting the framework, the category “Windows” is something of a misnomer when compared to, for example, “Desktop.”
- Web — You can create these projects, including Web services, from this section of the New Project dialog.
- Office — Visual Studio Tools for Office (VSTO). These are .NET applications that are hosted under Office. Visual Studio 2010 includes a set of templates you can use to target Office 2010, as well as a separate section for templates that target Office 2007.
- Cloud Services — These are projects that target the Azure online environment model. These projects are deployed to the cloud and as such have special implementation and deployment considerations.
- Reporting — This project type enables you to create a Reports application.
- SharePoint — This category provides a selection of SharePoint projects, including Web Part projects, SharePoint Workflow projects, Business Data Catalog projects, as well as things like site definitions and content type projects. Visual Studio 2010 includes significant new support for SharePoint.
- Silverlight — With Visual Studio 2010, Microsoft has finally provided full support for working with Silverlight projects. Whereas in the past you’ve had to add the Silverlight SDK and tools to your existing development environment, with Visual Studio 2010 you get support for both Silverlight projects and user interface design within Visual Studio.
- Test — This section is available only to those using Visual Studio Team Suite. It contains the template for a Visual Basic Unit Test project.
- WCF — This is the section where you can create Windows Communication Foundation projects.
- Workflow — This is the section where you can create Windows Workflow Foundation (WF) projects. The templates in this section also include templates for connecting with the SharePoint workflow engine.

Visual Studio has other categories for projects, and you have access to other development languages and far more project types than this chapter has room for. When looking to create an application you will choose from one or more of the available project templates. To use more than a single project to create an application you’ll leverage what is known as a solution. A solution is created by default whenever you create a new project and contains one or more projects.

When you save your project you will typically create a folder for the solution, then later if you add another project to the same solution, it will be contained in the solution folder. A project is always part of a solution, and a solution can contain multiple projects, each of which creates a different assembly. Typically for example you will have one or more Class Libraries that are part of the same solution as your Windows Form or ASP.NET project. For now, you can select a Windows Application project template to use as an example project for this chapter.

For this example, use ProVB_VS2010 as the project name to match the name of the project in the sample code download and then click OK. Visual Studio takes over and uses the Windows Application template to create a new Windows Forms project. The project contains a blank form that can be customized, and a variety of other elements that you can explore. Before customizing any code, let’s first look at the elements of this new project.

## The Solution Explorer

The Solution Explorer is a window that is by default located on the right-hand side of your display when you create a project. It is there to display the contents of your solution and includes the actual source file(s) for each of the projects in your solution. While the Solution Explorer window is available and applicable for Express Edition users, it will never contain more than a single project. Those with a version of Visual Studio above the Express Edition level have the capability to leverage multiple projects in a single solution. A .NET solution can contain projects of any .NET language and can include the database, testing, and installation projects as part of the solution. The advantage of combining these projects is that it is easier to deploy them as they reside in a common folder.

Before discussing these files in depth, let’s take a look at the next step, which is to reveal a few additional details about your project. Click the second button at the left in the Solution Explorer to display all of the project files, as shown in Figure 1-4. As this image shows, many other files make up your project. Some of these, such as those under the My Project grouping, don’t require you to edit them directly. Instead, you can double-click the My Project entry in the Solution Explorer and open the pages to edit your project settings. You do not need to change any of the default settings for this project, but the next section of this chapter walks you through the various property screens.

![](img/855329d412afe94041d9d66af91073f1_57_0.png)

## FIGURE 1-4

The bin and obj directories are used when building your project. The obj directory contains the first-pass object files used by the compiler to create your final executable file. The “binary” or compiled version of your application is then placed in the bin directory by default. Of course, referring to the Microsoft intermediate language (MSIL) code as binary is something of a misnomer, as the actual translation to binary does not occur until runtime when your application is compiled by the just-in-time (JIT) compiler. However, Microsoft continues to use the bin directory as the default output directory for your project’s compilation.

Figure 1-4 also shows that the project does not contain an app.config file by default. Most experienced ASP.NET developers are familiar with using web.config files. app.config files work on the same principle in that they contain XML, which is used to store project-specific settings such as database connection strings and other application-specific settings. Using a .config file instead of having the settings in the Windows registry enables your applications to run side-by-side with another version of the application without the settings from either version affecting the other. Because each version of your application resides in its own directory, its settings are contained in the directory with it, which enables the different versions to run with unique settings. Before we are done going through the project properties, we will add an app.config file to this project.

For now however, you have a new project and an initial Windows Form, Form1, available in the Solution Explorer. In this case, the Form1.vb file is the primary file associated with the default Windows form Form1. You’ll be customizing this form shortly, but before looking at that, it would be useful to look at some of the settings available by opening your project properties. An easy way to do this is to right-click on the My Project heading shown in Figure 1-4.

## Project Properties

Visual Studio uses a vertically tabbed display for editing your project settings. The project properties display shown in Figure 1-5 provides access to the newly created ProVB_VS2010 project settings. The project properties window gives you access to several different aspects of your project. Some, such as Signing, Security, and Publish, are covered in later chapters. For now, just note that this display makes it easier to carry out several tasks that once required engineers to work outside the Visual Studio environment.

![](img/855329d412afe94041d9d66af91073f1_58_0.png)

## FIGURE 1-5

You can customize your assembly name from this screen, as well as reset the type of application and object to be referenced when starting your application. However, resetting the type of your application is not recommended. If you start with the wrong application type, it is better to create a new application, due to all the embedded settings in the application template. In the next section you will look at a button for changing your assembly information, as well as the capability to define a root namespace for your application classes. Namespaces are covered in detail in Chapter 4.

You can also associate a given default icon with your form (refer to Figure 1-5), and select a screen other than the default Form1 as the startup screen.

Near the middle of the dialog are two buttons. Assembly Information is covered in the next section. The other button, labeled View Windows Settings refers to User Access Control settings, which enable you to

