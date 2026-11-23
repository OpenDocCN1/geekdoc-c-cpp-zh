
The true power of the Visual Studio debugger is its interactive debugging. To demonstrate this, with your application running, select Visual Studio as the active window. Change your display to the Form1.vb Code view (not Design view) and click in the border alongside the line of code you added to increment the count when the button is clicked. Doing this creates a breakpoint on the selected line (refer to Figure 1-26). Return to your application and then click the “Hello World” button. Visual Studio takes the active focus, returning you to the code window, and the line with your breakpoint is now selected.

Visual Studio 2010 introduces a new window that is located in the same set of tabs as the Solution Explorer. As shown in Figure 1-26, the IntelliTrace window tracks your actions as you work with the application in Debug mode. Figure 1-27 focuses on this new feature available to the Ultimate edition of Visual Studio. Sometimes referred to as _historical debugging_, the IntelliTrace window provides a history of how you got to a given state.

![](img/855329d412afe94041d9d66af91073f1_90_0.png)

FIGURE 1-27

When an error occurs during debugging, your first thought is likely to be “What just happened?” But how do you reproduce that error? As indicated in Figure 1-27, the IntelliTrace window tracks the steps you have taken — in this case showing that I had used the Run Code button a second time since the steps shown in Figure 1-26. By providing a historical trail, IntelliTrace enables you to reproduce a given set of steps through your application. You can also filter the various messages either by message type or by thread.

The ability to select these past breakpoints and review the state of variables and classes in your running application can be a powerful tool for tracking down runtime issues. The historical debugging capabilities are unfortunately only available in Visual Studio 2010 Ultimate, but they take the power of the Visual Studio debugger to a new level.

However, even if you don’t have the power of historical debugging, the Visual Studio debugger is a powerful development ally. It is, arguably, more important than any of the other developer productivity features of Visual Studio. With the execution sitting on this breakpoint, it is possible to control every aspect of your running code. Hovering over the property Count, as shown in Figure 1-28, Visual Studio provides a debug ToolTip showing the current value of this property. This “hover over” feature works on any variable in your environment and is a great way to get a feel for the different values without needing to go to another window.

Windows such as Locals and Autos display similar information about your variables, and you can use these to update those properties while the application is running. However, you’ll note that the image in Figure 1-28 includes a small pin symbol. Using this you can keep the status window for this variable open in your Code view. This was done in Figure 1-29, and now as I step past the line where my breakpoint was set, the information in the window is updated to show the new value of Count. Visual Studio has just allowed you to create a custom watch window to reflect the value of Count.

![](img/855329d412afe94041d9d66af91073f1_91_0.png)

FIGURE 1-28

![](img/855329d412afe94041d9d66af91073f1_91_1.png)

FIGURE 1-29

This isn't the end of it. As you'll note in Figure 1-29, by clicking on the down arrows you see on the right-hand side of your new custom watch window, just below the pin, you can add one or more comments to your custom watch window for this value. You also have the option to unpin the initial placement of this window and move it off of your Code view display. Not only that, but the custom watch window is persistent in Debug mode. If you stop debugging and restart, the window is automatically restored and remains available until you choose to close it using the close button.

Next, move your mouse and hover over the parameter sender. This will open a window similar to the one for Count as you review the reference to this object. More important, note the small plus sign on the right-hand side, which if clicked expands the pop-up to show details about the properties of this object. As shown in Figure 1-30, this capability is available even for parameters like sender, which you didn't define. Figure 1-30 also illustrates a key point about looking at variable data. Notice that by expanding the top-level objects you can eventually get to the properties inside those objects. Next to some of those properties, on the right-hand side, is a little magnifying glass icon. That icon tells you that Visual Studio will open the potentially lengthy string value in any one of these visualization windows. When working with complex XML or other complex data, these visualizers offer significant productivity benefits by enabling you to review data.

![](img/855329d412afe94041d9d66af91073f1_92_0.png)

FIGURE 1-30

Once you are at a breakpoint, you can control your application by leveraging the Debug buttons on the Standard toolbar. These buttons, shown in Figure 1-31, provide several options for managing the flow of your application. From the left are the following buttons: Start Debugging, Break All, Stop Debugging, and three buttons that look like a carriage return next to a set of lines. The first of these, which is the fourth button overall represents stepping into code. The last two buttons represent stepping over and stepping out, respectively. In this case you should use the Step Into or Step Over buttons to move to the next line of code as shown in Figure 1-29.

![](img/855329d412afe94041d9d66af91073f1_92_1.png)

FIGURE 1-31

Step-In tells the debugger to jump to whatever line of code is first within the next method or property you call. Keep in mind that if you pass a property value as a parameter to a method, then the first such line of code is in the Get method of the parameter. Once there, you may want to step out. Stepping out of a method tells the debugger to execute the code in the current method and return you to the line that called the method. Thus, you could step out of the property and then step in again to get into the method you are actually interested in debugging.

Of course, sometimes you don't want to step into a method; this is where the Step-Over button comes in. It enables you to call whatever method(s) are on the current line and step to the next sequential line of code in the method you are currently debugging. The final button, Step-Out, is useful if you know what the code in a method is going to do, but you want to determine which code called the current method. Stepping out takes you directly to the calling code block.

Each of the buttons shown on the debugging toolbar in Figure 1-31 has an accompanying shortcut key for experienced developers who want to move quickly through a series of breakpoints.

Of course, the ability to leverage breakpoints goes beyond what you can do with them at runtime. You can also disable breakpoints that you don't currently want to stop your application flow, and you can move a breakpoint, although it's usually easier to just click and delete the current location, and then click and create a new breakpoint at the new location.

Keeping in mind that Visual Basic 2010 Express Edition does not support the advanced properties of breakpoints, Visual Studio provides additional properties for managing and customizing breakpoints. As shown in Figure 1-32, it's also possible to add specific properties to your breakpoints. The context menu shows several possible options.

![](img/855329d412afe94041d9d66af91073f1_93_0.png)

FIGURE 1-32

More important, it's possible to specify that a given breakpoint should execute only if a certain value is defined (or undefined). In other words, you can make a given breakpoint conditional, and a pop-up window enables you to define this condition. Similarly, if you've ever wanted to stop, for example, on the thirty-seventh iteration of a loop, then you know the pain of repeatedly stepping at a breakpoint inside a loop. Visual Studio enables you to specify that a given breakpoint should only stop your application after a specified number of hits.
