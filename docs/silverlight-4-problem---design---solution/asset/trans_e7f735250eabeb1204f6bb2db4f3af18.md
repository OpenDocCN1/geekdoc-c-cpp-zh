

<CheckBox x:Name="DeleteEntry"
Style="{StaticResource DataGridCheckBox}" />
</DataTemplate>
</DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
</data:DataGrid>

Code snippet ExerciseLog.xaml 可用

## 使用 DomainDataSource 控件

在向页面添加 DataGrid 控件后，您需要决定在此处使用的数据绑定实现方式。在上一页中，所有数据绑定逻辑都是通过直接使用 DomainContext 对象在代码隐藏中处理的。虽然您可以在此处直接使用 DomainContext 来实现数据绑定，但您需要添加大量自定义代码来适当筛选 DataGrid 控件，以便它们根据正在记录的锻炼类型显示相应的条目。

与其走这条路，不如我向您介绍一个包含在 WCF RIA Services Framework 中的新控件，它可以实现更平滑的实现，只需在代码隐藏中编写极少量代码，并提供对筛选、分页、排序和分组的内置支持。这个新控件就是 DomainDataSource 控件，它是 WCF RIA Services Framework 最酷的新功能之一。ASP.NET 开发者始终拥有大量数据控件，可用于在 ASP.NET 页面中以声明方式执行数据绑定功能，且代码隐藏页面中只需编写少量代码。其中大多数控件甚至还为数据对象提供了对 CRUD 操作的内置支持。有了 DomainDataSource 控件，Silverlight 开发者终于拥有了与传统 ASP.NET 数据绑定控件类似的解决方案。开始使用 DomainDataSource 之前，您首先需要在锻炼日志页面顶部添加以下命名空间声明：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_269_0.png)

```
xmlns:ria_controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Ria"
xmlns:ria_data="clr-namespace:System.Windows.Data;assembly=System.Windows.Controls.Ria"
```

Code snippet ExerciseLog.xaml

然后，您应该在先前定义的每个 DataGrid 控件下方添加一个 DomainDataSource 控件，从而得到以下 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_269_1.png)

```
<data:DataGrid x:Name="CardioDataGrid">
<ria_controls:DomainDataSource x:Name="CardioData"
</ria_controls:DomainDataSource>
<data:DataGrid x:Name="WeightTrainingLogGrid">
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

<data:DataGrid x:Name="ActivityLogGrid">
<ria_controls:DomainDataSource x:Name="ActivityData"
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

在每个 DataGrid 控件下方添加 DomainDataSource 控件后，您现在需要告诉控件如何加载所需数据。DomainDataSource 依赖于在 XAML 声明中包含的底层 DomainContext 对象，如以下代码所示：

```
<ria_controls:DomainDataSource x:Name="CardioData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

页面加载时，DomainDataSource 将实例化一个新的 ExerciseContext 实例。除了 DomainContext 之外，您还需要指定用于加载 DomainContext 的方法。在此示例中，您希望将 GetExerciseLogEntries 分配为 QueryMethod：

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

通过将 AutoLoad 设置为 true，DomainDataSource 将在页面加载时自动执行查询，并将请求的实体加载到底层 DomainContext 中。完成 DomainDataSource 声明后，您还需要修改 DataGrid 控件，以确保 ItemsSource 属性绑定到 DomainDataSource 加载的数据，使用以下代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_0.png)

```
<data:DataGrid x:Name="CardioLogGrid" ItemsSource="{Binding Path=Data, ElementName=CardioData}"
<data:DataGrid x:Name="WeightTrainingLogGrid" ItemsSource="{Binding Path=Data, ElementName=WeightTrainingData}"
<data:DataGrid x:Name="ActivityLogGrid" ItemsSource="{Binding Path=Data, ElementName=ActivityData}"
```

Code snippet ExerciseLog.xaml

如果 GetExerciseLogEntries 方法不需要其他参数，您的工作就完成了，加载页面将导致所有三个 DataGrid 控件都从 DomainDataSource 加载数据。但实际上，由于 GetExerciseLogEntries 方法实际上需要当前用户的 ID 和条目日期，指定的查询方法将失败。话虽如此，要使此解决方案正常工作，似乎仍有其他工作要完成。让我们先快速了解一下每个 DomainDataSource 控件中如何使用 DomainContext。目前，每个控件都有自己定义的 DomainContext。由于三个控件实际上都将从同一表加载数据，但根据要求进行筛选，您应该能够在所有三个 DomainDataSource 控件之间共享一个通用的 DomainContext 对象。为此，您需要在页面顶部的 page.Resources 部分中添加一个新的 ExerciseContext。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_1.png)

```
<navigation:Page.Resources>
<fitnesstrackerplus:ExerciseContext x:Key="ExerciseContext" />
</navigation:Page.Resources>
```

Code snippet ExerciseLog.xaml

接下来，您需要修改所有三个 DomainDataSource 控件，在 XAML 代码中指向此 ExerciseContext 实例：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_2.png)

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}"
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

这样做，您可以确保所有三个控件都绑定到同一个 ExerciseContext 实例。现在您只需为指定的查询方法配置所需参数并设置筛选，以便每个 DataGrid 仅显示指定锻炼类型的锻炼日志条目。配置 DomainDataSource 控件以使用自定义参数并不十分困难。该控件可以以 Parameter 或 ControlParameter 声明的形式支持自定义参数。每当用户从 GlobalCalendar 控件选择新日期时，条目日期参数都会更改。做出选择后，您应刷新所有 DataGrid 数据以反映所选日期。这非常适合使用 ControlParameter。您只需添加 QueryParameters 声明以及一个新的 ControlParameter，该参数将 GlobalCalendar 的 SelectedDate 属性分配给 GetExerciseLogEntries 方法的 entry_date 参数。ControlParameter 还包含一个 RefreshDataEvent 属性，用于告知 DomainDataSource 在指定控件事件触发时重新加载其数据；在此示例中，该事件是 GlobalCalendar 控件上的 SelectedDatesChanged 事件。以下是 ControlParameter 的 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_272_0.png)

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:DomainDataSource.QueryParameters>
<ria_controls:ControlParameter ParameterName="entry_date"
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:ControlParameter ParameterName="entry_date"
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:ControlParameter ParameterName="entry_date"
```

