
## The Start Page that's displayed when you start Visual Studio

![](img/71238040e6ebdb807ff663de9d2d2b61_40_0.png)

### Description

- To start Visual Studio, locate and select Visual Studio 2015 from the Start menu (Windows XP, Windows 7, and Windows 10) or the Apps list (Windows 8).
- To make it easier to start Visual Studio, you may want to create a shortcut for Visual Studio 2015 and place it on the desktop (Windows XP and Windows 7) or pin it to the start page (Windows 8 and Windows 10).
- When Visual Studio starts, a Start Page is displayed in the Visual Studio IDE. You can use this page to open recent projects, create new ones, access resources, and so on.

### Variations between the Professional and Community Editions

- In this book, all of the screen illustrations are from the Professional Edition of Visual Studio 2015. In most cases, these illustrations are the same for both the Professional Edition and the Community Edition and when they’re not, the differences are trivial.

## How to open or close an existing project

To open a project, you can use the File→Open→Project/Solution command to display the dialog box shown in figure 1-7. From this dialog box, you can locate and open your C# projects. You can also open a recently used project by using the File→Recent Projects and Solutions command.

In case you aren’t familiar with this notation, File→Open→Project/Solution means to pull down the File menu from the menu bar, select the Open submenu, and then select the Project/Solution command. Usually, you only need to pull down one menu and select a command. But sometimes, you need to go from a menu to one or more submenus and then to the command.

The Open Project dialog box in this figure shows both the solution file and the project file for a project. As this figure explains, a project can contain multiple files, including the files for source code. A solution, on the other hand, is a container that holds one or more projects.

For the applications in this book, a solution contains just a single project. In that case, there’s not much distinction between a solution and a project. However, a solution can contain more than one project. This is often the case for large applications that are developed by teams of programmers.

With a multi-project solution, programmers can work independently on the projects that make up the solution. In fact, the projects don’t even have to be written in the same language. For example, a solution can contain two projects, one written in C#, the other in Visual Basic.

At this point, you might wonder whether you should open a project or a solution. In this figure, for example, FinancialCalculations.sln is a solution and FinancialCalculations.csproj is a C# project. In most cases, it doesn’t matter whether you open the solution or the project. Either way, both the solution and the project files will be opened. And when you use the File→Close Solution command, both the solution and the project files will be closed.

## Some possible menu variations

Curiously, some of the menus vary slightly based on the development settings that are set the first time you run Visual Studio 2015. So don’t be surprised if you find that you use the File→Open Project command to open a project on your system instead of the File→Open→Project/Solution command. In this book, we specify the menus that you get when you use the Visual C# development settings, and we’ll show you how to change your settings in the next chapter. Since these menu variations are trivial, though, you shouldn’t have any trouble using menus even if the ones on your system are slightly different than the ones we specify.

### The Open Project dialog box

![](img/71238040e6ebdb807ff663de9d2d2b61_42_0.png)

### Project and solution concepts

- Every C# project has a *project file* with an extension of *csproj* that keeps track of the files that make up the project and records various settings for the project. In this figure, the project file is just above the highlighted file.
- Every solution has a *solution file* with an extension of *sln* that keeps track of the projects that make up the solution. In this figure, the solution file is highlighted.
- When you open a project file, Visual Studio opens the solution that contains the project. And when you open a solution file, Visual Studio automatically opens all the projects contained in the solution. So either way, both the project and the solution are opened.
- Sometimes the project and solution files are stored in the same directory. Sometimes the project file is stored in a subdirectory of the directory that contains the solution file.

### How to open a project

- To open an existing project, use the File→Open→Project/Solution command. Then, use the controls in the Open dialog box to locate and select the project or solution you want to open.
- After you’ve worked on one or more projects, their names will be listed in the File→Recent Projects and Solutions submenu. Then, you can click on a project name to open it.
- You can also use the links on the Start Page to open a project.

### How to close a project

- Use the File→Close Solution command.

### How to use the Form Designer

When you open an existing C# project, you’ll see a screen like the one in figure 1-8. In this example, two tabbed windows are displayed in the main part of the Visual Studio window. The first tab is for a form named frmInvestment.cs, and the second tab is for a form named frmDepreciation.cs. Since the tab for the first form is selected, its form is displayed in the Form Designer window (or just Form Designer). You use the Form Designer to develop the user interface for a form, and you’ll learn more about working with the Form Designer in chapter 2.

This figure also shows some of the other windows that you use as you develop C# applications. To add controls to a form, for example, you use the Toolbox. To set the properties of a form or control, you use the Properties window. And to manage the files that make up a solution, you use the Solution Explorer. If any of these windows aren’t shown when you open a project, you can use the techniques in figure 1-11 to open and arrange them.

This figure also points out two of the toolbars that are available from Visual Studio. You can use these toolbars to perform a variety of operations, and the toolbars change depending on what you’re doing. Of course, you can also perform any operation by using the menus at the top of Visual Studio. And you can perform some operations by using the context-sensitive shortcut menu that’s displayed when you right-click on an object within Visual Studio.

### Visual Studio with the Form Designer window displayed

![](img/71238040e6ebdb807ff663de9d2d2b61_44_0.png)

### Description

- The main Visual Studio workspace contains one or more *tabbed windows*. To develop a form, you use the *Form Designer window* (or just *Form Designer*). To develop code, you use the Code Editor window that’s shown in figure 1-9.
- To open the Form Designer, you can double-click on a form in the Solution Explorer, or you can select the form in the Solution Explorer and then choose View→Designer.
- To add controls and other items to a form, you use the *Toolbox*. The Toolbox contains a variety of items organized into categories such as Common Controls, Containers, Menus & Toolbars, Data, and so on.
- To change the way a form or control looks or operates, you use the *Properties window*. This window displays the properties of the item that’s selected in the Form Designer.
- You use the Solution Explorer window to manage project files. You’ll learn more about the Solution Explorer in figure 1-10.
- Several toolbars are available from Visual Studio. The Standard toolbar includes standard Windows toolbar buttons such as Open, Save, Cut, Copy, and Paste, plus other buttons that you’ll learn about as you progress through this book.
- As you work with Visual Studio, you’ll find that other toolbars are displayed, depending on what you’re doing.
