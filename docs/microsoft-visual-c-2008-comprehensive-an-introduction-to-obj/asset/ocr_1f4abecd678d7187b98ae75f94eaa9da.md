# HANDLING MOUSE EVENTS

Mouse events include all the actions a user takes with a mouse, including clicking, pointing, and dragging. Mouse events can be handled for any Control through an object of the class MouseEventArgs. The delegate used to create mouse event handlers is MouseEventHandler. Every mouse event-handling method must have two parameters: an object representing the sender and an object representing the event. Depending on the event, the type of the second parameter is EventArgs or MouseEventArgs. Table 12-2 describes several common mouse events, and Table 12-3 lists some properties of the MouseEventArgs class.

NOTE The MouseEventArgs class descends from EventArgs.

| Mouse Event | Description | Event Argument Type |
| :--- | :--- | :--- |
| MouseClick | Occurs when the user clicks the mouse within the Control's boundaries | MouseEventArgs |
| MouseDoubleClick | Occurs when the user double-clicks the mouse within the Control's boundaries | MouseEventArgs |
| MouseEnter | Occurs when the mouse cursor enters the Control's boundaries | EventArgs |
| MouseLeave | Occurs when the mouse cursor leaves the Control's boundaries | EventArgs |
| MouseDown | Occurs when a mouse button is pressed while the mouse is within the Control's boundaries | MouseEventArgs |
| MouseHover | Occurs when the mouse cursor is within the Control's boundaries | MouseEventArgs |
| MouseMove | Occurs when the mouse is moved while within the Control's boundaries | MouseEventArgs |
| MouseUp | Occurs when a mouse button is released while the mouse is within the Control's boundaries | MouseEventArgs |

Table 12-2 Common mouse events

NOTE A MouseDown event can occur without a corresponding MouseUp if the user presses the mouse but switches focus to another control or application before releasing the mouse button.