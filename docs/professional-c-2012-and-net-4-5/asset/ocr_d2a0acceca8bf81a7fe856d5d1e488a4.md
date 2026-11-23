```
```xml
<Grid>
    <Ellipse Name="GelBackground" StrokeThickness="0.5" Fill="Black">
        <Ellipse.Stroke>
            <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                <GradientStop Offset="0" Color="#f7e7e7" />
                <GradientStop Offset="1" Color="Black" />
            </LinearGradientBrush>
        </Ellipse.Stroke>
        <Ellipse.Fill>
            <RadialGradientBrush>
                <GradientStop Offset="0" Color="Black" />
                <GradientStop Offset="1" Color="Transparent" />
            </RadialGradientBrush>
        </Ellipse.Fill>
    </Ellipse>
    <Ellipse Margin="15,15,15,50">
        <Ellipse.Fill>
            <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                <GradientStop Offset="0" Color="#aaffff" />
                <GradientStop Offset="1" Color="Transparent" />
            </LinearGradientBrush>
        </Ellipse.Fill>
    </Ellipse>
    <ContentPresenter Name="GelButtonContent"
        VerticalAlignment="Center"
        HorizontalAlignment="Center"
        Content="{TemplateBinding Content}" />
</Grid>
</ControlTemplate>
</Setter.Value>
```
```

![](bbox=[0.82, 0.3, 0.92, 0.41])

Such a styled button now looks very fancy on the screen, but there's still a problem: There is no action if the mouse is clicked or the mouse moves over the button. This isn't the typical experience a user has with a button. This can be solved, however. With a template-styled button, you must have triggers that enable the button to look differently in response to mouse moves and mouse clicks.

Using property triggers (discussed previously), this can be done easily. The triggers just need to be added to the `Triggers` collection of the `ControlTemplate` as shown next. Here, two triggers are defined. One property trigger is active when the `IsMouseOver` property of the button is true. Then the `Fill` property of the `Ellipse` with the name `GelBackground` is changed to a `RadialGradientBrush` with values from `Lime` to `DarkGreen`. With the `IsPressed` property, other colors are specified for the `RadialGradientBrush`:

```
```xml
<ControlTemplate.Triggers>
    <Trigger Property="IsMouseOver" Value="True">
        <Setter Property="Ellipse.Fill" TargetName="GelBackground">
            <Setter.Value>
                <RadialGradientBrush>
                    <GradientStop Offset="0" Color="Lime" />
                    <GradientStop Offset="1" Color="DarkGreen" />
                </RadialGradientBrush>
            </Setter.Value>
        </Setter>
    </Trigger>
    <Trigger Property="IsPressed" Value="True">
        <Setter Property="Ellipse.Fill" TargetName="GelBackground">
            <Setter.Value>
                <RadialGradientBrush>
                    <GradientStop Offset="0" Color="#ffcc34" />
                    <GradientStop Offset="1" Color="#cc9900" />
                </RadialGradientBrush>
            </Setter.Value>
        </Setter>
    </Trigger>
</ControlTemplate.Triggers>
```
```