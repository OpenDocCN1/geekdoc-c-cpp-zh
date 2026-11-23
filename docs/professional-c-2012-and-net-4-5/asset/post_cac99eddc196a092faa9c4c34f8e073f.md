
Among the points to note are that you can select the name of the assembly as well as the type of assembly to be generated. The options here are Console Application, Windows Application, and Class Library. Of course, you can change the assembly type if you want (though arguably, you might wonder why you did not pick the correct project type when you asked Visual Studio to generate the project for you in the first place!)

Figure 17-30 shows the build configuration properties. Note that a list box near the top of the dialog enables you to specify which configuration you want to look at. You can see—in the case of the Debug configuration—that the compiler assumes that the DEBUG and TRACE preprocessor symbols have been defined. In addition, the code is not optimized and extra debugging information is generated.

![](img/9fdff676649c44eb6299d9627f96c2c3_502_0.png)

FIGURE 17-30

In general, you won't need to adjust the configuration settings; but if you ever do need to modify them, you are now familiar with the different available configuration properties.

## DEBUGGING YOUR CODE

At this point, you are ready to run and debug the application. In C#, as in pre-.NET languages, the main technique involved in debugging is simply setting breakpoints and using them to examine what is going on in your code at a certain point in its execution.

## Setting Breakpoints

You can set breakpoints from Visual Studio on any line of your code that is actually executed. The simplest way is to click the line in the code editor, within the shaded area near the far left of the document window (or press the F9 key when the appropriate line is selected). This sets up a breakpoint on that particular line, which pauses execution and transfers control to the debugger as soon as that line is reached in the execution process. As in previous versions of Visual Studio, a breakpoint is indicated by a red circle to the left of the line in the code editor. Visual Studio also highlights the line by displaying the text and background in a different color. Clicking the circle again removes the breakpoint.

If breaking every time at a particular line is not adequate for your particular problem, you can also set conditional breakpoints. To do this, select Debug ➤ Windows ➤ Breakpoints. This brings up a dialog that requests details about the breakpoint you want to set. Among the options available, you can do the following:

- Specify that execution should break only after the breakpoint has been passed a certain number of times.
- Specify that the breakpoint should be activated only after the line has been reached a defined number of times—for example, every twentieth time a line is executed. (This is useful when debugging large loops.)
- Set the breakpoints relative to a variable, rather than an instruction. In this case, the value of the variable will be monitored and the breakpoints triggered whenever the value of this variable changes. You might find, however, that using this option slows down your code considerably. Checking whether the value of a variable has changed after every instruction adds a lot of processor time.

With this dialog you also have the option to export and import breakpoint settings, which is useful for working with different breakpoint arrangements depending on what scenario you want to debug into, and to store the debug settings.

## Using Data Tips and Debugger Visualizers

After a breakpoint has been hit, you will usually want to investigate the values of variables. The simplest way to do this is to hover the mouse cursor over the name of the variable in the code editor. This causes a little *data tip* box that shows the value of that variable to pop up, which can also be expanded for greater detail. This data tip box is shown in Figure 17-31.

![](img/9fdff676649c44eb6299d9627f96c2c3_503_0.png)

FIGURE 17-31

Some of the values shown in the data tip offer a magnifying glass. Clicking this magnifying glass provides one or more options to use a *debugger visualizer*—depending on the type. With WPF controls, the WPF Visualizer enables you to take a closer look at the control (see Figure 17-32). With this visualizer you can view the visual tree that is used during runtime, including all the actual property settings. This visual tree also gives you a preview of the element that you selected within the tree.

![](img/9fdff676649c44eb6299d9627f96c2c3_504_0.png)

FIGURE 17-32

Figure 17-33 shows the XML Visualizer, which displays XML content. Many other visualizers are available as well, such as HTML and Text visualizers, and visualizers that display the content of a DataTable or DataSet.

![](img/9fdff676649c44eb6299d9627f96c2c3_504_1.png)

FIGURE 17-33

## Monitoring and Changing Variables

Sometimes you might prefer to have a more continuous look at values. For that you can use the Autos, Locals, and Watch windows to examine the contents of variables. Each of these windows is designed to monitor different variables:

