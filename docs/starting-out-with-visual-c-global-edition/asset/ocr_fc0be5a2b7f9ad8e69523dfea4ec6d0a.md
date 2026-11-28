When an application is running and the user clicks a control, we say that a **Click event** has occurred on the control. The code that has been added to the Form1.cs file (shown in Figure 2-33) is an event handler that will execute when a Click event occurs on the myButton control. For now you do not need to understand all parts of the event handler code. At this point, you need to understand only the following concepts:

+   • As shown in Figure 2-34, the event handler's name is `myButton_Click`. The `myButton` portion of the name indicates that the event handler is associated with the `myButton` control, and the `Click` portion of the name indicates that the event handler responds to Click events. This is the typical naming convention that Visual Studio uses when it generates event handler code. When you see the name `myButton_Click`, you understand that it is an event handler that executes when a Click event occurs on the `myButton` control.

![](bbox=[0.25, 0.305, 0.88, 0.46])

+   • The event handler that Visual Studio generates doesn't actually do anything. You can think of it as an empty container to which you can add your own code. Notice that the second line of the event handler is an opening brace (`{`) and the last line is a closing brace (`}`). Any code that you want to be executed when the user clicks the `myButton` control must be written between these braces.

Now you know how to create an empty Click event handler for a Button control. But what code do you write inside the event handler? In this example, we write code that displays the message *Thanks for clicking the button!* in a message box, which is a small pop-up window.

# Message Boxes

A message box is a small window, sometimes referred to as a **dialog box**, that displays a message. Figure 2-35 shows an example of a message box displaying the message *Thanks for clicking the button!* Notice that the message box also has an **OK** button. When the user clicks the OK button, the message box closes.

![](bbox=[0.25, 0.79, 0.88, 0.94])