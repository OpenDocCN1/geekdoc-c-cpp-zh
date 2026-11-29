Even the structure of Macros IDE is very similar to Visual Studio IDE, so you may guess that it is a standalone application that can be loaded independently of Visual Studio. The macro system is a part of Visual Studio, and Macros IDE works with the projects composing the macro system. Even if it seems like a standalone application, it is a part of Visual Studio IDE.

# Using the Project Explorer and the Class View

The Project Explorer contains a hierarchical list of projects and modules just like Macro Explorer. However, here you cannot see macros in the list. The Project Explorer contains some other project-specific information not visible in the Macro Explorer, such as the list of referenced assemblies and a module called `EnvironmentEvents`. Figure 6-10 shows the Project Explorer displaying the referenced assemblies in the `Samples` project.

You may find it disturbing to have two separate UIs for displaying the structure of macro projects. The logic behind this approach is that you only need Macro Explorer to have a great overview about what macros you have, and, if you need any of them, you can immediately start from this tool window. The Project Explorer is built up very similarly to Solution Explorer. The view it provides is a development-time view where your main focus is to edit, try, and debug macros.

From the user experience point of view, the only thing that is a bit disturbing is that both the Macro Explorer and Project Explorer allow you to create new modules and macros. These two windows are synchronized, so any changes applied in one window will automatically appear in the other one.

Just as you can have a class view for your source code in Solution Explorer, you also have a Class View tool window in Macros IDE to see your code's structure. Figure 6-11 shows the `MyMacros` project with the methods of the `Greetings` class.

You can use the Class View for browsing your own modules, classes, and members, as well as objects in the referenced assemblies. You can see a few objects in Figure 6-11 that have names starting with an underscore (for example, `__ApplicationObject` and `__Startup_Utility`). These are hidden modules that were created along with the macro project and are responsible for the run-time integration of macros with the Visual Studio IDE.

![](bbox=[0.67, 0.21, 0.94, 0.52])

![](bbox=[0.67, 0.57, 0.94, 0.92])

# Editing Projects and Macros

The Macros IDE provides a friendly environment to edit macro projects and individual macros. The UI and the logic are very similar to the user surface of Visual Studio, and functions work