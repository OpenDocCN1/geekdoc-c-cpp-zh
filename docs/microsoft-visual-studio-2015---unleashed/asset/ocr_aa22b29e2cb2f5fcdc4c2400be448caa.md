# Step Out

The Step Out command (Shift+F11) is another useful tool. It allows you to tell the debugger to finish executing the current method you are debugging but return to break mode as soon as it is finished. This is a great tool when you get stuck in a long method you wish you had stepped over. In addition, you might step into a given function only to debug a portion of it and then want to step back out.

For example, refer again to Figure 10.19. Recall that you stepped into this method from the code in Figure 10.18. Suppose that you start stepping. After you take a look and verify some of the code, you simply want to have the function complete and return to debugging back in the calling function (the next line in Figure 10.18). To do so, you invoke Step Out from the toolbar. This also saves you from stepping should code in this function call other code.

# Continuing Execution

When you are in a debug session, the Start Debugging command changes to Continue. The Continue command is available when when you are paused on a given line of code in the debugger. It enables you to let the application continue to run on its own without stepping through each line. For example, suppose you walked through the lines of code you wanted to see, and now you want to continue checking your application from a user's perspective. Using Continue, you tell the application and debugger to keep running until either an exception occurs or a breakpoint is hit.

# Ending a Debug Session

You can end your debug session in several ways. One common method is to kill the currently executing application. This might be done by closing the browser window for a web application or clicking the Close button of a Windows application. Calls in your code that terminate your application also end a debug session.

You also have a couple of options available to you from the Debug menu. The Terminate All command kills all processes that the debugger is attached to and ends the debug session. There is also the Detach All option. Figure 10.21 shows both options from the Debug menu. Detach All simply detaches the debugger from all running processes without terminating them. This capability can be useful if you've temporarily attached to a running process, debugged it, and want to leave it running.