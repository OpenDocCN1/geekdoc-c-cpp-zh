![](bbox=[0.02, 0.11, 0.83, 0.46])

FIGURE 11.3 Xcode creates the action declaration.

**NOTE**

IBAction is handled by the compiler and converted to void. While you are using Interface Builder, Xcode uses IBAction to indicate action methods, but once the compiler takes over, it is changed to void.

The structure is slightly different for iOS, as you will see in the next “Try It Yourself” activity.

+   13. Show AppDelegate.m either in the Standard or Assistant editor. A shell for the action definition has been created (see Figure 11.4).
+   
+   14. Set a breakpoint on the action implementation and run the app. Select the Experiment command from the Test menu, and you drop into the debugger, as shown in Figure 11.5. You may want to use the Standard editor and show the debug area to make the window easier to view.