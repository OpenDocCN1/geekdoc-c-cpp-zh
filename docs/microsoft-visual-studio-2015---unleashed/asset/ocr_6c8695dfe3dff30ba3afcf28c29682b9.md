```
```xml
<ListView x:Name="ListViewMeals"
    ItemsSource="{Binding Meals}"
    SelectionChanged="ListViewMeals_SelectionChanged"
    Tapped="ListViewMeals_Tapped" >
    <ListView.ItemTemplate>
        <DataTemplate>
            <StackPanel Margin="0,0,0,17">
                <TextBlock Text="{Binding DateString}"
                    TextWrapping="Wrap"
                    Style="{StaticResource ListViewItemTextBlockStyle}" />
                <TextBlock Text="{Binding Description}"
                    TextWrapping="Wrap"
                    Margin="12,-6,12,0"
                    Style="{StaticResource GroupHeaderTextBlockStyle}"
                    FontSize="14" />
            </StackPanel>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```
```