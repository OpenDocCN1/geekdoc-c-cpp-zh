
## Common members of the TraceContext class

| Property | Description |
|---|---|
| IsEnabled | True if tracing is enabled for the page. |

| Method | Description |
|---|---|
| Write(message) | Writes a message to the trace output. |
| Write(category, message) | Writes a message to the trace output with the specified category. |
| Warn(message) | Writes a message in red type to the trace output. |
| Warn(category, message) | Writes a message in red type to the trace output with the specified category. |

## Code that writes a custom trace message

```
if (Trace.IsEnabled)
{
    Trace.Write("Binding products drop-down list.");
}
```

![](img/5cb033197cf93d63092d2de16fc45438_218_0.png)

## Description

- You can use the TraceContext object to write your own messages to the trace output. The TraceContext object is available through the Trace property of a page.
- Use the Write method to write a basic text message. Use the Warn method to write a message in red type.
- Trace messages are written only if tracing is enabled for the page. To determine whether tracing is enabled, you use the IsEnabled property of the TraceContext object.
- Traces messages in red and trace messages without a category can be easier to find in a long list of trace information.

## Perspective

As you can now appreciate, Visual Studio provides a powerful set of tools for debugging ASP.NET applications. For simple applications, you can usually get the debugging done just by using breakpoints, data tips, and the Autos or Locals window. You may also need to step through critical portions of code from time to time.

For complex applications, though, you may discover the need for some of the other features that are presented in this chapter. With tools like these, a difficult debugging job becomes manageable.

### Terms

| testing | breakpoint |
| --- | --- |
| debugging | break mode |
| browser incompatibilities | tracepoint |
| concurrency error | data tip |
| Browser Link | performance tip |
| developer tools | watch expression |
| exception | trace feature |
| debugger | |

### Summary

- When you *test* an application, you try to find all of its errors. When you *debug* an application, you find the causes of the errors and fix them.
- To test for *browser incompatibilities*, you run a web application in all of the common browsers.
- To test a database application for *concurrency errors*, you run the application in more than one browser at the same time and then change the same rows in the database.
- You can use the browser's *developer tools* to find problems in your HTML and CSS, and Visual Studio's *Browser Link* to view changes in all open browsers.
- Visual Studio's *debugger* lets you set a *breakpoint*, step through the statements in an application when it is in *break mode*, and view the changes in the data after each statement is executed. This works on both server-side and client-side code.
- *Tracepoints* are like breakpoints but they also let you perform actions like printing messages in the Output window.
- *Data tips* provide an easy way to view the data when an application is in break mode. But you can also use the Locals, Watch, and Immediate windows for this.
- You can use the Diagnostic Tools window to monitor performance issues.
- The *trace feature* is useful when you have to test an application and Visual Studio isn't available. This happens when the web application has already been deployed on a remote server.

## Exercise 5-1 Use the Visual Studio debugger

In this exercise, you'll use the debugger to step through the Shopping Cart application that you studied in chapter 4. However, you'll work with another version of it so you can experiment without changing the original version.

### Use breakpoints, step through statements, and view data tips

- 1. Open the Ex05Cart web application in the aspnet46_cs directory. Then, set the starting page to the Order page.
- 2. Display the code for the Order page, and set a breakpoint on the statement in the Load event handler that calls the GetSelectedProduct method.
- 3. Run the application in the default browser. When the application enters break mode, point to the IsPostBack property to see that its value in the data tip is false. Then, point to the data tip and click the pin icon so the data tip remains open.
- 4. Use the Debug→Step Into command to execute the next statement. Notice that this statement is in the GetSelectedProduct method. Click the Step Into button in the Debug toolbar two more times to see that only one statement is executed each time.
- 5. Use the Debug→Step Out command to skip over the remaining statements in the GetSelectedProduct method. This should return you to the Page_Load method.
- 6. Click the Continue button in the Debug toolbar. This should execute the remaining statements in the Page_Load method and display the Order page.
- 7. Select another product from the combo box. This should cause the application to enter break mode again and stop on the statement that calls the GetSelectedProduct method. Notice that the data tip for the IsPostBack property is still displayed, but now its value is True.
- 8. Press the F10 key to execute the Step Over command. This should step over all statements in the GetSelectedProduct method and enter break mode before the next statement in the Page_Load method is executed.
- 9. Point to the selectedProduct variable to see its data tip, and then point to the arrowhead to its left to see the values of its members. Click outside the data tip to make it disappear.
- 10. Next, point to the Text property of the label variables that follow to display their data tips, and pin those data tips so they stay open. If necessary, drag the pinned data tips so you can see them better. Then, step through the statements that assign the product properties to the Text property of the labels and note how these values change.

### Use the Locals and Autos window, a Watch window, and the Immediate window

- 11. Click on the Locals window tab and note the values that are displayed. Click the arrowhead to the left of the form object (this) to expand it and review the information that's available. When you're done, click the arrowhead again to collapse the information for this object.
- 12. Remove the breakpoint from the Page_Load method. Then, set another breakpoint on the statement in the GetSelectedProduct method that sets the value of the selected product's name, continue execution of the application, and select another product. When the application enters break mode again, click on the Autos window tab and note the variables that are displayed. Press F10 twice and see how the variables displayed in the Autos window change.
- 13. Display a Watch window. Add the Name column of the DataViewRow object to this window by selecting it and then dragging it from the Code Editor window. In the Watch window, it should look something like this:

`row["Name"].ToString()`

Then, enter an expression into the Watch window that displays the Count property of the DataView object. It should look something like this:

`productsTable.Count`

- 14. Enter the same expression into the Immediate window, preceded by a question mark. Press the Enter key to see the value that's displayed. It should be 1.
- 15. Click the Stop Debugging button in the Debug toolbar to end the application. Note that the debugging windows close but the breakpoint remains in the Code Editor even after you have stopped debugging.

## Exercise 5-2 Use the trace feature

In this exercise, you'll use the trace feature of ASP.NET to display trace output on the Order page of the Shopping Cart application that you created in the exercises for chapter 4.

- 1. If it's not already open, open the Ex05Cart web application. Then, use the Debug→Delete All Breakpoints command to delete any previous breakpoints.
- 2. Display the Order page in the Web Forms Designer in Source view. Then, enable tracing for the page by adding a Trace attribute to the Page directive as shown in figure 5-10.
- 3. Run the application and scroll down to see the trace output displayed below the controls on the Order page. View the trace information. In particular, review the session state information.
- 4. Add a product to the cart and go to the Cart page. Notice that the trace output isn't displayed on that page. Click on Continue Shopping to go back to the Order page. View the session state information again and notice there is now a Cart object in the session state data. When you're done, close the application.

### Use custom trace messages

- 5. Add two custom trace messages to the GetSelectedProduct method as shown in figure 5-11. Put the first message at the top of this method. To do that, use the Trace.Warn method with the method name as the category and have the message indicate that the method is starting. Put the second message at the bottom of the GetSelectedProduct method, right before the return statement. Use the Trace.Write method, but don't include a category, and have the message indicate that a new Product object has been created.
- 6. Run the application to see what messages are displayed.
