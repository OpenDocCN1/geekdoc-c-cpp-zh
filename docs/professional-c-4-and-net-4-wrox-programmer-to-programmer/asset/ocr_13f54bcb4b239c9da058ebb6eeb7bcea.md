| HEADEREDCONTENTCONTROL | DESCRIPTION |
|---|---|
| Expander | With the Expander control, you can create an “advanced” mode with a dialog box that, by default, does not show all information but that can be expanded by the user to show more information. In the unexpanded mode, header information is shown. In expanded mode, the control is visible. |
| GroupBox | The GroupBox control provides a border and a header to group controls. |
| TabItem | The TabItem controls are items within the class TabControl. The Header property of the TabItem defines the content of the header shown with the tabs of the TabControl. |

A simple use of the Expander control is shown in the next example. The Expander control has the property Header set to Click for more. This text is displayed for expansion. The content of this control is shown only if the control is expanded. Figure 35-10 shows the application with a collapsed Expander control. Figure 35-11 shows the same application with an expanded Expander control.

```
<Window x:Class="ExpanderDemo.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Expander Demo" Height="340" Width="500">
    <StackPanel>
        <TextBlock>Short information</TextBlock>
        <Expander Header="Additional Information">
            <Border BorderBrush="Black" Background="Yellow">
                <TextBlock Height="100" Background="White">
                    TextBlock HorizontalAlignment="Center"
                    VerticalAlignment="Center">
                    More information here!
                </TextBlock>
            </Border>
        </Expander>
    </StackPanel>
</Window>
```

code snippet ExpanderDemo/MainWindow.xaml

> To make the header text of the Expander control change when the control is expanded, you can create a trigger. Triggers are explained later in this chapter.

![](bbox=[0.14, 0.67, 0.36, 0.87])

FIGURE 35-10

![](bbox=[0.4, 0.67, 0.62, 0.87])

FIGURE 35-11