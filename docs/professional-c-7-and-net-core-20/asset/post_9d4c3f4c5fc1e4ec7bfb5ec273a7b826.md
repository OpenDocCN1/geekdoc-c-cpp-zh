
![](img/f39ef1cbdb002552be11a83e02969baf_576_0.png)

### FIGURE 18-29

> NOTE The rest of this section describes several other windows. If any of these windows are not visible on your monitor, you can select them from the View menu. To show the design view and code editor, right-click the filename in Solution Explorer and select View Designer or View Code from the context menu, or select the item from the toolbar at the top of Solution Explorer. The design view and code editor share the same tabbed window.

## Using the Design View Window

If you are designing a user interface application, such as a Windows app, or a Class Library (Universal Windows), you can use the Design View window. This window presents a visual overview of what your form will look like. You normally use the Design View window in conjunction with a window known as the toolbox. The toolbox contains many .NET components that you can drag onto your program. Toolbox components vary according to project type. Figure 18-30 shows the items displayed within a Windows app.

![](img/f39ef1cbdb002552be11a83e02969baf_577_0.png)

### FIGURE 18-30

To add your own custom categories to the toolbox, execute the following steps:

- 1. Right-click any category.
- 2. Select Add Tab from the context menu.

You can move your code snippets to the items in the toolbox, so you can easily access them. You can also place other tools in the toolbox by selecting Choose Items from the same context menu; this is particularly useful for adding your own custom components or Universal Windows Components that are not present in the toolbox by default, as shown in Figure 18-31.

![](img/f39ef1cbdb002552be11a83e02969baf_578_0.png)

### FIGURE 18-31

## Using the Properties Window

As mentioned in the first part of the book, .NET classes can implement properties. The Properties window is available with projects and files and when you're selecting items using the Design view. Figure 18-32 shows the Properties view with a control of a Windows app.

![](img/f39ef1cbdb002552be11a83e02969baf_578_1.png)

### FIGURE 18-32

With this window you can see all the properties of an item and configure it accordingly. You can change some properties by entering text in a text box; others have predefined selections, and some have a custom editor. You can also add event handlers to events with the Properties window.

## Using the Class View Window

Although the Solution Explorer can show classes and members of classes, that's normally the job of the Class View (see Figure 18-33). To invoke the class view, select View ➤ Class View. The Class View shows the hierarchy of the namespaces and classes in your code. It provides a tree view that you can expand to see which namespaces contain what classes, and what classes contain what members.

![](img/f39ef1cbdb002552be11a83e02969baf_579_0.png)

### FIGURE 18-33

A nice feature of the Class View is that if you right-click the name of any item for which you have access to the source code, then the context menu displays the Go To Definition option, which takes you to the definition of the item in the code editor. Alternatively, you can do this by double-clicking the item in Class View (or, indeed, by right-clicking the item you want in the source code editor and choosing the same option from the resulting context menu). The context menu also enables you to add a field, method, property, or indexer to a class. In other words, you specify the details for the relevant member in a dialog, and the code is added for you. This feature can be particularly useful for adding properties and indexers, as it can save you quite a bit of typing.

## Using the Object Browser Window

An important aspect of programming in the .NET environment is being able to find out what methods and other code items are available in the base classes and any other libraries that you are referencing from your assembly. This feature is available through a window called the Object Browser (see Figure 18-34). You can access this window by selecting Object Browser from the View menu in Visual Studio 2017. With this tool you can browse for and select existing component sets—such as .NET Framework versions from 4 to 4.7.1, what’s available with the Windows Runtime, and .NET for UWP—and view the classes and members of the classes that are available with this subset. You can select the Windows Runtime by selecting Universal Windows in the Browse drop-down to find all namespaces, types, and methods of this native new API for UWP apps.

![](img/f39ef1cbdb002552be11a83e02969baf_580_0.png)

> NOTE Don't be annoyed with the Object Browser that many selections offered from the drop-down list don’t show any results. This is by design.

## Using the Server Explorer Window

You can use the Server Explorer window, shown in Figure 18-35, to find out about aspects of the computers in your network while coding. With the Servers section, you can find information about services running (which is extremely useful in developing Windows Services), create new performance counters, and access the event logs. The Data Connections section enables not only connecting to existing databases and querying data, but also creating a new database. Visual Studio 2017 also has a lot of Microsoft Azure information built in to Server Explorer, including options for App Services, Virtual Machines, Notifications, Storage, and more.

![](img/f39ef1cbdb002552be11a83e02969baf_581_0.png)

### FIGURE 18-35

## Using the Cloud Explorer

The Cloud Explorer (see Figure 18-36) is an explorer that is available with Visual Studio 2017 if you install the Azure SDK. With the Cloud Explorer you can get access to your Microsoft Azure subscription and have access to your resources, view log files, attach debuggers, start and stop services, go directly to the Azure portal, and start debug sessions.

## Using the Document Outline

A window available with WPF and UWP apps is the Document Outline. Figure 18-37 shows this window opened with an application from Bonus Chapter 1, “Composition,” which you can find online. Here, you can view the logical structure and hierarchy of the XAML elements, lock elements to prevent changing them unintentionally, easily move elements within the hierarchy, group elements within a new container element, and change layout types.

![](img/f39ef1cbdb002552be11a83e02969baf_581_1.png)

### FIGURE 18-36

![](img/f39ef1cbdb002552be11a83e02969baf_582_0.png)

### FIGURE 18-37

With this tool you can also create XAML templates and graphically edit data binding.

## Arranging Windows

While exploring Visual Studio, you might have noticed that many of the windows have some interesting functionality that's more reminiscent of toolbars. In particular, they can all either float (also on a second display), or they can be docked. When they are docked, they display a pin icon that looks like a pin next to the minimize button in the top-right corner of each window. This icon really does act like a pin—you can use it to pin the window open. A pinned window (the pin is displayed vertically) behaves just like the regular windows you are used to. When windows are unpinned (the pin is displayed horizontally), however, they remain open only as long as they have the focus. As soon as they lose the focus (because you clicked or moved your mouse somewhere else), they smoothly retreat into the main border around the entire Visual Studio application. Pinning and unpinning windows provides another way to make the best use of the limited space on your screen.

A feature with Visual Studio 2017 is that you can store different layouts. It's likely that you're running in different environments. For example, in your office you might have connected your laptop to two big screens, but this is not the case when you're programming in a plane, where you only have a single screen. In the past, you probably always arranged the windows according to your needs and had to change these several times a day. Another scenario in which you might need different layouts is when you're doing web development and creating UWP and Xamarin apps. Now you can save your layout and easily switch from one to the other from the Window menu, select Save Window Layout to save your current arrangement of the tools. Use Apply Window Layout to select one of your saved layouts to arrange the windows as you have saved them.

## BUILDING A PROJECT

Visual Studio is not only about coding your projects. It is an IDE that manages the full life cycle of your project, including the building or compiling of your solutions. This section examines the options that Visual Studio provides for building your project.
