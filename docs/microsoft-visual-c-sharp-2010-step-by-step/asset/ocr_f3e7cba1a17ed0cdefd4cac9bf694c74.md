Note You could use ordinary string concatenation instead of a StringBuilder object, but the StringBuilder class is far more efficient and is the recommended approach for performing the kind of tasks required in this code. In the .NET Framework and C#, the string data type is immutable; when you modify the value in a string, the run time actually creates a new string containing the modified value and then discards the old string. Repeatedly modifying a string can cause your code to become inefficient because a new string must be created in memory at each change. (The old strings will eventually be garbage collected.) The StringBuilder class, in the System.Text namespace, is designed to avoid this inefficiency. You can add and remove characters from a StringBuilder object using the Append, Insert, and Remove methods without creating a new object each time.

+   7. On the Debug menu, click Start Without Debugging to build and run the application.

+   8. Type some sample data for the member's first name and last name, select a tower, and pick a few methods. Click the Add button, and verify that the Member Information message box appears displaying the details of the new member and the methods he can ring. In the Member Information message box, click OK.

+   9. Click the Clear button, and verify that the controls on the form are reset to the correct default values.

+   10. Close the form, and return to Visual Studio 2010.

In the final exercise in this chapter, you will add an event handler to handle the Closing event for the window so that users can confirm that they really want to quit the application. The Closing event is raised when the user attempts to close the form but before the form actually closes. You can use this event to prompt the user to save any unsaved data or even ask the user whether she really wants to close the form—if not, you can cancel the event in the event handler and prevent the form from closing.

# Handle the Closing event for the form

+   1. In the Design View window, in the XAML pane, begin entering the code shown in bold type to the XAML description of the MainWindow window:

```
<window x:Class="BellRingers.MainWindow"
    Title="..." ... Closing>
```

+   2. When the shortcut menu appears after you type the = character, double-click the <New Event Handler> command.

Visual Studio generates an event method called Window_Closing and associates it with the Closing event for the form, like this:

```
<window x:Class="BellRingers.MainWindow"
    ...
    Title="..." ... Closing="Window_Closing">
```