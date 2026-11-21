Figure 13-18 contains a Form with a single Label named clickLocationLabel that changes as the user continues to click the mouse on it. The figure shows how the Label changes in response to a series of user clicks. Initially, the Label is empty (that is, the default Text property has been deleted and not replaced), but the following code was added to the Form.cs file:

```
private void Form1_MouseClick(object sender, MouseEventArgs e)
{
    clickLocationLabel.Text += "\nClicked at " + e.X +
    ", " + e.Y;
}
```

Every time the mouse is clicked on the Form, the Label is appended with a new line that contains “Clicked at” and the x- and y-coordinate position where the click occurred on the Form.

![](bbox=[0.3, 0.37, 0.7, 0.67])

# Figure 13-18 A Form that responds to clicks

When the programmer selects the MouseClick() event for Form1 from the Event list in the IDE, the following code is generated in the Designer.cs file. This code instantiates the MouseClick delegate.

```
this.MouseClick += new System.Windows.Forms.MouseEventHandler
(this.Form1_MouseClick);
```

# Handling Keyboard Events

Keyboard events, also known as key events, occur when a user presses and releases keyboard keys. Table 13-4 lists some common keyboard events. Similar to the way mouse events work,