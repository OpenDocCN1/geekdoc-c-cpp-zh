+   8. Click the **Form1.cs[Design]** tab at the top of the Designer screen to view the Bailey's Bed and Breakfast Form. Double-click the **BelleAire Suite CheckBox**. The program code (the method shell for the default event of a CheckBox) appears in the IDE main window. Within the belleAireCheckBox_CheckedChanged() method, add an if statement that determines whether the BelleAire CheckBox is checked. If it is checked, create a new instance of BelleAireForm and display it.

```
private void belleAireCheckBox_CheckedChanged(object sender,
EventArgs e)
{
    if (belleAireCheckBox.Checked)
    {
        BelleAireForm belleAireForm = new BelleAireForm();
        belleAireForm.ShowDialog();
    }
}
```

When a new Frame (or other Windows class) is instantiated, it is not visible by default. ShowDialog() shows the window and disables all other windows in the application. The user must dismiss the new Frame before proceeding. A secondary window that takes control of a program is a **modal window**; the user must deal with this window before proceeding.

+   9. Save and then execute the program by selecting **Debug** from the main menu, then **Start Without Debugging**. The main Bed and Breakfast Form appears. Click the **BelleAire Suite CheckBox**. The BelleAire Form appears. Dismiss the Form. Click the **Lincoln Room CheckBox**. Nothing happens because you have not yet written event code for this CheckBox. When you uncheck and then check the **BelleAire Suite CheckBox** again, the BelleAire Form reappears. Dismiss the BelleAire Form.

+   10. When you dismiss the BelleAire Form, the BelleAire CheckBox remains checked. To see it appear as unchecked after its Form is dismissed, dismiss the program's main form (Bailey's Bed and Breakfast) and add a third statement within the if block in the CheckedChanged() message as follows: