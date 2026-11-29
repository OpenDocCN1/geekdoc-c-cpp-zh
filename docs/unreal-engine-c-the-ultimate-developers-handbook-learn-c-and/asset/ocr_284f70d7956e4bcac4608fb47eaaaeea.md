Compile and run the game again. The Output Log will now contain:

![](bbox=[0.305, 0.121, 0.695, 0.195])

# Figure 10.4: Adding Verbose to the Countess Log

If you don't see the above results, you might need to close the Unreal Engine editor and reopen it after a fresh compile. Notice that we get the Verbose Log, but not the VeryVerbose Log. This is of course because VeryVerbose is more verbose than Verbose. Now, change the CountessLog declaration to:

```
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, VeryVerbose, All);
```

And now we get the following printed to the Output Log:

![](bbox=[0.285, 0.425, 0.715, 0.495])

# Figure 10.5: Adding VeryVerbose to the Countess Log

This is because we have raised the Verbosity for CountessLog to VeryVerbose, allowing for Logs declared with the verbosity level of VeryVerbose to be printed.

Now we can see the results of changing the Compile Time Verbosity. Change the declaration of CountessLog to:

```
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, VeryVerbose, Log);
```

And now we see that in the Output Log we get:

![](bbox=[0.305, 0.675, 0.695, 0.725])

# Figure 10.6: Output Log with Log Level Compile Time Verbosity

This is because with the Compile Time Verbosity set to Log, Verbose and VeryVerbose logs don't even get compiled into the code. Setting