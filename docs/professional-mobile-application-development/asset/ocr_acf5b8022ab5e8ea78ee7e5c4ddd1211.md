```
<d:League>TBD (delete 5/10/11)</d:League>
</m:properties>
</content>
</entry>
```

In Figure 8-17 you see that the ItemsSource for the ListBox has been marked as the binding container, and the two TextBlocks in the Data Template have the bindings to the League and Name properties. Please remember that casing is important.

# PANORAMA ITEM

```
<controls:Panorama Title="derby girls">
<controls:PanoramaItem Header="names">
<ListBox x:Name="DerbyNamesList"
Margin="0,0,-12,0" ItemsSource="{Binding}">
<ListBox.ItemTemplate>
<DataTemplate>
<StackPanel Margin="0,0,0,17" Width="432">
<TextBlock Text="{Binding Name}"
TextWrapping="Wrap" Margin="12,-6,12,0"
Style="{StaticResource PhoneTextExtraLargeStyle}" />
<TextBlock Text="{Binding League}"
TextWrapping="Wrap" Margin="12,-6,12,0"
Style="{StaticResource PhoneTextSmallStyle}" />
</StackPanel>
</DataTemplate>
</ListBox.ItemTemplate>
</ListBox>
</controls:PanoramaItem>
</controls:Panorama>
```

> **WHEN WILL THEN BE NOW?**
> 
> The Panorama item has the reference to the StaticResource of PhoneTextExtraLargeStyle. This is what I was mentioning earlier in the “Metro” section. This is a system property that I am leveraging to get the instant UI update when the system theme is changed.

Now that you have the ListBox ready to be bound to you can load content from the service.

In the WCF Data Services namespaces you receive access to specialized collections for working from remote data. The DataServiceCollection<T> object holds the dynamic entities bound from the web service.

Because you are only querying the base set of data and not passing any parameters to the query, the data binding method is very simple. You first create a collection of type DerbyName to hold the data. Bind that collection to the ItemsSource property of the list you want the data bound to. Assign a callback to the LoadCompleted event on the collection (this is a great place for exception handling), and set your query (in this case /DerbyNames because you want all the names on the system). Then you bind the collection asynchronously with the web service by running your query.