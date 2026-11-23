
| IF YOU CHOOSE . . . | YOU GET THE C# CODE AND COMPILATION OPTIONS TO GENERATE . . . |
|---|---|
| Syndication Service Library | A WCF project that allows you to build and expose a syndication service. |
| Console Application | An application that runs at the command-line prompt, or in a console window. |
| WCF Service Application | A project type for Windows Communication Foundation services. |
| Windows Service | A service that runs in the background on a Windows operating system. |
| Enable Windows Azure Tools | Allows you to load Azure-based tools for cloud computing solutions. |
| Reports Application | A project for creating an application with a Windows user interface and a report. |
| Crystal Reports Application | A project for creating a C# application with a Windows user interface and a sample Crystal Report. |
| Activity Designer Library | A project that provides an Activity Designer template for working with Windows Workflow. |
| Activity Library | A project that provides a blank Workflow Activity Library. This project provides for creating a library of activities that can later be reused as building blocks in workflows. |
| Workflow Console Application | A project that provides a basic console application to use with Windows Workflow. |
| WCF Service Library | A project that provides for creating a WCF service class library (.dll) that has endpoints controlled via XML configuration files. |
| WCF Workflow Service Application | A project type that allows you to create a WCF-based distributed communication applications that make use of Windows Workflow. |
| Office | A series of projects that are aimed at building applications or add-ins targeted at the Microsoft Office applications (Word, Excel, PowerPoint, InfoPath, Outlook, Visio, and SharePoint). |

As mentioned, this is not a full list of the .NET Framework 4 projects, but it is a good start. The big additions to this project table are the latest projects that are aimed at the WPF, the WCF, and the WF. You will find chapters covering these new capabilities later in this book. Be sure to look at Chapter 35, “Core WPF,” Chapter 43, “Windows Communication Foundation,” and Chapter 44, “Windows Workflow Foundation 4.”

You will also notice that new project templates are available because of the ability to search online for templates through the New Project dialog.

## Reviewing the Newly Created Console Project

When you click OK after selecting the Console Application option, Visual Studio gives you a couple of files, including a source code file, Program.cs, which contains the initial framework code. Figure 16-8 shows what code Visual Studio has written for you.

![](img/70ec1e507fa16a933b9a183760a019c9_443_0.png)

### FIGURE 16-8

As you can see, you have a C# program that does not do anything yet but contains the basic items required in any C# executable program: a namespace and a class that contains the `Main()` method, which is the program’s entry point. (Strictly speaking, the namespace is not necessary, but it would be very bad programming practice not to declare one). This code is all ready to compile and run, which you can do immediately by pressing the F5 key or by selecting the Debug menu and choosing Start. However, before you do that, add the following line of code – to make your application actually do something!

```
static void Main(string[] args)
{
    Console.WriteLine("Hello from all the authors of Professional C#");
}
```

If you compile and run the project, you will see a console window that stays onscreen barely long enough to read the message. The reason this happens is that Visual Studio, remembering the settings you specified when you created the project, arranged for it to be compiled and run as a console application. Windows then realizes that it has to run a console application but does not have a console window to run it from. Therefore, Windows creates a console window and runs the program. As soon as the program exits, Windows recognizes that it does not need the console window anymore and promptly removes it. That is all very logical but does not help you very much if you actually want to look at the output from your project!

A good way to prevent this problem is to insert the following line just before the `Main()` method returns in your code:

```
static void Main(string[] args)
{
    Console.WriteLine("Hello from all the folks at Wrox Press");
    Console.ReadLine();
}
```

That way, your code will run, display its output, and come across the `Console.ReadLine()` statement, at which point it will wait for you to press the Return (or Enter) key before the program exits. This means that the console window will hang around until you press Return.

Note that all this is only an issue for console applications that you test run from Visual Studio — if you are writing a Windows Presentation Foundation or Windows Forms application, the window displayed by the application will automatically remain onscreen until you exit it. Similarly, if you run a console application from the command-line prompt, you will not have any problems with the window disappearing.

## Viewing Other Project Files

The Program.cs source code file is not the only file that Visual Studio has created for you. Looking in the folder in which you asked Visual Studio to create your project, you will see not just the C# file but also a complete directory structure that looks like the one shown in Figure 16-9.