- Autos—Monitors the last few variables that have been accessed as the program was executing.
- Locals—Monitors variables that are accessible in the method currently being executed.
- Watch—Monitors any variables that you have explicitly specified by typing their names into the Watch window. You can drag and drop variables to the Watch window.

These windows are only visible when the program is running under the debugger. If you do not see them, select Debug ➤ Windows, and then select the desired menu. The Watch window offers four different windows in case there’s so much to watch and you want to group them. With all these windows you can both watch and change the values, enabling you to try different paths in the program without leaving the debugger. The Locals window is shown in Figure 17-34.

![](img/9fdff676649c44eb6299d9627f96c2c3_505_0.png)

FIGURE 17-34

Another window that not directly relates to the other windows discussed, but is still an important one on monitoring and changing variables is the Immediate window. This window also enables looking at variable values. You can use this window to enter code and run it. This is very helpful when doing some tests during a debug session, enabling you to hone in on details, try a method out, and change a debug run dramatically.

## Exceptions

Exceptions are great when you are ready to ship your application, ensuring that error conditions are handled appropriately. Used well, they can ensure that users are never presented with technical or annoying dialogs. Unfortunately, exceptions are not so great when you are trying to debug your application. The problem is twofold:

- If an exception occurs when you are debugging, you often do not want it to be handled automatically—especially if automatically handling it means retiring gracefully and terminating execution! Rather, you want the debugger to help you determine why the exception has occurred. Of course, if you have written good, robust, defensive code, your program will automatically handle almost anything—including the bugs that you want to detect!
- If an exception for which you have not written a handler occurs, the .NET runtime will still search for one. Unfortunately, by the time it discovers there isn’t one, it will have terminated your program. There will not be a call stack left, and you will not be able to look at the values of any of your variables because they will all have gone out of scope.

Of course, you can set breakpoints in your catch blocks, but that often does not help very much because when the catch block is reached, flow of execution will, by definition, have exited the corresponding try block. That means the variables you probably wanted to examine the values of, to figure out what has gone wrong, will have gone out of scope. You will not even be able to look at the stack trace to find what method was being executed when the throw statement occurred, because control will have left that method. Setting the breakpoints at the throw statement will obviously solve this, but if you are coding defensively, there will be many throw statements in your code. How can you tell which one threw the exception?

Visual Studio provides a very neat answer to all of this. In the main Debug menu is an item called Exceptions. Clicking this item opens the Exceptions dialog (see Figure 17-35), where you can specify what happens when an exception is thrown. You can choose to continue execution or to stop and start debugging—in which case execution stops and the debugger steps in at the throw statement.

![](img/9fdff676649c44eb6299d9627f96c2c3_506_0.png)

FIGURE 17-35

What makes this a really powerful tool is that you can customize the behavior according to which class of exception is thrown. You can configure to break into the debugger whenever it encounters any exception thrown by a .NET base class, but not break into the debugger for specific exception types.

Visual Studio is aware of all the exception classes available in the .NET base classes, and of quite a few exceptions that can be thrown outside the .NET environment. Visual Studio is not automatically aware of any custom exception classes that you write, but you can manually add your exception classes to the list, and specify which of your exceptions should cause execution to stop immediately. To do this, just click the Add button (which is enabled when you have selected a top-level node from the tree) and type in the name of your exception class.

## Multithreading

Visual Studio also offers great support for debugging multithreaded programs. When debugging multithreaded programs, you must understand that the program behaves differently depending on whether it is running in the debugger or not. If you reach a breakpoint, Visual Studio stops all threads of the program, so you have the chance to access the current state of all the threads. To switch between different threads you can enable the Debug Location toolbar. This toolbar contains a combo box for all processes and another combo box for all threads of the running application. Selecting a different thread you’ll find the code line where the thread currently halts, and the variables currently accessible from different threads. The Parallel Tasks window (shown in Figure 17-36) shows all running tasks, including their status, location, task name, the current thread that’s used by the task, the application domain, and the process identifier. This window also indicates when different threads block each other, causing a deadlock.
