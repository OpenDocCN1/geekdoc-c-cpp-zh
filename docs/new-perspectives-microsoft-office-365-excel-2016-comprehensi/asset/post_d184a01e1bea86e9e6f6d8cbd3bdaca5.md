
## Creating an Error Alert Style and Message

An error alert determines what happens after a user tries to make an invalid entry in a cell that has a validation rule defined. The three error alert styles are Stop, Warning, and Information. The Stop alert prevents the entry from being stored in the cell. The Warning alert prevents the entry from being stored in the cell unless the user overrides the rejection and decides to continue using the data. The Information alert accepts the data value entered and allows the user to choose to cancel the data entry.

Stephen wants to display an error alert if a volunteer enters data that violates the validation rule. Although the registration date is usually equal to the current date, a user might forget to enter the date. To account for this possibility, Stephen wants to create a Warning error alert that appears when a user does not enter a registration date or enters a date prior to 1/1/2017. The user can then verify the date entered. If the entry is correct, the user can accept the entry. If the entry is incorrect, the user can reenter the correct date. You'll create the Warning error alert for the Registration Date cell.

**TIP**
You can change between showing and hiding the input and error alert messages as needed for new and experienced users.

- To create the Warning error alert for the Registration Date cell:
  1. Make sure cell B3 is still the active cell and the Data Validation dialog box is still open.
  2. In the Data Validation dialog box, click the Error Alert tab. You use this tab to select the type of error alert and enter the message you want to appear.
  3. Make sure that the Show error alert after invalid data is entered check box is selected. If unchecked, the error alert won't appear when an invalid value is entered in the cell.
  4. Click the Style arrow, and then click Warning. This style allows the user to accept the invalid value, return to the cell and reenter a valid value, or cancel the data entry and restore the previous value to the cell.
  5. Click in the Title box, and then type Invalid Registration Date. This text will appear as the title of the error alert box.
  6. Press the Tab key to move the insertion point to the Error message box, and then type Enter a Registration Date after 1/1/2017. If the date you entered is correct, click Yes. If it is incorrect, click No. If you are not sure, click Cancel. See Figure 7-17.

### Figure 7-17 Error Alert tab in the Data Validation dialog box

![](img/bfb362756a85d7209eea121a5a434438_444_0.png)

- 7. Click the OK button. The Data Validation dialog box closes.

## Creating an Input Message

One way to reduce the chance of a data-entry error is to display an input message when a user makes the cell active. An input message provides additional information about the type of data allowed for that cell. Input messages appear as ScreenTips next to the cell when the cell is selected. You can add an input message to a cell even if you don’t set up a rule to validate the data in that cell.

Stephen wants volunteers to see that they must enter a value for the Youth Name in cell B4. An input message will minimize the chance of a volunteer skipping this cell, so you will create an input message for cell B4.

### To create an input message for the Youth Name cell:

- 1. Select cell B4. You will create an input message for this cell.
- 2. On the Data tab, in the Data Tools group, click the Data Validation button. The Data Validation dialog box opens.
- 3. Click the Input Message tab. You enter the input message title and text on this tab.
- 4. Verify that the Show input message when cell is selected check box contains a checkmark. If you uncheck this option, you cannot enter a new input message, and any existing input message will not be displayed when the selected cell becomes active.
- 5. Click in the Title box, and then type Youth Name. This title will appear in bold at the top of the ScreenTip above the text of the input message.
- 6. Press the Tab key to move the insertion point to the Input message box, and then type Enter the youth’s first and last name. See Figure 7-18.

TIP
The maximum number of characters allowed in the Title box is 32.

### Figure 7-18 Input Message tab in the Data Validation dialog box

![](img/bfb362756a85d7209eea121a5a434438_445_0.png)

- 7. Click the OK button. The Data Validation dialog box closes. The input message appears in a ScreenTip because the cell is active. See Figure 7-19.

### Figure 7-19 Input message for the Youth Name cell

![](img/bfb362756a85d7209eea121a5a434438_446_0.png)

