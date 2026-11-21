+   3. Display the MainWindow.xaml file in the Design View window.

+   4. From the Toolbox, drag a DockPanel control from the All WPF Controls section anywhere onto the form. (Make sure that you drop it onto the form and not onto one of the controls on the form.) In the Properties window, set the Width property of the DockPanel to Auto, set the HorizontalAlignment property to Stretch, set the VerticalAlignment property to Top, and set the Margin property to 0.

Note Setting the Margin property to 0 is the same as setting it to 0, 0, 0, 0.

The DockPanel control should appear at the top of the form, occupying the full width of the form. (It will cover the First Name, Last Name, Tower, and Captain user interface elements.)

The DockPanel control is a panel control that you use for controlling the arrangement of other controls that you place on it, such as the Grid and StackPanel controls that you met in Chapter 22. You can add a menu directly to a form, but it is better practice to place it on a DockPanel because you can then more easily manipulate the menu and its positioning on the form. For example, if you want to place the menu at the bottom or on one side, you can relocate the entire menu elsewhere on the form simply by moving the panel either at design time or at run time by executing code.

+   5. From the Toolbox, drag a Menu control from the All WPF Controls section onto the DockPanel control. In the Properties window, set the DockPanel.Dock property to Top, set the Width property to Auto, set the HorizontalAlignment property to Stretch, and set the VerticalAlignment property to Top.

The Menu control appears as a gray bar across the top of the DockPanel. If you examine the code for the DockPanel and Menu controls in the XAML pane, they should look like this:

```
<DockPanel Height="100" HorizontalAlignment="Stretch" Margin="0"
Name="dockPanel1" VerticalAlignment="Top" Width="Auto">
<Menu Height="23" Name="menu1" Width="Auto" DockPanel.Dock="Top"
VerticalAlignment="Top">
</DockPanel>
```

The HorizontalAlignment property does not appear in the XAML code because the value "Stretch" is the default value for this property.

Note Throughout this chapter, lines from the XAML pane are shown split and indented so that they fit on the printed page.

+   6. Click the Menu control on the form. In the Properties window, locate the Items property. The value of this property is reported as (Collection). A Menu control contains