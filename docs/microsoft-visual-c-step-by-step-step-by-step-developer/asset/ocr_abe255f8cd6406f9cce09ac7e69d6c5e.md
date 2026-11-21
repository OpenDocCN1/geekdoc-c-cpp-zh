+   3. In the Visual Studio toolbar, in the **Debug** menu, select **Start Debugging**.
+   
+   The application starts, but halts when it reaches the statement marked as the breakpoint.

+   4. In the Debug toolbar, select **Step Over** to allow this statement to execute.

+   5. Switch to the console window for the application. It should display the message "Enter your daily rate" and the user is prompted to enter a value on the same line.
+   
+   You decide that you want to change the way this message is displayed. You want to add a new-line character after the message.

+   6. Switch back to Visual Studio currently running the application in debug mode.

+   7. Change the statement `Console.Write(v);` to `Console.WriteLine(v);` without stopping the application.

+   8. Right-click the amended statement, and then select **Set Next Statement**.

![](bbox=[0.2, 0.35, 0.85, 0.91])