When the first shaded statement in Figure 10-5 executes, the first MessageBox in Figure 10-6 appears and a sound is played. The user hears the sound only if the user's system has speakers and they are turned on. This sound calls the user's attention to the MessageBox. No caption appears in the first MessageBox—just the message “This is the message!”. A Close button is available in the upper-right corner. A MessageBox is a modal dialog box, which means that the program cannot progress until the user dismisses the box. (When you dismiss a component, you get rid of it, frequently by pressing its Close button, but in some cases by making some other selection.) When the user clicks OK or Close, the program proceeds; in this case, the second MessageBox appears.

The second shaded statement in Figure 10-5 creates a MessageBox to which a caption is added. In the second box in Figure 10-6, the message is updated with the new value of count , and the count is displayed in the caption. This MessageBox is automatically wider than the first one to accommodate the title bar caption.

OK and Cancel buttons are added in the third MessageBox. The OK button has a darker outline than the Cancel button, which means that the OK button has focus. When a button has focus , not only is the user's attention drawn to it visually, but if the user presses the Enter key, the action associated with the button executes, just as it would if the user clicked the button. If you press the Tab key or use the right and left arrow keys on your keyboard, you can change the focus from one button to the other. In this example, whether a user dismisses the third MessageBox by pressing the Enter key, closing the box, or clicking one of the two buttons, the fourth MessageBox appears.

The fourth MessageBox contains Retry and Cancel buttons and the Warning icon—an exclamation point in a triangle. The Warning icon might come with a different sound than a box without a warning. Because you normally would use the Warning icon in a “dangerous” situation, the sound is intended to get the user's attention. For example, you might use the Warning icon if a user leaves a required field blank on an order form or enters a phone number with too few or too many digits.

The last MessageBox includes an Information icon and three buttons. When this box appears, the button on the far right has focus because MessageBoxDefaultButton.Button3 was used as an argument to the MessageBox . Show ( ) method.

+   >>> TWO TRUTHS AND A LIE: CREATING A MessageBox
+   
+   1. You create a new instance of the MessageBox class using the keyword new and the MessageBox constructor.
+   2. A MessageBox is a modal dialog box, which means a user must dismiss the box before the program continues.
+   3. When a button has focus and the user presses the Enter key, the action associated with the button executes.
+   
+   The false statement is #1. You cannot create a new instance of the MessageBox class because its constructor is not public. Instead, you use the static class methods Show() to display a MessageBox.