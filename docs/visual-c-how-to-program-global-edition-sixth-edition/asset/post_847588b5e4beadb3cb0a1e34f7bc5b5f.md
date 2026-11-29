
open an existing one. You also can click the corresponding links in the Start Page's Start section.

## 2.2.5 New Project Dialog and Project Templates

For the discussions in the next several sections, we'll create a new project. Select File > New > Project... to display the New Project dialog (Fig. 2.3). Dialogs are windows that facilitate user–computer communication.

Visual C# Windows Forms Application (selected) Default project name (provided by Visual Studio) Description of selected project (provided by Visual Studio)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_77_0.png)

Fig. 2.3 | New Project dialog.

Visual Studio provides many templates (left column of Fig. 2.3)—the project types that users can create in Visual C# and other languages. The templates include Windows Forms apps, WPF apps and others—full versions of Visual Studio provide additional templates. In this chapter, you'll build a Windows Forms Application—an app that executes within a Windows operating system (such as Windows 7, 8 or 10) and typically has a graphical user interface (GUI). Users interact with this visual part of the app. GUI apps include Microsoft software products like Microsoft Word, Internet Explorer and Visual Studio, software products created by other vendors, and customized software that you and other app developers create. You'll create many Windows apps in this book.

To create a Windows Forms Application, under Templates select Visual C# > Windows > Classic Desktop, then in the middle column select Windows Forms Application. By default, Visual Studio assigns the name WindowsFormsApplication1 to a new Windows Forms Application project and solution (Fig. 2.3). Click OK to display the IDE in Design view (Fig. 2.4), which contains the features that enable you to create an app's GUI.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_78_0.png)

Fig. 2.4 | Design view of the IDE.

## 2.2.6 Forms and Controls

The rectangle in the Design area titled Form1 (called a Form) represents the main window of the Windows Forms app that you're creating. Each Form is an object of class Form in the .NET Framework Class Library. Apps can have multiple Forms (windows)—however, the app you'll create in Section 2.6 and most other Windows Forms apps you'll create later in this book will contain a single Form. You'll learn how to customize the Form by adding GUI controls—in Section 2.6, you'll add a Label and a PictureBox. A Label typically contains descriptive text (for example, “Welcome to Visual C#!”), and a PictureBox displays an image. Visual Studio has many preexisting controls and other components you can use to build and customize your apps. Many of these controls are discussed and used throughout the book. Other controls are available from third parties.

In this chapter, you'll work with preexisting controls from the .NET Framework Class Library. As you place controls on the Form, you'll be able to modify their properties (discussed in Section 2.4).

Collectively, the Form and controls make up the app's GUI. Users enter data into the app by typing at the keyboard, by clicking the mouse buttons and in a variety of other ways. Apps use the GUI to display instructions and other information for users to view. For example, the New Project dialog in Fig. 2.3 presents a GUI where the user clicks the mouse button to select a template type, then inputs a project name from the keyboard (the figure shows the default project name WindowsFormsApplication1).

Each open document's name is listed on a tab. To view a document when multiple documents are open, click its tab. The active tab (the tab of the currently displayed document) is highlighted (for example, Form1.cs [Design] in Fig. 2.4). The active tab's light color displays on the Visual Studio theme—the blue theme uses a yellow highlight and the light and dark themes use a blue highlight.

## 2.3 Menu Bar and Toolbar

Commands for managing the IDE and for developing, maintaining and executing apps are contained in menus, which are located on the menu bar of the IDE (Fig. 2.5). The set of menus displayed depends on what you're currently doing in the IDE.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_79_0.png)

Fig. 2.5 | Visual Studio menu bar.

Menus contain groups of related commands called _menu items_ that, when selected, cause the IDE to perform specific actions—for example, open a window, save a file, print a file and execute an app. For example, selecting **File > New > Project...** tells the IDE to display the **New Project** dialog. The menus depicted in Fig. 2.5 are summarized in Fig. 2.6.