input message appears when the cell is selected

## Creating a List Validation Rule

You can use the data validation feature to restrict a cell to accept only entries that are on a list you create. You can create the list of valid entries in the Data Validation dialog box, or you can create a list of valid entries in a single column or row. Once you create a list validation rule for a cell, a list box with the possible values appears when the user selects the cell.

Stephen wants you to use list validation rules for the Activity, Grade, and Shirt Size cells to ensure that users select a valid entry. The Activity has four possible values—First Friday, Kids Game Night, Kids in the Kitchen, and Modern Manners. You will create a validation rule so that users can select a valid entry. You will also create an input message for the cell.

- **To create a validation rule and an input message for the Activity cell:**
  1. Select cell B5. You will create a list validation rule for this cell.
  2. On the Data tab, in the Data Tools group, click the Data Validation button to open the Data Validation dialog box, and then click the Settings tab.
  3. Click the Allow arrow, and then click List. The dialog box expands to display the Source box. You can enter values separated by commas directly in the Source box, or you can select a range of valid entries in the worksheet.
  4. Next to the Source box, click the Collapse button so you can see the entire worksheet.
  5. Select the range D4:D7, which contains the four valid entry values, and then click the Expand button. The Data Validation dialog box returns to its full size, and =$D$4:$D$7 appears in the Source box. See Figure 7-20.

### Figure 7-20 Activity List validation rule settings

![](img/bfb362756a85d7209eea121a5a434438_447_0.png)

type of data validation

range that contains the entry values

Next, you’ll create an input message and an error alert.

- 6. Click the **Input Message** tab, click in the **Title** box, and then type **Activity** to enter the title of the input message.
- 7. Click in the **Input message** box, and then type **Click the arrow to select the Activity.** to enter the text of the input message.
- 8. Click the **Error Alert** tab, and then make sure that **Stop** appears in the Style box. You want to prevent a user from entering a value that is not included in the list of values you specified.
- 9. In the Title text box, type **Invalid Activity** to enter the title of the error alert.
- 10. In the Error message box, type **An Invalid Activity has been entered. Click Cancel, and then use the arrow to select a valid Activity.** as the error message. See Figure 7-21.

### Figure 7-21 Stop error alert for the Activity cell

![](img/bfb362756a85d7209eea121a5a434438_447_1.png)

Stop error alert prevents user from entering invalid values

title of the error alert

text of the error message

- 11. Click the OK button. The Data Validation dialog box closes, an arrow appears to the right of cell B5, and the input message appears in a ScreenTip.
- 12. Click the arrow button to the right of cell B5 to view the list of valid Activity entries. See Figure 7-22.

### Figure 7-22 List of valid activity entries

![](img/bfb362756a85d7209eea121a5a434438_448_0.png)

- 13. Press the Esc key to close the list.

Next, Stephen wants you to enter a list validation rule for cells B6 and B7, which specify the participant's Grade (G3, G4, G5, or G6) and Shirt Size (XS, S, M, L, or XL), respectively. Both rules will include an error alert.

### To create list validation rules for the Grade and Shirt Size cells:

- 1. Select cell B6. You will create a list validation rule for the Grade cell.
- 2. On the Data tab, in the Data Tools group, click the Data Validation button. The Data Validation dialog box opens.
- 3. Click the Settings tab, select List in the Allow box, click the Source box, and then select the range E4:E7. This range contains the four values you want to allow users to select for Grade.
- 4. Click the Input Message tab, type Grade in the Title box, and then type Click the arrow to select the Grade. in the Input message box.
- 5. Click the Error Alert tab, verify that Stop appears in the Style box, type Invalid Grade in the Title box, and then type An invalid Grade has been entered. Click Cancel, and then use the arrow to select the Grade. in the Error message box.
- 6. Click the OK button. The dialog box closes, an arrow button appears to the right of cell B6, and the input message appears in a ScreenTip.
- 7. Select cell B7 so you can create the validation rule for the Shirt Size cell.
