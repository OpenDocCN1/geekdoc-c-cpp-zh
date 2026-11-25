(e.g., “clicking” a button) is a call a _callback_. That is the system calls back into our program. Here, `[]` indicates “ do nothing and proceed.” Most callbacks do more. Before showing that code, let’s consider what is going on here:

![](bbox=[0.296, 0.183, 0.752, 0.353])

Our program runs on top of several layers of software. It directly uses our graphics/GUI library that we implemented using Qt. Qt in turn is implemented using operating system interfaces. In the operating system there are more layers until we reach the device drivers that put pixels on our screen and keep track of what our mouse is doing. Such layering helps us manage our complex system by letting us focus on one – or only a few – layers at a time.

# 14.3.1 A wait loop

So, in this – our simplest – case, what do we want done by `Simple_window` each time the button is “pressed”? We want to stop the execution of our program to give us a chance to see what we have done so far. Then, the program should wait for us to press the button to proceed:

```
// ... create some objects and/or manipulate some objects, display them in a window ...
win.wait_for_button(); // next() causes the program to proceed from here
// ... create some objects and/or manipulate some objects ...
```

Actually, that’s easily done because we rely on Qt facilities, rather than the raw system:

```
void Simple_window::wait_for_button() // wait for button to be pushed
{
    get_impl().wait_for_button(&next_button); // pass &next_button to the Window’s implementation
}
```

This looks simple, but there is significant complexity hidden here. For example, the code is portable across different operating systems, including MacOS, iOS, Linux, Android, and Windows. In our interface library, the Qt specific code is “hidden” in a class called WidgetPrivate that is part of the implementation of our Window class.

Like most GUI systems, Qt provides a function that suspends (stops) a program until something happens. The Qt version is called exec() and it wakes up our program whenever anything that our program has expressed interest in happens. In this case, by attaching next_button to the window we expressed interest in “clicks” on the button. So, when someone clicks our “Next” button, exec() calls our [] action and returns (to wait for more events).