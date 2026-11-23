However, the concepts around positioning controls in WPF are slightly different than how controls are positioned in Windows Forms. Along with controls that provide a specific function (for example, buttons, TextBoxes, and so on), WPF also has a number of controls used specifically for defining the layout of your user interface.

Layout controls are invisible controls that handle the positioning of controls upon their surface. In WPF there isn't a default surface for positioning controls as such — the surface you work with is determined by the layout controls further up the hierarchy, with a layout control generally used as the element directly below the root node of each XAML file to define the default layout method for that XAML file. The most important layout controls in WPF are the Grid, the Canvas, and the StackPanel, so this section takes a look at each of those. For example, in the default XAML file created for the MainWindow class provided earlier, the Grid element was the element directly below the Window root node, and thus would act as the default layout surface for that window. Of course, you could change this to any layout control to suit your requirements, and use additional layout controls within it if necessary to create additional surfaces that change the way their containing controls are positioned.

The next section looks at how to lay out your forms using the designer surface, but look at the XAML to use these controls first.

In WPF, if you want to place controls in your form using absolute coordinates (similar to the default in Windows Forms) you would use the Canvas control as a “surface” to place the controls on. Defining a Canvas control in XAML is straightforward:

```
<Canvas>
</Canvas>
```

To place a control (for example, a TextBox control) within this surface using given x and y coordinates (relative to the location of the top-left corner of the canvas) you need to introduce the concept of attached properties within XAML. The TextBox control doesn’t actually have properties to define its location because its positioning within the layout control it is contained within is totally dependent on the type of control. So correspondingly, the properties that the TextBox control