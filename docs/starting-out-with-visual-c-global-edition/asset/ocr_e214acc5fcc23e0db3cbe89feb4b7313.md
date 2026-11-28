# Figure 3-26 The Test Average form

![](bbox=[0.246, 0.115, 0.735, 0.335])

# Table 3-14 Control property settings

| Control Name | Control Type | Property Settings |
| :--- | :--- | :--- |
| test1PromptLabel | Label | Text: Test 1: |
| test2PromptLabel | Label | Text: Test 2: |
| test3PromptLabel | Label | Text: Test 3: |
| outputDescriptionLabel | Label | Text: Average Test Score: |
| test1TextBox | TextBox | No properties changed |
| test2TextBox | TextBox | No properties changed |
| test3TextBox | TextBox | No properties changed |
| averageLabel | Label | AutoSize: False<br>BorderStyle: FixedSingle<br>Text: (The contents of the Text property have been erased.)<br>TextAlign: MiddleCenter |
| calculateButton | Button | Text: Calculate Sale Price |
| clearButton | Button | Text: Clear |
| exitButton | Button | Text: Exit |

# Step 3:

Once you have set up the form with its controls, you can create the Click event handlers for the Button controls. At the end of this tutorial, Program 3-4 shows the completed code for the form. You will be instructed to refer to Program 3-4 as you write the event handlers. (Remember, the line numbers that are shown in Program 3-4 are not part of the program. They are shown for reference only.)

In the Designer, double-click the calculateButton control. This will open the code editor, and you will see an empty event handler named calculateButton_Click. Complete the calculateButton_Click event handler by typing the code shown in lines 22–45 in Program 3-4. Let’s take a closer look at the code:

Line 22: This is the beginning of a try-catch statement. The try block appears in lines 24–39, and the catch block appears in lines 43–44.

Lines 24–27: These statements declare the following double variables: test1, test2, test3, and average. The variables will hold the three test scores and the average test score.