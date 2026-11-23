To have a single method handle multiple events from controls, you must attach those controls' events to the handler. You can do that with multiple controls specified in a Handles clause or by using AddHandler for each control. Unless controls are being added to your form on-the-fly, using additional controls in the Handles clause is usually preferable. Here is an example of a declaration for a Click event that handles three RadioButton controls:

```
```vb
Private Sub RadioButton3_Click(ByVal sender As Object, _
    ByVal e As EventArgs_
    Handles RadioButton1.Click, _
    Handles RadioButton2.Click,
    Handles RadioButton3.Click
```
```

There is no Index property as in old-style control arrays in VB6. Instead, simply use the Sender parameter of the event handler to determine which control originated the event.

A simple application is helpful to see how to set this up. Create a new Windows application and set the Text property of the blank Form1 to Add Dynamic Control Demo. Then add two buttons to the form, as shown in Figure 14-26.

![](bbox=[0.635, 0.275, 0.89, 0.335])

FIGURE 14-26

Double-click Button1 to switch over to the code that handles the Button1.Click event. To make this method respond to the Button2 .Click event as well, simply add a Button2.Click event handler to the end of the Handles list, and then add some simple code to display a message box indicating which button triggered the event:

```
```vb
' Note the change in the method name from Button1_Click. Since
' two objects are hooked up, it's a good idea to avoid having the
' method specify Button1_Click(ByVal sender As System.Object, _
Private Sub Button_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs)
    Handles Button1.Click, Button2_Click
    Dim buttonClicked As Button =
    DirectCast(sender, Button)
    ' Tell the world what button was clicked
    MessageBox.Show("You clicked " & buttonClicked.Text)
End Sub
```
```

Run the program and click the two buttons. Each one will trigger the event and display a message box with the appropriate text from the button that was clicked.

# Adding Controls at Runtime

You may add controls to a form at runtime. Here is an example that enhances the preceding program to add a third button dynamically at runtime. Add another button to your form that will trigger the addition of Button3, as shown in Figure 14-27.

![](bbox=[0.635, 0.675, 0.89, 0.735])

FIGURE 14-27

Name the new button AddNewButton and add the following code to handle its Click event:

```
```vb
Private Sub AddNewButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) _
    Handles AddNewButton.Click
    Dim newButton As Button
    ' Create the new control
    newButton = New Windows.Forms.Button()
    ' Set it up on the form
    newButton.Location = New System.Drawing.Point(184, 12)
    newButton.Size = New System.Drawing.Size(75, 23)
    newButton.Text = "Button3"
    ' Add it to the Form's controls collection.
```
```