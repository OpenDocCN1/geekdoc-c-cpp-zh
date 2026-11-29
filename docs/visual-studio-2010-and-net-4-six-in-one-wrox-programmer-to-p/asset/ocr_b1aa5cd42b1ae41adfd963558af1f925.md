When you start the project with Start Debugging (by pressing F5), Visual Studio attaches the debugger to the Experimental Hive instance, and so you can set breakpoints in Visual Studio. As your package running in the Experimental Hive reaches a breakpoint, you are taken back to the Debug view, as shown in Figure 6-33. In this case, a breakpoint was set within the Initialize method of the package class.

![](bbox=[0.15, 0.22, 0.8, 0.6])

FIGURE 6-33: Debugging a package

You can use the same techniques for debugging a VSPackage as for any other application. All debugging features of Visual Studio are accessible. You can watch variables, evaluate expressions, set up conditional breakpoints, and so on.

# EXTENDING THE NEW EDITOR

The new code editor of Visual Studio 2010 is not just a piece of the Shell that is re-architected to leverage WPF technology and managed code. It is also a great subject of extensibility. Extending the behavior of the old code editor (built into Visual Studio 2005 or 2008) was painful because of the lack of documentation and complex interfaces.

This is no longer true for the new editor. Using the templates provided by the VS SDK, it takes just a few clicks to create a working skeleton of an extensible editor component.