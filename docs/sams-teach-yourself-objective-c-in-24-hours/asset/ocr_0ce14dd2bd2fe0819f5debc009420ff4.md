And here is the corresponding output:

```
2014-01-17 09:15:14.608 Test[1159:70b] SLOG: File=AppDelegate.m line=23
proc=-AppDelegate application:didFinishLaunching]
returning application's ready property
```

# TIP

# Logging

One guideline to which many developers subscribe is that you shouldn't waste a log message. By that, they mean that if you go to the trouble of creating a log message, don't throw it away. It only takes a few moments to bracket a log message in compiler directives so that you can choose to compile verbose log messages or not based on a single compiler option that you create. Just about as much effort can be expended so that a runtime variable can be turned on and off by users and testers. Not even compiling the log messages obviously improves runtime performance.

# Using Smart Breakpoints

Several times in this book you have seen how to set breakpoints: You click in the gutter of the Xcode editor next to the line on which you want to break. As shown in Figure 23.2, just before that line is executed, the debugger appears and shows you the current values of variables.

![](bbox=[0.03, 0.54, 0.85, 0.89])

FIGURE 23.2 Use a breakpoint.