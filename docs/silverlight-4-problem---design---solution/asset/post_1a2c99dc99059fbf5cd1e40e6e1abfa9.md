
## LISTING 10-1 (continued)

```
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" />
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=servings}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Serving Size"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Food.serving_size}" Style="{StaticResource DataGridTextBlock}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridColumn>
<data:DataGridTemplateColumn Header="CardioLog"
x:Name="CardioLogGrid" Style="{StaticResource
ReadOnlyDataGrid}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Cardio"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Duration"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=duration, StringFormat='H:mm:ss'}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Distance"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=distance}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
<data:DataGrid x:Name="WeightTrainingLogGrid"
Style="{StaticResource ReadOnlyDataGrid}">
<data:DataGridTemplateColumn>
<data:DataGridTemplateColumn.Header>
<TextBlock Text="Weight Training"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Reps"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=reps}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Weight"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=weight}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
<data:DataGrid x:Name="ActivityLogGrid" Style="{StaticResource
ReadOnlyDataGrid}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Activities"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Duration"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=duration, StringFormat="'hh:mm:ss'"}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
<data:DataGridTemplateColumn.CellTemplate>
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

After creating the user interface for the MySpace application, you then need to make some modifications to the existing public journal settings page. Don't forget that you need to link the MySpace display name with an existing account here at FitnessTrackerPlus in order to populate the DataGrid controls with the correct entries. The easiest way to achieve this is to add a field on the journal settings page that lets the users enter their MySpace display name in order to link the two accounts. It is also entirely possible that users won't want any data to be shared on their MySpace account. To account for that possibility, you should add another CheckBox control to enable/disable this feature entirely. The MySpace application needs to perform a check first to see if the member has enabled sharing to MySpace. If not, it must display the “Data not being shared” statement. The following code shows the additional section required to support the MySpace sharing settings on the public journal settings page.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_426_0.png)

```
<CheckBox x:Name="EnableMySpace" Content="Enable MySpace Sharing:"
IsChecked="{Binding Path=EnableComments}" Style="{StaticResource
JournalCheckBoxStyle}" />
<StackPanel Style="{StaticResource AboutTextStackPanelStyle}">
<StackPanel Style="{StaticResource JournalSettingsTextStyle}" />
<TextBox x:Name="MySpaceName" Text="{Binding Path=MySpaceName}"
Style="{StaticResource MySpaceTextBoxStyle}" />
</StackPanel>
```

Code snippet journalSettings.xml

## Database

As discussed earlier, you must add two additional columns to the existing profiles table in order to support both the enabling/disabling of the MySpace sharing feature, as well as the MySpace display name that links the two accounts. Once again, you should make use of SQL Server Management Studio to edit the table and add the required columns. Once this is completed, you should be left with the updated profiles table, as shown in the database diagram depicted in Figure 10-6.

| profiles |
| :--- |
| v |
| current_theme |
| about_text |
| share_journal |
| share_photos |
| share_videos |
| share_images |
| share_messages |
| enable_comments |
| enable_ratings |
| myspace_name |
| myspace_page_name |
| user_id |

FIGURE 10-6

## Data Access

The only work required in the data access layer is to update the Profile entity class to reflect the new columns that have been added to the profiles table. The easiest way to do this is to just open up the Users.dbml file and delete the Profile entity definition; then drag and drop the profiles table back on to the designer and rebuild. Now the Profile entry will update to include the additional properties. Figure 10-7 shows the updated Users.dbml file reflecting the changes.
