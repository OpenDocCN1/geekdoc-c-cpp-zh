# Presenting Lists of Options

UIActionSheet instances create simple iOS menus. On the iPhone and iPod touch, they slide choices—basically a list of buttons representing possible actions—onto the screen and wait for the user to respond. On the iPad, they appear in popovers and do not display Cancel buttons. Instead, users cancel actions by tapping outside the popovers.

Action sheets are different from alerts, although both classes derive from the same origins. They were split into separate classes early in iPhone history. Alerts stand apart from the interface and are better used for demanding attention. Menus slide into a view and better integrate with ongoing application work. Cocoa Touch supplies five ways to present menus:

+   * showInView:—On the iPhone and iPod touch, this method slides the menu up from the bottom of the view. On the iPad, the action sheet is centered in the middle of the screen.
+   * showFromToolbar: and showFromTabBar:—For the iPhone and iPod touch, when you’re working with toolbars, tab bars, or any other kinds of bars that provide those horizontally grouped buttons that you see at the bottom of many applications, these methods align the menu with the top of the bar and slide it out exactly where it should be. On the iPad, the action sheet is centered in the middle of the screen.
+   * showFromBarButtonItem:animated:—On the iPad, this method presents the action sheet as a popover from the specified bar button.
+   * showFromRect:inView:animated:—This method shows the action sheet originating from the rectangle you specify in the coordinates of the view you specify.

# Note

Do not use showInView with tabbed child view controllers. The action sheet appears properly, but the lower part with the Cancel button becomes unresponsive.

The following snippet shows how to initialize and present a simple UIActionSheet instance. Its initialization method introduces a concept that is missing from UIAlertView: the Destructive button. Colored in red, a Destructive button indicates an action from which there is no return, such as permanently deleting a file (see Figure 3-3). Its bright red color warns the user about the choice. Use this option sparingly.