# # How to use tracepoints

Visual Studio also provides a feature called *tracepoints*. A tracepoint is a special type of breakpoint that performs an action when it’s encountered. Figure 5-6 shows how tracepoints work.

To set a tracepoint, you use the Breakpoint Settings window to indicate what you want to do when the tracepoint is “hit.” In most cases, you’ll log a message to the Output Window and continue execution. The message you log can include variable values and other expressions as well as special keywords.

For example, the message shown here will include the value of the SelectedValue property of the ddlProducts control. You can see the output from this tracepoint in the Output window in this figure. Here, the first tracepoint message was displayed the first time the page was requested. The second message was displayed when a product was selected from the drop-down list.

Notice that the Output window is also used to display Visual Studio messages like the first three shown in this figure. Because of that, this window is displayed automatically when you run an application. If you close it and want to reopen it without running the application again, you can use the View→Output command.

By default, program execution continues after the tracepoint action is performed. If that’s not what you want, you can remove the check mark from the Continue Execution option. Then, the program will enter break mode when the tracepoint action is complete.

After you set a tracepoint on a statement, the statement will be highlighted and a breakpoint indicator will appear in the margin. If program execution will continue after the tracepoint action is performed, the indicator will appear as a large diamond. But if the program will enter break mode, the standard breakpoint indicator is used.

Tracepoints are useful in situations where a standard breakpoint would be cumbersome, like in the execution of a loop. For example, suppose you have a loop that does 100 iterations, and an exception occurs in the middle somewhere. Imagine how tedious it would be to manually continue execution until you get to the error. In contrast, a tracepoint will give you a report of the loop’s execution with just one click of the Start Debugging button.