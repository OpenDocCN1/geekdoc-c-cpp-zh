![](bbox=[0.16, 0.1, 0.88, 0.42])

Continue along this way and you will define the ControlTemplate for TextBox under the XAML code in Window.Resources as shown here.

# Window.Resources TextBox - XAML Code

```
<ControlTemplate
x:Key="**TextBoxTemplate**" TargetType="TextBox">
<Grid HorizontalAlignment="Center">
<Rectangle
Fill="LightGray" Stroke="Black"
Width="{TemplateBinding TextBox.Width}"
Height="{TemplateBinding TextBox.Height}"/>
<ContentControl
Foreground="{TemplateBinding Foreground}"
Content="{TemplateBinding TextBox.Text}"
VerticalContentAlignment="Center"/>
</Grid>
</ControlTemplate>
<ControlTemplate
```