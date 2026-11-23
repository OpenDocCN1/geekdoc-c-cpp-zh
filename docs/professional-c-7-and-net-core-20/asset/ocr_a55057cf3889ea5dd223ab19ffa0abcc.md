![](bbox=[0.153, 0.088, 0.712, 0.386])

# FIGURE 18-21

Using the NuGet Package Manager, you can not only select the package source, but you can also select a filter to see all packages that are installed, or where an upgrade is available, and search for packages on the server.

> NOTE With ASP.NET CORE, JavaScript libraries are no longer used from NuGet server. Instead, JavaScript package managers, such as NPM and Bower, are directly supported from within Visual Studio 2017. This is discussed in Chapter 30.

Another option you have with dependencies or references is the menu Add Connected Service. This opens the dialog as shown in Figure 18-22, which allows easily adding specific features to your applications. Selecting one of these packages adds NuGet packages, makes some configuration changes in the app, and usually opens a web page to help what needs to be done next. You can access more Connected Services via the Find More Services... link in this dialog.

# Working with the Code Editor

The Visual Studio code editor is where most of your development work takes place. This editor increased in size in Visual Studio after the removal of some toolbars from the default configuration, and the removal of borders from the menus, toolbars, and tab headers. The following sections look at some of the most useful features of this editor.

# The Folding Editor

One notable feature of Visual Studio is its use of a folding editor as its default code editor. Figure 18-23 shows the code for the console application that you generated earlier. Notice the little minus signs on the left-hand side of the window. These signs mark the points where the editor assumes that a new block of code (or documentation comment) begins. You can click these icons to close the view of the corresponding block of code just as you would close a node in a tree control (see Figure 18-24).