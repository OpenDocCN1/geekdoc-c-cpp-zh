```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
NSLog (@"Programming is fun!");
[pool drain];
return 0;
}
```

> **Note**
> Don't worry about all the colors shown for your text onscreen. Xcode indicates values, reserved words, and so on with different colors. This will prove very valuable as you start programming more, as it can indicate the source of a potential error.

Now it’s time to compile and run your first program—in Xcode terminology, it’s called *building* (and *running*). Before doing that, we need to reveal a window pane that will display the results (*output*) from our program. You can do this most easily by selecting the middle icon under View in the toolbar. When you hover over this icon, it says “Hide or show the Debug area.” Your window should now appear as shown in Figure 2.8.

![](bbox=[0.206, 0.446, 0.793, 0.756])

# Figure 2.8 Xcode Debug area revealed

Now, if you press the Run button located at the top left of the toolbar or select Run from the Product menu, Xcode will go through the two-step process of first building and then running your program. The latter occurs only if no errors are discovered in your program.