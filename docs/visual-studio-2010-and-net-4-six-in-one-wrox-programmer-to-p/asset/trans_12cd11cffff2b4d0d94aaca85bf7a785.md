

| 值 | 说明 |
| --- | --- |
| Default | 序列化所有具有非默认属性值的图表内容。这包括外观属性、系列及其数据点、轴最小值/最大值等等。 |
| Data | 序列化所有图表系列的数据值。这不包括外观属性。 |
| Appearance | 如果具有非默认值，则序列化所有外观属性（例如颜色或线条样式）。 |
| All | 序列化所有图表信息。这包括所有外观属性和数据点值。 |

图表控件具有一个 `Serializer` 属性，其背后有一个 `ChartSerializer` 对象实例。使用 `ChartSerializer` 的属性，您可以控制图表数据的序列化方式。通过设置 `SerializableContent` 属性，您可以精确设置表示图表视图状态的字符串值。

## 在状态管理中使用序列化

在 PetShopCharts 项目中，您可以找到 AdvancedChartStateManagement.aspx 页面，该页面演示了这些视图状态序列化概念。该页面的 UI 与 BasicChartStateManagement.aspx 页面完全相同。清单 16-12 显示了代码隐藏文件的源代码。少数方法未更改，其主体已为简洁起见省略。

```csharp
using System;
using System.Web.UI.DataVisualization.Charting;
using System.IO;

namespace PetShopCharts
{
    public partial class AdvancedChartStateManagement : System.Web.UI.Page
    {
        protected void Form_Init(object sender, EventArgs e)
        {
            Chart1.EnableViewState = true;
        }

        protected void Page_Load(object sender, EventArgs e)
        {
            var content = SerializationContents.Default;
            if (!IsPostBack)
            {
                GenerateRandomData(Chart1.Series[0]);
                var sw = new StringWriter();
                Chart1.Serializer.Content = content;
                Chart1.Serializer.Save(sw);
                Chart1.ViewStateData = sw.ToString();
            }
            else
            {
                var sr = new StringReader(Chart1.ViewStateData);
                Chart1.Serializer.Content = content;
                Chart1.Serializer.Load(sr);
            }

            if (UpperSpline.Checked)
                AddNewSeries("UpperSpline", 5.0);
            else RemoveSeries("UpperSpline");
            if (LowerSpline.Checked)
                AddNewSeries("LowerSpline", -5.0);
            else RemoveSeries("LowerSpline");
        }

        private void GenerateRandomData(Series series)
        {
            // --- No change
        }

        private void AddNewSeries(string name, double distance)
        {
            // --- No change
        }

        private void RemoveSeries(string name)
        {
            // --- No change
        }
    }
}
```

代码文件 [AdvancedChartStateManagement.aspx.cs] 可在 Wrox.com 上下载

Page_Load 方法是为实现此高级视图状态管理而更改的方法。它首先将 content 变量设置为 SerializationContents.Default，稍后将使用它来定义应序列化哪些图表属性。如果页面即将第一次加载，则会生成基系列数据点并立即将其保存到图表的视图状态中：

```csharp
GenerateRandomData(Chart1.Series[0]);
var sw = new StringWriter();
Chart1.Serializer.Content = content;
Chart1.Serializer.Save(sw);
Chart1.ViewStateData = sw.ToString();
```

Serializer 属性为您提供了创建视图状态数据的其他属性和方法。Save 方法会序列化所有具有非默认属性值的图表内容（这是通过 content 变量将 Content 属性设置为 SerializationContents.Default 的结果）。设置 ViewStateData 属性会告知图表，所有重要信息均已创建。图表不会序列化其状态信息，而是接受 ViewStateData 的内容作为要持久化的状态。

此时，只有默认系列具有数据点，因此不会序列化其他数据点。

当 Page_Load 方法因回发而被调用时，基系列的视图状态数据将从图表的 ViewStateData 属性中反序列化：

```csharp
var sr = new StringReader(Chart1.ViewStateData);
Chart1.Serializer.Content = content;
Chart1.Serializer.Load(sr);
```

Page_Load 的最后一部分会基刚刚生成或从视图状态重新加载的基系列数据，创建其他系列。

经过此调整，生成的 HTML 页面大小从 13 KB 减小到约 8 KB。

## 调整序列化内容

