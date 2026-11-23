control. The Slider control defines Minimum and Maximum values that define the scale, and an initial value of 1 is assigned to the Value property (XAML file BooksDemo/BooksUC.xaml):

```
<DockPanel>
    <StackPanel DockPanel.Dock="Bottom" Orientations="Horizontal"
        HorizontalAlignment="Right">
        <Slider x:Name="slider1" Value="1" Minimum="0.4" Maximum="3*"
        Width="150" HorizontalAlignment="Right" />
        <Slider x:Name="slider2"
    </StackPanel>
</DockPanel>
```

Now you set the LayoutTransform property of the Grid control and add a ScaleTransform element. With the ScaleTransform element, the ScaleX and ScaleY properties are data bound. Both properties are set with the Binding markup extension. In the Binding markup extension, the ElementName is set to slider1 to reference the previously created Slider control. The Path property is set to the Value property to get the value of the slider:

```
<Grid>
    <Grid.LayoutTransform>
        <ScaleTransform x:Name="scale1">
            <ScaleX="{Binding Path=Value, ElementName=slider1}" />
            <ScaleY="{Binding Path=Value, ElementName=slider1}" />
        </ScaleTransform>
    </Grid.LayoutTransform>
</Grid>
```

When running the application, you can move the slider and thus resize the controls within the Grid, as shown in Figures 36-5 and 36-6.

![](bbox=[0.105, 0.45, 0.48, 0.64])

![](bbox=[0.5, 0.45, 0.895, 0.64])

Rather than define the binding information with XAML code, as shown in the preceding code with the Binding metadata extension, you can do it with code-behind. With code-behind you have to create a new binding object and set the Path and Source properties. The Source property must be set to the source object; here, it is the WPF object slider1. The Path is set to a PropertyPath instance that is initialized with the name of the property of the source object, Value. With controls that derive from FrameworkElement, you can invoke the method SetBinding to define the binding. However, SetBinding is a protected member of FrameworkElement, so you cannot use a base class instead. Use the helper class BindingOperations to bind such objects. The SetBinding method of the BindingOperations class requires a DependencyObject—which is the ScaleTransform instance in the example. With the second and third argument, the SetBinding method requires the dependency property of the target (which should be bound), and the Binding object:

```
var binding = new Binding
{
    Path = new PropertyPath("Value"),
    Source = slider1
}
```