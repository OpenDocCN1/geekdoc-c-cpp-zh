
对于同一日期但不同时间存在多个条目。接下来，你添加 GROUP BY 语句的 LINQ 等效写法：

```csharp
group c by c.Measurement.measurement_name into latestMeasurements
```

这会在幕后创建一个键值对集合，其中键是 measurement_name 字段，值当然是记录的实际值。需要知道正在创建键值对集合，因为你只希望每个标准测量有一个测量日志条目，因此你仍然不能立即使用结果。查询的下一部分将创建键值对列表，但确保每个标准测量只向列表中添加一个测量值：

```csharp
select new
{
    Measurement = latestMeasurements.Key,
    LatestEntry = latestMeasurements.Take(1).SingleOrDefault()
}).ToList();
```

> 这种类型的 LINQ 查询可能会让人困惑，我首先要告诉你，我并不是创建复杂 LINQ 查询的专家。关于此主题的进一步帮助基本上超出了本书的范围；但是，如果你参考 Scott Klein 编写的 Professional LINQ (Wrox Press, ISBN: 978-0-470-04181-9)，我相信你将对之前的查询实际工作原理及幕后发生的情况有更深入的理解。

## 用户界面代码隐藏文件

MeasurementSummary 控件的代码隐藏文件非常简单。如你所料，此控件也实现了 IDailySummary 接口，并且如你所见，在清单 8-5 中，LoadSummary 方法只是检索 DailyMeasurementSummary 对象并设置摘要控件的 DataContext 属性。完成后，剩下的唯一事情就是设置最近用户图像的 Source 属性，为此你只需使用与测量日志完全相同的技术。这包括在用户尚未上传任何图像文件时使用 image_unavailable.png 文件。

### 清单 8-5: MeasurementSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Media.Imaging;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class MeasurementSummary : UserControl, IDailySummary
    {
        private MeasurementContext context = new MeasurementContext();

        public MeasurementSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyMeasurementSummary>(context.
                GetDailyMeasurementSummaryQuery(user_id, summary_date),
                (SummaryLoaded) =>
                {
                    if (!SummaryLoaded.HasError)
                    {
                        IEnumerator<DailyMeasurementSummary> enumerator =
                        SummaryLoaded.Entities.GetEnumerator();
                        {
                            this.DataContext = enumerator.Current;

                            if (enumerator.Current.latest_image != null)
                            {
                                BitmapImage updatedImage = null;

#if DEBUG
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://localhost:1154/UploadedImages/{0}",
                                    enumerator.Current.latest_image), UriKind.Absolute));
#else
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
                                    SummaryLoaded.Value.latest_image), UriKind.Absolute));
#endif

                                updatedImage.CreateOptions =
                                    BitmapCreateOptions.IgnoreImageCache;
                                CurrentImage.Source = updatedImage;
                            }
                            else
                            {
                                CurrentImage.Source = new BitmapImage(new
                                    Uri("/Images/image_unavailable.png", UriKind.Relative));
                            }
                        }
                    }
                }, null);
        }
    #endregion

    }
}
```

代码隐藏文件完成后，你应该能够运行项目，并在测量日志页面中输入一些当前测量值。完成后，你可以返回仪表板，应该会看到类似于图 8-5 所示的 MeasurementSummary 控件。

## 添加打印支持

现在所有摘要控件都已完成，仪表板也基本完成，是时候将注意力转向为食物、运动和测量日志页面上的各种 DataGrid 控件添加打印支持了。合理地假设，一些用户可能有兴趣打印其条目的副本。当然，这些用户始终可以使用基本的浏览器打印功能。但是，打印功能对 Silverlight 应用程序来说并不总是效果良好。最好的情况下，它只会给用户留下一个包含横幅、导航菜单、数据输入控件和其他元素的完整应用程序截图，而这些元素对于制作副本的用户来说都不感兴趣。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_0.png)

图 8-5

如你所知，早期版本 Silverlight 中一个明显的缺失是无法直接从代码与打印机交互。由于这一限制，用户很难甚至几乎不可能打印报告或屏幕上感兴趣的其他区域。幸运的是，Microsoft 听取了用户的请求，为 Silverlight 4 添加了一项很棒的新功能——打印机支持。

要使用此功能，你首先需要在食物日志页面的右键上下文菜单中添加一个新项。以下代码显示了上下文菜单的更新 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_1.png)

```xml
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}" >
    <Border x:Name="RightClickBorder" Style="{StaticResource RightClickMenuBorderStyle}" >
        <StackPanel>
            <TextBlock x:Name="DeleteEntryMenu"
                Text="Delete Selected Entries" Style="{StaticResource
                RightClickMenuItemStyle}" />
            <TextBlock x:Name="PrintMenuItem" Text="Print Entries"
                Style="{StaticResource RightClickMenuItemStyle}" />
            <TextBlock x:Name="CancelMenuItem" Text="Cancel"
                Style="{StaticResource RightClickMenuItemStyle}" />
        </StackPanel>
    </Border>
</Canvas>
```

在代码隐藏文件中，你还需要添加一个 MouseLeftButtonDown 事件处理程序，它负责实际打印 DataGrid 控件。

`PrintEntryMenu.MouseLeftButtonDown += new MouseButtonEventHandler(PrintEntryMenu_MouseLeftButtonDown);`

代码片段 FoodLog.xaml.cs

在以下代码中，为了打印 FoodLogGrid 的内容，你首先必须创建一个新的 PrintDocument 对象。接下来，为文档指定一个名称，在此例中即为 Food Log Entries。大部分操作都在 PrintPage 事件处理程序中进行，该处理程序简单地使用 PrintableArea 对象将 FoodLogGrid 拉伸以占据所有可用空间。然后将 PageVisual 对象设置为实际的 FoodLogGrid。最后，调用 Print 方法，这会弹出打印机对话框并开始打印操作。

```csharp
protected void PrintEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    PrintDocument entries = new PrintDocument();
    entries.DocumentName = "Food Log Entries";
    entries.PrintPage += (se, ev) =>
    {
        FoodLogGrid.Width = ev.PrintableArea.Width;
        FoodLogGrid.Height = ev.PrintableArea.Height;
        ev.PageVisual = FoodLogGrid;
        ev.HasMorePages = false;
    };
    entries.Print();
    RightClickMenu.Visibility = Visibility.Collapsed;
}
```

代码片段 FoodLog.xaml.cs

基本上，PrintPage 事件处理程序在页面实际打印前触发。这就是你需要告诉 Silverlight 正在打印什么的地方。拉伸内容是一个可选步骤，因此最重要的是确保 PageVisual 对象设置为你想要打印的内容。如前所述，这可以是任何从 UIElement 派生的对象。

在这个特定示例中，你只关心打印 FoodLogGrid，因此只有一个格式化页面需要关注。这就是为什么 HasMorePages 变量设置为 false。如果你需要打印大量内容并希望精确控制每页显示的内容，可以将 HasMorePages 设置为 true，PrintPage 事件处理程序代码将再次触发，以便你格式化下一个可用页面并设置 PageVisual。

再说一次，这是一个相当简单的界面，缺少一些高级格式控制——但这是一个开始。不要惊讶于即将到来的 Silverlight 版本会调整这一切的工作方式，添加更多格式选项并总体控制打印过程。
