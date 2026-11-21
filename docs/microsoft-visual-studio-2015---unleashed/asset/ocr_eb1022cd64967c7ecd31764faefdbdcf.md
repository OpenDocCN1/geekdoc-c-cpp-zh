| Menu Item | Description |
| :--- | :--- |
| Step Into | Advances the debugger a line. If you choose to “step into” a function, the code of the function is shown in the IDE and the debugger move to the first line of code in it. If the current line is not a function, the line is executed. |
| Step Over | Functions the same as Step Into with one major difference: If you choose to “step over” a function, the line calling the function is executed (along with the function), and the debugger sets the next line after the function call as the next line to be debugged. |
| Step Out | Tells the debugger to execute the code up to the end of the current function and then break back into debugging at the line that was calling it of the previous method in the callstack. This capability is useful if you step into a function but then want to have that function just execute and yet return you to debug mode when it is complete. |
| QuickWatch | Brings up the QuickWatch window when the debugger is in break mode. The QuickWatch window shows one variable or expression you are watching and its value. |
| Toggle Breakpoint | Turns an active breakpoint on or off. |
| New Breakpoint | Brings up the New Breakpoint dialog box (see Table 10.1 for more information). |
| Delete All Breakpoints | Deletes all breakpoints in your solution. |
| Enable All Breakpoints | Enables all breakpoints in your solution. |
| Disable All Breakpoints | Disables breakpoints in the solution without deleting them. You can also disable individual breakpoints. This capability is very useful if you want to keep the breakpoints around for later but simply don't want to hit that one at the moment. |
| Clear All DataTips | Allows you to clear any data tips you might have pinned to the IDE (including comments). See “DataTips” later in this chapter. |
| Export DataTips | Enables you to export your DataTips as an XML file for sharing with other developers. See “DataTips” later in this chapter. |
| Import DataTips | Enables you to import an XML DataTips file for use inside your debug sessions. See “DataTips” later in this chapter. |
| Save Dump As | Enables you to save a memory dump for the active debug session. |
| Options | Brings up the Options dialog box for debugging. See “Debug Options” later in this chapter. |
| (project) Properties | Brings up the Properties dialog box for the current project. |

TABLE 10.2 Debug Menu Items for an Active Debug Session

# The Debug Toolbar

The Debug toolbar provides quick access to some of the key items available on the Debug menu. From here, you can manage your debug session. For example, you can start or continue a debug session, stop an executing session, step through lines of code, and so on.