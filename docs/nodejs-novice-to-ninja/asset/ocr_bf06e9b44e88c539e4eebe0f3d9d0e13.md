+   - a Watch pane, which allows you to monitor variables by clicking the + icon and entering their name
+   - a Breakpoints pane, which shows a list of all breakpoints and allows them to be enabled or disabled
+   - a Scope pane, which shows the state of all available local and global variables
+   - a Call Stack pane, which shows the functions that were called to reach this point

The row of icons above the Paused on breakpoint message is pictured below.

![](bbox=[0.12, 0.34, 0.37, 0.4])

These options perform the following actions (from left to right):

+   1. resume execution: continue processing until the next breakpoint
+   2. step over: execute the next command but stay within the current function; don't jump into any function it calls
+   3. step into: execute the next command and jump into any function it calls
+   4. step out: continue processing to the end of the function and return to the calling command
+   5. step: similar to step into, except it won't jump into async functions
+   6. deactivate all breakpoints
+   7. pause on exceptions: halt processing whenever an error occurs

You can find a video demonstration of debugging with Chrome here.

# Debugging Node.js Apps with VS Code

Node.js debugging in VS Code requires no configuration when you run a Node.js application on your local system. Open the starting file (use webhello1o.js here), activate the Run and Debug pane, click the Run and Debug Node.js button, and choose the Node.js environment.