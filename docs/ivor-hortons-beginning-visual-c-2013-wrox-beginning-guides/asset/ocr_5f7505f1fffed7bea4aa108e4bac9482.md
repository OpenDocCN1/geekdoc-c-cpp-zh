The first argument to the TrackPopupMenu() function consists of two flags ORed together. One flag specifies how the pop-up menu should be positioned and can be any of the following values:

+   TPM_CENTERALIGN centers the pop-up horizontally relative to the x-coordinate supplied as the second argument to the function.

+   TPM_LEFTALIGN positions the pop-up so that the left side of the menu is aligned with the x-coordinate supplied as the second argument to the function.

+   TPM_RIGHTALIGN positions the pop-up so that the right side of the menu is aligned with the x-coordinate supplied as the second argument to the function.

This is just a selection of the options. There are more options available which you can find in the documentation.

The other flag specifies the mouse button and can be either of the following values:

+   TPM_LEFTBUTTON specifies that the pop-up only tracks the left mouse button.

+   TPM_RIGHTBUTTON specifies that the pop-up tracks either the left or the right mouse button.

The next two arguments to TrackPopupMenu() specify the x- and y-coordinates of the context menu in screen coordinates. The y-coordinate determines the position of the top of the menu. The fourth argument specifies the window that owns the menu and that should receive all WM_COMMAND messages from the menu.

Now you can add the handler for the item in the context menu for moving elements. Return to the Resource View and double-click on IDR_CONTEXT MENU. Right-click the Move menu item and then select Add Event Handler from the menu. It's a COMMAND handler and you create it in the CSketchView class. Click the Add and Edit button to create the handler function. You can follow the same procedure to create the handler for the Delete menu item.

# Checking Context Menu Items

You don't have to do anything for COMMAND events for the no element menu items, as you already have handlers for them in the document class. These will automatically take care of the messages from the pop-up items. However, the menu items are in a separate resource, and the menu items will not get checked to reflect the currently selected element type and color. You can fix this in the OnContextMenu() handler, before the context menu is displayed.

The Cmenu class has a CCheckMenuItem() member that checks a menu item. This function checks or unchecks any item in a menu. The first argument selects which item in the menu is to be checked or unchecked; the second argument is a combination of two flags, one of which determines how the first argument specifies which item is to be checked, and the other specifies whether the menu item is to be checked or unchecked. Because each flag is a single bit in a UINT value, you combine the two using the bitwise OR. The second argument can contain the flag MF_BYCOMMAND if the first parameter is a menu ID or it can contain the flag MF_BYPOSITION which implies the first argument is an index. You can use the former because you know the element IDs. If the second argument