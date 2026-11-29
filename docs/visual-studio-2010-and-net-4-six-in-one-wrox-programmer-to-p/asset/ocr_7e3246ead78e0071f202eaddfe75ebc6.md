```
<GradientStop Color="Gray" Offset="1" />
</LinearGradientBrush>
</UserControl.Resources>
```

```
<Grid x:Name="LayoutRoot" Background="White">
    <TextBlock Text="I am stylish, am I not?" HorizontalAlignment="Center"
        VerticalAlignment="Center" FontFamily="(StaticResource FontFamily1)"
        FontSize="20" FontStyle="Italic" FontWeight="Bold"
        TextTrimming="WordEllipsis" Width="199"
        Effect="(StaticResource Effect1)"
        Foreground="(StaticResource ForegroundBrush)" />
    </TextBlock>
</Grid>
</UserControl>
```

Now, you can reuse the resources in any other control. For example, the resource with the key ForeGroundBrush can be reused in another TextBlock, or even to specify the stroke brush of a Rectangle:

```
<Rectangle Fill="White" Height="63" Width="121"
    Stroke="(StaticResource ForegroundBrush)" StrokeThickness="5" />
```

Of course, the Rectangle can only refer to the resource — if it is within the same UserControl. If you want to reuse the resource throughout your entire project, you can create a new resource dictionary and move it there, or make it truly global by putting it into the App.xaml resource directory.

Still, even with resources, if you want all your TextBlocks to look the same, you must set all the important properties to the proper resources. Styles to the rescue! A style is nothing more than a set of property setters. For example, you can collect the properties of the TextBlock into a style:

```
<Style x:Key="TextBlockStyle1" TargetType="TextBlock">
    <Setter Property="Foreground" Value="(StaticResource ForegroundBrush)" />
    <Setter Property="Effect" Value="(StaticResource Effect1)" />
    <Setter Property="FontFamily" Value="(StaticResource FontFamily1)" />
    <Setter Property="FontStyle" Value="(StaticResource Italics)" />
    <Setter Property="FontSize" Value="20" />
    <Setter Property="FontSize" Value="Italic" />
    <Setter Property="FontWeight" Value="Bold" />
</Style>
```

The Style definition is placed inside a resource dictionary — either within the UserControl, or an external one (such as the App.xaml). Using the previous style, the TextBlock definition is reduced to the following:

```
<TextBlock Text="I am stylish, am I not?" HorizontalAlignment="Center"
    VerticalAlignment="Center" Width="199"
    Style="(StaticResource TextBlockStyle1)" />
```