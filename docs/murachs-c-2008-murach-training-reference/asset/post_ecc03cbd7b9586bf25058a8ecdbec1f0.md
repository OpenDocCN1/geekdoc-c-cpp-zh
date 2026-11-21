
## How a C++ application is compiled and run

![](img/d01353d46586237b3644ce924377c2d1_30_0.png)

## Operation

- 1. The programmer uses Visual Studio to create a *project* made up of files that contain C++ source code. In some cases, a project will also include resource, graphic image, sound, or text files.

- 2. The C++ *compiler* builds (translates) the C++ source code for a project into *Microsoft Intermediate Language (MSIL)*, or just *Intermediate Language (IL)*. This language is stored on disk in an *assembly* that also contains references to the required classes. An assembly is an executable file that has an *.exe* or *.dll* extension.

- 3. The assembly is run by the .NET Framework's Common Language Runtime. The CLR manages all aspects of how the assembly is run, including converting the Intermediate Language to native code that can be run by the operating system, managing memory for the assembly, and enforcing security.

## About projects and solutions

- A *solution* is a container that holds one or more projects.

## A tour of the Visual Studio IDE

With that as background, you're ready to take a tour of the Visual Studio IDE. Along the way, you'll learn some of the basic techniques for working in this environment. You'll also see how some of the terms that you just learned are applied within the IDE.

### How to start Visual Studio

Figure 1-6 shows how to start Visual Studio and what the opening view of the IDE looks like. In the main window within the IDE, a Start Page is displayed. This page lets you open recent projects, create new ones, and get news and information about Visual Studio. Often, though, this page just slows you down, so I usually close this page, which you'll learn how to do in figure 1-11.

Note that the first time you start Visual Studio, you'll be asked to select the default environment settings. Then, you can choose Visual C++ Development Settings so your menus will look like the ones in this book.

This figure demonstrates that there are some minor differences between the Visual C++ 2008 Express Edition and the other editions of Visual Studio. In this case, you access C++ 2008 Express a little differently from the Windows Start menu, and the Start Page for C++ 2008 Express is somewhat different from the Start Page for the other editions. Both of these differences are trivial, though, as are most of the differences between C++ 2008 Express and the other editions.

Throughout this book, all of the screen illustrations are based on the Professional Edition of Visual Studio 2008. Whenever the Express Edition varies in any way that is likely to confuse someone who's using it, though, we will carefully detail the differences.

In general, using the C++ 2008 Express Edition is an excellent way to get started with Visual Studio 2008. As you will see, you can develop professional applications with that edition. And both the skills that you learn and the applications that you develop will work whenever you want to upgrade to one of the other editions.

## The Start Page that's displayed when you start Visual Studio

![](img/d01353d46586237b3644ce924377c2d1_32_0.png)

## Description

- To start Visual Studio, open the Windows Start menu, then locate and select Microsoft Visual Studio 2008. Typically, this item is in the Microsoft Visual Studio 2008 submenu of the All Programs menu.
- To make it easier to start Visual Studio, you may want to create a shortcut for Microsoft Visual Studio 2008 or Microsoft Visual C++ 2008 Express Edition and place it on the desktop.
- When Visual Studio starts, a Start Page is displayed in the Visual Studio IDE. You can use this page to open recent projects, create new ones, start tutorials, and so on.

## Variations between the Professional and Express Editions

- In this book, all of the screen illustrations are from the Professional Edition of Visual Studio 2008. In general, these illustrations are the same for both the Professional Edition and the Visual C++ 2008 Express Edition.
- Whenever the Express Edition differs significantly from the Professional Edition, we’ll point out the differences.

## Express Edition differences

- To start Visual Studio, open the Windows Start menu and select Microsoft Visual C++ 2008 Express Edition. Typically, this item is in the All Programs menu.
- The Start page includes information specific to Visual C++ Express, and it doesn’t include a Visual Studio Headlines section.

## How to open or close an existing project

To open a project, you can use the File->Open->Project/Solution command to display the dialog box shown in figure 1-7. From this dialog box, you can locate and open your C++ projects. You can also open a recently used project by using the File->Recent Projects command.

In case you aren't familiar with this notation, File->Open->Project/Solution means to pull down the File menu from the menu bar, select the Open submenu, and then select the Project/Solution command. Usually, you only need to pull down one menu and select a command. But sometimes, you need to go from a menu to one or more submenus and then to the command.

The Open Project dialog box in this figure shows both the solution file and the project file for a project, along with a folder that contains debugging information for the project. As this figure explains, a project can contain multiple files, including the files for source code. A solution, on the other hand, is a container that holds one or more projects.

For the applications in this book, a solution contains just a single project. In that case, there's not much distinction between a solution and a project. However, a solution can contain more than one project. This is often the case for large applications that are developed by teams of programmers.

With a multi-project solution, programmers can work independently on the projects that make up the solution. In fact, the projects don't even have to be written in the same language. For example, a solution can contain two projects, one written in C++, the other in Visual Basic.

At this point, you might wonder whether you should open a project or a solution. In this figure, for example, FinancialCalculations.sln is a solution and FinancialCalculations.vcproj is a C++ project. In most cases, though, it doesn't matter whether you open the solution or the project. Either way, both the solution and the project files will be opened. And when you use the File->Close Solution command, both the solution and the project files will be closed.

### Some possible menu variations

Curiously, some of the menus vary slightly based on the import and export settings that are set the first time you run Visual Studio 2008. So don't be surprised if you find that you use the File->Open Project command to open a project on your system instead of the File->Open->Project/Solution command. In this book, we specify the menus that you get when you use the Visual C++ Development Settings, and we'll show you how to change your settings in the next chapter. Since these menu variations are trivial, though, you shouldn't have any trouble using menus even if the ones on your system are slightly different than the ones we specify.

## The Open Project dialog box

![](img/d01353d46586237b3644ce924377c2d1_34_0.png)

## Project and solution concepts

- Every C++ project has a *project file* with an extension of *.vcproj* that keeps track of the files that make up the project and records various settings for the project. In this figure, the project file is just below the highlighted file.
- Every solution has a *solution file* with an extension of *.sln* that keeps track of the projects that make up the solution. In this figure, the solution file is highlighted.
- When you open a project file, Visual Studio opens the solution that contains the project. And when you open a solution file, Visual Studio automatically opens all the projects contained in the solution. So either way, both the project and the solution are opened.
- Sometimes, as in the case here, the project and solution files are stored in the same directory. Sometimes the project file is stored in a subdirectory of the directory that contains the solution file.

## How to open a project

- To open an existing project, use the File->Open->Project/Solution command. Then, use the controls in the Open dialog box to locate and select the project or solution you want to open.
- After you've worked on one or more projects, their names will be listed in the File->Recent Projects submenu. Then, you can click on a project name to open it.
- You can also use the links on the Start Page to open a project.

## How to close a project

- Use the File->Close Solution command.

## Express Edition difference

- To open an existing project, use the File->Open Project command.
