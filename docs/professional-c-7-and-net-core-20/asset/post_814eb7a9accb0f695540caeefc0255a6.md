
![](img/f39ef1cbdb002552be11a83e02969baf_552_0.png)

FIGURE 18-2

## Visual Studio Editions

Visual Studio 2017 is available in a few editions. The least expensive is Visual Studio 2017 Community Edition, which is free in some cases. It’s free for individual developers, open-source projects, academic research, education, and small professional teams.

You can purchase the Professional and Enterprise editions. Only the Enterprise edition includes all the features. Exclusive to the Enterprise edition is IntelliTrace, load testing, and some architecture tools. The Microsoft Fakes framework (unit test isolation) is only available with Visual Studio Enterprise. This chapter’s tour of Visual Studio 2017 includes a few features that are available only with specific editions.

For detailed information about the features of each edition of Visual Studio 2017, see https://www.visualstudio.com/vs/compare/.

![](img/f39ef1cbdb002552be11a83e02969baf_553_0.png)

FIGURE 18-3

## Visual Studio Settings

When you start Visual Studio the first time, you are asked to select a settings collection that matches your environment, for example, General Development, Visual Basic, Visual C#, Visual C++, or Web Development. These different settings reflect the different tools typically used for these languages. When writing applications on the Microsoft platform, different tools were used to create Visual Basic, C++, and web applications. Similarly, Visual Basic, Visual C++, and Visual InterDev had completely different programming environments, with completely different settings and tool options. Now, you can create apps for all these technologies with Visual Studio, but Visual Studio still offers the keyboard shortcuts that you can choose based on Visual Basic, Visual C++, and Visual InterDev. Of course, you also can select specific C# settings as well.

After choosing the main category of settings to define keyboard shortcuts, menus, and the position of tool windows, you can change every setting with Tools ➤ Customize (toolbars and commands) and Tools ➤ Options (here you find the settings for all the tools). You can also reset the settings collection with Tools ➤ Import and Export Settings, which invokes a wizard that enables you to select a default collection of settings (see Figure 18-4).

![](img/f39ef1cbdb002552be11a83e02969baf_554_0.png)

FIGURE 18-4

The following sections walk through the process of creating, coding, and debugging a project, demonstrating what Visual Studio can do to help you at each stage.

## CREATING A PROJECT

After installing Visual Studio 2017, you will want to start your first project. With Visual Studio, you rarely start with a blank file and then add C# code, in the way that you have been doing in the previous chapters in this book. (Of course, the option of asking for an empty application project is there if you really do want to start writing your code from scratch or if you are going to create a solution that will contain a few projects.)

Instead, the idea is that you tell Visual Studio roughly what type of project you want to create, and it generates the files and C# code that provide a framework for that type of project. You then proceed to add your code to this outline. For example, if you want to build a Windows desktop application (a WPF application), Visual Studio starts you off with an XAML file and a file containing C# source code that creates a basic form. This form can communicate with Windows and receiving events. It can be maximized, minimized, or resized; all you need to do is add the controls and functionality you want. If your application is intended to be a command-line utility (a console application), Visual Studio gives you a basic namespace, a class, and a Main method to get you started.

Last, but hardly least, when you create your project, Visual Studio also sets up the compilation options that you are likely to supply to the C# compiler—whether it is to compile to a command-line application, a library, or a WPF application. It also tells the compiler which base class libraries and NuGet packages you need to reference (a WPF GUI application needs to reference many of the WPF-related libraries; a console application probably does not). Of course, you can modify all these settings as you are editing if necessary.

The first time you start Visual Studio, you are presented with an IDE containing menus, a toolbar, and a page with getting-started information, how-to videos, and latest news (see Figure 18-5). The Start Page contains various links to useful websites and links to some actual articles, and it enables you to open existing projects or start a new project altogether.

![](img/f39ef1cbdb002552be11a83e02969baf_555_0.png)

FIGURE 18-5

In the case of Figure 18-5, the Start Page reflects what is shown after you have already used Visual Studio 2017, as it includes a list of the most recently edited projects. You can just click one of these projects to open it again.

## Multi-Targeting .NET

Visual Studio enables you to target the version of the .NET version that you want to work with. When you open the New Project dialog, shown in Figure 18-6, a drop-down list in the top area of the dialog displays the available options.

![](img/f39ef1cbdb002552be11a83e02969baf_556_0.png)

