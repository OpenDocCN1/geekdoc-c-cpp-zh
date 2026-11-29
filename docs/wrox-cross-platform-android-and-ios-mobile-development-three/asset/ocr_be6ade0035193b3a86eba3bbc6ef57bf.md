# LISTING 4-5 (continued)

```
observer1 = NSNotificationCenter.DefaultCenter.AddObserver
(UIKeyboard.WillShowNotification, delegate (NSNotification n)
{
    var kbdRect = UIKeyboard.BoundsFromNotification (n);
    var frame = TextBox.Frame;
    frame.Height -= kbdRect.Height;
    TextBox.Frame = frame;
    DoneButton.Enabled = true;
}));
observer2 = NSNotificationCenter.DefaultCenter.AddObserver
(UIKeyboard.WillHideNotification, delegate (NSNotification n)
{
    var kbdRect = UIKeyboard.BoundsFromNotification (n);
    var frame = TextBox.Frame;
    frame.Height += kbdRect.Height;
    TextBox.Frame = frame;
    DoneButton.Enabled = false;
});
window.MakeKeyAndVisible ();
return true;
}
public override void WillTerminate (UIApplication application)
{ // usually removed in ViewWillDisappear
    NSNotificationCenter.DefaultCenter.RemoveObserver (observer1);
    NSNotificationCenter.DefaultCenter.RemoveObserver (observer2);
}
```

When a control has first responder status in the iPhone OS (that is,
IsFirstResponder = true), it behaves similarly to a .NET control that
“has focus”. It is the first recipient of any user input.

When a UITextView becomes editable, it becomes the FirstResponder and
automatically causes the keyboard to appear. To make the keyboard disap-
pear you must call ResignFirstResponder(), which is similar to a .NET
control “losing focus”.

Figure 4-9 shows the UITextView in read and edit modes.

UITextView shares some features with UITextField from Chapter 3:

+   - AutocapitalizationType: Determines when the Shift key is automatically used (for example,
+     at the start of typing and new sentences). The default is None.
+   - AutocorrectionType: Whether auto-correction is enabled during typing. The default is cor-
+     rection enabled.
+   - ReturnKeyType: Note that UITextView does not support the same Done editing behavior as
+     UITextField.
+   - KeyboardType: Allows the control to show a keyboard appropriate for the type of data you
+     are expecting, for example, plain text, an e-mail address, or numeric data.