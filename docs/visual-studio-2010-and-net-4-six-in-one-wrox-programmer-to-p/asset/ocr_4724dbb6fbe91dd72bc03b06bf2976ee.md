visual tree only for those items that are visible in the current scroll window. By redefining the ItemsPanelTemplate, the default VirtualizingStackPanel can be replaced with any container item — such as a WrapPanel, or even a RadialPanel that arranges the items in a circle. However, for this example, a StackPanel with a horizontal layout will do.

```
<UserControl.Resources>
    <DataTemplate x:Key="AuthorTemplate">
        <StackPanel Width="100">
            <TextBlock Text="{Binding Name}" x:Name="tbName" />
            <TextBlock Text="{Binding Chapters}" TextTrimming="WordEllipsis" />
        </StackPanel>
    </DataTemplate>
    <ItemsPanelTemplate x:Key="ItemsPanelTemplate1">
        <StackPanel Orientation="Horizontal"/>
    </ItemsPanelTemplate>
</UserControl.Resources>
```

And to reference the newly created ItemsPanelTemplate, the declaration of the ListBox changes to the following:

```
<ListBox x:Name="myListBox" Height="160" Margin="8,8,8,0" VerticalAlignment="Top"
    ItemTemplate="{StaticResource AuthorTemplate}"
    ItemsPanel="{StaticResource ItemsPanelTemplate}"/>
```

The result can be seen on Figure 8-23.

The selected item still retains the default selection border. This is where the ItemsContainer style comes into the scene. The default style defines the following VisualStateGroups:

+   - CommonStates for mouseover and disabled
+   - FocusStates for focused/unfocused look
+   - LayoutStates for adding fancy transitions when an item is loaded or unloaded (that is, removed)
+   - removalStates for handling selections

The sample to demonstrate ItemContainerStyle rotates the selected item 180 degrees with a little bounty effect. It is fun, but not something to use in a business application. Listing 8-15 shows the final XAML illustrating ItemTemplate, ItemsPanelTemplate, and ItemContainerStyle.

![](bbox=[0.53, 0.48, 0.9, 0.55])

# LISTING 8-15: DatabindingTemplates.xaml

```
<UserControl x:Class="TemplatesDemos.DatabindingTemplates"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```