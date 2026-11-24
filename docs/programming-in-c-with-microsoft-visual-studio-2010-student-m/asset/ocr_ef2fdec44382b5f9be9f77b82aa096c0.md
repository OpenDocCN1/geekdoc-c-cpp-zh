+   b. Edit the data in the file so that it resembles the data shown.
+   c. On the File menu, click Save All.
+   d. Close the DataFile.txt window.

**Note:** There must be a blank line at the end of DataFile.txt.

# # Task 2: Step through the application by using the Visual Studio 2010 debugger

+   1. Set a breakpoint at the start of the Window_Loaded event handler:
+   a. Display the MainWindow.xaml.cs file.
+   b. Scroll down to the Window_Loaded event.
+   c. Right-click the statement in the following code example, point to Breakpoint, and then click Insert Breakpoint.

```
private void Window_Loaded(object sender, RoutedEventArgs e)
```

+   2. Start the application running in Debug mode:
+   * On the Debug menu, click Start Debugging.
+   When the application runs the Window_Loaded event handler, it reaches the breakpoint and drops into Visual Studio. The opening brace of the method is highlighted.

+   3. Step into the first statement in the Window_Loaded method that contains executable code:
+   * On the Debug menu, click Step Into, or press F11.
+   The while statement should be highlighted. This is because the statement that declares the line variable does not contain any executable code.

+   4. Examine the value of the line variable. It should be null because it has not yet been assigned a value:
+   * In the Locals window, verify that the value of line is null.

+   5. Step into the next statement:
+   * On the Debug menu, click Step Into, or press F11.