| Menu | Contains commands for |
| :--- | :--- |
| File | Opening, closing, and saving projects, as well as printing project data and exiting Visual Studio. |
| Edit | Editing apps, such as cut, copy, paste, undo, redo, delete, find and select. |
| View | Displaying IDE windows (for example, Solution Explorer, Toolbox, Properties window) and for adding toolbars to the IDE. |
| Project | Managing projects and their files. |
| Build | Turning your app into an executable program. |
| Debug | Compiling, debugging (that is, identifying and correcting problems in apps) and running apps. |
| Team | Connecting to a Team Foundation Server—used by development teams that typically have multiple people working on the same app. |
| Format | Arranging and modifying a Form's controls. The Format menu appears only when a GUI component is selected in Design view. |
| Tools | Accessing additional IDE tools and options for customizing the IDE. |
| Test | Performing various types of automated testing on your app. |
| Analyze | Locating and reporting violations of the .NET Framework Design Guidelines (https://msdn.microsoft.com/library/ms229042). |
| Window | Hiding, opening, closing and displaying IDE windows. |
| Help | Accessing the IDE's help features. |

Fig. 2.6 | Summary of Visual Studio menus that are displayed when a Form is in Design view.

You can access many common menu commands from the toolbar (Fig. 2.7), which contains icons that graphically represent commands. By default, the standard toolbar is displayed when you run Visual Studio for the first time—it contains icons for the most commonly used commands, such as opening a file, saving files and running apps (Fig. 2.7). The icons that appear on the standard toolbar may vary, depending on the version of Visual Studio you're using. Some commands are initially disabled (grayed out or unavailable to use). These commands are enabled by Visual Studio only when you can use them. For example, Visual Studio enables the command for saving a file once you begin editing a file.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_80_0.png)

Fig. 2.7 | Standard Visual Studio toolbar.

You can customize which toolbars are displayed by selecting View > Toolbars then selecting a toolbar from the list in Fig. 2.8. Each toolbar you select is displayed with the other toolbars at the top of the Visual Studio window. You move a toolbar by dragging its handle

![](img/0bb58a0bf8cd9ce396869b1f2d921360_80_1.png)

at the left side of the toolbar. To execute a command via the toolbar, click its icon.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_81_0.png)

Fig. 2.8 | List of toolbars that can be added to the top of the IDE.

It can be difficult to remember what each toolbar icon represents. Hovering the mouse pointer over an icon highlights it and, after a brief pause, displays a description of the icon called a tool tip (Fig. 2.9)—these tips help you become familiar with the IDE’s features and serve as useful reminders for each toolbar icon’s functionality.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_81_1.png)

Fig. 2.9 | Tool tip for the New Project button.

## 2.4 Navigating the Visual Studio IDE

The IDE provides windows for accessing project files and customizing controls. This section introduces several windows that you'll use frequently when developing Visual C# apps. Each of the IDE’s windows can be accessed by selecting its name in the View menu.

### Auto-Hide

Visual Studio provides an auto-hide space-saving feature. When auto-hide is enabled for a window, a tab containing the window’s name appears along the IDE window’s left, right or bottom edge (Fig. 2.10). Clicking the name of an auto-hidden window displays that window (Fig. 2.11). Clicking the name again (or clicking outside) hides the window. To “pin down” a window (that is, to disable auto-hide and keep the window open), click the pin icon. When auto-hide is enabled, the pin icon is horizontal

![](img/0bb58a0bf8cd9ce396869b1f2d921360_82_0.png)

as shown in Fig. 2.11. When a window is “pinned down,” the pin icon is vertical

![](img/0bb58a0bf8cd9ce396869b1f2d921360_82_1.png)

as shown in Fig. 2.12.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_82_2.png)

Fig. 2.10 | Auto-hide feature demonstration.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_82_3.png)

Fig. 2.11 | Displaying the hidden Toolbox window when auto-hide is enabled.
