
在 AutoCompleteBox 旁边还会有一个用于创建自定义食物的按钮。在代码隐藏中，你将处理 Click 事件以显示自定义食物创建对话框。此按钮的 XAML 非常简单：

```
<Style x:Key="CustomFoodButtonStyle" TargetType="Button">
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="VerticalAlignment" Value="Center" />
    <Setter Property="FontSize" Value="10" />
    <Setter Property="Content" Value="Custom Food" />
</Style>
<Button x:Name="CustomFood" Style="{StaticResource CustomFoodButtonStyle}" />
```

代码片段 FoodLog.xaml

页面上的下一个主要控件是 GlobalCalendar。可以通过向页面添加以下命名空间来使用此控件：

```
xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Toolkit"
```

代码片段 FoodLog.xaml

如前所述，对此控件的增强最终将允许你更改特定日历日期的外观。这在 FitnessTrackerPlus 应用程序中尤其重要，因为用户将使用 GlobalCalendar 查看之前的食物日志条目。为了让用户知道哪些日期实际包含食物日志条目，你需要更改包含条目的日期的背景颜色。这个视觉线索让用户知道选择哪个日历日期，而不是强迫他们记住确切输入数据的日期。在以前版本的运行时中，根本无法更改特定日期的外观，但新的 GlobalCalendar 提供了一种出色的机制，让你创建自定义 CalendarDayButtonStyleSelector 类以及可使用选择器应用的自定义样式。你将在代码隐藏讨论中看到这一切如何工作，但目前只需知道 ValidLogDateSelector 和 InvalidLogDateSelector 的样式由 ValidLogDateSelector 类返回。

```
<!-- Calendar style is shared so it resides in App.xaml -->
<Style x:Key="CalendarStyle" TargetType="toolkit:GlobalCalendar">
    <Setter Property="SelectionMode" Value="SingleDate" />
</Style>
<toolkit:GlobalCalendar x:Name="Calendar" Style="{StaticResource CalendarStyle}">
    <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
        <fitnesstrackerplus_calendar:ValidLogDateSelector>
            <fitnesstrackerplus_calendar:ValidLogDateSelector.ValidDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background" Value="#FF999999" />
                </Style>
            </fitnesstrackerplus_calendar:ValidLogDateSelector.ValidDateStyle>
            <fitnesstrackerplus_calendar:ValidLogDateSelector.InvalidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background" Value="#FFFFFF" />
                </Style>
            </fitnesstrackerplus_calendar:ValidLogDateSelector.InvalidLogDateStyle>
        </fitnesstrackerplus_calendar:ValidLogDateSelector>
    </toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
</toolkit:GlobalCalendar>
```

代码片段 FoodLog.xaml

前面的代码中有一点我想提请你注意。请注意，ValidLogDateStyle 和 InvalidLogDateStyle 中定义的样式均基于 BasicDayButtonStyle。BasicDayButtonStyle 是 GlobalCalendar 的一部分，并在 App.xaml 中需要以下命名空间声明。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_227_0.png)

```
xmlns:toolkit_primitives="clr-namespace:System.Windows.Controls.Primitives;assembly=System.Windows.Controls.Toolkit"
```

代码片段 App.xaml

你还需要在 App.xaml 文件中包含完整的 BasicDayButtonStyle 定义，以便 BasedOn 属性能够正确工作。我不会列出该特定样式，因为它非常庞大，但如果你查看 App.xaml，将在那里找到完整的声明。既然你已经设计了几个样式，GlobalCalendar 究竟如何使用它们呢？实际上，GlobalCalendar 正在查找 CalendarDayButtonStyleSelector 的自定义实现。在此示例中，该实现就是 ValidLogDateSelector 类。

你应该在 Silverlight 项目中创建一个名为 Utility 的新文件夹，并将新类添加到项目中。通常，此讨论可以推迟到业务逻辑讨论中，但我想在 XAML 代码仍然记忆犹新时向你展示这是如何工作的。添加类后，GlobalCalendar 将调用 SelectStyle 方法，传入当前日期和按钮容器对象。在此方法中，你可以将日期与有效食物日志日期列表进行比较，看是否匹配。如果日期在列表中，则返回 ValidLogDateStyle；否则，返回 InvalidLogDateStyle。清单 5-1 显示了 ValidLogDateSelector 类的代码：

