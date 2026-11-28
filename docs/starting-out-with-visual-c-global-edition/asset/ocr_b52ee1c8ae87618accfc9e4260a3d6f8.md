Line 30: This statement converts the test1TextBox control's Text property to a double and assigns the result to the test1 variable.
Line 31: This statement converts the test2TextBox control's Text property to a double and assigns the result to the test2 variable.
Line 32: This statement converts the test3TextBox control's Text property to a double and assigns the result to the test3 variable.
Line 35: This statement calculates the average of the test1, test2, and test3 variables and assigns the result to the average variable.
Line 39: This statement converts the average variable to a string and assigns the result to the averageLabel control's Text property. Notice that the "n1" format string is passed as an argument to the ToString method. This causes the number to be rounded to one decimal point.

Step 4: Switch your view back to the Designer and double-click the clearButton control. In the code editor you will see an empty event handler named clearButton_Click. Complete the clearButton_Click event handler by typing the code shown in lines 50–54 in Program 3-4.
Lines 51–53: Each of these statements assigns an empty string ("") to the Text property of one of the TextBox controls. When these statements have finished executing, the TextBox controls appear empty.
Line 54: This statement assigns an empty string ("") to the averageLabel control's Text property. After the statement has executed, the label appears empty.

Step 5: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 59–60 in Program 3-4.

Step 6: Save the project. Then, press the key on the keyboard or click the Start Debugging button on the toolbar to compile and run the application.
First, test the application by entering valid numeric values into the TextBoxes and clicking the Calculate Average button. A test average should be displayed, similar to the image shown on the left in Figure 3-27.

# Figure 3-27 The Test Average application

![](bbox=[0.21, 0.68, 0.8, 0.92])