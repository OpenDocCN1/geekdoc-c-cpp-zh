# Figure 4-33 The Color Theme form

![](bbox=[0.443, 0.126, 0.686, 0.335])

# Table 4-9 Control property settings

| Control Name | Control Type | Property Settings |
| :--- | :--- | :--- |
| promptLabel | Label | Text: Select a city and I will give you the time zone. |
| cityListBox | ListBox | Items: Denver Honolulu Minneapolis New York San Francisco |
| outputDescriptionLabel | Label | Text: Time Zone: |
| timeZoneLabel | Label | AutoSize: False BorderStyle: FixedSingle Text: (The contents of the Text property have been erased.) TextAlign: MiddleCenter |
| okButton | Button | Text: OK |
| exitButton | Button | Text: Exit |

Step 3: Once you have set up the form with its controls, you can create the Click event handlers for the Button controls. At the end of this tutorial, Program 4-6 shows the completed code for the form. You will be instructed to refer to Program 4-6 as you write the event handlers.

In the Designer, double-click the okButton control. This opens the code editor, and you see an empty event handler named okButton_Click. Complete the okButton_Click event handler by typing the code shown in lines 22–53 in Program 4-6. Let's take a closer look at the code:

Line 22: This line declares a string variable named city. It is used to hold the name of the city that the user selects from the ListBox.

Line 24: This If statement determines whether the user has selected an item in the cityListBox control. If an item is selected, the control's SelectedIndex property is set to the item's index (a value of 0 or greater), and the program