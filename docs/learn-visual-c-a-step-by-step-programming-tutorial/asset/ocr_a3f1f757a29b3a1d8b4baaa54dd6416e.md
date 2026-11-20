The specified default button is relative to the displayed buttons, left to right. So, if you have Yes, No and Cancel buttons displayed and the second button is selected as default, the No button will have focus (be default).

When you invoke the Show method of the MessageBox object, the method returns a value from the DialogResult constants. The available members are:

| Member | Description |
| :--- | :--- |
| Abort | The Abort button was selected |
| Cancel | The Cancel button was selected |
| Ignore | The Ignore button was selected |
| No | The No button was selected |
| OK | The OK button was selected |
| Retry | The Retry button was selected |
| Yes | The Yes button was selected |

MessageBox Example: This little code snippet (the first line is very long): if (MessageBox.Show("This is an example of a message box", "Message Box Example", MessageBoxButtons.OKCancel, MessageBoxIcon.Information, MessageBoxDefaultButton.Button1) == DialogResult.OK) {

```
// everything is OK
}
else
{
    // cancel was pressed
}
```

displays this message box:

![](bbox=[0.32, 0.64, 0.68, 0.8])

Of course, you would need to add code for the different tasks depending on whether OK or Cancel is clicked by the user.

Another MessageBox Example: Many times, you just want to display a quick message to the user with no need for feedback (just an OK button). This code does the job: MessageBox.Show("Quick message for you.", "Hey You!"); The resulting message box: