![](bbox=[0.165, 0.102, 0.875, 0.388])

The following example shows how to specify an event handler for the SelectedItemChanged event for getting selected city name.

# SelectedItemChanged event – C# Code

```
private void treeViewCountry_SelectedItemChanged (object sender,
    RoutedPropertyChangedEventArgs<object> e)
{
    // Get selected tree view item
    TreeViewItem item = (TreeViewItem) e.NewValue;
    if (item!=null)
    {
        textBlockTitle.Text =
            Convert.ToString (item.Header);
    }
}
```

The following demo shows the usage of the SelectedItemChanged event to get city name from TreeViewItem element.