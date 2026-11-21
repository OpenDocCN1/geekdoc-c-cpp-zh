
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_421_0.png)

FIGURE 10.9 Manage breakpoint settings (conditions and actions) directly from the code editor.

## Continuing Debugging After a Breakpoint

When you hit a breakpoint, you often end up examining running code, code that was run (call stack), and code that will be run. Of course, you also verify variables, check the call stack, look for bugs, and more. Once you are done with the breakpoint, you want to tell Visual Studio to continue executing the code normally (or at least until you hit another breakpoint). You do so by simply hitting the large green arrow button (with the word “Continue” now) again.

It is easy to get lost in a debug session. You often have to navigate off the executing code to find issues. You scroll through the current file and even switch files. It can often be hard to find your way back; the line that was executing could be buried in any one of the open code windows. Thus, Visual Studio provides the Show Next Statement button (gray arrow) on the Debug toolbar to take you back, effectively returning you to the line of code that the debugger broke on. Figure 10.10 shows this button on the toolbar in a debug session. Note you can also get here from a right-click in the code editor.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_422_0.png)

FIGURE 10.10 Show Next Statement takes you back to the code that will execute next in the debug session.

There are times when you are debugging and want to skip lines or sections of your code. In this instance, you can tell Visual Studio the next statement to execute (and thereby skip any code that might have otherwise executed). You do so with Set Next Statement. You can access this option by right-clicking a line of code and selecting Set Next Statement from the context menu.

## Stepping Through Code to Find an Error

The debugger breaks execution and steps into code as soon as it hits a breakpoint or an unhandled exception is thrown. This allows you to step through the code. To step line by line through the code, you can click the Step Into button (blue arrow pointing to a dot) on the Debug toolbar or press the F11 function key. This executes the code one line at a time, enabling you to view both execution flow and the state of the application as code executes. You can also exit the current method and return to the calling method using Shift+F11.

In many scenarios, you can make a fix to bugs found during the debug session and continue stepping through or running the code; this is referred to as Edit and Continue. However, this is not supported in certain scenarios. You cannot invoke Edit and Continue when the debugger has been attached to an already running process, for example.

If you are not using Edit and Continue, you can bookmark the line where you want to make the change using the Text Editor toolbar. You then click the Stop button (red square) on the Debug toolbar to stop the debug session. The code change can now be made. You again use the Text Editor toolbar to return to your bookmark and make your change. Figure 10.11 shows an example of creating a bookmark during a debug session.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_423_0.png)

FIGURE 10.11 You can use bookmarks to flag places in your code you intend to return to following the debug session.

To continue through self-checking following a change, you restart the debugging process. However, before restarting, you might want to clear the breakpoint you set by selecting the Debug menu, Windows, and then Breakpoints. This brings up the Breakpoints window shown in Figure 10.12. From this window, you can view all breakpoints in the application. Here, you select and clear the breakpoint by clicking the Delete button from the toolbar on the Breakpoints pane. Finally, you click the Start button to continue the debug self-check session.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_424_0.png)

FIGURE 10.12 You can manage your breakpoints using the Breakpoints window.

## Debugging Basics Summary

This section walked through the many phases of debugging and introduced the basic concepts of executing code line by line inside Visual Studio. If you are familiar with prior IDE versions, you probably noticed a lot of similarities. This section showed the many tools inside the debugging environment, including the Debug toolbar and menu, the Breakpoints window, the Watch window, and so on. Now that you have a grasp of the basics, in the next section we intend to explore these debug elements in greater detail.

## The Visual Studio Debugger

The debugger built in to Visual Studio 2015 is one of the largest and most complex tools in the IDE. With such a large feature-set area, we cannot possibly cover every scenario you might encounter. In this next section, however, we hope to expose the most commonly applicable features. We touch on advanced features in the next section.

## The Debug Menu and Toolbar

