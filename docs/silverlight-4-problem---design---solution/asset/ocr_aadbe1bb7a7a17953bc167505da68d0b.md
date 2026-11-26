# LISTING 10-1 (continued)

```
```
</data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGrid.Columns>
    </data:DataGrid>
    <data:DataGrid x:Name="MeasurementLogGrid"
    Style="{StaticResource ReadOnlyDataGrid}"
    <data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Measurements"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding
    Path=Measurement.measurement_name}"
    Style="{StaticResource
    DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Value"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding Path=value}"
    Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Unit"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding
    Path=MeasurementUnit.unit}"
    Style="{StaticResource
    DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
    </data:DataGrid>
    <TextBlock x:Name="DataNotShared" Text="Data is not being
    shared for this member" />
    </StackPanel>
</ScrollViewer>
</UserControl>
```
```

After creating the user interface for the MySpace application, you then need to make some modifications to the existing public journal settings page. Don't forget that you need to link the MySpace display name with an existing account here at FitnessTrackerPlus in order to populate the DataGrid