In Chapter 57, “DataTips, Debug Proxies, and Visualizers,” in the online archive, you’ll learn how the layout of this DataTip can be customized using type proxies and type visualizers.

# THE BREAKPOINTS WINDOW

When debugging a complex issue, you can set numerous breakpoints to isolate the problem. Unfortunately, this has two side effects. One, the execution of the application is hampered because you have to continually press F5 to resume execution. Two, and more significantly, the execution of the application is slowed considerably by the presence of conditional breakpoints, which enable you to specify an expression that is executed to determine if the application should be paused. The more complex the breakpoint conditions are, the slower the application will run. Because these breakpoints can be scattered through multiple source files, it becomes difficult to locate and remove breakpoints that are no longer required.

The Breakpoints window, as shown in Figure 30-2, is accessible via Debug . Windows . Breakpoints and provides a useful summary of all the breakpoints currently set within the application. Using this window, breakpoints can easily be navigated to, disabled, and removed.

![](bbox=[0.11, 0.58, 0.88, 0.69])

# FIGURE 30-2

Two currently active breakpoints are in the Customer.cs file (refer to Figure 30-2). The first is a regular breakpoint with no conditions. The second breakpoint has a condition whereby the application will break only if the order.OrderTotal property has a value less than 1000. The Breakpoints window, like most other debugging windows, is made up of two regions: the toolbar and the breakpoint list. Several functions are available on the toolbar in Visual Studio 2017, including