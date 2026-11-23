```
Content="M.B.A" Height="16"
HorizontalAlignment="Left" Margin="110,161,0,0"
Name="checkBox1" VerticalAlignment="Top" Tag="0"
IsChecked="True" />
<CheckBox
Content="B.A" Height="16" HorizontalAlignment="Left"
Margin="169,161,0,0" Name="checkBox2"
VerticalAlignment="Top" Tag="1" />
```

The following graphic shows an example of two CheckBoxes with contents are "M.B.A" and "B.A".

![](bbox=[0.25, 0.39, 0.78, 0.62])

In case of inserting image for check box controls, you can Image control and TextBlock controls as following example.

# CheckBox control - XAML Code

```
<CheckBox Height="16" HorizontalAlignment="Left" Name="checkBox3"
VerticalAlignment="Top" Margin="352,161,0,0" >
<CheckBox.Content>
<StackPanel Orientation="Horizontal">
<Image Source="/WpfApp1;
component/Images/hot.gif"
Stretch="None" />
<TextBlock Text="M.B.S" />
```