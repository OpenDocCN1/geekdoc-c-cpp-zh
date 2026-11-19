specify if you want synchronous (blocking) or asynchronous (queued) calls to the destination slots from the emit point.1

In Section 1.11, we discussed an example that employed a `QInputDialog` widget (Figure 8.5). When running that application, the user interacts with the first dialog by entering a value and then left-clicking on either the Cancel or the OK button.

![](bbox=[0.386, 0.253, 0.606, 0.365])

FIGURE 8.5 QInputDialog

The left mouse button release event, which is the final step in a mouse-click, causes the chosen button widget to emit the `clicked()` signal. That signal is the culmination of a sequence of lower-level mouse events that pinpoint the location of the mouse pointer (inside the button's rectangle) and verify the correct order of mouse button operations. (For example, the left mouse button was pressed and then released while still inside the rectangle.) In other words, mouse events have been combined to form a `clicked()` signal. The API of a well-designed widget should contain an adequate set of signals so that it is not necessary to work with low-level events unless you develop a custom widget.

> If you have multiple signals connected to the same slot and need to know which `QObject` emitted the signal, you can call `sender()` from inside the slot, and it returns a pointer to that object.

# 8.5.1 Points of Departure

There are other open source implementations of signals and slots, similar to the Qt `QObject` model. One is called XLObject12 which, in contrast to Qt, does not require