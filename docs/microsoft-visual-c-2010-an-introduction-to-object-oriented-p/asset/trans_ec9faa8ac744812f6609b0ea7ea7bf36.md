

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_588_0.png)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_588_1.png)

图 12-16 字符串集合编辑器填充 ListBox 以及窗体上已完成的 ListBox

假设 ListBox 的 Name 属性为 majorListBox，则在使用图 12-16 中的字符串填充字符串集合编辑器时，会在 InitializeComponent() 方法中生成以下代码：

```
this.majorListBox.Items.AddRange(new object[] {
    "Accounting",
    "Biology",
    "Chemistry",
    "English",
    "Math",
    "Psychology"});
```

添加到 ListBox 中的对象不必是字符串。例如，您可以添加 Employee 或 Student 对象的集合。每个添加对象的 ToString() 方法返回的值将显示在 ListBox 中。用户选择对象后，您可以将 ListBox 的 SelectedItem 转换为适当的类型并访问该对象的其他属性。您的学生文件中的 Chapter12 文件夹包含一个名为 AddRangeObjectsDemo 的项目，用以演示此技术。

使用 ListBox 时，您可以通过适当设置 SelectionMode 属性，允许用户进行单选或多选。例如，当 SelectionMode 属性设置为 One 时，用户只能从 ListBox 中进行单选。当 SelectionMode 设置为 MultiExtended 时，按住 Shift 并单击鼠标，或按住 Shift 并按下方向键之一（向上、向下、向左或向右），可将选择范围扩展到从先前选定的项目到当前项目。按住 Ctrl 并单击鼠标可在列表中选中或取消选中某个项目。表 12-9 列出了可能的 SelectionMode 值。

当 SelectionMode 属性设置为 SelectionMode.MultiSimple 时，单击鼠标或按空格键可在列表中选中或取消选中某个项目。

| 成员名称 | 说明 |
| :--- | :--- |
| MultiExtended | 可选择多个项目，用户可以按 Shift、Ctrl 和方向键进行选择 |
| MultiSimple | 可选择多个项目 |
| None | 无法选择任何项目 |
| One | 只能选择一个项目 |

例如，在 Form 的 Load() 方法（首次加载 Form 时执行的方法）中，您可以添加以下内容：

```
this.majorListBox.SelectionMode =
System.Windows.Forms.SelectionMode.MultiExtended;
```

如图 12-17 所示，当您调整 ListBox 的大小使得所有项目无法同时显示时，侧边会自动提供滚动条。ListBox 还提供布尔型 MultiColumn 属性，您可以将其设置为以列形式而非垂直直列表显示项目。这种方法允许控件显示更多项目，并避免用户需要向下滚动到某个项目。请参见图 12-18。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_589_0.png)

图 12-17 带有滚动条的 ListBox

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_590_0.png)

图 12-18 多列 ListBox

ListBox 的 SelectedItem 属性包含对用户所选项目的引用。例如，您可以在 majorListBox_SelectedIndexChanged() 方法中使用如下语句修改标签的 Text 属性：

```
private void majorListBox_SelectedIndexChanged
    (object sender, EventArgs e)
{
    majorLabel.Text = "You selected " + majorListBox.SelectedItem;
}
```

SelectedItem 会被追加到标签上。图 12-19 显示了典型结果。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_590_1.png)

图 12-19 用户选择 Math 后的 MajorListDemo 应用程序

ListBox 对象的 Items.Count 属性保存 ListBox 中的项目数。GetSelected() 方法接受一个整数参数，表示列表中项目的位置。如果选中某个项目，该方法返回 true；否则返回 false。因此，可以使用如下代码来统计用户从 majorListBox 中选择的项目数：

```
int count = 0;
for(int x = 0; x < majorListBox.Items.Count; ++x)
    if(majorListBox.GetSelected(x))
        ++count;
```

或者，您可以使用 ListBox 的 SelectedItems 属性；它包含列表中选定的项目。以下代码将用户从 majorListBox 中选择的项目数赋值给 count：

```
count = majorListBox.SelectedItems.Count;
```

