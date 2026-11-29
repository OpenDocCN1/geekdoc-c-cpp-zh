

您可以自定义股票图表，以启用或禁用开盘价和收盘价值。X 值为 6 的数据点显示禁用的收盘价。

极坐标图表类型是一种圆形图表，数据点根据极坐标系统使用角度和距中心点的距离来显示。X 轴位于圆的边界上，Y 轴将圆心与 X 轴连接起来。图 14-36 显示了此图表类型的示例。

雷达图用于以二维图表的形式显示多变量数据，其中三个或更多定量变量在从同一点开始的轴上表示。轴的相对位置和角度通常没有信息量。它也被称为网状图、蜘蛛图和星状图。与大多数其他图表类型不同，雷达图表类型使用图表的周长作为 X 轴。图 14-37 向您展示了此图表类型的示例。

![](img/82380937858cf194794c233587bd3c1e_657_0.png)

![](img/82380937858cf194794c233587bd3c1e_657_1.png)

## 关于自定义属性的更多信息

大多数图表类型都有几个可用于自定义图表呈现的自定义属性。当您设置 Series 实例的 ChartType 属性时，您会发现一个 CustomProperties 类别，其中包含在所选图表类型上下文中解释的特殊属性。在图 14-38 中，您可以并排查看柱状图（左侧）和股票图表（右侧）的自定义属性。

如果自定义属性同时适用于图表的 Series 和 DataPoint 对象，则为系列设置的任何自定义属性都将应用于该系列中包含的所有数据点。属于该系列的数据点继承这些自定义属性，但您可以按数据点基础更改它们。适用于 DataPoint 对象的自定义属性优先级高于适用于 Series 对象的自定义属性。如果为 Series 对象及其某个 DataPoint 对象设置了相同的自定义属性，则 DataPoint 对象的设置优先。

例如，创建图 14-35 时使用了此功能，其中一些数据点的呈现样式与其他数据点不同。

![](img/82380937858cf194794c233587bd3c1e_657_2.png)

有许多属性和自定义属性可用于根据您的需求定制图表类型。您可以在图表控件的 MSDN 文档中阅读更多相关内容，网址为 http://msdn.microsoft.com/en-us/library/dd489233 (VS.100).aspx。

## 图表坐标系统

Chart 控件使用坐标系统来定位图表图片中的标题、图例、注释和图表区域。为此，它使用每个元素的 Position 属性。图表坐标系统具有以下特征：

- 图表坐标系统的原点 (0, 0) 位于图表图片的左上角。
- 在 (X, Y) 坐标中，X 值指向水平轴，Y 值指向垂直轴。

度量单位是图表图片宽度和高度的百分比。坐标值必须在 0 到 100 之间。相对坐标确保在调整图表大小时，对象之间保持相对关系。

图表区域使用类似的坐标系统来定位其每个元素。坐标 (0, 0) 表示图表区域的左上角，坐标 (100, 100) 表示图表区域的右下角。当图例停靠到图表区域时，它使用图表区域的坐标系统进行定位。

了解坐标系统的工作原理在您想要实现自定义绘图或用户交互（例如，鼠标命中测试）时特别有用。要在代码中使用 GDI+ 函数执行自定义绘图，必须将相对坐标转换为绝对像素坐标。ChartGraphics 类包含用于 PointF、RectangleF 和 SizeF 结构的绝对到相对及相对到绝对转换的方法。为了演示这些概念，您可以修改 WpfSimpleChart 示例程序以添加自定义绘图。

打开 WpfSimpleChart 项目，然后在设计视图中打开 SimpleChart.cs 用户控件。在“属性”窗口中，为 PostPaint 事件添加事件处理程序方法，并按清单 14-7 所示编写方法体。

![](img/82380937858cf194794c233587bd3c1e_658_0.png)

### 清单 14-7：SimpleChart.cs (添加了 chart1_PostPaint 方法)

```csharp
using System.Drawing;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;
using System;

namespace WpfSimpleChart
{
    public partial class SimpleChart : UserControl
```

### 清单 14-7（续）

```csharp
{
    public SimpleChart()
    {
        InitializeComponent();
        SetupChart();
    }

    private void SetupChart()
    {
        var title = new Title("This is a Windows Forms chart in WPF");
        title.Font = new System.Drawing.Font("Calibri", 18F, FontStyle.Bold);
        chart1.Titles.Add(title);

        var datapoints = chart1.Series[0].Points;
        for (int i = 0; i < 10; i++)
            datapoints.Add(new DataPoint(i,
                Math.Pow(Math.Abs(5 - i), 2.5)));
    }

    private void chart1_PostPaint(object sender, ChartPaintEventArgs e)
    {
        // --- Uncomment this code to see how custom paint works
        // (e.ChartElement is ChartArea)
        {
            var chartArea = e.ChartElement as ChartArea;
            var absRect = new RectangleF(10.0F, 10.0F, 80.0F, 80.0F);
            var absAreaRect = e.ChartGraphics.GetAbsoluteRectangle(absRect);
            var rect = new Rectangle((int)absAreaRect.X, (int)absAreaRect.Y,
                (int)absAreaRect.Width, (int)absAreaRect.Height);
            e.ChartGraphics.Graphics.DrawRectangle(System.Drawing.Pens.Red, rect);
        }
        else if (e.ChartElement is Series)
        {
            var series = e.ChartElement as Series;
            foreach (DataPoint point in series.Points)
            {
                var position = new PointF();
                position.X = (float)e.ChartGraphics.GetPositionFromAxis(
                    "ChartArea1", AxisName.X, point.XValue);
                position.Y = (float)e.ChartGraphics.GetPositionFromAxis(
                    "ChartArea1", AxisName.Y, point.Values[0]);
                position = e.ChartGraphics.GetAbsolutePoint(position);
                for (int rad = 5; rad <= 30; rad += 10)
                {
                    e.ChartGraphics.Graphics.DrawEllipse(System.Drawing.Pens.Purple,
                        position.X - rad / 2, position.Y - rad / 2, rad, rad);
                }
            }
        }
    }
}
```

此代码在由 `absRect` 矩形定义的图表区域周围绘制一个边界矩形，并在图表区域内留出 10% 的填充。`ChartGraphics` 类的 `GetAbsoluteRectangle` 方法用于将相对坐标转换为存储在 `absAreaRect` 中的绝对坐标。

遍历数据点的循环在数据点周围绘制同心圆。该循环使用 `GetPositionFromAxis` 方法将数据点的 X 值和 Y 值转换为绝对坐标。

生成并运行应用程序时，您可以看到自定义绘图的结果，如图 14-39 所示。

![](img/82380937858cf194794c233587bd3c1e_660_0.png)

图 14-39：自定义绘图

## 三维图表

如您所见，Chart 控件支持显示三维图表。`ChartArea` 类具有一个名为 `Area3DStyle` 的属性，其类型为 `ChartArea3DStyle`。这是您可以用来设置和自定义特定图表区域应如何显示三维图表的属性。图 14-40 显示了 `ChartArea.Area3DStyle` 中的属性如何与三维图表区域的外观相对应。

![](img/82380937858cf194794c233587bd3c1e_660_1.png)

图 14-40：三维样式属性

