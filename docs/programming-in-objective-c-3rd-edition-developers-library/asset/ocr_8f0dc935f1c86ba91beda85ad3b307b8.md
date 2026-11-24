+   4. Because the `UILabel` object `display` connects to the label in the iPhone's window, this label updates to the corresponding text value, or to the value 1.

![](bbox=[0.206, 0.173, 0.783, 0.503])

# Figure 21.13 Adding a button to the interface.

For this sequence to work, we just need to make the two connections. There are several ways to do this, here we'll just describe one method.

First, let's get the source code displayed in the third pane. To do this, first select View, Utilities, Hide Utilities. Next select View, Editor, Assistant. Hopefully, your Xcode window will be close to that shown in Figure 21.14.

First, let's connect the button to the `fraction` method `click1`. You do this by holding down the Control key while you click on the button and drag the blue line that appears on the screen to the click1 method displayed in the rightmost pane (and you can drag it to either the method where it's declared in the interface section or where it's defined in the implementation section). This is shown in Figure 21.15.

Now, let's connect the `display` variable to the label. Select the label in the iPhone's window, hold down the Control key and click-drag the blue line that appears to the `display` property declaration in the interface file. This is shown in Figure 21.16.

When you release the mouse, the connection is made.