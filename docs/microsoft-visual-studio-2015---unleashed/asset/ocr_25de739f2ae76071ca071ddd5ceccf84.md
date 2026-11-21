![](bbox=[0.12, 0.07, 0.88, 0.27])

FIGURE 10.36 You can use the Autos window to automatically get VARIABLE values for the last executed and the currently executing line of code.

# The Watch Windows

The Visual Studio Watch windows enable you to set a custom list of variables and expressions that you want to keep an eye on. In this way, you decide the items in which you are interested. The Watch windows look and behave just like the Locals and Autos windows. In addition, the items you place in Watch windows persist from one debug session to another.

You access each Watch window from the Debug menu (Debug, Windows, Watch) or toolbar during an active debug session. The four Watch windows are named Watch 1, Watch 2, Watch 3, and Watch 4. Having four Watch windows enables you to set up four custom lists of items you want to monitor. This capability can be especially helpful if each custom list applies to a separate scope in your application.

You add a variable or an expression to the Watch window from either the code editor or the QuickWatch window. If you are in the code editor during a debug session, select a variable or highlight an expression, right-click, and choose the Add Watch menu item. This takes the highlighted variable or expression and places it in the Watch window. You can also drag and drop the highlighted item into a Watch window. Also, from the Autos and Locals windows, you can right-click a variable and select Add Watch.

> Note
> Watch windows now support lambda expressions; you can write a lambda expression as a Watch “variable” and monitor the value of the expression within the debug Watch window.

# QuickWatch

The QuickWatch dialog enables you to quickly view the result of a single variable or expression; you can also add an item from QuickWatch to an existing Watch window.

You set a QuickWatch item by highlighting it in the code editor, right-clicking, and choosing QuickWatch from the context menu. From the QuickWatch window, you can write expressions and add them to the Watch window. When