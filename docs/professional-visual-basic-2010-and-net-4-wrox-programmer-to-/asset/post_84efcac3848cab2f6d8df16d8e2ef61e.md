
```
`</ImageBrush>`
`<Application.Resources>`
`</Application>`

Code snippet from Application.xml
```

Here, you are going to create a new ImageBrush. An image brush, as you would expect, accepts an image source and then it “paints” this image onto the surface where it is applied. In the XAML, notice that you assign an x:Key value. As far as XAML is concerned, this name is the identity of the resource. Once this has been assigned, other controls and objects within your XAML can reference this resource and apply it to an object or property. Thus, you need to add a reference to this resource to your definition of the thumbResize control. This should result in a change to your XAML similar to this:

```
`<Thumb Grid.Row="1" Cursor="ScrollAll" HorizontalAlignment="Right" Height="20"`
`Background="{StaticResource ResizeImage}" Name="thumbResize"`
`Margin="0,0,0,0" Width="20" VerticalAlignment="Bottom" />`
```

This change involves what is assigned to the Background property of your Thumb control. As you look through XAML files, you will often see references to items such as StaticResources, and these can become fairly complex when you start to work with a tool such as Expression Blend. However, this example should help you recognize what you are seeing when you look at more complex XAML files. You will also see references to dynamic resources, which are discussed later in this chapter in conjunction with dependency properties.

Resources can be referenced by several different controls and even other resources. However, resources aren’t the only, or most maintainable, resource in all instances. Because a resource must be referenced within each object that uses it, it doesn’t scale well across several dozen controls. In addition, during maintenance, each time someone edited a XAML file that applies resources to every control, they would also need to be careful to add that resource to any new controls. Fortunately, XAML borrows other resource types based on the basic idea of style sheets. WPF supports other types of resources, including templates and styles, which are discussed later in this chapter. Unlike styles and resources, templates are applied to all objects of the same type. Coverage of templates is beyond the scope of this chapter, but they work similarly to resources except that the settings they define are automatically applied to every control of a given type.

This juncture is an excellent point to test your application. When you start it, you should see something similar to Figure 17-10. As noted earlier, at this point the application isn’t exactly going to win a beauty contest (although the baby might). When you click the Next button, nothing will happen. What enables you to literally treat an application UI as a blank slate, while still providing the standard Windows services that users have come to expect. This is important as you start to create applications that truly push the UI design envelope.

![](img/855329d412afe94041d9d66af91073f1_684_0.png)

## Customizing the Buttons

Your next task is to adjust the buttons in the application. Recall that the buttonPrev and buttonNext controls need to be round and only appear when the mouse is over them. This requires both XAML updates and new event handlers to hide the buttons. The second task results from the fact that when the mouse hovers over a button, Windows automatically changes the color of that button. This is a problem because the graphic guru doesn’t want Windows changing the color of elements in the display.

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
