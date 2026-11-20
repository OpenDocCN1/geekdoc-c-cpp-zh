# Savings Account – Setting Tabs

+   1. We will modify our savings account example so it has orderly Tab sequencing. We want the focus to start in the text box requesting Monthly Deposit. Next in sequence will be the text boxes for Interest and Number of Months. We will delete the Tab stop for the Final Deposit box, since we can't type a number there. Next the focus should move to the Calculate button (when this button has focus, if you press <Enter> on the keyboard, it is the same as if you clicked on the button). We'll finally delete the tab stop for the Exit key to avoid accidental stopping of the program.

+   2. Open Example 2-1. Add these two property changes: txtFinal Text Box control:
+   TabStop False
+   btnExit Button control:
+   TabStop False

+   3. Select the form and view the Tab Order. Set the values similar to those shown:

![](bbox=[0.04, 0.41, 0.4, 0.62])

+   4. Now run the project and notice the nicer orderly flow as the Tab key is pressed. Save the project (Example 2-2 folder in the LearnVCS\VCS Code\Class 2 folder).