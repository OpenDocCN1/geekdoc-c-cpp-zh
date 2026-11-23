
After selecting the ASP.NET Core Web Application Template, you get the choice of selecting some preconfigured templates as shown in Figure 18-10. Use the combo box at the top to choose between .NET Core and .NET Framework. ASP.NET Core runs on .NET Framework as well, not only on .NET Core. Then you can select the ASP.NET Core version number, which depends on the SDKs you’ve installed. A selection of .NET Framework is only useful if you need to use legacy libraries that only run with the .NET Framework. Otherwise keep the selection with .NET Core. If you select .NET Core and ASP.NET Core 2.0, you see a similar screen to Figure 18-10. These templates are described in the following table.

![](img/f39ef1cbdb002552be11a83e02969baf_560_0.png)

### FIGURE 18-10

| IF YOU CHOOSE ... | YOU GET THE C# CODE AND COMPILATION OPTIONS TO GENERATE ... |
|---|---|
| Empty | An ASP.NET Core web application. When choosing this template, you do not get a complete empty project, but a good starter to create a basic web app with .NET Core. This template is the template to start with in the Chapter 30, “ASP.NET Core,” and Chapter 31, “ASP.NET Core MVC.” You’ll learn what needs to be added. |
| Web API | A service offering a Web API using ASP.NET Core. The Web API template makes it possible to easily create RESTful services. This project is covered in Chapter 32, “Web API.” |
| Web Application | A web application with Razor Pages. This is a new option with ASP.NET Core 2.0 and is covered in Chapter 31. |
| MVC | A web application using ASP.NET Core MVC. This template makes use of the full-blown Model-View-Controller pattern. You can use this to create a rich web application. This template is covered in Chapter 31 as well. |
| Angular | A web application using the Angular script library to create a Single Page Application (SPA) together with ASP.NET Core for the backend services. |
| React.js | A web application using React.js and ASP.NET Core for the backend services. React.js is another SPA technology. |
| React.js and Redux | A web application using React.js and Redux for the client, and ASP.NET Core for the back-end services. This time, the Redux library is used in addition to React.js. |

## Using .NET Standard Templates

This category includes just a single template, but it is so important to get coverage here. You can create a Class Library (.NET Standard). From now on this is the preferred class library to create. This library can be shared between .NET Framework, .NET Core, Universal Apps, Xamarin, and more technologies. You just need to pay attention to the version of the .NET Standard you select after creating this library. .NET Standard libraries are covered in detail in Chapter 19, “Libraries, Assemblies, Packages, and NuGet.”

> NOTE The .NET Standard Library replaces the Portable Library. Portable Libraries are now listed as legacy in Visual Studio.

By far this is not a full list of the Visual Studio 2017 project templates, but it reflects some of the most commonly used templates.

## EXPLORING AND CODING A PROJECT

This section looks at the features that Visual Studio provides to help you add and explore code with your project. You find out about using the Solution Explorer to explore files and code, use features from the editor—such as IntelliSense and code snippets—and explore other windows, such as the Properties window and the Document Outline.

### Solution Explorer

After creating a project—for example, a Console App (.NET Core) that was used mostly in earlier chapters—the most important tool you will use, other than the code editor, is the Solution Explorer. With this tool you can navigate through all files and items of your project, and see all the classes and members of classes.

> NOTE When running a console app from within Visual Studio, there’s a common misconception that it’s necessary to have a Console.ReadLine method at the last line of the Main method to keep the console window open. That’s not the case. You can start the application with Debugging Start without Debugging (or press Ctrl+F5) instead of Debugging Start Debugging (or F5). This keeps the window open until you press a key. Using F5 to start the application makes sense if breakpoints are set, and then Visual Studio halts at the breakpoints anyway.

## Working with Projects and Solutions

The Solution Explorer displays your projects and solutions. It's important to understand the distinction between these:

- A project is a set of all the source-code files and resources that will compile into a single assembly (or in some cases, a single module). For example, a project might be a class library or a Windows GUI application.

- A solution is the set of all the projects that make up a particular software package (application).

To understand this distinction, consider what happens when you ship a project, which consists of more than one assembly. For example, you might have a user interface, custom controls, and other components that ship as libraries of parts of the application. You might even have a different user interface for administrators, and a service that is called across the network. Each of these parts of the application might be contained in a separate assembly, and hence they are regarded by Visual Studio as separate projects. However, it is quite likely that you will be building these projects in parallel and testing them together as a single solution.

To edit them all as one single unit in Visual Studio, Visual Studio enables this by regarding all the projects as forming one solution, and treating the solution as the unit that it reads in and allows you to work on.

Up until now, this chapter has been loosely talking about creating a console project. In fact, in the example you are working on, Visual Studio has created a solution for you—although this particular solution contains just one project. You can see this scenario reflected in the Solution Explorer (see Figure 18-11), which contains a tree structure that defines your solution.

![](img/f39ef1cbdb002552be11a83e02969baf_562_0.png)

### FIGURE 18-11

In this case, the project contains your source file, Program.cs, as well as a project configuration file, ConsoleApp1.csproj, which enables you to define project descriptions, versions, and dependencies. The project file is not clearly seen in Solution Explorer. You just need to select the project (ConsoleApp1 in Figure 18-11) and then select Edit ConsoleApp1.csproj from the context menu (either click the Menu button on your keyboard or right-click). With .NET Core projects, you can do this without unloading the solution. When you work with other project types (for example, Universal Windows Apps), you first need to unload the solution before you edit the project file directly from within Visual Studio.

The Solution Explorer also indicates the NuGet packages and projects that your project references. You can see this by expanding the Dependencies folder in the Solution Explorer.

> NOTE With older project types you see a References folder instead of Dependencies.

If you have not changed any of the default settings in Visual Studio, you will probably find the Solution Explorer in the top-right corner of your screen. If you cannot see it, just go to the View menu and select Solution Explorer.

The solution is described by a file with the extension .sln; in this example, it is ConsoleApp1.sln. The solution file is a text file that contains information about all the projects contained within the solution, as well as global items that can be used with all contained projects.

## REVEALING HIDDEN FILES

By default, Solution Explorer hides some files. By clicking the button Show All Files on the Solution Explorer toolbar, you can display all hidden files. For example, the `bin` and `obj` directories store compiled and intermediate files. Subfolders of `obj` hold various temporary or intermediate files, subfolders of `bin` hold the compiled assemblies.

## Adding Projects to a Solution

As you work through the following sections, you see how Visual Studio works with Windows apps and console apps. To that end, you create a Windows project called `SimpleApp` that you add to your current solution, `ConsoleApp1`.

> **NOTE** Creating the `SimpleApp` project means that you end up with a solution containing a UWP app and a console app. That is not a very common scenario—you are more likely to have one application and several libraries—but it enables you to see more code! You might, however, create a solution like this if, for example, you are writing a utility that you want to run either as a UWP app or as a command-line utility, or you need some extra command-line features with your app.

You can create the new project in several ways. One way is to select New Project from the File menu (as you have done already), or you can select Add ➤ New Project from the File menu. Selecting Add ➤ New Project from the File menu brings up the familiar Add New Project dialog, as shown in Figure 18-12, however, Visual Studio wants to create the new project in the preexisting ConsoleApp1 location of the solution.

![](img/f39ef1cbdb002552be11a83e02969baf_563_0.png)

### FIGURE 18-12
