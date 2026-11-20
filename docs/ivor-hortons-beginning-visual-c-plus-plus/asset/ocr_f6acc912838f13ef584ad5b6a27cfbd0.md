Windows messages often have additional data values that are used to refine the identification of a particular message specified by a given ID. The WM_COMMAND message, for instance, is sent for a whole range of commands, including those originating from the selection of a menu item or a click on a toolbar button.

Note that when you are adding message handlers manually, you should not map a message (or, in the case of command messages, a command ID) to more than one message handler in a class. If you do, it won't break anything, but the second message handler is never called. Normally, you add message handlers through the Properties window, and, in this case, you will not be able to map a message to more than one message handler. If you want to see the Properties window for a class, right-click a class name in Class View and select Properties from the pop-up menu. You add a message handler by selecting the Messages button at the top of the Properties window that is displayed (see Figure 15-2). To determine which button is the Messages button, simply hover the cursor over each button until the tooltip displays.

![](bbox=[0.59, 0.17, 0.93, 0.46])

FIGURE 15-2

Clicking the Messages button brings up a list of message IDs; however, before I go into what you do next, I need to explain a little more about the types of messages you may be handling.

# Message Categories

There are three categories of messages that your program may be dealing with, and the category to which a message belongs determines how it is handled. The message categories are:

| MESSAGE CATEGORY | DESCRIPTION |
|---|---|
| Windows messages | These are standard Windows messages that begin with the WM_ prefix, with the exception of WM_COMMAND messages, which we shall come to in a moment. Examples of Windows messages are WM_PAINT, which indicates that you need to redraw the client area of a window, and WM_LBUTTONUP, which signals that the left mouse button has been released. |
| Control notification messages | These are WM_COMMAND messages sent from controls (such as a list box) to the window that created the control, or from a child window to a parent window. Parameters associated with a WM_COMMAND message enable messages from the controls in your application to be differentiated. |
| Command messages | These are also WM_COMMAND messages that originate from the user interface elements, such as menu items and toolbar buttons. MFC defines unique identifiers for standard menu and toolbar command messages. |