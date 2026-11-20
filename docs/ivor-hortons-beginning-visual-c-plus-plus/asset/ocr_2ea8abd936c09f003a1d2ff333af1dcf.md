Because the index value for the entry selected from the list is zero-based, you must decrement the current scale value by one when setting the value in the `CScaleDialog` object. You also need to add one to the value obtained from the dialog to get the actual scale value to be stored in the view. The code to display this value in the view's status bar is exactly as before. The rest of the code to handle scale factors is already complete and requires no changes. After you've added back the `#include` directive for `ScaleDialog.h`, you can build and execute this version of Sketcher to see the list box in action.

# USING AN EDIT BOX CONTROL

You could use an edit box control to add annotations to a sketch in Sketcher. You'll need a new element type, `CText`, that corresponds to a text string, and an extra menu item to set a `TEXT` mode for creating elements. Because a text element needs only one reference point, you can create it in the `OnLButtonDown()` handler in the view class. You'll also need a new item in the Element menu to set `TEXT` mode. You'll add this text capability to Sketcher in the following sequence:

+   1. Create a dialog resource and its associated class with an edit box control for input.
+   2. Add the new menu item.
+   3. Add the code to open the dialog for creating an element.
+   4. Add the support for a `CText` class.

# Creating an Edit Box Resource

Create a new dialog resource in Resource View by right-clicking the Dialog folder and selecting Insert Dialog from the pop-up. Change the ID for the new dialog to `IDD_TEXT_DLG`, and the caption text to `Enter Text`.

To add an edit box, select the edit control icon from the list of controls and then click the position in the dialog where you want to place it. You can adjust the size of the edit control by dragging its borders, and you can alter its position in the dialog by dragging the whole thing around. You can display the properties for the edit box by right-clicking and selecting Properties from the pop-up. You could first change its ID to `IDC_EDIT_TEXT`, as shown in Figure 18-16.

Some of the properties for this control are of interest at this point. First, select the `Multiline` property. Setting the value for this as `True` creates a multiline edit box in which the text you enter can span more than one line. This enables you to enter a long line of text that will still remain visible in its entirety in the edit box. The `Align text` property determines

![](bbox=[0.53, 0.57, 0.88, 0.9])

FIGURE 18-16