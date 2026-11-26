
And here is the corresponding output:

```
2014-01-17 09:15:14.608 Test[1159:70b] SLOG: File=AppDelegate.m line=23
proc=-AppDelegate application:didFinishLaunching]
returning application's ready property
```

## TIP

## Logging

One guideline to which many developers subscribe is that you shouldn't waste a log message. By that, they mean that if you go to the trouble of creating a log message, don't throw it away. It only takes a few moments to bracket a log message in compiler directives so that you can choose to compile verbose log messages or not based on a single compiler option that you create. Just about as much effort can be expended so that a runtime variable can be turned on and off by users and testers. Not even compiling the log messages obviously improves runtime performance.

## Using Smart Breakpoints

Several times in this book you have seen how to set breakpoints: You click in the gutter of the Xcode editor next to the line on which you want to break. As shown in Figure 23.2, just before that line is executed, the debugger appears and shows you the current values of variables.

![](img/9da407f2ae297f36af759d609f6f9e9f_318_0.png)

FIGURE 23.2 Use a breakpoint.

## Enhancing Breakpoints with Messages

You can edit a breakpoint to provide more information and to control how it behaves.

## TRY IT YOURSELF

## Edit a Breakpoint

Here are the basic steps to use to edit a breakpoint:

- 1. Set a breakpoint. In this case, set it on the last executable line of the method shown in Figure 23.2 (that is, set it on RETURN YES).

- 2. Control-click on the breakpoint to open the menu shown in Figure 23.3.

![](img/9da407f2ae297f36af759d609f6f9e9f_319_0.png)

FIGURE 23.3 Start to edit a breakpoint.

- 3. Select Edit Breakpoint to see the window shown in Figure 23.4.

You can set a condition on which to break; if you are inside a loop, you can set a number of iterations to ignore before breaking. You can also check the value of one or more variables and only break if those values are or are not in certain ranges. Basically, if you can express the condition in terms of variables to which you have access at that point in the code, you can use the condition for a breakpoint. Remember that this expression is evaluated at runtime, however, so make certain you have done any necessary casts for it to function properly.

![](img/9da407f2ae297f36af759d609f6f9e9f_320_0.png)

FIGURE 23.4 Review the editing options.

The actions are a set of types of actions that can be performed automatically when the breakpoint is hit:

- AppleScript
- Capture OpenGL ES Frame
- Debugger Command
- Log Message
- Shell Command
- Sound

You can choose which of these you want to have happen at the breakpoint. Notice the + and – at the top right of the Actions section in Figure 23.5. You can have multiple actions on a single breakpoint.

Finally, you can choose whether or not to automatically continue after the actions are evaluated. If you do not automatically continue, you can use the debugger window to inspect variables. However, you might want to just run one or more actions and review the output at a later time.

- 4. If you choose Log Message, you can specify the message to log, as shown in Figure 23.5.
- 5. Click Done.
- 6. Click Run at the top left of the toolbar (or choose Product, Run or ⌘+R).
- 7. You should see the message, as shown in Figure 23.6. (The message is shown in the console at the right of the debugger area.)

![](img/9da407f2ae297f36af759d609f6f9e9f_321_0.png)

FIGURE 23.5 Specify a log message.

![](img/9da407f2ae297f36af759d609f6f9e9f_321_1.png)

FIGURE 23.6 View the breakpoint message.

## Breaking on a Condition

Customizing the breakpoint message is very useful, but there is much more that you can do. The easiest way to demonstrate this is to modify the code so that it is inside a loop that repeats several times. The simplest way to do this is to use the Code Snippet library: Drag the For statement into your code, as shown in Figure 23.7.

![](img/9da407f2ae297f36af759d609f6f9e9f_322_0.png)

FIGURE 23.7 Add a For loop to the code.

Do a bit of rearranging to put the existing code inside the loop and to add a counter variable, as shown in Listing 23.1.

LISTING 23.1 Implementing a For Loop for the Code

