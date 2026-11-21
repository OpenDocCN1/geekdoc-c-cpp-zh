the IDE (in this case on the `StudentController.cs` class).
Run to Cursor works even if the application user (tester or developer) is
required to activate some portion of the code prior to the code's reaching the
cursor position. In this way, it acts like an invisible, temporary breakpoint. For
instance, consider an example in which users are presented with a default web
page. From here, they can select to edit their profiles. If you set the Run to
Cursor command on a line inside the code that executes to edit a profile, the
debugger still executes the application and waits until the user invokes the
given line of code.

# Break All

If your application is already running in a debug session and you want to break
into the debugger, you can do so at any time by invoking the Break All
command from the Debug menu or toolbar (using the Pause button). (You can
also use the keyboard shortcut Ctrl+Alt+Break.) Invoking Break All stops your
application on the next executing line and enables you to interrogate the
debugger for information. The Break All command is especially useful if you
need to break into a long-running process or a loop that seems to have stalled
your application.

> **Note**
> Setting Break All on a web application that is waiting for a user
> request does not break into any code by default. Instead, you get a
> message from the IDE indicating that that call stack contains only
> external code (provided Just My Code is enabled for debugging,
> which is the default). You would need to click the Continue button
> (green play arrow) to continue debugging in this scenario.

# Step Into

During an active debug session (where the IDE is stopped on a line of code
waiting for instructions on how to move forward), you have basically three
options for moving through your code. You can step into a line or function, step
over a given function, or step out of a function. Let's look at each option.
The Step Into command (F11) enables you to progress through your code one
line at a time. Invoking this command executes the current, highlighted line of
code and positions your cursor on the next line to be executed. The important
distinction between stepping into and other similar commands is how Step Into
handles lines of code that contain method calls. If you are positioned on such a
line, calling Step Into takes you to the first line inside that method being called.
For example, look at [Figure 10.18]. It shows an example of a call to present the
edit page for a university course. This line of code is calling an internal
method, `PopulateDepartmentsDropDownList`, to get all the
departments from which to select. A call to Step Into will result in your
stepping into the first line of this method.