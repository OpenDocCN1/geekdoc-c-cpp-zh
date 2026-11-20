
## Starting Visual C#

We assume you have Visual C# installed and operational on your computer. **Visual C#** is included as a part of **Microsoft Visual Studio**. Visual Studio includes not only Visual C#, but also Visual C++ and Visual Basic. All three languages use the same development environment.

To start Visual C#:

- Click on the **Start** button on the Windows task bar.
- Select **All apps**, then **Visual Studio 2017**
- Click on **Visual Studio 2017**

Visual Studio will start and (among other things) a start page similar to this will appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_60_0.png)

There is lots of useful information on this page. There are links to resources to help with Visual C#, as well as lots of news on what's happening in the Visual C# (and Visual Studio) world. At some point, you might like to investigate some of these links. For now, we want to start a project.

On the screen is a **New Project** link. Click that link and the following dialog box will appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_61_0.png)

We want to build a Windows application. Expand the Visual C# heading under Installed Templates and click Windows. Then select the Windows Forms Applications template. Assign a Name to your project (mine is named TestProject). Location should show the directory your project folder will be in. You can Browse to an existing location or create a new directory by checking the indicated box. For this course, we suggest saving each of your project folders in the same directory. For the course notes, all project folders are saved in the \LearnVCS\VCS Code folder, with additional folders for each individual class' projects. We suggest you save your projects in a folder you create.

Once done, click OK and the Visual C# development environment will appear. Your project will consist of a single Windows form.

## Visual C# Integrated Development Environment (IDE)

The Visual C# IDE is where we build and test our application via implementation of the three steps of application development (draw controls, assign properties, write code). As you progress through this course, you will learn how easy-to-use and helpful the IDE is. There are many features in the IDE and many ways to use these features. Here, we will introduce the IDE and some of its features. You must realize, however, that its true utility will become apparent as you use it yourself to build your own applications.

Several windows appear when you start Visual C#. Each window can be viewed (made visible or active) by selecting menu options, depressing function keys or using the displayed toolbar. As you use the IDE, you will find the method you feel most comfortable with. The title bar area shows you the name of your project. When running your project you will also see one of two words in brackets: **Running** or **Debugging**. This shows the mode Visual C# is operating in. Visual C# operates in three modes.

- Design mode - used to build application (the mode if not Running or Debugging)
- Running mode - used to run the application
- Debugging mode - application halted and debugger is available; also referred to as Break mode

We focus here on the design mode. You should, however, always be aware of what mode you are working in.

Under the title bar is the Menu. This menu is dynamic, changing as you try to do different things in Visual C#. When you start working on a project, it should look like:

![](img/da3db8c23c9184c7b36b2733f0aad18a_64_0.png)

You will become familiar with each menu topic as you work through the course. Briefly, they are:

| File | Use to open/close projects and files. Use to exit Visual Basic |
| Edit | Used when writing code to do the usual editing tasks of cutting, pasting, copying and deleting text |
| View | Provides access to most of the windows in the IDE |
| Project | Allows you to add/delete components to your project |
| Build | Controls the compiling process |
| Debug | Comes in handy to help track down errors in your code (works when Visual C# is in Debugging mode) |
| Team | Used when several people work on one project. |
| Format | Used to modify appearance of your graphic interface. |
| Tools | Allows custom configuration of the IDE. Be particularly aware of the Options choice under this menu item. This choice allows you to modify the IDE to meet any personal requirements. |
| Test | Allows you to compile and run your completed application (go to Running mode) |
| Analyze | Performs analytics on your code. |
| Window | Lets you change the layout of windows in the IDE |

### Help

Perhaps, the most important item in the Menu. Provides access to the Visual C# on-line documentation via help contents, index or search. Get used to this item!

The View menu also allows you to choose from a myriad of toolbars available in the Visual C# IDE. Toolbars provide quick access to many features. The Standard (default) toolbar appears below the menu:

![](img/da3db8c23c9184c7b36b2733f0aad18a_65_0.png)

If you forget what a toolbar button does, hover your mouse cursor over the button until a descriptive tooltip appears. We will discuss most of these toolbar functions in the remainder of the IDE information.

In the middle of the Visual C# IDE is the Design Window. This window is central to developing Visual C# applications. Various items are available by selecting tabs at the top of the window. The primary use is to draw your application on a form and, later, to write code. Forms are selected using the tab named

![](img/da3db8c23c9184c7b36b2733f0aad18a_65_1.png)

FormName.cs [Design]:

The corresponding code for a form is found using the FormName.cs tab. The design window will also display help topics and other information you may choose.

The Toolbox is the selection menu for controls used in your application. It is active when a form is shown

![](img/da3db8c23c9184c7b36b2733f0aad18a_66_0.png)

in the design window:

Many of these tools will look familiar to you. They are used in a wide variety of Windows applications you have used (the Visual C# IDE even uses them!) We will soon look at how to move a control from the toolbox to a form.

The Properties Window serves two purposes. Its primary purpose is to establish design mode (initial) property values for objects (controls). It can also be used to establish event methods for controls. Here, we just look at how to work with properties. To do this, click the Properties button in the task bar:

Properties button

![](img/da3db8c23c9184c7b36b2733f0aad18a_66_1.png)

The drop-down box at the top of the window lists all objects in the current form. Under this box are the available properties for the active (currently selected) object. Two property views are available: Alphabetic and Categorized (selection is made using menu bar under drop-down box). Help with any property can be obtained by highlighting the property of interest and pressing <F1>. We will examine how to assign properties after placing some controls on a form.

The Solution Explorer Window displays a list of all forms and other files making up your application. To view a form in this window, simply double-click the file name. Or, highlight the file and press <Shift>+<F7>. Or, you can obtain a view of the form (View Designer) or code (View Code) windows (window containing the actual C# coding) from the Project window, using the toolbar near the top of the window. As we mentioned, there are many ways to do things using the Visual C# IDE.

![](img/da3db8c23c9184c7b36b2733f0aad18a_67_0.png)

The help facilities of Visual C# are vast and very useful. As you work more and more with Visual C#, you will become very dependent on these facilities. The on-line help feature is web-based (use the Help menu).

One other very useful source for help with Visual C# programming tasks is the Internet. Using a search engine such as Google will locate many helpful websites.

This completes our quick tour of the Visual C# IDE. After taking a look at how to save a project, we turn our attention to building our first application using these three steps:

- Draw the user interface (place controls on the form).
- Set control properties
- Write code
