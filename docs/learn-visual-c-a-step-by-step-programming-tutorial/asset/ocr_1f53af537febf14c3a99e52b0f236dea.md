# Debugging Visual C# Programs

We now consider the search for, and elimination of, logic errors. These are errors that don't prevent an application from running, but cause incorrect or unexpected results. Logic errors are sometimes difficult to find; they may be very subtle. Visual C# provides an excellent set of debugging tools to aid in this search.

A typical logic error could involve an if structure. Look at this example: if (a > 5 && b < 4)

```
{
..// do this code
}
else if (a == 6)
{
// do this code
}
```

In this example, if a is 6 and b is 2, the else if statement (which you wanted executed if a is 6) will never be seen. In this case, swap the two if clauses to get the desired behavior. Or, another possible source of a logic error:

```
StreamReader inputFile = new StreamReader(dlgOpen.FileName);
inputFile.ReadLine(myLine);
```

In this little ‘snippet,’ a file the user selected using an file open dialog control is opened and the first line read. It looks okay, but what if the user selected a file that really wasn’t meant to be used by your application. This would be a classic case of GIGO (garbage in – garbage out).

Debugging code is an art, not a science. There are no prescribed processes that you can follow to eliminate all logic errors in your program. The usual approach is to eliminate them as they are discovered.

What we’ll do here is present the debugging tools available in the Visual C# environment and describe their use with an example. You, as the program designer, should select the debugging approach and tools you feel most comfortable with. The more you use the debugger, the more you will learn about it. Fortunately, the simpler tools will accomplish the tasks for most debugging applications.

The interface between your application and the debugging tools is via several different windows in the Visual C# IDE: the Output window, the Locals window, the Breakpoints window, the Watch window, and the Auto window. These windows can be accessed from the View menu (the Immediate window can also be accessed by pressing Ctrl+G). Or, they can be selected from the dropdown button on the Debug Toolbar (accessed using the Toolbars option under the View menu):