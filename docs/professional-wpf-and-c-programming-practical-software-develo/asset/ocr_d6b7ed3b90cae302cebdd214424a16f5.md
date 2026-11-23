```
<GridViewColumn Header="Order No" Width="50"
DisplayMemberBinding="{Binding OrderNo}" />
<GridViewColumn Header="Order Date" Width="100"
DisplayMemberBinding="{Binding OrderDate}" />
<GridViewColumn Header="Client Name" Width="150"
DisplayMemberBinding="{Binding ClientName}" />
<GridViewColumn Header="Address " Width="225"
DisplayMemberBinding="{Binding Address}" />
<GridViewColumn Header="Amount" Width="80"
DisplayMemberBinding="{Binding Amount}" />
</GridView>
</ListView.View>
</ListView>
```

The following illustration shows a simple ListView with sale orders of 3 countries and their cities.

![](bbox=[0.16, 0.48, 0.87, 0.77])

The following example shows how to add an item into ListView control programmatically by using C# code.

# Click event – C# Code

```
private void buttonLoad_Click(object sender, RoutedEventArgs e)
```