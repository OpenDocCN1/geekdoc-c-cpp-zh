
![](img/8d750926e7c1e0d6ded8725292a4384d_24_0.png)

### Figure 5: The Resource View

The Resource View displays an organized tree list of the resources used on a project:

![](img/8d750926e7c1e0d6ded8725292a4384d_24_1.png)

### Figure 6: The ResourceView tab of the Workspace

### Practical Learning: Using the Studio Windows

- 1. In the Workspace, click the ClassView tab and, if necessary, click the + button of Exercise to expand it
- 2. Notice that the names of classes start with C
- 3. Double-click CMainFrame
- 4. Notice that this displays the contents of the CMainFrame class in the Code Editor
- 5. Also notice that the name of the file displays on the title bar, is MainFrm.h
- 6. To show the source file of the CMainFrame class, expand the class and double-click OnCreate to display its listing in the Code Editor:

![](img/8d750926e7c1e0d6ded8725292a4384d_25_0.png)

### Figure 7: The Source Code Editor

## 1.2 Floatable and Dockable Windows

### 1.2.1 Description

An object, called a window, is referred to as dockable when it can assume different "gluable" or floating positions on the screen. This means that such a window can be moved and glued to another or it can simply be placed independently of other windows of the same application. Windows that are dockable indicate this by the presence of "grippers", which are 3-D lines or bars on the left side of the window.

To move a window, find its gripper(s). Click and drag it in the desired direction. To dock a window is to glue it either to one side of the IDE or to another window. To do this, drag its gripper(s) to the desired side or the necessary window and release the mouse.

### Practical Learning: Docking and Floating Windows

- 1. Click and hold the mouse on top of the Workspace Drag to the center of the window

![](img/8d750926e7c1e0d6ded8725292a4384d_26_0.png)

### Figure 8: Moving a Dockable Window

- 2. To position the window to its previous position, double-click its title bar

## 1.3 Visual C++ Projects and Files

### 1.3.1 Creating a New Project

Microsoft Visual C++ allows creating various types of projects ranging from regular applications to complex libraries, from Win32 applications to communications modules or multimedia assignments.

Various options are available to create a project:

- On the main menu, you can click File -> New...
- The shortcut to create a new project is Ctrl + N

Any of these actions displays the New Project dialog box from where you can select the type of project you want.

### Practical Learning: Creating a Microsoft Visual C++ Project

- 1. On the main menu, click File -> New...
- 2. In the New dialog box, click the Projects tab
- 3. In the list, click Win32 Console Application
- 4. In the Location edit box, replace the text with C:\MSVC
- 5. In the Name edit box, type Exercise2

![](img/8d750926e7c1e0d6ded8725292a4384d_27_0.png)

### Figure 9: Creating a New Project - Exercise1

- 6. Click OK

- 7. In the Win32 Console Application – Step 1 of 1, Click An Empty Project

![](img/8d750926e7c1e0d6ded8725292a4384d_27_1.png)

### Figure 10: Win32 Application Wizard - Exercise1

- 8. Click Finish and click OK

### 1.3.2 Creating Files

Although the most popular files used in Visual C++ are header and source files, this IDE allows you to create various other types of files that are not natively C++ types.

To create a file, on the main menu, you can click File -> New... This would open the New dialog box from where you can select the desired type of file and click Open. By default, the new file would open in the Source Code Editor. If you want to open the file otherwise, after selecting it in the New dialog box, click the arrow of the Open As combo box

### Practical Learning: Creating a C++ File

- 1. On the main menu, click File -> New...
- 2. Make sure the Files tab is selected. Click C++ Source File
- 3. In the Name edit box, type Main and press Enter
- 4. In the empty file, type the following:

```cpp
#include <iostream>
#include <string>
using namespace std;
int main()
{
   cout << "Welcome to College Park - Auto Parts\n";
   return 0;
}
```

- 5. To save everything, on the Standard toolbar, click the Save All button

### 1.3.3 Adding Existing Files to a Project

If a file had already been created and exists on a separate folder, drive, directory or project, you can import and add it to your application. When you decide to adding an existing file to a project, because Visual allows you a great level of flexibility on the types of files you can add, it is your responsibility to check that the file is "valid", especially if the file was neither created using MSVC nor compiled in Visual C++.

If you copy a file from somewhere and paste it in the folder that contains your project, the file is still not considered as part of the project. You must explicitly add it. Before adding an existing file to your project:

- On the main menu, you can click File -> Add Existing Item...
- On the main menu, you can also click Project -> Add Existing Item...
- In the Solution Explorer, you can right-click the name of the project, position your mouse on Add and click Add Existing Item...

Any of these actions would open the Add Existing Item dialog box. This requires you to locate the item and select it. Once the item is ready, to add it to the project, click the Open button. If you want to open it first, click the arrow of the Open button and specify how you want to open the file.

### Practical Learning: Adding a File to a Project

- 1. On the main menu, click Project -> Add To Project -> Files...
- 2. Locate the folder that contains the exercises that accompany this book and display it in the Look In combo box.
- 3. In the list of files, click Main.h and click Open
- 4. In the FileView tab of the Workspace, if necessary, expand the Header Files node. Double-click Main.h to display it in the Source Code Editor

### 1.3.4 Adding Classes

To add a class to your project, you have various options. You can separately create a header file then create a source file. You can also import an existing header file and a source file from any valid path.

Microsoft Visual C++ makes it easy to create a C++ class. When doing this, a header and a source file are prepared. A (default) constructor and a destructor are added. You can delete or completely change the supplied constructor and/or the destructor. Also, Visual C++ includes the name of the header file in the source file so you would not have forgotten to do this.

> Note
> In this book, we will not follow the famous "hungarian" notation because nobody seems to be able to follow or keep up with it, not even programmers from Microsoft.

Most classes in Visual C++ have their names starting with the letter C. Although this is only a suggestion, and any valid class name would work fine, to keep some harmony, in this book, we will follow this convention.

To create a new class and add it to your project:

- On the main menu, you can click Insert -> New Class ...
- In the ClassView tab of the Workspace, you can right-click the name of the project and click New Class...

Any of these actions would open the New Class dialog box. From here, you can specify the type of class you want to create and click Open. You will then be asked to provide a name for the class.

### Practical Learning: Creating a Class

- 1. To create a new class, in the ClassView tab, right-click Exercise2 and click New Class...
- 2. In the New Class dialog box, in the Name edit box, type CPart

![](img/8d750926e7c1e0d6ded8725292a4384d_30_0.png)

### Figure 11: Adding a C++ Class

- 3. Click OK

- 4. To save everything, on the Standard toolbar, click Save All ![Save Icon]

### 1.3.5 Opening Files

A file is a series of computer bits that are aligned in the computer memory as one entity to constitute a document. To open a file, simply display the Open dialog box and proceed as you would for any other computer application that can be used to open a file.

If you had previously created or opened a file, Visual C++ keeps a list of the most recently used (MRU) file under its File menu. To control the maximum number of files that can be listed:

> - If you are using MSVC 6, display the Options dialog box and access its Workspace property page. Then change the value of the Recent File List Contains edit box
> - If you are using MSVC 7, open the Options dialog box and, under the Environment node, click the General link. Then, change the value of the second Display line

Its ability to open various types of files allows you to view a word processing document, a spreadsheet or a presentation.

When opening a file that is not a “native” C++ or Visual C++ file, the main menu and toolbar of its parent application take over the top area of the Visual C++ environment. This gives you all the features of the application. For example, you can open a word
