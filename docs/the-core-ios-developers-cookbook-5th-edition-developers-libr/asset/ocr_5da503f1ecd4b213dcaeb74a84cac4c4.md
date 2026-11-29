When working with text entry alerts, keep your button choices simple. Use no more than two side-by-side buttons—usually OK and Cancel. Too many buttons create improper visuals, with text fields floating above or to the sides of the alert.

You can recover the text entered in each text field of the alert view. The textFieldAtIndex: method takes one argument, an integer index starting at 0, and returns the text field at that index. In real use, the only text field that is not at index 0 is the password field, which uses index 1. After you've retrieved a text field, you can query its contents by using its text property, as follows:

```
NSLog(@"%@", [myAlert textFieldAtIndex:0].text);
```

# Recipe: Using Blocks with Alerts

Using an alert's delegate callbacks can produce unnecessarily complex code. All your code handling ends up in a common routine. You must implement tagging to differentiate which alert your method must handle. You must vigilantly track which button corresponds to the functionality you wish to execute, such as the alert in Figure 3-2.

![](bbox=[0.26, 0.45, 0.67, 0.91])

Figure 3-2 This alert processes responses in blocks passed at UIAlert button creation instead of in traditional delegate callbacks.