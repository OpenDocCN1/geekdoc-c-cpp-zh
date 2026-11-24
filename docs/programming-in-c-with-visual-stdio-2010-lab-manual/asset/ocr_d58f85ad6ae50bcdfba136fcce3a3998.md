+   a. In Solution Explorer, right-click the ConsoleApplication project, and then click Properties.
+   b. On the Debug tab, in the Command line arguments text box, type < DataFile.txt
+   c. On the File menu, click Save All.
+   d. Close the ConsoleApplication properties window.

# 7. Run the application in Debug mode from Visual Studio:

+   • Click Debug, and then click Start Debugging.

The application will run, but the console window will close immediately after the output is generated. This is because Visual Studio only prompts the user to close the console window when a program is run without debugging. When a program is run in Debug mode, Visual Studio automatically closes the console window as soon as the program finishes.

# 8. Set a breakpoint on the closing brace at the end of the Main method:

+   • In the Program.cs file, move the cursor to the closing brace (}) that corresponds to the end of the Main method, right-click, point to Breakpoint, and then click Insert Breakpoint.

# 9. Run the application again in Debug mode. Verify that the output that is generated is the same as the output that is generated when the program runs from the command line:

+   a. Click Debug, and then click Start Debugging. The application will run, and then the program will stop when control reaches the end of the Main method and Visual Studio has the focus.
+   b. In the Windows taskbar, click the icon for ConsoleApplication.exe.
+   c. Verify that the output that is displayed in the ConsoleApplication.exe window is the same as before.
+   d. Return to Visual Studio, and then on the Debug menu, click Continue. The application will finish.