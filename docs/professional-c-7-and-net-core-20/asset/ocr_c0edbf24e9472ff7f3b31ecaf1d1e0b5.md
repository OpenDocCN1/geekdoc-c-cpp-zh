```
Value="{LastNameLabel}" />
    <Setter Target="Image.(RelativePanel.Below)" Value="LastNameText" />
    <Setter Target="Image.(RelativePanel.AlignHorizontalCenterWith)" Value="LastNameText" />
</VisualState.Setters>
</VisualState>
<VisualState x:Name="NarrowState">
    <VisualState.StateTriggers>
        <AdaptiveTrigger MinWindowWidth="320" />
    </VisualState.StateTriggers>
    <VisualState.Setters>
        <Setter Target="LastNameText.(RelativePanel.Below)" Value="FirstNameLabel" />
        <Setter Target="FirstNameLabel.(RelativePanel.Below)" Value="FirstNameText" />
        <Setter Target="LastNameLabel.(RelativePanel.Below)" Value="FirstNameText" />
        <Setter Target="LastNameText.(RelativePanel.Below)" Value="LastNameLabel" />
        <Setter Target="Image.(RelativePanel.Below)" Value="LastNameText" />
        <Setter Target="OptionalImage.Visibility" Value="Collapsed" />
    </VisualState.Setters>
</VisualState>
</VisualStateManager.VisualStateGroups>
```

You can establish the minimum window width needed by the application by setting the SetPreferredMinSize with the ApplicationView class (code file LayoutSamples/app.xaml.cs):

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    ApplicationView.GetForCurrentView().SetPreferredMinSize(
        new Size { Width = 320, Height = 300 });
    ...
}
```

When you run the application, you can see different layout arrangements with the smallest width (see Figure 33-41), a medium width (see Figure 33-42), and the maximum width (see Figure 33-43).

![](bbox=[0.15, 0.58, 0.56, 0.92])

# FIGURE 33-41