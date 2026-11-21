The icons in the debugging toolbar at the top are used to resume execution, step over, step into, step out, restart, or stop the application. Identical options are available from the Run menu.

You can also right-click a line number.

![](bbox=[0.115, 0.235, 0.455, 0.375])

Once you've done that, you can set the following:

+   - A standard breakpoint.
+   - A conditional breakpoint that halts the program when criteria are met—such as count > 3.
+   - A logpoint. This is effectively console.log() without code! Enter any string with evaluated expressions in curly braces. For example, URL: { req.url } outputs the value of the req.url property.

![](bbox=[0.115, 0.585, 0.5, 0.735])

The DEBUG CONSOLE displays the logpoint value when the web page is refreshed.