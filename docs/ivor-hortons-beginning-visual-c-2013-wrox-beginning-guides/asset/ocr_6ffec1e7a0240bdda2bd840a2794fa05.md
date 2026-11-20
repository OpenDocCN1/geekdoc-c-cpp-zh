+   - Pressing a mouse button signals the start of a drawing operation.
+   - The location of the cursor when the mouse button is pressed provides a first defining point for the shape.
+   - A mouse movement after detecting that a mouse button has been pressed is a cue to draw a shape, and the cursor position provides a second defining point for the shape.
+   - Releasing the mouse button signals the end of the drawing operation and that the final version of the shape should be drawn using the last cursor position.

As you may have guessed, all the information about what is happening with the mouse and its buttons is provided by Windows in the form of messages sent to your program. The implementation of the process for drawing lines, rectangles, circles, and curves consists almost entirely of writing message handlers.

![](bbox=[0.69, 0.29, 0.93, 0.57])

# # Messages from the Mouse

When the users of your program are drawing an element, they will interact with a particular document view. The view class is, therefore, the obvious place to put the message handlers for the mouse. Right-click the CSketchView class name in Class View and then display its properties window by selecting Properties from the menu. If you then click the messages button (wait for the button tooltips to display if you don't know which it is) you'll see the list of IDs for the standard Windows messages that are sent to the class, which are prefixed with WM_ (see Figure 14-10).

FIGURE 14-10

You need to know about three mouse messages at the moment:

| MESSAGE | DESCRIPTION |
| :--- | :--- |
| WM_LBUTTONDOWN | Occurs when the left mouse button is pressed |
| WM_LBUTTONUP | Occurs when the left mouse button is released |
| WM_MOUSEMOVE | Occurs when the mouse is moved |

These messages are quite independent of one another and are sent to the document views in your program even if you haven't supplied handlers for them. It's quite possible for a window to receive a WM_LBUTTONUP message without having previously received a WM_LBUTTONDOWN message. This can happen if the button is pressed with the cursor over another window and the cursor is then moved to your view window before being released, so you must keep this in mind when coding handlers for these messages.