```
</Grid>
    </DataTemplate>
</GridView.ItemTemplate>
</GridView>

<Border x:Name="DetailsPaneBorder"
        Width="450"
        Background="White"
        Grid.Column="1">
    <Grid Margin="20,0,20,0*">
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
            <ColumnDefinition />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <Grid.RowDefinitions>
            <RowDefinition Height="15" />
            <RowDefinition Height="Auto" />
            <!- - Date -->
            <RowDefinition Height="Auto" />
            <!- - Sub Total -->
            <RowDefinition Height="Auto" />
```