清单 16-12 将图表 Serializer 的 Content 属性设置为 SerializationContents.Default，因此不仅保存了数据，还保存了在 Page_Load 方法中生成的默认系列的外观信息。

将方法的第一行更改为以下内容，以便仅保存系列数据：

```csharp
var content = SerializationContents.Data;
```

运行页面并设置显示任何其他系列时，结果可能不完全符合您的预期，如图 16-12 所示。

基系列显示为柱形图，而不是折线图。造成此行为的原因很简单。由于内容设置为 Data，因此未序列化基系列的 ChartType 属性，视图状态中未保存任何外观信息。在反序列化基系列时，ChartType 属性会设置为 Column，因为这是其默认值。

![](img/82380937858cf194794c233587bd3c1e_734_0.png)

图 16-12：意外结果

您可以在反序列化视图状态后立即设置缺失的系列属性来修复此问题：

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    var content = SerializationContents.Data;
    if (!IsPostBack)
    {   // ...
    }
    else
    {
        var sr = new StringReader(Chart1.ViewStateData);
        Chart1.Serializer.Content = content;
        Chart1.Serializer.Load(sr);
        // --- Add this:
        Chart1.Series["Default"].ChartType = SeriesChartType.Line;
        Chart1.Series["Default"].BorderWidth = 4;
    }
    // ...
}
```

虽然您可以这样做，但这会使您的代码可读性降低。

## 用户交互性

设计良好的图表可帮助您可视化数据，以分析过去、显示当前或未来趋势，并了解某些行为或现象的背景。图表本身“只是”一幅能说明千言万语的静态图表。为图表添加交互性可改善客户面对您的数据时所能获得的用户体验。

图表控件在设计时就考虑了交互性。本节将探讨几种可帮助您为图表添加交互性的方法。

### 使用工具提示

您可以为图表添加的最简单交互就是为数据点和图例项提供工具提示。当您将鼠标移到任何数据点或图例项上方时，将显示一个工具提示。

PetChartsSample 中的 TooltipValuesSample.aspx 页面演示了设置工具提示是多么容易。此图表允许您通过选择区域来针对宠物店数据库运行节足动物销售统计。当您将鼠标移到数据点上方时，将显示一个工具提示，如图 16-13 所示。将鼠标移到图例项上方也会显示工具提示。

![](img/82380937858cf194794c233587bd3c1e_735_0.png)

图 16-13：为数据点显示工具提示

清单 16-13 显示了启用图表数据以工具提示形式显示的代码。

### 清单 16-13：TooltipValuesSample.aspx.cs

```csharp
using System;
using System.Data;
using System.Data.OleDb;
using System.Web.UI.DataVisualization.Charting;

namespace PetShop.Charts
{
    public partial class TooltipValuesSample : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            var region = RegionList.SelectedValue;
            var connection = Helpers.Utility.GetChartDataConnection(this);
            var commandStr = "SELECT PetName, Total from PetSalesFor2007 where" +
                " Region = '" + region + "' and Kind=5;" +
                " -- -- Arthropods";
            var command = new OleDbCommand(commandStr, connection);
            command.Connection.Open();
            var reader = command.ExecuteReader(CommandBehavior.CloseConnection);
            var points = Chart1.Series[0].Points;
            points.DataBindXY(reader, "PetName", reader, "Total");

            // --- Set legend texts
            foreach (var point in points)
            {
                point.LegendText = point.AxisLabel;
                point.AxisLabel = "*";
            }
            reader.Close();
            connection.Close();

            // --- Set up series
            var series = Chart1.Series[0];
            series.ToolTip = "#LEGENDTEXT sold: #VAL(D) pieces\n" +
                "*PERCENT of total #TOTAL";
            series.LegendToolTip = "#PERCENT";
        }
    }
}
```

代码文件 [TooltipValuesSample.aspx.cs] 可在 Wrox.com 上下载

Page_Load 方法使用数据读取器对象从数据库获取销售统计信息。这次，数据点是通过 Series.Points.DataBindXY 方法绑定到图表的。DataBindXY 调用后的循环会为数据点设置图例文本，并删除其轴标签。

此示例中最重要的语句位于方法主体末尾，用于设置 ToolTip 和 LegendToolTip 属性。属性值中的标记（以 # 字符开头）将在运行时替换为具体值。

