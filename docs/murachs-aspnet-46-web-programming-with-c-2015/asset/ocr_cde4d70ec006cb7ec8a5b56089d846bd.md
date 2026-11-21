# The Exception Assistant dialog box

![](bbox=[0.15, 0.103, 0.82, 0.525])

# Description

+   - If you run an application with debugging and an *exception* occurs, the application enters break mode and the Exception Assistant displays a dialog box like the one above.
+   - The Exception Assistant provides the name and description of the exception, and it points to the statement in the program that caused the error. It also includes a list of troubleshooting tips that you can click on to display more information.
+   - The information provided by the Exception Assistant is often all you need to determine the cause of an error. If not, you can close this window and then use the debugging techniques presented in this chapter to determine the cause.
+   - If you continue program execution after an exception occurs, ASP.NET terminates the application and sends a Server Error page to the browser. This page is also displayed if you run an application without debugging. It provides the name of the application, a description of the exception, and the line in the program that caused the error.