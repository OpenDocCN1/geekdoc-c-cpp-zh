

现在你已为计算器控件界面逻辑制定了稳固的设计，需要为特定的计算器控件本身设计实际的用户界面。对于 BodyMassIndexCalculator，你需创建一个数据输入屏幕，允许输入满足 BMI 计算公式的数值，即 weight(kg)/height² (m²)。这意味着要添加一些用于计算的身高和体重 TextBox 控件。你还应添加一个 Button 控件来执行实际计算，并向测量日志页面触发 CalculationComplete 事件。

## 解决方案

到此，你已完成所有指定的设计细节，再次是时候查看本章的解决方案了。在本节中，你将创建一个图像上传机制，该机制使用 ASP.NET 项目中的自定义 HTTP 处理程序。你还将了解如何在加载 DataGrid 控件时对其进行修改，以支持显示需要使用计算器控件的测量项。本解决方案不会涵盖前两章中已介绍的一些 DataGrid 逻辑。你已经了解如何实现全选/取消全选 DataGrid 项的逻辑，也了解如何使用 DomainContext 和新的 DomainDataSource 控件删除现有条目。与其在这里为测量日志页面介绍非常相似的代码，不如将重点放在图像上传、创建新条目、自定义测量以及当然的计算器控件上。如果你需要回顾如何从 DomainDataSource 或 DomainContext 删除条目，可以随时跳回第 5 章和第 6 章，或者启动 Visual Studio 查看测量日志页面的源代码。

## 测量日志页面

测量日志的解决方案部分将包括页面所需用户界面组件的简要概述，随后是常规的数据库、数据访问、业务逻辑和用户界面代码隐藏格式。同样，解决方案的重点将放在图像上传实现和计算器插件系统上。

## 用户界面

测量日志的用户界面由常规的 DockPanel 容器以及用于保存所有可用测量项的 ComboBox 控件组成；一个用于让用户创建新自定义测量项的 Button 控件；GlobalCalendar，使用户在有正当理由时可以查看过去、现在和未来的测量项；以及一个用于保存所有正在记录的条目的 DataGrid。显示用户界面所需的 XAML 代码可能是三个日志页面中最简单的。你已经见过之前日志页面中使用的 DockPanel 容器设置，因此无需再次介绍该区域。相反，让我们从包含 ComboBox 控件和自定义测量按钮的主数据输入区域开始。以下是数据输入区域的 XAML：

```xml
<StackPanel Style="{StaticResource MeasurementEntryStackPanelStyle}">
    <ComboBox x:Name="Measurements"
        Style="{StaticResource MeasurementEntryComboBoxStyle}"
        DisplayMemberPath="measurement_name" />
    <Button x:Name="CustomMeasurement" Style="{StaticResource CustomMeasurementButtonStyle}" />
</StackPanel>
```

### 代码片段 MeasurementLog.xaml

XAML 代码相当简单，理应如此。你希望用户只需从 ComboBox 中可用的测量项快速选择，以便在测量日志中创建实际条目。然后他们会回去更新各个条目的数值和计量单位，就像处理食物和锻炼一样。

接下来是 DataGrid 的 XAML。此 DataGrid 将使用上一章中使用的 DomainDataSource 控件进行绑定。在以下 XAML 代码中，请注意测量名称模板目前只是一个 TextBlock 控件。如果测量具有需要提供的关联计算器插件以协助输入测量值，则此模板将更改为 HyperlinkButton。你将在代码隐藏页面的介绍中了解该功能的工作原理。

```xml
<data:DataGrid x:Name="MeasurementLogGrid" Style="{StaticResource DataGrid}"
    ItemsSource="{Binding Path=Data, ElementName=MeasurementData}" >
    <data:DataGrid.Columns>
        <data:DataGridTemplateColumn Header="Measurements"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=Measurement.measurement_name}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Value"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=value}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
            <data:DataGridTemplateColumn.CellEditingTemplate>
                <DataTemplate>
                    <TextBox Text="{Binding Path=value, Mode=TwoWay}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellEditingTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Unit"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=MeasurementUnit.unit}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
            <data:DataGridTemplateColumn.CellEditingTemplate>
                <DataTemplate>
                    <ComboBox x:Name="Units"
                        DisplayMemberPath="MeasurementUnit.Unit" ItemsSource="{Binding Path=MeasurementUnit.MeasurementUnit}" SelectedItem="{Binding Path=MeasurementUnit, Mode=TwoWay, Converter={StaticResource MeasurementUnitConverter}}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellEditingTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn HeaderStyle="{StaticResource DataGridColumnHeaderCheckBox}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock x:Name="DeleteEntry" Style="{StaticResource DataGridCheckBox}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
        </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
</data:DataGrid>
<ria:DomainDataSource x:Name="MeasurementData"
    DataName="GetMeasurementLogEntries" AutoLoad="True"
    QueryName="GetMeasurementLogEntries">
    <ria:controls:DomainDataSource.QueryParameters>
        <ria:controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria:controls:DomainDataSource.QueryParameters>
</ria:DomainDataSource>
```

### 代码片段 MeasurementLog.xaml

DataGrid 中唯一其他值得关注的区域是计量单位的 CellEditingTemplate 列。你将显示一个包含与测量关联的所有计量单位的 ComboBox。必须确保将 SelectedItem 属性绑定到分配给实际测量日志条目对象的计量单位，而不是绑定到计量单位集合本身，否则双向数据绑定将失败。

GlobalCalendar 的 XAML 代码使用了与之前页面完全相同的技术，以确保带有有效日志条目的日期以不同的样式显示。

以下是 GlobalCalendar 声明的 XAML：

```xml
<StackPanel Style="{StaticResource CalendarPanelStyle}">
    <toolkit:GlobalCalendar x:Name="Calendar"
        Style="{StaticResource CalendarStyle}">
        <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
            <fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector>
                <fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector.ValidLogDateStyle>
                    <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                        <Setter Property="Background" Value="#FF999999" />
                    </Style>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_312_0.png)

