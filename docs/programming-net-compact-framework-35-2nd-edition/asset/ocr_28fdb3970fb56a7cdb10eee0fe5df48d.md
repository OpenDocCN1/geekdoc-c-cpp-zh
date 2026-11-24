cooperatively. A failure to cooperate can result in deadlocks or random failures at random times. When the appropriate safeguards are in place to allow two or more threads to share things without conflict, we say the resulting code is thread-safe. If two threads communicate using only Win32 messages, those two threads are guaranteed to be thread-safe with respect to each other.

You must use MessageWindow as a base class for a custom class; it will do you no good to create an instance of a MessageWindow object. This is because the MessageWindow.WndProc method is not an event handler—it is an already defined method. Therefore, you must override it to specify the message-handling functionality you want. Like a Win32 window procedure that gets passed four parameters (a window handle, a message value, and two parameter values—wParam and lParam), MessageWindow.WndProc is also passed these four parameters but within a single structure that also contains a by-reference field for specifying a return value.

All calls to the WndProc method must be processed; that is, your derived function must call the base class function.

Here is a template for an overridden WndProc method:

```
protected override void WndProc(ref Message msg)
{
    switch(msg.Msg)
    {
        // Handle messages sent to this window.
    }

    // Send unhandled messages to the default handler.
    base.WndProc(ref msg);
}
```

A difference between this function and a Win32 window procedure is the parameters—a Win32 window procedure accepts four, while this function has one. That parameter is a reference to a Message structure that, as previously mentioned, has the four properties Win32 programmers expect to see, plus one they might not. Here are the five properties:

+   1. IntPtr Hwnd
+   2. int Msg
+   3. IntPtr WParam
+   4. IntPtr LParam
+   5. IntPtr Result