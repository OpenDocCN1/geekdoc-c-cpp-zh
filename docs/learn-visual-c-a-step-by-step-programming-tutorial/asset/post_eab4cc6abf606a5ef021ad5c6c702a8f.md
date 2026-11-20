
group box name is grp).

- **BackColor**: Gets or sets the group box background color.
- **Enabled**: Gets or sets a value indicating whether the group box is enabled. If False, all controls in the group box are disabled.
- **Font**: Gets or sets font name, style, size.
- **ForeColor**: Gets or sets color of text.
- **Text**: Gets or sets string displayed in title region of group box.
- **Visible**: If False, hides the group box (and all its controls).

The GroupBox control has some methods and events, but these are rarely used. We are more concerned with the methods and events associated with the controls in the group box.

### Typical use of GroupBox control:

- Set **Name** and **Text** property (perhaps changing **Font**, **BackColor** and **ForeColor** properties).
- Place desired controls in group box. Monitor events of controls in group box using usual techniques.

## Panel Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_385_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_385_1.png)

The **Panel** control is another Visual C# grouping control. It is nearly identical to the **GroupBox** control in behavior. The Panel control lacks a Text property (titling information), but has optional scrolling capabilities. Controls are placed in a Panel control in the same manner they are placed in the GroupBox. And, radio buttons in the Panel control act as an independent group. Panel controls can also be used to display graphics (lines, curves, shapes, animations). We will look at those capabilities in later chapters.

### Panel Properties:

| Name | Gets or sets the name of the panel (three letter prefix for panel name is pnl). |
| :--- | :--- |
| AutoScroll | Gets or sets a value indicating whether the panel will allow the user to scroll to any controls placed outside of its visible boundaries. |
| BackColor | Gets or sets the panel background color. |
| BorderStyle | Gets or sets the panel border style. |
| Enabled | Gets or sets a value indicating whether the panel is enabled. If False, all controls in the panel are disabled. |
| Visible | If False, hides the panel (and all its controls). |

Like the GroupBox control, the Panel control has some methods and events, but these are rarely used (we will see a few Panel events in later graphics chapters). We usually only are concerned with the methods and events associated with the controls in the panel.

### Typical use of **Panel** control:

- Set **Name** property.
- Place desired controls in panel control.
- Monitor events of controls in panel using usual techniques.

## Handling Multiple Events in a Single Method

In the few applications we've built in this course, each event method handles a single event. Now that we are grouping controls like check boxes and radio buttons, it would be nice if a single method could handle multiple events. For example, if we have 4 radio buttons in a group, when one button is clicked, it would be preferable to have a single method where we decide which button was clicked, as opposed to having to monitor 4 separate event methods. Let's see how to do this.

We use this radio button example to illustrate. Assume we have four radio buttons (radioButton1, radioButton2, radioButton3, radioButton4) that we want to share the same CheckedChanged event method. To make this method sharing possible, we use the properties window to establish events. First, we select radioButton1, go to the properties window and click the Events button. The CheckedChanged event will be highlighted since it is the default event for the radio button control:

![](img/da3db8c23c9184c7b36b2733f0aad18a_388_0.png)

Usually, at this point, we would double-click the event and the Visual C# environment would build an event method named radioButton1_CheckedChanged. The name assigned to this method by Visual C# is arbitrary. We can assign any name we want and it would still handle the CheckedChanged event for radioButton1. To use a different name, we type the name next to the event in the properties window. Since the method will now handling multiple events, we would want to use a name to represent a group of radio buttons, not just a single button. A name like group1_CheckedChanged might be more appropriate – we will use that in this example.

Once you type a name for an event in the properties window and press <Enter>, the code window will open in the new method. For this example, we would see:

```
private void group1_CheckedChanged(object sender, EventArgs e) {
}
```

Right now, this method only handles the CheckedChanged event for radioButton1.

To have another control share this method, we again use the properties window. Next, we would choose radioButton2 in the properties window, then display its events and click the drop-down box that appears to the right of the **CheckedChanged** event. One of the choices will be the **group1_CheckedChanged** event method. By simply choosing this existing method, it will now be the method called for the **CheckedChanged** event for **radioButton2**. We then repeat this process for each control we want to share the same event method. **Hint:** a quick way to do this is to “group select” every control on the form that is to share an event method. Then using event selection in the properties window, choose the shared method.

With this process, we can attach any existing event of any control to any method we want! It is best to append like events of like controls. It is possible to process dissimilar events of dissimilar controls with a single event method, but you need to be careful.

If we have a single method responding to events from multiple controls, how do we determine which particular event from which particular control invoked the method. In our example with a single method handling the **CheckedChanged** event for 4 radio buttons, how do we know which of the 4 buttons is invoking the method? The **sender** argument of the event method provides the answer.

Each event method has a **sender** argument (the first argument of two) which identifies the control whose event caused the method to be invoked. With a little Visual C# coding, we can identify the **Name** property (or any other needed property) of the sending control. For our radio button example, that code is:

```
string buttonName;
// Determine which button was clicked
rdoExample = (RadioButton) sender;
buttonName = rdoExample.Name;
```

In this code, we define a variable (**rdoExample**) to be the type of the control attached to the method (a **RadioButton** in this case). Then, we assign this variable to **sender** (after casting sender to the proper control type). Once this variable is established, we can determine any property we want to identify the button. In the above example, we find the radio button’s **Name** property. With this information, we now know which particular button was selected and we can process any code associated with this radio button. Notice a shortcut way to identify the **Name** property (without declaring any variables) is to use: ((RadioButton) sender).Name

## Control Arrays

When using controls that work in groups, like check boxes and radio buttons, it is sometimes desirable to have some way to quickly process every control in that group. A concept of use in this case is that of a control array.

In Chapter 2, we learned about variable arrays – variables referred by name and index to allow quick processing of large amounts of data. The same idea applies here. We can define an array of controls, using the same statements used to declare a variable array. For example, to declare an array of 20 buttons, use: `Button[] myButtons = new Button[20];`

This array declaration is placed according to desired scope, just like variables. For form level scope, place the statement at the top of the form code (after the `Form` constructor). For method level scope, place it in the respective method. Once the array has been declared, each element of the ‘control array’ can be referred to by its name (`myButton`) and index. An example will clarify the advantage of such an approach.

Say we have 10 check boxes (chkBox00, chkBox01, chkBox02, chkBox03, chkBox04, chkBox05, chkBox06, chkBox07, chkBox08, chkBox09) on a form and we need to examine each check box’s Checked property. If that property is true, we need to process 30 lines of additional code. For one check box, that code would be: `if (chkBox00.Checked)`

```
{
    [do these 30 lines of code]
}
```

We would need to repeat this 9 more times (for the nine remaining check boxes), yielding a total of 32 x 10 = 320 lines of code. And, if we needed to add a few lines to the code being processed, we would need to add these lines in 10 different places – a real maintenance headache. Let’s try using an array of check boxes to minimize this headache.

Here’s the solution. Define an array of 10 check box controls and assign the array values to existing controls: `CheckBox[] myCheck = new CheckBox[10];`

```
myCheck[0] = chkBox00;
myCheck[1] = chkBox01;
myCheck[2] = chkBox02;
myCheck[3] = chkBox03;
myCheck[4] = chkBox04;
myCheck[5] = chkBox05;
myCheck[6] = chkBox06;
myCheck[7] = chkBox07;
myCheck[8] = chkBox08;
myCheck[9] = chkBox09;
```
