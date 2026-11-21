
add buttons and an icon. Table 10-1 summarizes the features of six of the 12 versions of the MessageBox.Show() method. (The other six versions correspond to the table entries, with the addition of naming a component in front of which you want the MessageBox to display.) When you use any version of the Show() method, you must provide values in the correct order for each argument listed in the table.

| Argument to MessageBox.Show() | Explanation |
| :--- | :--- |
| string | Displays a message box with the specified text |
| string, string | Displays a message box with the specified text and caption |
| string, string, MessageBoxButtons | Displays a message box with specified text, caption, and buttons |
| string, string, MessageBoxButtons, MessageBoxIcon | Displays a message box with specified text, caption, buttons, and icon |
| string, string, MessageBoxButtons, MessageBoxIcon, MessageBoxDefaultButton | Displays a message box with the specified text, caption, buttons, icon, and default button |
| string, string, MessageBoxButtons, MessageBoxIcon, MessageBoxDefaultButton, MessageBoxOptions | Displays a message box with the specified text, caption, buttons, icon, default button, and options |

Table 10-1 Arguments used with the MessageBox.Show() method

For example, the program in Figure 10-3 uses two string arguments with the MessageBox.Show() method. Figure 10-4 shows the execution; notice that the second string argument passed to the Show() method in the program appears in the title bar of the MessageBox.

```
using System;
using System.Windows.Forms;
public class MessageBox2
{
    public static void Main()
    {
        MessageBox.Show("Hello!", "MessageBox2");
    }
}
```

Figure 10-3 Using two string parameters with MessageBox.Show()

![](img/eb7f478c8faf5839c481ed4df6f56c8b_446_0.png)

Figure 10-4 Output of MessageBox2 program

Besides string parameters, the MessageBox.Show() method can also accept MessageBoxButtons, MessageBoxIcon, MessageBoxDefaultButton, and MessageBoxOptions parameters. Tables 10-2 through 10-5 describe all of the possible values for each of the arguments you can send to MessageBox.Show(). Using different combinations of these arguments provides you with a wide variety of appearances for your MessageBox objects.

> The MessageBoxOptions values are not used frequently. They are listed in Table 10-5 but are not used in this chapter.

| Member Name | Description |
| :--- | :--- |
| AbortRetryIgnore | The message box contains Abort, Retry, and Ignore buttons |
| OK | The message box contains an OK button |
| OKCancel | The message box contains OK and Cancel buttons |
| RetryCancel | The message box contains Retry and Cancel buttons |
| YesNo | The message box contains Yes and No buttons |
| YesNoCancel | The message box contains Yes, No, and Cancel buttons |

Table 10-2 MessageBoxButtons values

NOTE The description of each MessageBoxIcon value contains a typical representation of the symbol. The actual graphic displayed depends on the operating system in which the program is running.

| Member Name | Description |
| :--- | :--- |
| Asterisk | The message box contains a lowercase letter i in a circle (the result is the same as Information) |
| Error | The message box contains a white X in a circle with a red background |
| Exclamation | The message box contains an exclamation point in a triangle with a yellow background (the result is the same as Warning) |
| Hand | The message box contains a white X in a circle with a red background (the result is the same as Stop) |
| Information | The message box contains a lowercase letter i in a circle |
| None | The message box contains no symbols |
| Question | The message box contains a question mark in a circle |
| Stop | The message box contains a white X in a circle with a red background |
| Warning | The message box contains an exclamation point in a triangle with a yellow background |

Table 10-3 MessageBoxIcon values

| Member Name | Description |
| :--- | :--- |
| Button1 | The first button on the message box is the default button |
| Button2 | The second button on the message box is the default button |
| Button3 | The third button on the message box is the default button |

Table 10-4 MessageBoxDefaultButton values

| Member Name | Description |
| :--- | :--- |
| DefaultDesktopOnly | The message box appears on the active desktop |
| RightAlign | The message box text is right-aligned |
| RtlReading | The message box text is displayed with right-to-left reading order |
| ServiceNotification | The message box appears on the active desktop even if no user is logged on to the computer |

Table 10-5 MessageBoxOptions values

NOTE You can combine MessageBoxOptions placing an ampersand (&) between them. In Chapter 3, you learned that the ampersand specifies the access key AND operator.

Figure 10-5 shows an application that uses a variety of MessageBox.Show() options. Figure 10-6 shows how the MessageBoxes display in sequence.

```
using System;
using System.Windows.Forms;
public class MessageBoxDemo
{
    public static void Main()
    {
        string message = "This is message ";
        string caption = "Message box experiment ";
        int count = 1;
        MessageBox.Show(message + count);
        ++count;
        MessageBox.Show(message + count, caption + count);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.OKCancel);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.RetryCancel, MessageBoxIcon.Warning);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.YesNoCancel,
            MessageBoxIcon.Information,
            MessageBoxDefaultButton.Button3);
    }
}
```

Figure 10-5 MessageBoxDemo program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_448_0.png)

Figure 10-6 Output of MessageBoxDemo program

When the first shaded statement in Figure 10-5 executes, the first MessageBox in Figure 10-6 appears and a sound is played. The user hears the sound only if the user's system has speakers and they are turned on. This sound calls the user's attention to the MessageBox. No caption appears in the first MessageBox—just the message “This is the message!”. A Close button is available in the upper-right corner. A MessageBox is a modal dialog box, which means that the program cannot progress until the user dismisses the box. (When you dismiss a component, you get rid of it, frequently by pressing its Close button, but in some cases by making some other selection.) When the user clicks OK or Close, the program proceeds; in this case, the second MessageBox appears.

The second shaded statement in Figure 10-5 creates a MessageBox to which a caption is added. In the second box in Figure 10-6, the message is updated with the new value of count, and the count is displayed in the caption. This MessageBox is automatically wider than the first one to accommodate the title bar caption.

OK and Cancel buttons are added in the third MessageBox. The OK button has a darker outline than the Cancel button, which means that the OK button has focus. When a button has focus, not only is the user's attention drawn to it visually, but if the user presses the Enter key, the action associated with the button executes, just as it would if the user clicked the button. If you press the Tab key or use the right and left arrow keys on your keyboard, you can change the focus from one button to the other. In this example, whether a user dismisses the third MessageBox by pressing the Enter key, closing the box, or clicking one of the two buttons, the fourth MessageBox appears.

The fourth MessageBox contains Retry and Cancel buttons and the Warning icon—an exclamation point in a triangle. The Warning icon might come with a different sound than a box without a warning. Because you normally would use the Warning icon in a “dangerous” situation, the sound is intended to get the user's attention. For example, you might use the Warning icon if a user leaves a required field blank on an order form or enters a phone number with too few or too many digits.

The last MessageBox includes an Information icon and three buttons. When this box appears, the button on the far right has focus because MessageBoxDefaultButton.Button3 was used as an argument to the MessageBox.Show() method.

### TWO TRUTHS AND A LIE: CREATING A MessageBox

1. You create a new instance of the MessageBox class using the keyword new and the MessageBox constructor.
2. A MessageBox is a modal dialog box, which means a user must dismiss the box before the program continues.
3. When a button has focus and the user presses the Enter key, the action associated with the button executes.

The false statement is #1. You cannot create a new instance of the MessageBox class because its constructor is not public. Instead, you use the static class methods Show() to display a MessageBox.
