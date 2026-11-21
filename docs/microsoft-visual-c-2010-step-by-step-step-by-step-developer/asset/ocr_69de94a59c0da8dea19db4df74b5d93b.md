of bell-ringing methods, and they have rather quaint-sounding names such as Plain Bob, Reverse Canterbury, Grandsire, Stedman, Kent Treble Bob, and Old Oxford Delight. New methods are being written with alarming regularity, so the list of methods can vary over time. In a real-world application, you would store this list in a database. In this application, you will use a small selection of methods that you want hard-wire into the form. (You will see how to access and retrieve data from a database in Part V of this book, “Managing Data.”) A good control for displaying this information and indicating whether a member can ring a method is a ListBox containing a list of CheckBox controls.

When the user has entered the member’s details, the Add button will validate and store the data. The user can click Clear to reset the controls on the form and cancel any data entered.

# Add controls to the form

+   1. Ensure that MainWindow.xaml is displayed in the Design View window. Remove the two button controls and the text box control from the form.

> Tip To remove a control from a form, click the control and then press the Delete key.

+   2. In the XAML pane, change the Height property of the form to 470 and the Width property to 600, as shown in bold type here:

```
<window x:Class="BellRingers.MainWindow"
    ...
    Title="..." Height="470" Width="600">
...
</window>
```

+   3. In the Design View window, click the MainWindow form. From the Toolbox, drag a Label control onto the form and place it near the upper left corner. Do not worry about positioning and sizing the label precisely, because you will do this task for several controls later.

+   4. In the XAML pane, change the text for the label to First Name, as shown in bold type here:

```
<Label Content="First Name" ... />
```

> Tip You can also change the text displayed by a label and many other controls by setting the Content property in the Properties window.

+   5. In the Design View window, click the MainWindow form. From the Toolbox, drag a TextBox control onto the form and place it to the right of the label.