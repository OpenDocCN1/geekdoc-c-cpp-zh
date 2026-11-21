18. On the WPF form, click Start.

The form now displays the correct times and updates every second, as shown in the following image. (I am based in the UK, so my local time is the same as London time.)

![](bbox=[0.203, 0.156, 0.63, 0.386])

19. Click Stop.

The display stops updating the clocks.

20. Click Start again.

The display resumes processing, corrects the time, and updates the time every second.

21. Close the form, and return to Visual Studio 2010.

# # Lambda Expressions and Delegates

All the examples of adding a method to a delegate that you have seen so far use the method's name. For example, returning to the automated factory scenario described earlier, you add the `StopFolding` method of the `folder` object to the `stopMachinery` delegate like this:

```
this.stopMachinery += folder.StopFolding;
```

This approach is very useful if there is a convenient method that matches the signature of the delegate, but what if this is not the case? Suppose that the `StopFolding` method actually had the following signature:

```
void StopFolding(int shutDownTime); // Shut down in the specified number of seconds
```

This signature is now different from that of the `FinishWelding` and `PaintOff` methods, and therefore you cannot use the same delegate to handle all three methods. So, what do you do?