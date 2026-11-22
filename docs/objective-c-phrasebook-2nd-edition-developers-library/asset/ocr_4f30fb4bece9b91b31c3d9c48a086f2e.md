there are some good reasons why you might. One of the most obvious is error reporting. When an assertion is encountered, it means that something has gone badly wrong with your program. You may want to collect some information about the conditions that cause this and upload it to a bug-tracking system, rather than just crash. You can disable asserts by defining the NS_BLOCK_ASSERTS macro. This is generally only worth doing in performance-critical code. It's usually better to waste a little bit of CPU time than it is to continue in an undefined state.

# Logging Debug Messages

```
- (void)log
{
    NSLog(@"%s:%d:%s (%d) Log message", __FILE__,
          __LINE__, __PRETTY_FUNCTION__, self);
}
```

We've used the NSLog() function in quite a bit of code already. When you run an application in the terminal, messages passed to NSLog() go to the standard error stream. On OS X, NSLog() in graphical applications sends messages to the system console. On Microsoft Windows, with GNUstep, they go to the system event monitor. The NSLog() function writes a format string,