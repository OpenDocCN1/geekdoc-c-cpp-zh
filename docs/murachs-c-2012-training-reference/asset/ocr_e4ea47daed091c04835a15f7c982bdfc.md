# How to use the Immediate window to execute commands

Another window that you can use for debugging is the Immediate window that's shown in figure 11-8. By default, this window is displayed in the group of windows located in the lower right corner of Visual Studio.

You can use the Immediate window to display the value of a variable or property or to execute code. For example, you can enter an assignment statement to change the value of a variable or property. Similarly, you can use this window to execute a method or to display the value returned by the method. This can be useful for testing the result of a method with different arguments. When you do this, you can execute the available methods from classes in the .NET Framework as well as any methods that you have coded in your project.

When you enter commands in the Immediate window, they're executed in the same scope as the application that's running. That means that you can't display the value of a variable that's out of scope and you can't execute a private method that's in a class that isn't currently executing. If you try to do that, Visual Studio displays a blank line or an error message.

You should also know that the commands that you enter into the Immediate window remain there until you exit from Visual Studio or explicitly delete them using the Clear All command in the shortcut menu for the window. That way, you can use standard Windows techniques to edit and re-use the same commands from one execution of an application to another without having to re-enter them. Unlike expressions in the Watch window, though, the command results aren't updated as the application executes.

To execute a command that you've already entered in the Immediate window, press the Up or Down arrow keys to locate the command. This displays the command at the bottom of the window. Then, if you want, you can edit the command. Or, you can press Enter to execute the command.