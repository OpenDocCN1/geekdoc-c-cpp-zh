The event-handler method is also known as an **event receiver**. The control that generates an event is an **event sender**. The first parameter in the list for the event receiver method is an object named sender; it is a reference to the object that generated the event. For example, if you code the event handler as follows, the output appears as in Figure 13-3.

```
private void changeButton_Click(object sender, EventArgs e)
{
    helloLabel.Text = sender.ToString();
}
```

![](bbox=[0.065, 0.285, 0.715, 0.41])

**Figure 13-3** EventDemo application modified to display sender information

The label in Figure 13-3 shows that the sender of the event is an instance of System.Windows.Forms.Button, whose Text property is “Change Label”.

The second parameter in the event-handler parameter list is a reference to an event arguments object of type EventArgs; in this method, the EventArgs argument is named e. EventArgs is a C# class designed for holding event information. If you change the code in the event handler to the following, then run the program and click the button, you see the output in Figure 13-4.

```
private void changeButton_Click(object sender, EventArgs e)
{
    helloLabel.Text = e.ToString();
}
```

![](bbox=[0.065, 0.74, 0.715, 0.87])

**Figure 13-4** EventDemo application modified to display EventArgs information

In Figure 13-4, you can see that the e object is a MouseEventArgs object. That makes sense, because the user used the mouse to click the Button.