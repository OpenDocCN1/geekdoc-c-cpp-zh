We'll begin with making the current buttons round and changing them to use images instead of text. Making the buttons round in Visual Studio isn't as hard as it sounds. You can clip the button display and thus quickly create a round button. The easiest way to do this is to place the button on a Panel control and then clip the display region of the panel. You might be tempted to clip the button or place it within a border region, but neither of these actions will work as expected.

What you need to leverage is the capability of layer controls and a Panel control for each of these buttons. In this case, placing a panel on the display and then telling the panel that its contents have been clipped to fit within a geometric shape enables the clipped control to be displayed with the desired shape. Additionally, when it comes to hiding the button and only showing it when the mouse is over the control, the container is the control you need to detect the MouseEnter event. Instead of adding a panel to your application window, you are welcome to try the following: Go to the ButtonPrev XAML and set its visibility to Hidden. Next, from within the XAML, add a new event handler for the MouseEnter event and generate the stub. Within this stub, add a single line of code to make the button visible and set a break point on this line of code.

Now start your application. Do you see any good way of knowing when the mouse is over the area where the control should be? No matter how many times you move across the area where the control should be, your MouseEnter event handler isn't called. Similarly, you can stop your application and change the visibility setting on the button from Hidden to Collapsed. Restart the application. You'll get the same result. In fact, short of attempting to move the mouse over every point on your application, then carefully moving the mouse from one edge of the button to another to detect where the mouse is over your application's client area, there is no falling back to that region, there isn't a good way to handle this aside from adding another control. If you chose to run this experiment, you should remove the reference to the event handler from your XAML — you can leave the button visibility set to either Hidden or Collapsed — and the event handler code.

The UI trick is that the Panel, or in this case the StackPanel, control that you use supports true background transparency. Thus, even though it doesn't display, it does register for handling events. Thus, the StackPanel acts not only as a way to clip the display area available to the button, but also as the control that knows when the button should be visible. You'll create MouseEnter and MouseLeave event handlers for the StackPanel, and these will then tell ButtonNext when to be visible and when to be hidden.

First, add a StackPanel control to your display. This stack panel, once it has been added to your design surface, will be easier to manipulate from within the XAML display. Ensure that the StackPanel was created in the second grid row. Then ensure that it has both an open and a close tag, and position these tags so they encapsulate your existing ButtonNext declaration. At this point, the ButtonNext declaration is constrained by the StackPanel's display region. Next, ensure that most of the layout settings previously associated with the button are instead associated with the StackPanel:

```
<StackPanel Background="Transparent" Margin="0, 0.25, 0" Height="75" Width="75"
Name="StackPanelNext" Grid.Row="1" HorizontalAlignment="Right"
VerticalAlignment="Center">
<Button Name="ButtonNext" Height="75" Width="75" HorizontalAlignment="Center"
VerticalAlignment="Center" Name="ButtonNext" Visibility="Hidden">Next</Button>
</StackPanel>
```

Code snippet from MainWindow.xaml

The preceding snippet shows how the Margin property was set on the button is now associated with the StackPanel. Similarly, the StackPanel has the VerticalAlignment and HorizontalAlignment settings that were previously defined on the button. The Button now places both its vertical and horizontal alignment settings to Stretch because it is mainly concerned with filling the available area. Finally, note that both the ButtonNext control and the StackPanelNext control are given Height and Width properties of 75 pixels, making them square.

Before you address that issue, it makes sense to set up the event handlers to show and hide ButtonNext; otherwise, there won't be anything in the display. Within the code you can create an event handler for