## 清单 5-4: ValidLogDateSelector.cs

![](img/48bd489c833bd759ce4dd6ba5f9656fe_228_0.png)

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Data;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Utility
{
    public class ValidLogDateSelector:
        CalendarDayButtonStyleSelector
    {
        private static List<DateTime> ValidLogDates = new List<DateTime>();
        private static FoodContext context = new FoodContext();

        public Style ValidLogDateStyle { get; set; }
        public Style InvalidLogDateStyle { get; set; }

        public ValidLogDateSelector()
        {
            context.GetLogEntryDates(Globals.CurrentUser.id,
                DatesLoaded) =>
            {
                if (!DatesLoaded.HasError)
                {
                    IEnumerator<DateTime> enumerator =
                        DatesLoaded.Value.GetEnumerator();
                    ValidLogDates.Clear();
                    while (enumerator.MoveNext())
                        ValidLogDates.Add(enumerator.Current.Date);
                }
            }, null);
        }

        public override Style SelectStyle(DateTime day,
            GlobalCalendarDayButton container)
        {
            if (ValidLogDates.Contains(day.Date))
                return ValidLogDateStyle;
            return InvalidLogDateStyle;
        }
    }
}
```

如你所见，在构造函数中，你正在获取当前登录用户包含日志条目的日期列表。该列表需要是静态的，因为 SelectStyle 方法将为每个当前显示的日期调用。因此，如果用户切换到不同的月份，你需要再次执行查找逻辑。你很快就会看到 GetLogEntryDates 方法的业务逻辑，但目前只需知道它将返回包含食物日志条目的有效 DateTime 对象列表。

最后，在经历了所有这些之后，你只剩下 DataGrid 控件。在将普通的旧 DataGrid 直接添加到用户界面之前，有几件事需要考虑。请记住，你希望用户对其食物日志数据拥有完整的 CRUD 功能。这意味着你需要考虑希望用户如何删除条目。许多简单的 DataGrid 定义仅为每一行包含一个删除按钮。我从来都不是这个的大粉丝，更倾向于为单个行提供可选择的 CheckBox 控件，并在标题中提供一个 CheckBox 以全选/取消全选所有条目。

如果你过去使用过 DataGrid 控件，那么你可能已经知道这些难题：

- 你不能简单地将 CheckBox 控件添加到给定 DataGrid 列的标题中。相反，你需要创建一个自定义标题样式，在其模板中包含上述 CheckBox 控件。

- 尽管 DataGrid 控件包含内置的 CheckBox 列，但你必须将其绑定到食物日志条目中的某个属性，才能使其正确工作。你其实不想为此单独设置一个字段。因此，为了实现单个行的 CheckBox，你必须依赖自定义列模板。

说了这么多，以下是 DataGrid 控件的 XAML，其中包含带有 CheckBox 控件的自定义标题样式。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_229_0.png)

```
<Style x:Key="DataGrid" TargetType="data:DataGrid">
    <Setter Property="AutoGenerateColumns" Value="False" />
    <Setter Property="IsReadOnly" Value="False" />
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="HorizontalScrollBarVisibility" Value="Auto" />
    <Setter Property="CanUserResizeColumns" Value="True" />
    <Setter Property="SelectionMode" Value="Single" />
    <Setter Property="ColumnWidth" Value="SizeToHeader" />
</Style>
<Style x:Key="DataGridColumnHeaderCheckBox"
    TargetType="data:primitives:DataGridColumnHeader">
    <Setter Property="Foreground" Value="#FF444444" />
    <Setter Property="HorizontalContentAlignment" Value="Center" />
    <Setter Property="VerticalContentAlignment" Value="Center" />
    <Setter Property="FontSize" Value="10.5" />
    <Setter Property="FontWeight" Value="Bold" />
    <Setter Property="IsTabStop" Value="False" />
    <Setter Property="SeparatorBrush" Value="#FFC9CACA" />
    <Setter Property="Padding" Value="4,4,3,4" />
    <Setter Property="Template">
        <ControlTemplate>
```
