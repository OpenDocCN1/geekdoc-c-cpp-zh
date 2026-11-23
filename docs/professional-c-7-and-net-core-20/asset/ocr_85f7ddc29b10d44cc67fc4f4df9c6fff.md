```
<AdaptiveTrigger MinWindowWidth="320" />
</VisualState.StateTriggers>
<VisualState.Setters>
    <Setter Target="OverflowContainer1.Visibility" Value="Collapsed" />
    <Setter Target="OverflowContainer2.Visibility" Value="Collapsed" />
    <Setter Target="Column3.Width" Value="0" />
    <Setter Target="Column2.MinWidth" Value="0" />
    <Setter Target="Column3.MinWidth" Value="0" />
</VisualState.Setters>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

> NOTE Adaptive triggers are discussed in Chapter 33.

When you run the application, you can see the overflow with a wide screen size and two overflow controls (see Figure 36-16), a medium screen size and one overflow control (see Figure 36-17), or a narrow screen without overflow controls (see Figure 36-18).

![](bbox=[0.1, 0.39, 0.88, 0.78])

FIGURE 36-16