```
// (BOOL) application:(UIApplication *)
applicationDidFinishLaunchingWithOptions: (NSDictionary *)launchOptions
{
// Override point for customization after application launch
for (int counter = 1; counter < 10; counter++) {
NSNumber * myFactor = [NSNumber numberWithFloat:8];
NSNumber * myUnits = [NSNumber numberWithFloat:5];
self.converter = [[Converter alloc] initWithFactor:myFactor];
NSNumber *result = [self.converter units: myUnits];
}
}
```

Move the breakpoint into the loop (it does not matter where). Make certain that it logs a message as before, but now use the Options check box to have it automatically continue. Make certain to click Done when you are finished.

Run the app again from Xcode, and view the results. Because the app is continuing after the action, the debugger is not shown as messages are written to the console. However, if you show the debugger (or use the Console app in the Utilities folder) later on in the project (just set a breakpoint anywhere), you see all of the action messages.

Change the breakpoint so that the action fires for the condition counter > 5 and run it again. Continue with the various options (and add more with the + and –) to see how you can control the breakpoint’s behavior.

## TIP

## OS X Debugging Magic

Don’t let the title of Tech Note 2124 mislead you: These are tips for both OS X and iOS debugging commands and options. You can find it at https://developer.apple.com/library/mac/technotes/tn2124/index.html.

This tech note, as well as the Xcode debugger documentation, show you how to inspect and change variable values while the app is paused in the debugger as well as other very useful techniques.

## Summary

In this hour, you have explored some of the debugging tools available in Xcode and Objective-C. You have seen how to use NSLog as well as how to enhance it with defines that provide additional debugging information. You have also seen how to enhance breakpoints so that they perform actions based on conditions as well as on iterations through a loop.

## Q&A

Q. What is the purpose of continuing with execution after a breakpoint fires?

A. If the breakpoint contains an action such as a log message or an AppleScript script, it continues running and generates output for you to review later. You do not have to sit there and click your way through each iteration of a debugged loop.

Q. How is a breakpoint condition useful?

A. For pesky bugs that only seem to happen sometimes, you can set a breakpoint on a value so that you find out exactly when that value is set to a peculiar number (such as zero, causing a divide by zero). You do not have to watch to find out when this happens; the breakpoint does the watching for you.

## Workshop

## Quiz

- 1. How do you choose what action to use for a breakpoint?
- 2. How do you specify values to be logged at a breakpoint?

## Quiz Answers

- 1. You do not need to choose because you can use + and – at the top right of the breakpoint-editing window to add as many actions as you want.
- 2. To explore values at a breakpoint, do not use the check box to continue execution at the breakpoint. You drop into the debugger and can explore on your own.

## Activities

Use one of the more complex examples on developer.com or in an Xcode template to explore breakpoints. A good test case is the Master-Detail Application in Xcode templates for iOS. Set a breakpoint at the end of insertNewObject: in MasterViewController.m and explore what happens each time you add another object with the + in the master view controller.

## HOUR 24

## Using Xcode Debug Gauges for Analysis

## What You'll Learn in This Hour

- Exploring debug gauges
- Using instruments

## Putting Debug Gauges in Perspective

Broadly speaking, there are four steps to developing and implementing an app whether it is for an iOS device, a Mac, or any other computer, including a Windows computer, an old-fashioned mainframe, or even more obscure devices:

- Define and design—Decide what your app is supposed to do.
- Compile—If you cannot pass this hurdle, no one can run your app.
- Work as expected—This means that calculations are correct and that the app delivers on the design promise.
- Work properly in the computing environment—This section explores this point.

In any development process, some people stop after any of these steps. Being unable to agree on the definition and design of a project is common, and, in many ways, it is positive. It is much less expensive to cancel a project if you decide at the start that it will not work than it is to cancel the project after it has flopped.

Some developers think their work is done when they get a clean compile and build, but most know that the app still needs extensive testing to make certain that it works as expected. Many think that is the end of the road.

The last step—working properly in the computing environment—is critical. Almost every app today runs in a shared environment, and it has to work well with the other components in that environment. Perhaps nowhere is this so critical as when your app runs in a shared environment that includes telephony and battery power.
