# 474 Chapter 21 Writing iPhone Applications

For this sequence to work, we just need to make the two connections. Let's discuss how to do it.

First, let's connect the button to the `touchUpInside` method. You do this by holding down the Control key while you click on the button and drag the blue line that appears on the screen to the application delegate in the `MainWindow.xib` window. This is shown in Figure 21.16.

When you release the mouse over the Delegate cube, a drop-down appears that allows you to select an `action` method to connect to this button. In our case, we have only one such method called `clickMe:` so that appears in the drop down. Select that method to make the connection, as shown in Figure 21.17.

Now, let's connect the display variable to the label. Whereas pressing the button causes a method in the application to be executed (that is, the flow of action is from the interface to the application delegate), setting the value of an instance variable in the application causes the label in the iPhone's window to be updated. (Here the flow is from the application delegate to the interface.) So for this reason, you start by holding down the Control key while clicking on the application delegate icon and dragging the blue line that appears to the label in the window. This is shown in Figure 21.18.

![](bbox=[0.38, 0.425, 0.61, 0.74])

Figure 21.16 Adding an action for a button.