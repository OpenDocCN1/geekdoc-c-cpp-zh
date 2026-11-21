```
<Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
</Style>
<Window.Resources>
<Grid
Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Margin="169,84,34,0" Name="button1" Height="23"
VerticalAlignment="Top">
<Button Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Height="23" Margin="0,0,0,0" Name="button2"
Width="76" />
<Image Panel.ZIndex="0" Margin="0,0,0,0" Name="image1">
<Image.Source>
<BitmapImage UriSource="Bell.gif" />
</Image.Source>
</Image>
</Grid>
</Window>
```

Both buttons now appear in the Design View window using the same style.

The code you have just entered references the button style by using the StaticResource keyword rather than the DynamicResource keyword. The scoping rules of static resources are like those of C# in that they require you to define a resource before you can reference it. In step 1 of this exercise, you referenced the buttonStyle style above the XAML code that defined it, so the style name was not actually in scope. This out-of-scope reference works because using DynamicResource defers until run time the time at which the resource reference is resolved, at which point the resource should have been created.

Generally speaking, static resources are more efficient than dynamic ones because they are resolved when the application is built, but dynamic resources give you more flexibility. For example, if the resource itself changes as the application executes (you can write code to change styles at run time), any controls referencing the style using StaticResource will not be updated, but any controls referencing the style using DynamicResource will be.

> Note There are many other differences between the behavior of static and dynamic resources and restrictions on when you can reference a resource dynamically. For more information, consult the .NET Framework documentation provided with Visual Studio 2010.

There is still a little bit of repetition involved in the definition of the style; each of the properties (background, foreground, and font family) explicitly state that they are button properties. You can remove this repetition by specifying the TargetType attribute in the Style tag.