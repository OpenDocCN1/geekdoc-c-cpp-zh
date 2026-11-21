
| MouseEventArgs Property | Description |
| :--- | :--- |
| Button | Specifies which mouse button triggered the event; the value can be Left, Right, Middle, or none |
| Clicks | Specifies the number of times the mouse was clicked |
| X | The x-coordinate where the event occurred on the control that generated the event |
| Y | The y-coordinate where the event occurred on the control that generated the event |

Table 12-3 Properties of the MouseEventArgs class

> NOTE MouseClick and Click are separate events. The click event takes an EventArgs parameter, but MouseClick takes a MouseEventArgs parameter. For example, if you define a Click event, you do not have the MouseEventArgs class properties.

Each part of Figure 12-18 contains a Form with a single Label named clickLocationLabel that changes as the user continues to click the mouse on it. The figure shows how the Label changes in response to a series of user clicks. Initially, the Label is empty (that is, the default Text property has been deleted and not replaced), but the following code was added to the Form.cs file:

```csharp
private void Form1_MouseClick(object sender, MouseEventArgs e)
{
    clickLocationLabel.Text += "\nClicked at " + e.X +
    ", " + e.Y;
}
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_575_0.png)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_575_1.png)

Figure 12-18 A Form that responds to clicks (continued)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_576_0.png)

Every time the mouse is clicked on the Form, the Label is appended with the words “Clicked at” on a new line and the x- and y-coordinate position where the click occurred on the Form.

When the programmer selects the MouseClick() event for Form1 from the Event list in the IDE, the following code is generated in the Designer.cs file. This code instantiates the MouseClick delegate.

```csharp
this.MouseClick += new System.Windows.Forms.MouseEventHandler
(this.Form1_MouseClick);
```

## TWO TRUTHS AND A LIE: HANDLING MOUSE EVENTS

- 1. The delegate used to create mouse event handlers is MouseEventHandler.
- 2. Depending on the event, the type of the second parameter to a mouse-handling method is EventArgs or MouseEventArgs.
- 3. Commonly used mouse events include ClickMouse(), DoubleClickMouse(), and MoveMouse().

The false statement is #2. ClickMouse(), DoubleClickMouse(), and MoveMouse() are not mouse events. Commonly used mouse events include Click(), DoubleClick(), and MouseMove().

## HANDLING KEYBOARD EVENTS

Keyboard events, also known as key events, occur when a user presses and releases keyboard keys. Table 12-4 lists some common keyboard events. Similar to the way mouse events work, every keyboard event-handling method must have two parameters: an object representing the sender and an object representing the event. Depending on the event, the delegate used to create a keyboard event handler is either KeyEventHandler or KeyPressEventHandler, and the type of the second parameter is KeyEventArgs or KeyPressEventArgs.

| Keyboard Event | Description | Event Argument Type |
|---|---|---|
| KeyDown | Occurs when a key is first pressed | KeyEventArgs |
| KeyUp | Occurs when a key is released | KeyEventArgs |
| KeyPress | Occurs when a key is pressed | KeyPressEventArgs |

Table 12-5 describes KeyEventArgs properties, and Table 12-6 describes KeyPressEventArgs properties. An important difference is that KeyEventArgs objects include data about helper keys or modifier keys that are pressed with another key. For example, if you need to distinguish between a user pressing A and pressing Alt+A in your application, then you must use a keyboard event that uses an argument of type KeyEventArgs.

| Property | Description |
|---|---|
| Alt | Indicates whether the Alt key was pressed |
| Control | Indicates whether the Control (Ctrl) key was pressed |
| Shift | Indicates whether the Shift key was pressed |
| KeyCode | Returns the code for the key |
| KeyData | Returns the key code along with any modifier key |
| KeyValue | Returns a numeric representation of the key (this number is known as the Windows virtual key code) |

| Property | Description |
|---|---|
| KeyChar | Returns the ASCII character for the key pressed |

For example, suppose you create a Form with an empty Label1, like the first Form in the series in Figure 12-18. From the Properties window for the Form, you can double-click the KeyUp event to generate the shell for a method named Form1KeyUp(). Suppose you then insert the statements into the method in the Form1.cs file, as shown in Figure 12-19. When the user runs the program and presses and releases a keyboard key, the Label1 is filled with information about the key. Figure 12-20 shows four executions of this modified program. During the first execution, the user typed a. You can see on the form that the KeyCode is “A” (not “a”), but you also can see that the user did not press the Shift key.

```csharp
private void Form1_KeyUp(object sender,
    KeyEventArgs e)
{
    label1.Text += "Key Code " + e.KeyCode;
    label1.Text += "\nAlt " + e.Alt;
    label1.Text += "\nShift " + e.Shift;
    label1.Text += "\nControl " + e.Control;
    label1.Text += "\nKey Data " + e.KeyData;
    label1.Text += "\nKey Value " + e.KeyValue;
}
```

Figure 12-19 KeyUp() method

![](img/eb7f478c8faf5839c481ed4df6f56c8b_578_0.png)

Figure 12-20 Four executions of KeyDemo program

In the second execution in Figure 12-20, the user held down Shift, pressed a, and then released the Shift key. This causes two separate KeyUp events. The first has KeyCode “A” with Shift true, and the second has KeyCode Shift.Key. Notice that the Key values generated after typing a, A, and Shift are all different.

In the third execution in Figure 12-20, the user pressed the number 1, whose code is D1. In the final execution, the user pressed Alt+F10 and released the F10 key first. When you view the Form1.Designer.cs file for the KeyDemo program, you see the following automatically created statement, which defines the composed delegate:

```csharp
this.KeyUp += new System.Windows.Forms.KeyEventHandler
(this.Form1_KeyUp);
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_579_0.png)

