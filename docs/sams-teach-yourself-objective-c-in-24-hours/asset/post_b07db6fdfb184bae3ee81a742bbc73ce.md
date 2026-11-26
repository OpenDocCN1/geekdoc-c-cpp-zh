
## Designing with Queues

You can create your own queues to manage specific tasks or types of tasks. In general, the smaller and more focused your tasks are, the more they benefit from GCD and queues. The best way to get familiar with queues and GCD is with the sample code on developer.apple.com.

Remember that you can use __block specifiers for variables that you want to access within a block, and that you can have read-only access to variables declared in the scope where your block is defined. Together, these tools let you communicate into and out of blocks in queues.

### TIP

More on Grand Central Dispatch
There is a good deal of information available for you on blocks and GCD. Look at the sample code on developer.apple.com, videos from the Worldwide Developers Conference, and discussion lists on developer.apple.com. It can help to appreciate an overview of GCD such as this and then to explore it when you are actually confronted with an issue that lends itself to concurrency. Most people find it much easier to learn about concurrency in the context of a real-life problem they are trying to deal with.

## Summary

This hour has provided an introduction to queues and Grand Central Dispatch, the generalized replacement for threading in Cocoa and Cocoa Touch. Because of the complexity of working with threads (not to mention the fact that multicore processors were not widely available), many developers stayed away from all of the issues of concurrency. With Grand Central Dispatch, concurrency and highly efficient (automated) use of multicore processors is readily available.

## Q&A

Q. What is the biggest difference between Grand Central Dispatch and thread-based concurrency?

A. With GCD, the actual scheduling of the queue tasks is handled by the Unix level kernel, deep in the operating system. From a developer’s point of view, the biggest difference is that Grand Central Dispatch is much easier to use than threads.

Q. Why are asynchronous tasks and concurrent queues particularly advantageous when using GCD?

A. CPUs are not idle while tasks are waiting for completion of another task.

## Workshop

## Quiz

- 1. What are the four default global concurrent queues?
- 2. What is a good replacement for locking when using queues?

## Quiz Answers

- 1. The four default global concurrent queues are default, low, high, and background priority.
- 2. Use serial queues.

## Activities

On developer.apple.com, search for sample code using Grand Central Dispatch (GCD). Also on developer.apple.com, search the WWDC videos for sessions demonstrating GCD. Furthermore, look at Apple Developer Forums for discussions. GCD can be intimidating at first, but as you get into it and communicate with other developers, you will become more comfortable with it.

Because concurrency is important to different types of apps and in different ways, you will probably feel more at home if you look at examples and discussions of concurrency for the type of processing that you are doing (processing images or video, handling real-time data streams, and so forth).

## Working with the Debugger

## What You'll Learn in This Hour

- Understanding how to communicate with yourself and other developers from an app
- Using the log entries for messages
- Enhancing breakpoints with actions, conditions, and iteration control

## Logging Information

When you want to communicate with your users, you have a wide variety of tools available to you in the Cocoa and Cocoa Touch frameworks. In this book, the emphasis is primarily on the Objective-C language, so the Cocoa frameworks are outside the scope of this book. What this means is that you have to use the communication tools of the language itself and Foundation on both iOS and OS X, which is a good way of summarizing a few of the communication tools you need to communicate with yourself and your co-developers on a project.

## Communicating with Developers

You can use log messages to explain what you are doing in code so that other people working on the project can follow what is happening. It is generally agreed that code should be commented, but by using the log, a user can run the program in one window and open the log in another. The log messages (even if they are identical to comments in the code) can provide a running commentary.

Leaving aside the user interface features in Cocoa, there are two primary ways of communicating:

- Console logs—You can write to the console as you can in most languages.
- Breakpoints—You can insert breakpoints into your code; when the code stops at a breakpoint, the current variables and their values are displayed.

## Using Console Logs

OS X contains an app in the /Applications/Utilities folder called Console. It lets you view the various log files on your Mac. Figure 23.1 shows an excerpt from Console.

