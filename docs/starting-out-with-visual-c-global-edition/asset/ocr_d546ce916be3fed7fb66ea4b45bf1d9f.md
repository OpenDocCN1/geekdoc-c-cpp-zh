| Control Name | Control Type | Property Settings |
| :--- | :--- | :--- |
| milesPromptLabel | Label | Text: Enter the number of miles driven: |
| gasPromptLabel | Label | Text: Enter the gallons of gas used: |
| outputDescriptionLabel | Label | Text: Your car's MPG: |
| milesTextBox | TextBox | No properties changed |
| gallonsTextBox | TextBox | No properties changed |
| mpgLabel | Label | AutoSize: False
BorderStyle: FixedSingle
Text: (The contents of the Text property have been erased.)
TextAlign: MiddleCenter |
| calculateButton | Button | Text: Calculate MPG |
| exitButton | Button | Text: Exit |

Line 24: This statement declares a double variable named mpg. This variable is used to hold the MPG, which will be calculated.
Line 28: This statement converts the milesTextBox control's Text property to a double and assigns the result to the miles variable.
Line 32: This statement converts the gallonsTextBox control's Text property to a double and assigns the result to the gallons variable.
Line 35: This statement calculates MPG. It divides the miles variable by the gallons variable and assigns the result to the mpg variable.
Line 38: This statement converts the mpg variable to a string and assigns the result to the mpgLabel control's Text property. This causes the value of the mpg variable to be displayed in the mpgLabel control.

+   Step 4: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 43–44 in Program 3-2.

+   Step 5: Save the project. Then, press the key on the keyboard or click the Start Debugging button on the toolbar to compile and run the application. Test the application by entering values into the TextBoxes and clicking the Calculate MPG button. The MPG should be displayed, similar to Figure 3-18. Click the Exit button and the form should close.

# Figure 3-18 The Fuel Economy application

![](bbox=[0.42, 0.77, 0.7, 0.94])