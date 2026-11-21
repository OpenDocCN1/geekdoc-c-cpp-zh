![](bbox=[0.02, 0.09, 0.34, 0.33])

Figure 17-22 The window displayed by the code in Figure 17-21

![](bbox=[0.38, 0.24, 0.91, 0.34])

Figure 17-23 The window displayed by the code in Figure 17-21 after the user alters the size

> NOTE If you drag TextBox objects onto the Window in the IDE instead of creating them using the code in Figure 17-21, your output might not resemble Figure 17-22 unless you delete the automatically generated Height, Width, and Margin settings.

> NOTE The project that contains the windows displayed in Figures 17-22 and 17-23 is in the WpfDemo2 folder on your Student Data Disk.

Figure 17-24 shows the code between the <Grid> tags with a newly added TextBox in the shaded statement. This TextBox is docked to the right side of the containing Grid, so now TextBoxes are anchored to all four sides, and the area left over for the last TextBox is in the center of the Grid. Figure 17-25 shows the application when it first executes, and Figure 17-26 shows the application after the user has significantly reduced the Window's size.

```
<Grid>
    <DockPanel>
        <TextBox Backgrounds="Yellow" DockPanel.Dock="Top">
        This is the top</TextBox>
        <TextBox Backgrounds="Yellow" DockPanel.Dock="Bottom">
        This is the bottom</TextBox>
        <TextBox Backgrounds="Honeydew" DockPanel.Dock="Left">
        This is left</TextBox>
        <TextBox Backgrounds="Honeydew" DockPanel.Dock="Right">
        This is rights</TextBox>
        <TextBox Backgrounds="LightCoral">
        This always fills the space left over.</TextBox>
    </DockPanel>
</Grid>
```

Figure 17-24 XAML code that docks five TextBox objects