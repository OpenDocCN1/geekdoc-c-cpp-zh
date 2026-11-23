```
<GradientStop Offset="0.7" Color="DarkCyan" />
    </LinearGradientBrush>
    </Setter.Value>
    </Setter>
</Style>
```

The next button in this example has a fancy style with cyan applied as the linear gradient:

```
<Button Width="200" Content="Fancy button style"
    Style="{StaticResource FancyButtonStyle}" Margin="3" />
```

Styles offer a kind of inheritance. One style can be based on another one. The style AnotherButtonStyle
is based on the style FancyButtonStyle. It uses all the settings defined by the base style (referenced by the
BasedOn property, except the Foreground property—which is set to LinearGradientBrush:

```
<Style x:Key="AnotherButtonStyle" BasedOn="{StaticResource FancyButtonStyle}"
    TargetType="Button">
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0.2" Color="White" />
                <GradientStop Offset="0.5" Color="LightYellow" />
                <GradientStop Offset="0.9" Color="Orange" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

The last button has the AnotherButtonStyle applied:

```
<Button Width="200" Content="Style inheritance"
    Style="{StaticResource AnotherButtonStyle}" Margin="3" />
```

The result of all these buttons after styling is shown in Figure 35-18.

![](bbox=[0.78, 0.44, 0.95, 0.6])

# Resources

As you have seen with the styles sample, usually styles are stored within resources. You can define any freez-
able element within a resource. For example, the brush created earlier for the background style of the button
can itself be defined as a resource, so you can use it everywhere a brush is required.

The following example (code file StylesAndResources/ResourcesDemo.xaml) defines a
LinearGradientBrush with the key name MyGradientBrush inside the StackPanel resources.
button1 assigns the Background property by using a StaticResource markup extension to the resource
MyGradientBrush. Figure 35-19 shows the output from this XAML code:

```
<StackPanel x:Name="myContainer">
    <StackPanel.Resources>
        <LinearGradientBrush x:Key="MyGradientBrush" StartPoint="0,0"
            EndPoint="0,3.14">
            <GradientStop Offset="0.0" Color="LightCyan" />
            <GradientStop Offset="0.14" Color="Cyan" />
            <GradientStop Offset="0.7" Color="DarkCyan" />
        </LinearGradientBrush>
    </StackPanel.Resources>
    <Button Width="200" Height="50" Foreground="White" Margin="5"
        Background="{StaticResource MyGradientBrush}" Content="Click Me!" />
</StackPanel>
```

![](bbox=[0.78, 0.82, 0.94, 0.87])