The two folders, bin and obj, store compiled and intermediate files. Subfolders of obj hold various temporary or intermediate files; subfolders of bin hold the compiled assemblies.

> Traditionally, Visual Basic developers would simply write the code and then run it. Before shipping, the code would then need to be compiled into an executable. Visual Basic tended to hide the process of compilation when debugging. In C#, it is more explicit: to run the code, you have to compile (or build) it first, which means that an assembly must be created somewhere.

You will also find a Properties folder that holds the AssemblyInfo.cs file. The remaining files in the project’s main folder, ConsoleApplication1, are there for Visual Studio’s benefit. They contain information about the project (for example, the files it contains) so that Visual Studio knows how to have the project compiled and how to read it in the next time you open the project.

![](img/70ec1e507fa16a933b9a183760a019c9_444_0.png)

FIGURE 16-9

## Distinguishing Projects from Solutions

One important distinction you must understand is that between a project and a solution:

- A project is a set of all the source code files and resources that will compile into a single assembly (or in some cases, a single module). For example, a project might be a class library or a Windows GUI application.

- A solution is the set of all the projects that make up a particular software package (application).

To understand this distinction, look at what happens when you ship a project — the project consists of more than one assembly. For example, you might have a user interface, custom controls, and other components that ship as libraries of the parts of the application. You might even have a different user interface for administrators. Each of these parts of the application might be contained in a separate assembly, and hence, they are regarded by Visual Studio as separate projects. However, it is quite likely that you will be coding these projects in parallel and in conjunction with each other. Thus, it is quite useful to be able to edit them all as one single unit in Visual Studio. Visual Studio allows this by regarding all the projects as forming one solution and by treating the solution as the unit that it reads in and allows you to work on.

Up until now, we have been loosely talking about creating a console project. In fact, in the example you are working on, Visual Studio has actually created a solution for you — although this particular solution contains just one project. You can see the situation in a window in Visual Studio known as the Solution Explorer (see Figure 16-10), which contains a tree structure that defines your solution.

Figure 16-10 shows that the project contains your source file, Program.cs, as well as another C# source file, AssemblyInfo.cs (found in the Properties folder), which allows you to provide information that describes the assembly as well as the ability to specify versioning information. (You look at this file in detail in Chapter 18, “Assemblies.”) The Solution Explorer also indicates the assemblies that your project references according to namespace. You can see this by expanding the References folder in the Solution Explorer.

![](img/70ec1e507fa16a933b9a183760a019c9_445_0.png)

FIGURE 16-10

If you have not changed any of the default settings in Visual Studio, you will probably find the Solution Explorer in the top-right corner of your screen. If you cannot see it, just go to the View menu and select Solution Explorer.

The solution is described by a file with the extension .sln — in this example, it is ConsoleApplication1.sln. The project is described by various other files in the project’s main folder. If you attempt to edit these files using Notepad, you will find that they are mostly plain-text files, and, in accordance with the principle that .NET and .NET tools rely on open standards wherever possible, they are mostly in XML format.

> C++ developers will recognize that a Visual Studio solution corresponds to an old Visual C++ project workspace (stored in a .dsw file), and a Visual Studio project corresponds to an old C++ project (.dsp file). By contrast, Visual Basic developers will recognize that a solution corresponds to an old Visual Basic project group (.vbg file), and the .NET project corresponds to an old Visual Basic project (.vbp file). Visual Studio differs from the old Visual Basic IDE in that it always creates a solution for you automatically. In Visual Studio 6, Visual Basic developers would get a project; however, they would need to request a project group from the IDE separately.

## Adding Another Project to the Solution

As you work through the following sections, you will see how Visual Studio works with Windows applications as well as with console applications. To that end, you create a Windows project called BasicForm that you will add to your current solution, ConsoleApplication1.

> This means that you will end up with a solution containing a Windows application and a console application. That is not a very common scenario — you are more likely to have one application and a number of libraries — but it allows you to see more code! You might, however, create a solution like this if, for example, you are writing a utility that you want to run either as a Windows application or as a command-line utility.
