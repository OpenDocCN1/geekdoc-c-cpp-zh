To analyze a complete run of the application, you can use the diagnostics tools. These tools enable you to find what methods are called, how often methods are called, how much time is spent in what methods, how much memory is used, and much more. With Visual Studio 2017, the diagnostics tools are started automatically when you start the debugger. With the diagnostics tools, you can also see IntelliTrace (historical debugging) events (see Figure 18-51). When you hit a breakpoint, you can have a look at previous information in time such as previous breakpoints, exceptions that were thrown, database access, ASP.NET Core events, tracing, or user input gestures, such as a user clicking a button. By clicking the information of previous events, you can have a look at local variables, the call stack, and method calls that were done. This makes it easy to find problems without restarting a debug session and setting breakpoints to methods that have been invoked before you see the issue.

![](bbox=[0.09, 0.25, 0.62, 0.5])

# FIGURE 18-51

> NOTE IntelTrace is only available in the Visual Studio 2017 Enterprise edition.

Another way to start diagnostics tools is to start them via the profiler: Debug > Performance Profiler or Analyze > Performance Profiler. Here you have more control over the features to start (see Figure 18-52). Depending on the project type used, more or fewer features are available. With UWP projects you can see the application timeline, memory usage, CPU usage, and memory. Other tools have HTML UI Responsiveness, JavaScript Memory, UI Analysis, and a Performance Wizard.

The first option, Application Timeline (see Figure 18-53), gives information about the UI thread and the time it is spending in parsing, layout, rendering, I/O, and application code. Depending on where the most time is spent, you know where optimization can be useful.