FIGURE 18-6

In this case, you can see that the drop-down list enables you to target the .NET Framework 4.0, 4.5, 4.5.1, 4.5.2, 4.6, 4.6.1, 4.7, and 4.7.1. However, with many application types, this option does not apply. If you create .NET Core apps, or Windows Universal apps, it doesn't matter what you select. However, you can change the .NET Core version or Windows Runtime version target later.

If you want to change the target framework with a .NET Core application, you can right-click the project in the Solution Explorer, select the Project Properties, choose the Application tab, and select the .NET Core version from the Target Framework list (see Figure 18-7).

This is not that different with Windows apps. Here, right-click the project in the Solution Explorer, select the Project Properties, choose the Application tab, and now you can select the target and the minimum build versions, as shown in Figure 18-8.

![](img/f39ef1cbdb002552be11a83e02969baf_557_0.png)

FIGURE 18-7

![](img/f39ef1cbdb002552be11a83e02969baf_557_1.png)

FIGURE 18-8

## Selecting a Project Type

To create a new project, select File > New Project from the Visual Studio menu. The New Project dialog displays (see Figure 18-9), giving you your first inkling of the variety of projects you can create.

![](img/f39ef1cbdb002552be11a83e02969baf_558_0.png)

FIGURE 18-9

Using this dialog, you effectively select the initial framework files and code you want Visual Studio to generate for you, the programming language you want to create your project with, and different categories of application types.

The following tables describe the most important options that are available to you under the Visual C# projects as related to this book. Legacy project templates you might still need are not covered here; for these, you should consult older editions of this book.

## Using Windows Universal Project Templates

The first table covers templates for the Universal Windows Platform. These templates are available on both Windows 10 and Windows 8.1, but you need a Windows 10 system to test the application. The templates are used to create applications running on Windows 10 using any device family—the PC, X-Box, IoT devices, and more.

| IF YOU CHOOSE . . . | YOU GET THE C# CODE AND COMPILATION OPTIONS TO GENERATE . . . |
| :--- | :--- |
| Blank App (Universal Windows) | A basic empty Universal Windows app with XAML, without styles and other base classes. |
| Class Library (Universal Windows) | A .NET class library that can be called up by other Windows Store apps programmed with .NET. You can use the API of the Windows Runtime within this library. |
| Windows Runtime Component (Universal Windows) | A Windows Runtime class library that can be called up by other Windows Store apps developed with different programming languages (C#, C++, JavaScript). |
| Unit Test App (Universal Windows) | A library that contains unit tests for Universal Windows Platform apps. |
| Coded UI Test Project (Universal Windows) | A project to define coded UI tests for Windows apps. |
| Windows Application Packaging Project | A WPF or Windows Forms project. You can build a Windows 10 installation package and mix the app with modern Windows 10 code. |

NOTE. For Windows 10, the number of default templates for Universal apps have been reduced. Creating Windows Store apps for Windows 8, Visual Studio offers more project templates to predefine Grid-based, Split-based, or Hub-based apps. For Windows 10 only an empty template is available. You can either start with the empty template or consider using the Windows Template Studio as a starter. The Windows Template Studio Visual Studio template is available as soon as you install the Windows Template Studio extension from Microsoft, which is available via Tools > Extensions and Updates.

## Using .NET Core Project Templates

Interesting enhancements with Visual Studio 2017 are available with the .NET Core project templates. Initially, there are five selections, which are described in the following table.

| IF YOU CHOOSE . . . | YOU GET THE C# CODE AND COMPILATION OPTIONS TO GENERATE . . . |
| :--- | :--- |
| Console App (.NET Core) | A console app with .NET Core. This is the template you primarily used when creating the code for the previous chapters. |
| Class Library (.NET Core) | A class library that can be used with .NET Core applications. Don't use this template if you want to share the library between .NET Core, Universal Apps, and Xamarin. Look for the Standard Library instead. You need to use this library for creating some specific .NET Core features that are not available with .NET Standard. |
| Unit Test Project (.NET Core) | A unit test project to test .NET Core and .NET Standard projects and libraries with MSTest. |
| xUnit Test Project (.NET Core) | A unit test project to test .NET Core and .NET Standard projects and libraries with xUnit. |
| ASP.NET Core Web Application | An ASP.NET Core web application, no matter whether it's a website returning HTML code to the client or a service returning JSON. The selections that are available after you have selected this project template are described in the next table. |
