referenced. Near the bottom of the XAML are the declarations for the new labels and text boxes, which are located at the bottom of the window.

Of particular interest here, however, is the second highlighted code section, which describes the new Label control. Keep in mind that the goal is to have this label display the path for the images, the same path that is now represented with a dependency object. To make this association you could add XAML similar to what was done for ButtonBrowse in the ImageRotator XAML. However, this is an opportunity to bind with an alternate XAML syntax.

In this case, between the <Label> and </Label> tags you'll want to add the following XAML:

```
<Label Content="
    <Binding ElementName="ImageRotator1" Path="ImageURI" />
</Label.Content>
```

Code snippet from MainWindow.xaml

The preceding XAML should look familiar, as it has the same attributes that you embedded within the ButtonBrowse binding. However, in this case you'll see that you have a very readable binding declaration, and if you were going to bind several different properties, this format might be a bit more readable. However, at this point, instead of having custom code to listen for a custom event, you're simply binding the label to the control's ImageURI property.

This causes only one visible change to how the application behaves, and it occurs within the designer. Unlike Figure 17-13, where the title bar's label isn't visible, once you have mapped the dependency property, the path to the default image that is shown in figure is displayed on the title bar. However, at runtime, you get what is shown in Figure 17-14.

Before departing this section, let's shift over to the Properties window for the label control. Now that you've manually added this XAML you can use the Properties window to examine this binding. The Properties window for WPF has been greatly enhanced, as you can see in Figure 17-15, which shows the Content property for the LabelWindowTitle control. Notice that this property's binding definition is accurately reflected within the Properties window, which shows the source as the ImageRotator1 control, and that the ImageURI property is the path for the binding within that control.

![](bbox=[0.13, 0.56, 0.6, 0.93])