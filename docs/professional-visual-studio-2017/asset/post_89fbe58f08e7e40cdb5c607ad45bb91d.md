
of its control, you can assign a StackPanel (discussed in the next section) containing both an Image control and a TextBlock control to achieve the same effect. Though this may initially appear to be more work than it would be to achieve the same outcome in Windows Forms, it does enable you to easily lay out the content of the button in whatever form you choose (rather than how the control chooses to implement the layout), and demonstrates the incredible flexibility of WPF and XAML. The XAML for the button in Figure 14-3 is as follows:

## FIGURE 14-3

```
<Button HorizontalAlignment="Left" VerticalAlignment="Top"
Width="100" Height="30">
<Button.Content>
<StackPanel Orientation="Horizontal">
<Image Source="Resources/FloppyDisk.png"
Width="16" Height="16"/>
<TextBlock Margin="5,0,0,0" Text="Save"
VerticalAlignment="Center"/>
</StackPanel>
</Button.Content>
</Button>
```

Other notable property name changes from Windows Forms include the IsEnabled property (which was simply Enabled in Windows Forms) and the Visibility property (which was Visible in Windows Forms). Like IsEnabled, you can notice that most Boolean properties are prefixed with Is (for example, IsTabStop, IsHitTestVisible, and so on), conforming to a standard naming scheme. The Visibility property, however, is no longer a boolean value — instead it is an enumeration that can have the value Visible, Hidden, or Collapsed.

## The WPF Layout Controls

Windows Forms development used absolute placement for controls on its surface (that is, each control had its x and y coordinates explicitly set); although over time the TableLayoutPanel and FlowLayoutPanel controls were added, in which you could place controls to provide a more advanced means of laying out the controls on your form.

However, the concepts around positioning controls in WPF are slightly different than how controls are positioned in Windows Forms. Along with controls that provide a specific function (for example, buttons, TextBoxes, and so on), WPF also has a number of controls used specifically for defining the layout of your user interface.

Layout controls are invisible controls that handle the positioning of controls upon their surface. In WPF there isn't a default surface for positioning controls as such — the surface you work with is determined by the layout controls further up the hierarchy, with a layout control generally used as the element directly below the root node of each XAML file to define the default layout method for that XAML file. The most important layout controls in WPF are the Grid, the Canvas, and the StackPanel, so this section takes a look at each of those. For example, in the default XAML file created for the MainWindow class provided earlier, the Grid element was the element directly below the Window root node, and thus would act as the default layout surface for that window. Of course, you could change this to any layout control to suit your requirements, and use additional layout controls within it if necessary to create additional surfaces that change the way their containing controls are positioned.

The next section looks at how to lay out your forms using the designer surface, but look at the XAML to use these controls first.

In WPF, if you want to place controls in your form using absolute coordinates (similar to the default in Windows Forms) you would use the Canvas control as a “surface” to place the controls on. Defining a Canvas control in XAML is straightforward:

```
<Canvas>
</Canvas>
```

To place a control (for example, a TextBox control) within this surface using given x and y coordinates (relative to the location of the top-left corner of the canvas) you need to introduce the concept of attached properties within XAML. The TextBox control doesn’t actually have properties to define its location because its positioning within the layout control it is contained within is totally dependent on the type of control. So correspondingly, the properties that the TextBox control requires to specify its position within the layout control must come from the layout control itself. (Because it will be handling the positioning of the controls within it.) This is where attached properties come in. In a nutshell, attached properties are properties assigned a value on a control, but the property is actually defined on and belongs to another control higher up in the hierarchy. When using the property, the name of the property is qualified by the name of the control that the property is actually defined on, followed by a period, and then the name of the property on that control you are using (for example, Canvas.Left). By setting that value on another control that is hosted within it (such as your TextBox), the Canvas control is actually storing that value and will manage that TextBox’s position using that value. For example, this is the XAML required to place the TextBox at coordinates 15, 10 using the Left and Top properties defined on the Canvas control:

```
<Canvas>
<TextBox Text="Hello" Canvas.Left="15" Canvas.Top="10"/>
</Canvas>
```

Although absolute placement is the default for controls in Windows Forms, best practice in WPF is to actually use the Grid control for laying out controls. The Canvas control should be used only sparingly and where necessary, because the Grid control is actually far more powerful for defining form layouts and is a better choice in most scenarios. One of the big benefits of the Grid control is that its contents can automatically resize when its own size is changed. So you can easily design a form that automatically sizes to fill all the area available to it — that is, the size and location of the controls within it are determined dynamically.

> NOTE
> One of the controls available in the WPF Toolkit is a layout control called a ViewBox. When a Canvas element is placed inside a ViewBox, the positioning of the elements on the Canvas will be dynamically changed based on the size of the ViewBox container. This is a big deal for people who want absolute positioning but still want the benefit of dynamic positioning.

The Grid control allows you to divide its area into regions (cells) into which you can place controls. These cells are created by defining a set of rows and columns on the grid, and are defined as values on the RowDefinitions and ColumnDefinitions properties on the grid. The intersections between rows and columns become the cells that you can place controls within.

To support defining rows and columns, you need to know how to define complex values in XAML. Up until now you have been assigning simple values to controls, which to either .NET primitive data types, the name of an enumeration value, or have a type converter to convert the string value to its corresponding object. These simple properties had their values applied as attributes within the control definition element. However, complex values cannot be assigned this way because they map to objects (which require the value of multiple properties on the object to be assigned), and must be defined using property element syntax instead. Because the RowDefinitions and ColumnDefinitions properties of the Grid control are collections, they take complex values that need to be defined with property element syntax. For example, here is a grid that has two rows and three columns defined using property element syntax:

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="100"/>
        <ColumnDefinition Width="150"/>
    </Grid.ColumnDefinitions>
</Grid>
```

To set the RowDefinitions property using property element syntax, you need to create a child element of the Grid to define it. Qualifying it by adding Grid before the property name indicates that the property belongs to a control higher in the hierarchy (as with attached properties), and making the property an element in XAML indicates you are assigning a complex value to the specified property on the Grid
