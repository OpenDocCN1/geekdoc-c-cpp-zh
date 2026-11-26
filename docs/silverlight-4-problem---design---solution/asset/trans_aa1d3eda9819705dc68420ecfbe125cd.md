
## 清单 10-1（续）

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

在为 MySpace 应用程序创建用户界面后，您还需要对现有的公共日记设置页面进行一些修改。请不要忘记，您需要在此处的 FitnessTrackerPlus 上将 MySpace 显示名称与现有帐户关联，以便用正确的条目填充 DataGrid 控件。实现此目的的最简单方法是在日记设置页面上添加一个字段，让用户输入其 MySpace 显示名称，从而关联两个帐户。用户也完全可能不希望将任何数据共享到其 MySpace 帐户。为了考虑到这种可能性，您应该添加另一个 CheckBox 控件来完全启用/禁用此功能。MySpace 应用程序需要先检查成员是否已启用共享到 MySpace。如果没有，则必须显示“数据未共享”语句。以下代码显示了在公共日记设置页面上支持 MySpace 共享设置所需的附加部分。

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

代码片段 journalSettings.xml

## 数据库

如前所述，您必须向现有的 profiles 表添加两个额外列，以同时支持启用/禁用 MySpace 共享功能以及关联两个帐户的 MySpace 显示名称。再次，您应使用 SQL Server Management Studio 编辑表并添加所需列。完成此操作后，您将得到更新后的 profiles 表，如图 10-6 所示的数据库关系图。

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

图 10-6

## 数据访问

数据访问层中所需的唯一工作是更新 Profile 实体类，以反映已添加到 profiles 表的新列。实现此目的的最简单方法是打开 Users.dbml 文件并删除 Profile 实体定义；然后将 profiles 表拖回设计器并重新生成。现在，Profile 条目将更新以包含其他属性。图 10-7 显示了反映更改的更新后的 Users.dbml 文件。
