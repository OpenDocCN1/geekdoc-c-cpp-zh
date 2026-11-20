| MESSAGE CATEGORY | DESCRIPTION |
|---|---|
| Control notification messages | These are WM_COMMAND messages sent from controls (such as a list box) to the window that created the control or from a child window to a parent window. Parameters associated with a WM_COMMAND message enable messages from the controls in your application to be differentiated. |
| Command messages | These are WM_COMMAND messages that originate from user interface elements such as menu items and toolbar buttons. MFC defines unique identifiers for standard menu and toolbar command messages. |

You'll be writing handlers for standard Windows messages in the first category in the next chapter. The messages in the second category are a group of WM_COMMAND messages that you'll see in Chapter 16 when you work with dialogs. You'll deal with command messages originating from menus and toolbars in this chapter. In addition to the message IDs defined by the MFC for standard menus and toolbars, you can define your own message IDs for menus and toolbar buttons that you create. If you don't supply IDs for these, MFC generates IDs based on the menu text.

# Handling Messages in Your Program

You can't put message handlers anywhere you like. The classes where you can implement a handler depend on the kind of message. The first two categories in the previous section — standard Windows messages and control notification messages — are always handled by objects of classes that are ultimately derived from CWnd. Frame window classes and view classes, for example, have CWnd as an indirect base class, so they can handle Windows messages and control notification messages. Application classes, document classes, and document template classes are not derived from CWnd, so they can't handle these messages.

Using the Properties window for a class to add a handler solves the problem of remembering where to place handlers, because it only offers you the IDs allowed for the class. For example, you won't be offered any of the WM_ messages in the Properties window for the CSketchDoc class.

The CWnd class provides default message handling for standard Windows messages. If your class doesn't include a handler for one of these, it will be processed by the default handler in CWnd. If you do provide a handler sometimes still need to call the base class handler from your handler to ensure that the message is processed properly. When you're creating your own handler through the Properties window for a class, a skeleton implementation is provided that includes a call to the base handler where necessary.

You have much more flexibility with handling command messages than you have with standard Windows messages. You can put handlers for command messages in the application class, the document and document template classes, and in the window and view classes. So what happens when a command message is sent to your application, bearing in mind that there are a lot of options as to where it is handled?