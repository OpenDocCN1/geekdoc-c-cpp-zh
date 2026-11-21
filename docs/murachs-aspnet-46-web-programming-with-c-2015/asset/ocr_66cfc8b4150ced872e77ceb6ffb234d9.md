# How to test a web application

After you design the forms and develop the C# code for a web application, you need to test it to be sure it works properly. Then, if you discover any errors, you need to find the errors, correct them, and test again. For now, you'll just learn some basic skills for testing and application. But in chapter 5, you'll learn more about testing and debugging.

# How to run a web application

To run a web application, you can use one of the techniques in figure 2-18. Before Visual Studio runs the application, though, it compiles the aspx and C# code for the web forms. Then, if the web forms compile without errors, Visual Studio runs the application using IIS Express and displays the starting page of the application in your default browser. At that point, you can test the application to make sure that it works the way you want it to.

However, if any errors are detected as part of the compilation, Visual Studio opens the Error List window and displays the errors. These can consist of syntax errors that have to be corrected as well as warning messages. In this figure, just one error message and no warning messages are displayed.

To fix an error, you can double-click on it in the Error List window. This moves the cursor to the line of code that caused the error in the Code Editor. By moving from the Error List window to the Code Editor for all of the messages, you should be able to find the coding problems and fix them.

Keep in mind, though, that the error may not be in the statement in the line of code that causes the problem. For instance, the message in this example says that futurevalue doesn't exist, but the problem is that this variable was spelled differently when it was declared. To fix that, you need to fix the declaration.

After you fix all of the compilation errors and run the application in the browser, you should be aware that an exception may occur. That happens when ASP.NET can't execute one of the statements in the C# code, even though it compiled without error. Then, if the exception isn't handled by the application, ASP.NET switches to the Code Editor window and highlights the statement that caused the exception. At that point, you can stop the application by clicking on the Stop Debugging button in the Debug toolbar or using the Debug→Stop Debugging command. Then, you can fix the problem and test again.

In addition to testing whether the web application runs without error, you should also test to see that it displays correctly in different browsers. Visual Studio makes it easy to change the default browsers for this purpose by providing a drop-down browser list. After you use that list to change the default browser, you can click on the browser name or press F5 to run the web application in that browser.