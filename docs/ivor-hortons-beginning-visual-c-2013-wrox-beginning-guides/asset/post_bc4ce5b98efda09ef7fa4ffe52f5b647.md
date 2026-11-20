
base and therefore always includes the DECLARE_MESSAGE_MAP() macro. All the other application classes in Sketcher are ultimately derived from CCmdTarget too, so they all can handle messages.

When you add your own members directly to a class, it’s best to leave the DECLARE_MESSAGE_MAP() macro as the last line in the class definition. If you do add members after DECLARE_MESSAGE_MAP(), you’ll need to include an access specifier for them: public, protected, or private.

## Message Handler Definitions

A class definition that includes the DECLARE_MESSAGE_MAP() macro will have the BEGIN_MESSAGE_MAP() and END_MESSAGE_MAP() macros in its .cpp file. If you look in Sketcher.cpp, you’ll see the following code as part of the implementation of CSketchApp:

```
BEGIN_MESSAGE_MAP(CSketchApp, CWinApp)
ON_COMMAND(ID_APP_ABOUT, &CSketchApp::OnAppAbout)
// Standard file based document commands
ON_COMMAND(ID_FILE_NEW, &CWinApp::OnFileNew)
ON_COMMAND(ID_FILE_OPEN, &CWinApp::OnFileOpen)
// Standard print setup command
ON_COMMAND(ID_FILE_PRINT_SETUP, &CWinApp::OnFilePrintSetup)
END_MESSAGE_MAP()
```

This is a message map. The BEGIN_MESSAGE_MAP() and END_MESSAGE_MAP() macros define its boundaries, and each message handler in the class appears between these macros. These message handlers are all dealing with the same type of message, WM_COMMAND messages. These are called command messages. A command message is generated when the user selects a menu option or enters an accelerator key. (There’s another kind of WM_COMMAND message called a control notification message, which provides information about the activity of a control.)

The message map identifies the menu item or key press that will cause a handler to be called by an identifier (ID) that’s included in the message handler macro. There are four ON_COMMAND macros in the preceding code, one for each of the command messages to be handled by the CSketchApp object. The first argument to an ON_COMMAND macro is an ID identifying a particular command source, and the macro ties the address of a function (i.e., a pointer to a function) to commands originating from the source specified by the ID. Thus, when a command message corresponding to the identifier ID_APP_ABOUT is received, the OnAppAbout() function is called. Similarly, for a command message corresponding to the ID_FILE_NEW identifier, OnFileNew() is called. This handler is inherited from the base class, CWinApp, as are the two remaining handlers.

The BEGIN_MESSAGE_MAP() macro has two arguments. The first identifies the class name for which the message map is defined, and the second identifies the base class that will be searched for a message handler when a handler isn’t found in the class that defined the message map.

Command IDs for messages from standard menu items and toolbar buttons such as ID_APP_ABOUT are defined in the MFC. The ID_prefix identifies a command as associated with a menu item or a toolbar button, as you’ll see when I discuss resources later. For example, ID_FILE_NEW is the ID that corresponds to the selection of the File ➤ New menu item, and ID_APP_ABOUT corresponds to Help ➤ About.

The WM_ prefix for message IDs stands for “Windows message.” There are many other identifiers for Windows messages and these are defined in winuser.h along with a lot of other stuff. This header is included in Windows.h. If you want to look at the message IDs, you’ll find winuser.h in the C:\Program Files (x86)\Windows Kits\8.1\Include\um folder.

NOTE There’s a shortcut for viewing any .h file that appears in an #include directive in the editor window — you can right-click the name and select Open Document “Filename.h” from the menu. This works with standard library header files as well as those you have created.

Windows messages often have additional data values that refine the identification of a particular message specified by a given ID. The WM_COMMAND message, for instance, is sent to a range of commands, including those originating from the selection of a menu item or a toolbar button.

![](img/a15a882028969bf2beb78a417e3d0eec_679_0.png)

FIGURE 13-1

When you are adding message handlers manually, you should not map a message (or, in the case of command messages, a command ID) to more than one message handler. If you do, it won’t break anything, but the second message handler is never called. Normally, you add message handlers through the Properties window for a class, and in this case you will not be able to map a message to more than one handler. To see the Properties view for a class such as CSketchApp, right-click its name in Class View and select Properties from the menu. You add a message handler by selecting the Messages button at the top of the Properties window that is displayed (see Figure 13-1). To determine which button is the Messages button, simply hover the cursor over each button until the tooltip displays.

Clicking the Messages button brings up a list of message IDs; however, before I go into what you do next, I’ll explain a little more about the types of messages you may be handling.

## Message Categories

Many Windows messages are identified by an ID with the prefix WM_. There are many categories, and the category to which a message belongs determines how it is handled. The categories of Windows messages that your program may be dealing with include:

| MESSAGE CATEGORY | DESCRIPTION |
|---|---|
| Standard Windows messages | These are Windows messages that begin with the WM_ prefix other than WM_COMMAND messages. Examples of these messages are WM_PAINT, which indicates that you need to redraw the client area of a window, and WM_BUTTONUP, which signals that the left mouse button has been released. |
| Control notification messages | These are WM_COMMAND messages sent from controls (such as a list box) to the window that created the control or from a child window to a parent window. Parameters associated with a WM_COMMAND message enable messages from the controls in your application to be differentiated. |
| Command messages | These are WM_COMMAND messages that originate from user interface elements such as menu items and toolbar buttons. MFC defines unique identifiers for standard menu and toolbar command messages. |

You'll be writing handlers for standard Windows messages in the first category in the next chapter. The messages in the second category are a group of WM_COMMAND messages that you'll see in Chapter 16 when you work with dialogs. You'll deal with command messages originating from menus and toolbars in this chapter. In addition to the message IDs defined by the MFC for standard menus and toolbars, you can define your own message IDs for menus and toolbar buttons that you create. If you don't supply IDs for these, MFC generates IDs based on the menu text.

## Handling Messages in Your Program

You can't put message handlers anywhere you like. The classes where you can implement a handler depend on the kind of message. The first two categories in the previous section — standard Windows messages and control notification messages — are always handled by objects of classes that are ultimately derived from CWnd. Frame window classes and view classes, for example, have CWnd as an indirect base class, so they can handle Windows messages and control notification messages. Application classes, document classes, and document template classes are not derived from CWnd, so they can't handle these messages.

Using the Properties window for a class to add a handler solves the problem of remembering where to place handlers, because it only offers you the IDs allowed for the class. For example, you won't be offered any of the WM_ messages in the Properties window for the CSketchDoc class.

The CWnd class provides default message handling for standard Windows messages. If your class doesn't include a handler for one of these, it will be processed by the default handler in CWnd. If you do provide a handler, you sometimes still need to call the base class handler from your handler to ensure that the message is processed properly. When you're creating your own handler through the Properties window for a class, a skeleton implementation is provided that includes a call to the base handler where necessary.

You have much more flexibility with handling command messages than you have with standard Windows messages. You can put handlers for command messages in the application class, the document and document template classes, and in the window and view classes. So what happens when a command message is sent to your application, bearing in mind that there are a lot of options as to where it is handled?
