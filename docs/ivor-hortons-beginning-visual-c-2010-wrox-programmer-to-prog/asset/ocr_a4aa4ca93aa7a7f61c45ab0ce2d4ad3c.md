this exercise. However, when you rerun the program it fails almost immediately. You can see from the Console window that you got a message from the constructor, so you know roughly how far the execution went. Restart the program under the control of the debugger and you can see what happened.

# ## DEBUGGING A PROGRAM

When the debugger starts, you get a message box indicating you have an unhandled exception. In the debugger, you have a comprehensive range of facilities for stepping through your code and tracing the sequence of events. Click Break in the dialog that indicates there is an unhandled exception to halt execution. The program is at the point where the exception occurred and the code currently executing is in the Editor window. The exception is caused by referring to a memory location way outside the realm of the program, so a rogue pointer in the program is the immediate suspect.

# ## The Call Stack

The call stack stores information about functions that have been called and are still executing because they have not returned yet. As you saw earlier, the Call Stack window shows the sequence of function calls outstanding at the current point in the program. Refer to Figure 11-9.

![](bbox=[0.15, 0.51, 0.72, 0.64])

FIGURE 11-9

The sequence of function calls outstanding runs from the most recent call at the top, the library function `strcat()`, down to the `Kernel32` calls at the bottom of the window in Figure 11-9. Each function was called directly or indirectly by the one below it, and none of those displayed have yet executed a return. The `Kernel32` lines are all system routines that start executing prior to our `main()` function. Your interest is the role of your code in this, and you can see from the second line down in the window that the `Name` class constructor was still in execution (had not returned) when the exception was thrown. If you double-click on that line, the Editor window displays the code for that function, and indicates the line in the source code being executed when the problem arose, which in this case is:

```
```
strcpy(pSurname, pSecond);
```
```