
every keyboard event-handling method must have two parameters. Depending on the event, the delegate used to create the keyboard event handler is either KeyEventHandler or KeyPressEventHandler, and the type of the second parameter is KeyEventArgs or KeyPressEventArgs.

| Keyboard event | Description | Event argument type |
| :--- | :--- | :--- |
| KeyDown | Occurs when a key is first pressed | KeyEventArgs |
| KeyUp | Occurs when a key is released | KeyEventArgs |
| KeyPress | Occurs when a key is pressed | KeyPressEventArgs |

Table 13-5 describes KeyEventArgs properties, and Table 13-6 describes KeyPressEventArgs properties. An important difference is that KeyEventArgs objects include data about helper keys or modifier keys that are pressed with another key. For example, if you need to distinguish between a user pressing A and pressing Alt+A in your application, then you must use a keyboard event that uses an argument of type KeyEventArgs.

| Property | Description |
| :--- | :--- |
| Alt | Indicates whether the Alt key was pressed |
| Control | Indicates whether the Control (Ctrl) key was pressed |
| Shift | Indicates whether the Shift key was pressed |
| KeyCode | Returns the code for the key |
| KeyData | Returns the key code along with any modifier key |
| KeyValue | Returns a numeric representation of the key (this number is known as the Windows virtual key code) |

| Property | Description |
| :--- | :--- |
| KeyChar | Returns the ASCII character for the key pressed |

For example, suppose you create a Form with an empty Label1, like the first Form in the series in Figure 13-20. From the Properties window for the Form, you can double-click the KeyUp event to generate the shell for a method named Form1_KeyUp(). Suppose you then insert the statements into the method in the Form1.cs file, as shown in Figure 13-19. When the user runs the program and presses and releases a keyboard key, the label1 is filled with information about the key. Figure 13-20 shows four executions of this modified program. During the first execution, the user typed a. You can see on the form that the KeyCode is “A” (not “a”), but you also can see that the user did not press the Shift key.

```
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    label1.Text += "Key Code " + e.KeyCode;
    label1.Text += "\nAlt " + e.Alt;
    label1.Text += "\nShift " + e.Shift;
    label1.Text += "\nControl " + e.Control;
    label1.Text += "\nKey Data " + e.KeyData;
    label1.Text += "\nKey Value " + e.KeyValue + "\n\n";
}
```

### Figure 13-19 KeyUp() method

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_653_0.png)

### Figure 13-20 Four executions of KeyDemo program

In the second execution in Figure 13-20, the user held down Shift, pressed a, and then released the Shift key. This causes two separate KeyUp events. The first has KeyCode “A” with Shift true, and the second has KeyCode ShiftKey. Notice that the Key values generated after typing A and Shift are different.

In the third execution in Figure 13-20, the user pressed the number 1, whose code is D1.

In the final execution, the user pressed Alt+F10 and released the F10 key first. When you view the Form1.Designer.cs file for the KeyDemo program, you see the following automatically created statement, which defines the composed delegate:

```
this.KeyUp += new System.Windows.Forms.KeyEventHandler(this.Form1_KeyUp);
```

## Handling Mouse and Keyboard Events

- 1. The delegate used to create mouse event handlers is MouseEventHandler.
- 2. Keyboard events, also known as key events, occur when a user presses and releases keyboard keys.
- 3. Unlike mouse events, every keyboard event-handling method must be parameterless.

> The false statement is #3. Like mouse events, every keyboard event-handling method must have two parameters: an object representing the sender and an object that holds information about the event.

## Managing Multiple Controls

When Forms contain multiple Controls, you often want one to have focus. You also might want several actions to have a single, shared consequence. For example, you might want the same action to occur whether the user clicks a button or presses the Enter key, or you might want multiple buttons to generate the same event when they are clicked.

## Defining Focus

When users encounter multiple GUI Controls on a Form, usually one Control has focus. For example, when a Button has focus, a user expects that clicking the button or pressing the Enter key will raise an event.

TabStop is a Boolean property of a Control that identifies whether the Control will serve as a stopping place—that is, a place that will receive focus—in a sequence of Tab key presses. The default value for TabStop for a Button is true, but the default value for a Label is false because Labels are not expected to be part of a tabbing sequence.

> Setting two or more Controls' TabIndex values to 0 does not cause an error. Only one Control will receive focus, however.

TabIndex is a numeric property that indicates the order in which the Control will receive focus when the user presses the Tab key. Programmers typically use small numbers for TabIndex values, beginning with 0. When a Control's TabStop value is true and the Control has the lowest TabIndex of a Form's Controls, it receives focus when the Form is initialized.

Figure 13-21 shows a Form that contains three Buttons and a Label. Each Button has been associated with a Click() event such as the following:

```
private void button1_Click(object sender, EventArgs e)
{
    buttonInfoLabel.Text = "Button 1 selected";
}
```

Each Button has been assigned a TabIndex value in ascending order. When the application starts, the first Button (labeled "1") has focus. Whether the user clicks that button or presses Enter, the message appears as shown on the left in Figure 13-21. In the next part of the figure, the user has pressed Tab and Enter to select button2, so it has focus and the Label's Text property has changed. Alternatively, the user could have clicked button2 to achieve the same result. The user could then select either of the other Buttons by clicking them as usual, or by pressing Tab until the desired button has focus and then pressing Enter.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_655_0.png)

### Figure 13-21 The FocusDemo application

## Handling Multiple Events with a Single Handler

When a Form contains multiple Controls, you can create a separate event handler for each Control. However, you can also associate the same event handler with multiple Controls. For example, suppose you create a Form that contains three Buttons and a Label. The buttons have been labeled "A", "B", and "3". Further suppose you want to display one message when the user clicks a letter button and a different message when the user clicks a number button. In the IDE, you can double-click the first Button and create an associated method such as the following:

```
private void button1_Click(object sender, EventArgs e)
{
    buttonInfoLabel.Text += "You clicked a letter button";
}
```

If you click the second button so its properties are displayed in the IDE's Properties list, you can click the Events icon to see a list of events associated with the second button. In Figure 13-22, no Click event has been chosen yet, but a list box is available. This list contains all the existing events that have the correct signature to be the event handler for the event. The list shows that the button1_Click() handler can also handle a button2_Click event, so you can select it. When you run the program, clicking either button produces the output shown in Figure 13-23. When you run the program and click the third button, no message is displayed.

> If you run the application in Figure 13-23 and click a letter button, the label changes. If you subsequently click the "3" button, nothing happens because no event has been associated with the third button, so the Label's Text property remains "You clicked a letter button." Most likely, you would want to associate an event with the "3" button to modify the Label's Text to "You clicked a number button."

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_656_0.png)

### Figure 13-22 Event properties for button2