SetSelected() 方法可用于将 ListBox 项目设置为自动选中。例如，以下语句会使 majorListBox 中的第一个项目成为选中项：

```
majorListBox.SetSelected(0, true);
```

ComboBox 与 ListBox 类似，但它显示一个额外的编辑字段，允许用户从列表中选择或输入新文本。默认的 ComboBox 显示带有隐藏列表框的编辑字段。图 12-20 中的应用程序包含一个用于选择航空公司的 ComboBox。CheckedListBox 也与 ListBox 类似，每个所需项目左侧都有复选框。图 12-20 中的应用程序使用 CheckedListBox 来处理航班选项。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_591_0.png)

图 12-20 用户做出一些选择后的 FlightDemo 应用程序

## 向窗体添加 ListBox、CheckedListBox 和 ComboBox 控件

- 1. ListBox 控件使您能够显示用户可单击选择的项目列表；用户每次只能选择一个选项。
- 2. ComboBox 与 ListBox 类似，但它显示一个额外的编辑字段，允许用户从列表中选择或输入新文本。
- 3. CheckedListBox 也与 ListBox 类似，每个所需项目左侧都有复选框。

> 错误的陈述是 #1。使用 ListBox 时，您可以通过适当设置 SelectionMode 属性，允许用户进行单选或多选。

## 向窗体添加 MonthCalendar 和 DateTimePicker 控件

MonthCalendar 和 DateTimePicker 控件允许您检索日期和时间信息。图 12-21 显示了放置在窗体上的 MonthCalendar。默认情况下，当前日期包含在一个矩形中，用户单击的日期会被遮阴。日历顶部的控件允许用户一次向前或向后翻一个月。表 12-10 描述了常用的 MonthCalendar 属性和默认事件。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_592_0.png)

图 12-21 MonthCalendarDemo 的典型执行

| 属性或方法 | 说明 |
|---|---|
| MaxDate | 设置可选择的最后一天（默认值为 12/31/9998） |
| MaxSelectionCount | 设置一次可选择的最大日期数（默认值为 7） |
| MinDate | 设置可选择的第一天（默认值为 1/1/1753） |
| MonthlyBoldedDates | 日历中以粗体显示的日期数组（例如，节假日） |
| SelectionEnd | 用户选择的日期范围中的最后一天 |
| SelectionRange | 用户选择的日期 |
| SelectionStart | 用户选择的日期范围中的第一天 |
| ShowToday | 如果为 true，日期会以文本形式显示在日历底部 |
| ShowTodayCircle | 如果为 true，当前日期会被圈出（“圆圈”显示为正方形） |
| DateChanged() | 用户选择日期时生成的默认事件 |

表 12-10 常用的 MonthCalendar 属性和默认事件

如果将 MinDate 值设置为 MonthCalendar 的 TodayDate 属性，用户将无法选择早于您所选日期的日期。例如，您无法预约或安排过去发生的交付，因此您可能会编写以下代码：
monthCalendar1.MinDate = monthCalendar1.TodayDate;
相反，您可能希望阻止用户选择未来的日期——例如，如果用户正在输入他下单的日期。在这种情况下，您可以编写类似以下的语句：
monthCalendar1.MaxDate = monthCalendar1.TodayDate;

日期显示的格式取决于操作系统的区域设置。例如，使用英国设置时，短字符串格式会先使用日期，然后是月份，如 16/02/2012。上述列表中的示例假设使用美国设置。

您可以将多个有用方法与 MonthCalendar 的 SelectionStart 和 SelectionEnd 属性一起使用，包括以下方法：

- ToShortDateString()，以 2/16/2012 格式显示日期
- ToLongDateString()，以 Thursday, February 16, 2012 格式显示日期
- AddDays()，接受 double 参数并向日期添加指定天数
- AddMonths()，接受 int 参数并向日期添加指定月数
- AddYears()，接受 int 参数并向日期添加指定年数

AddDays() 方法接受 double 参数，因为您可以向 SelectionStart 和 SelectionEnd 添加小数天数。

