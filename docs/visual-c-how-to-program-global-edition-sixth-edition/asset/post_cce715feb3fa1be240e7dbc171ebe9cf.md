
control's tool tip text. Figure 14.32 demonstrates the ToolTip component. For this example, we create a GUI containing two Labels, so we can demonstrate different tool tip text for each Label. Since there's no event-handling code in this example, we do not show you the code for the Form class.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_618_0.png)

In this example, the IDE named the ToolTip component toolTip1. Figure 14.33 shows the ToolTip in the component tray. We set the tool tip text for the first Label to "First Label" and the tool tip text for the second Label to "Second Label". Figure 14.34 demonstrates setting the tool tip text for the first Label.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_618_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_618_2.png)

## 14.10 NumericUpDown Control

At times, you'll want to restrict a user's input choices to a specific range of numeric values. This is the purpose of the NumericUpDown control. This control appears as a TextBox, with two small Buttons on the right side—one with an up arrow and one with a down arrow.

By default, a user can type numeric values into this control as if it were a TextBox or click the up and down arrows to increase or decrease the value in the control, respectively. The largest and smallest values in the range are specified with the `Maximum` and `Minimum` properties, respectively (both of type decimal). The `Increment` property (also of type decimal) specifies by how much the current value changes when the user clicks the arrows. Property `DecimalPlaces` specifies the number of decimal places that the control should display. Figure 14.35 describes common `NumericUpDown` properties and an event.

| NumericUpDown properties and an event | Description |
| :--- | :--- |
| **Common Properties** | |
| `DecimalPlaces` | Specifies how many decimal places to display in the control. |
| `Increment` | Specifies by how much the current number in the control changes when the user clicks the control's up and down arrows. |
| `Maximum` | Largest value in the control's range. |
| `Minimum` | Smallest value in the control's range. |
| `UpDownAlign` | Modifies the alignment of the up and down Buttons on the `NumericUpDown` control. This property can be used to display these Buttons either to the left or to the right of the control. |
| `Value` | The numeric value currently displayed in the control. |
| **Common Event** | |
| `ValueChanged` | This event is raised when the value in the control is changed. This is the default event for the `NumericUpDown` control. |

Fig. 14.35 | NumericUpDown properties and an event.

Figure 14.36 demonstrates a `NumericUpDown` control in a GUI that calculates interest rate. The calculations performed in this app are similar to those in Fig. 6.6. TextBoxes are used to input the principal and interest rate amounts, and a `NumericUpDown` control is used to input the number of years for which we want to calculate interest.

```csharp
1 // Fig. 14.36: InterestCalculatorForm.cs
2 // Demonstrating the NumericUpDown control.
3 using System;
4 using System.Windows.Forms;
5
6 namespace NumericUpDownTest
7 {
8    public partial class InterestCalculatorForm : Form
9    {
10      // default constructor
11      public InterestCalculatorForm()
12      {
```

Fig. 14.36 | Demonstrating the NumericUpDown control. (Part 1 of 2).

```csharp
13 InitializeComponent();
14 }
15
16 private void calculateButton_Click(object sender, EventArgs e)
17 {
18 // retrieve user input
19 decimal principal = decimal.Parse(principalTextBox.Text);
20 double rate = double.Parse(interestTextBox.Text);
21 int year = (int) yearUpDown.Value;
22
23 // set output header
24 string output = "Year\tAmount on Deposit\r\n";
25
26 // calculate amount after each year and append to output
27 for (int yearCounter = 1; yearCounter <= year; ++yearCounter)
28 {
29 decimal amount = principal *
30 (decimal) Math.Pow((1 + rate / 100), yearCounter));
31 output += $"{yearCounter}\t{amount:C}\r\n";
32 }
33
34 displayTextBox.Text = output; // display result
35 }
36 }
37 }
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_620_0.png)

Fig. 14.36 | Demonstrating the NumericUpDown control (Part 2 of 2).

For the NumericUpDown control named yearUpDown, we set the Minimum property to 1 and the Maximum property to 10. We left the Increment property set to 1, its default value. These settings specify that users can enter a number of years in the range 1 to 10 in increments of 1. If we had set the Increment to 0.5, we could also input values such as 1.5 or 2.5. If you don't modify the DecimalPlaces property (0 by default), 1.5 and 2.5 display as 2 and 3, respectively. We set the NumericUpDown's ReadOnly property to true to indicate that the user cannot type a number into the control to make a selection. Thus, the user must click the up and down arrows to modify the value in the control. By default, the ReadOnly property is set to false. The output for this app is displayed in a multiline read-only TextBox with a vertical scrollbar, so the user can scroll through the entire output. Notice that \r\n is required (lines 24 and 31) to move to the next line in the TextBox.

## 14.11 Mouse-Event Handling

This section explains how to handle mouse events, such as clicks and moves, which are generated when the user interacts with a control via the mouse. Mouse events can be handled for any control that derives from class System.Windows.Forms.Control. For most mouse events, information about the event is passed to the event-handling method through an object of class MouseEventArgs, and the delegate used to create the mouse-event handlers is MouseEventHandler. Each mouse-event-handling method for these events requires an object and a MouseEventArgs object as arguments.

Class MouseEventArgs contains information related to the mouse event, such as the mouse pointer’s x- and y-coordinates, the mouse button pressed (Right, Left or Middle) and the number of times the mouse was clicked. The x- and y-coordinates of the MouseEventArgs object are relative to the control that generated the event—i.e., point (0, 0) represents the upper-left corner of the control where the mouse event occurred. Several common mouse events and event arguments are described in Fig. 14.37.

| Mouse events and event arguments |
| :--- |
| **Mouse Events with Event Argument of Type EventArgs** |
| MouseEnter | Mouse cursor enters the control's boundaries. |
| MouseHover | Mouse cursor hovers within the control's boundaries. |
| MouseLeave | Mouse cursor leaves the control's boundaries. |
| **Mouse Events with Event Argument of Type MouseEventArgs** |
| MouseDown | Mouse button is pressed while the mouse cursor is within a control's boundaries. |
| MouseMove | Mouse cursor is moved while in the control's boundaries. |
| MouseUp | Mouse button is released when the cursor is over the control's boundaries. |
| MouseWheel | Mouse wheel is moved while the control has the focus. |
| **Class MouseEventArgs Properties** |
| Button | Specifies which mouse button was pressed (Left, Right, Middle or None). |
| Clicks | The number of times that the mouse button was clicked. |
| X | The x-coordinate within the control where the event occurred. |
| Y | The y-coordinate within the control where the event occurred. |

**Fig. 14.37** Mouse events and event arguments.

Figure 14.38 uses mouse events to draw on a Form. Whenever the user drags the mouse (i.e., moves the mouse while a mouse button is pressed), small circles appear on the Form at the position where each mouse event occurs during the drag operation. In line 12, the program declares property ShouldPaint, which determines whether to draw on the Form. We want the program to draw only while the mouse button is pressed (i.e., hold down). Thus, when the user clicks or holds down a mouse button, the system generates a MouseDown event, and the event handler (lines 21–25) sets ShouldPaint to true. When the user releases the mouse button, the system generates a MouseUp event, ShouldPaint is set to false in the PainterForm_MouseUp event handler (lines 28–32) and the program stops
