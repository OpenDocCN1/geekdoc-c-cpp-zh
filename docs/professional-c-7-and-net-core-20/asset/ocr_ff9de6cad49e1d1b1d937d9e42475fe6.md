```
</Popup.ChildTransitions>
</Popup>
<Popup X:Name="popup2" Width="200" Height="90" Margin="60">
    <Border Background="Red" Width="100" Height="60">
        <Border>
        </Border>
    </Border>
</Popup>
<Popup.ChildTransitions>
    <TransitionCollection>
        <PopupThemeTransition />
    </TransitionCollection>
</Popup.ChildTransitions>
</Popup>
<Popup X:Name="popup3" Margin="60" Width="200" Height="90">
    <Popup.ChildTransitions>
        <Border Background="Green" Width="100" Height="60">
            <Border>
            </Border>
        </Border>
    </Popup.ChildTransitions>
</Popup>
</StackPanel>
```

The code-behind file opens and closes the Popup controls by setting the IsOpen property. This in turn starts the transition (code file Transitions/PaneTransitionUserControl.xaml):

```
private void OnShow(object sender, RoutedEventArgs e)
{
    popup1.IsOpen = true;
    popup2.IsOpen = true;
    popup3.IsOpen = true;
}
```

```
private void OnHide(object sender, RoutedEventArgs e)
{
    popup1.IsOpen = false;
    popup2.IsOpen = false;
    popup3.IsOpen = false;
}
```

When you run the application, you can see that the PopupThemeTransition looks good for opening Popup and Flyout controls. The PaneThemeTransition opens the popup slowly from the right side. This transition can also be configured to open from other sides by setting properties, and thus is best for panels, such as the settings bar, that move in from a side.

# Transitions for Items

Adding and removing items from an item's control also defines a transition. The following ItemsControl makes use of the EntranceThemeTransition and RepositionThemeTransition. The EntranceThemeTransition is used when an item is added to the collection; the RepositionThemeTransition is used when items are re-arranged—for example, by removing an item from the list (code file Transitions/ListItemThemeUserControl.xaml):

```
<ItemsControl Grid.Row="1" x:Name="list1">
    <ItemsControl.ItemContainerTransitions>
        <TransitionCollection>
            <EntranceThemeTransition />
            <RepositionThemeTransition />
        </TransitionCollection>
    </ItemsControl.ItemContainerTransitions>
    <ItemsControl>
        <ItemControl Grid.Row="1" Grid.Column="1" x:Name="list2" />
    </ItemsControl>
```