## MANAGING MULTIPLE CONTROLS

When Forms contain multiple Controls, you often want several actions to have a single consequence. For example, you might want the same action to occur whether the user clicks a button or presses the Enter key, or you might want multiple buttons to generate the same event when they are clicked.

## DEFINING FOCUS

When users encounter multiple GUI Controls on a Form, usually one Control **has focus**. That is, if the user presses the Enter key, the Control will raise an event.

TabStop is a Boolean property of a Control that identifies whether the Control will serve as a stopping place in a sequence of Tab key presses.

TabIndex is a numeric property that indicates the order in which the Control will receive focus when the user presses the Tab key. Programmers typically use small numbers for TabIndex values, beginning with 0. When a Control has the lowest TabIndex of a Form’s Controls, it receives focus when the Form is initialized.

> Setting two or more Controls’ TabIndex values to 0 does not cause an error. Only one Control will receive focus, however.

Figure 12-21 shows a Form that contains three Buttons and a Label. The Button labeled "1" has focus because the TabStop value has been set to true for each of the Buttons, and they have been assigned TabIndex values in ascending order. When the application starts, the first Button has focus; whether the user clicks that button or presses Enter, the message appears as shown on the second view of the Form in the figure. In the third part of the figure, the user has pressed Tab and Enter to select button2, so it has focus and the Label's Text property has changed. Alternatively, the user could have clicked button2 to achieve the same result. The user could then select either of the other Buttons by clicking them as usual, or by pressing Tab until the desired button has focus and then pressing Enter.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_580_0.png)

Figure 12-21 The TabStopDemo application

In the application that generates the results shown in Figure 12-21, each button was associated with a Click() event such as the following:

```csharp
private void button1_Click(object sender, EventArgs e)
{
    buttonInfoLabel.Text = "Button 1 selected";
}
```

## HANDLING MULTIPLE EVENTS WITH A SINGLE HANDLER

When a Form contains multiple Controls, you can create a separate event handler for each Control. However, you can also associate the same event handler with multiple Controls. For