The Debug menu and its related toolbar provide your first-level access to starting debug sessions, stepping into code, managing breakpoints, and accessing the many features of debugging with Visual Studio. There are two states to the debug menu: at rest (or inactive) and in debug mode. Figure 10.13 shows the menu in the at-rest state.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_425_0.png)

FIGURE 10.13 The Debug menu before starting a debug session.

In the at-rest state, the Debug menu provides features to start a debug session, attach code to a running process, or access some of the many debug windows. Table 10.1 lists all the features available from the Debug menu at rest.

| Menu Item | Description |
|---|---|
| Windows, Breakpoints | Opens the Breakpoints window in the IDE. This window provides access to all the breakpoints in the open solution. |
| Windows, Output | Shows the Output window in the IDE. The Output window is a running log of the many messages that are emitted by the IDE, the compiler, and the debugger and the debugged application. Therefore, the information transcends just debug sessions. |
| Windows, Immediate | Opens the Immediate window in the IDE. This window allows you to execute commands. For example, during application design, you can call your methods directly from the Immediate window. This will start the application and enter directly into a debug session. |
| Graphics | Used to debug code running on your graphics processing unit (GPU). Includes options for DirectX. |
| Show Diagnostic Tools | Shows the new Diagnostic Tools pane for your application running in debug mode. This pane provides information on your running application such as memory and CPU usage. |
| Start Debugging | Starts to debug your application. |
| Start Without Debugging | Starts your application without connecting the debugger to the executing process. In this mode, the developer sees what users would see (instead of breaking into the IDE for errors and breakpoints). |
| Attach to Process | Allows you to attach the debugger to a running process (executable) that contains your code. If, for example, you started the application without debugging, you could then attach to that running process and begin debugging. |
| Other Debug Targets | Used to start debugging an App Package, Windows Store app, or Windows Phone app. |
| Exception Settings | Opens the Exception Settings pane that enables you to choose how the debugger breaks on any given exception. |
| Profiler | Allows you to launch the diagnostic tools without a debug session. |
| Step Into | For most projects, clicking the Step Into command invokes the debugger on the first executing line of the application. In this way, you can step into the application from the first line. |
| Step Over | When not in a debugging session, the Step Over command simply starts to debug the application the same way as clicking the Start button would. |
| Start Windows Phone Application Analysis | Launches the analysis tool for Windows Phone (provided you are creating a Windows phone application). |
| Toggle Breakpoint | Toggles the breakpoint on or off for the current, active line of code in a text editor. The option is inactive if you do not have a code window active in the IDE. |
| New Breakpoint, Break at Function | Brings up the New Breakpoint dialog box. This dialog box enables you to indicate a function name to define for which to create a breakpoint. This can be useful if you know a function's name but do not want to search your code files for it. |
| New Breakpoint, Data Breakpoint | This option is available only for native, C++ applications. It allows you to define a breakpoint that breaks into the IDE when a value in a specific memory location changes. |
| Delete All Breakpoints | Removes all breakpoints from your solution. |
| Enable All Breakpoints | Enables all the breakpoints in your solution. |
| Disable All Breakpoints | Disables (without removing) all the breakpoints in your solution. |
| Clear All DataTips | Enables you to clear any data tips you might have pinned to the IDE (including comments). See “DataTips” later in this chapter. |
| Export DataTips | Allows you to export your data tips as an XML file for sharing with other developers. See “DataTips” later in this chapter. |
| Import DataTips | Allows you to import an XML data tips file for use inside your debug sessions. See “DataTips” later in this chapter. |
| Options | Brings up the Options dialog box for debugging. See “Debug Options” later in this chapter. |
| (project) Properties | Brings up the Properties dialog box for the current project. |

TABLE 10.1 Debug Menu Items at Rest

When the debugger is engaged and you are working through a debug session, the state of the Debug menu changes. It now provides several additional options over those provided by the at-rest state. These options include those designed to move through the code, restart the session, and access even more debug-related windows. Figure 10.14 shows the Debug menu during a debug session.