![](img/9da407f2ae297f36af759d609f6f9e9f_315_0.png)

FIGURE 23.1 View logs on OS X with Console.

Well-behaved apps use the system logging facility to generate log entries in the hard disk root at /Library/Logs/<app name> or in <home>/Library/Logs/<app name> depending on the nature of the log. Console can see all of them. The logs are listed at the left of the window. Each entry is automatically time-stamped. As you can see at the top right of the window, log entries are searchable.

Because your system software is constantly updating various logs, you can launch Console and explore log entries for yourself.

### TIP

### Using Logs for Troubleshooting

Console is valuable to you for routine troubleshooting. You can track down unusual slowdowns and other strange behaviors with the help of the Console log. Furthermore, note that you can save a log to a file so that you can ship it off to technical support at Apple or elsewhere.

## Using NSLog

You use the Foundation function NSLog to generate your log entries. The time stamp and the process ID that you saw at the left of each entry in Figure 23.1 are automatically generated for you by NSLog. Here is the syntax for NSLog:

```
void NSLog (
    NSString *format,
    ...
);
```

### NOTE

Note that NSLog takes a variable list of arguments. In fact, it puts them together and calls NSLogv, which has two arguments—an NSString format argument and a variable argument list (va_list), which contains the elements of the variable argument list. You rarely worry about NSLogv.

It is important to note that the format argument (the NSString) is a standard C format string, although it can be augmented with additional information. For example, here is a typical invocation of NSLog:

```
NSLog(@"Finished conversion routine");
```

This simply writes a time-stamped log entry with the format string, which, in this case, is simply a string.

You can use the format string to format data as in this example:

```
NSLog(@"Finished conversion routine with result %d", myResult);
```

Here, the format string contains an informational string followed by a standard C format string for an integer representation of a decimal number (%d).

### TIP

**Using the Format String in Log Messages**

In the relatively rare case that you are printing out a C string variable, you should format it (probably with %s) in the format string. Otherwise, your string variable will be used as formatting information, which might (but probably won’t) be satisfactory. (NSString variables should normally use %@.) Remember that the format string is enclosed in @" and ".

## Enhancing NSLog

There are some built-in macros and expressions defined in the C preprocessor that are useful for logging. Table 23.1 shows the macros for the C languages (Objective-C, C, and C++).

| Macro | Format | Description |
|---|---|---|
| __func__ | %s | Function signature |
| __LINE__ | %d | Current source code line number |
| __FILE__ | %s | Current source code file |
| __PRETTY_FUNCTION__ | %s | Similar to __func__ but provides additional information for C++ |

Table 23.2 shows you the Objective-C expressions.

| Expression | Format | Description |
|---|---|---|
| NSStringFromSelector(_cmd) | %@ | Current selector (note that _cmd is a single underscore) |
| NSStringFromClass([self class]) | %@ | Current object's class |
| [[NSString stringWithUTF8String:__FILE__] lastPathComponent] | %@ | Source code filename |
| [NSThread callStackSymbols] | %@ | NSArray of current stack trace |

This enables you to create defines such as the following SLOG define, which is based on the Simple Scripting example on developer.apple.com. The define wraps a call to NSLog that uses some of the macros shown in Table 23.1. The only tricky point is that the format string from the invocation of the SLOG define is passed through, and the variables in the define for the filename, line number, and function are also automatically added to the log entry. The ##__VA_ARGS__ is the define for the variable arguments. A define such as this can appear in a precompiled header if you use it throughout your project, but it can also appear in a shared interface file or even on implementation file.

```
#define SLOG(format, ...) NSLog(@"SLOG: File=%s line=%d proc=%s ",
format, strrchr(__FILE__, '/')+1, __LINE__, __PRETTY_FUNCTION__,
##__VA_ARGS__ )
```

Here is what a typical invocation of that define looks like:

```
SLOG(@" returning application's ready property");
```
