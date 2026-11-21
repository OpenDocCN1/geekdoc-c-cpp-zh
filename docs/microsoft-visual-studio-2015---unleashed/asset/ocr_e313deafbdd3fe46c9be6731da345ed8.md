```
<GridView x:Name="GridViewMeals"
    Grid.Column="0"
    ItemsSource="{Binding Meals}"
    Tapped="GridViewMeals_Tapped" >
<GridView.ItemTemplate>
<DataTemplate>
<Grid HorizontalAlignment="Stretch">
    <Grid.RowDefinitions>
        <RowDefinition Height="auto"/>
        <RowDefinition Height="auto"/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="250" />
    </Grid.ColumnDefinitions>
    <TextBlock Text="{Binding DateString}"
        Grid.Row="0"
        TextWrapping="Wrap"
        HorizontalAlignment="Left"
        Style="{StaticResource HeaderTextBlockStyle}"
        FontSize="32" />
    <TextBlock Text="{Binding Description}"
        Grid.Row="1"
        TextWrapping="Wrap"
```