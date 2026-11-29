
有一些图表（极坐标图、饼图、环形图和雷达图）使用了类似极坐标的轴。当然，它们的轴位置与表 14-6 中所示的不同。

轴可以使用几十个属性进行自定义。表 14-8 描述了最常用的属性。

## 表 14-8：轴属性

| 属性 | 描述 |
| :--- | :--- |
| ArrowStyle | 获取或设置二维轴的箭头样式。该样式不应用于三维图表区域。可能的样式由 AxisArrowStyle 枚举的值定义（None, Triangle, SharpTriangle, Lines）。 |
| InterlacedColor | 获取或设置交错条带线的颜色。 |
| IsInterlaced | 获取或设置一个标志，用于确定轴是否显示交错条带线。 |
| StripLines | 获取一个 StripLinesCollection 对象，该对象保存轴的条带线。条带线用于在 ChartArea 对象上绘制矩形条带，且始终绘制在整个区域上。 |
| MajorGrid | 获取或设置一个 Grid 对象，用于设置轴的主网格线属性。主网格线始终与数据点一起绘制。也就是说，对于类别轴刻度标记，它们将沿轴与数据点出现在同一位置。对于值轴，主网格线默认在标签出现的位置绘制。 |
| MajorTickMark | 获取或设置一个 TickMark 对象，用于设置轴的主刻度标记属性。主刻度标记始终与数据点一起绘制。类别轴刻度标记将沿轴与数据点出现在同一位置。对于值轴，主刻度标记默认在标签出现的位置绘制。 |
| MinorGrid | 获取或设置一个 Grid 对象，用于指定轴的次要网格线属性。次要网格线绘制在主网格线之间。 |
| MinorTickMark | 获取或设置一个 TickMark 对象，用于设置轴的次要刻度标记属性。 |
| Interval | 获取或设置轴的间隔。该属性确定与轴关联的标签、主刻度标记和网格线的绘制频率。 |
| IntervalAutoMode | 获取或设置一个标志，用于确定轴上是使用固定数量的间隔，还是间隔数量取决于轴的大小。可以使用 IntervalAutoMode 枚举的值（FixedCount, VariableCount）。 |
| IntervalOffset | 获取或设置轴的间隔偏移量。该值用作轴标签以及与轴关联的主刻度标记和网格线的间隔偏移量。 |
| IntervalOffsetType | 该属性确定轴的间隔偏移类型，并用于轴标签、主刻度标记或主网格线的间隔偏移类型。 |
| IntervalType | 该属性确定轴的间隔类型，并用于轴标签、主刻度标记或主网格线的间隔类型。 |
| CustomLabels | 获取一个 CustomLabelsCollection 对象，用于存储 CustomLabel 对象。 |
| IsLabelAutoFit | 获取或设置一个标志，用于确定轴标签是否自动适配。 |
| LabelAutoFitMinFontSize | 获取或设置标签自动适配算法可以使用的最小字体大小。 |
| LabelAutoFitMaxFontSize | 获取或设置标签自动适配算法可以使用的最大字体大小。 |
| LabelAutoFitStyle | 获取或设置可用于使标签沿轴适配的允许标签更改。 |
| LabelStyle | 指定轴标签的样式、格式等。 |
| | 如果 IsLabelAutoFit 属性为 true，则字体大小、字体角度和偏移标签的使用将自动确定。如果设置了 LabelStyle.Font.Size、Angle 或 IsStaggered 属性中的任何一个，LabelAutoFit 属性将设置为 false。 |
| MaximumAutoSize | 获取或设置轴的最大大小，以图表区域的百分比衡量。该值由自动布局算法使用。 |
| Enabled | 获取或设置一个值，用于指示轴是否启用。如果轴未启用，则轴及其属性（刻度标记、条带线、标签等）将不显示。如果轴已启用，则轴及其所有属性（刻度标记、条带线、标签等）将显示，无论是否正在用于绘制系列。如果使用 Auto 值，轴可能显示也可能不显示，具体取决于它是否正在用于绘制系列。用于绘制数据的轴由 XAxisType 和 YAxisType 属性设置确定。 |

### 表 14-8（续）

| 属性 | 描述 |
| :--- | :--- |
| Crossing | 为主轴设置此属性将确定另一主轴与其交叉的位置；同样，为次轴设置此属性将确定另一次轴与其交叉的位置。例如，设置主 X 轴的 Crossing 属性将确定主 Y 轴将在何处与其交叉。 |
| IsLogarithmic | 获取或设置一个标志，用于指示轴是否为对数轴。对数图表不允许零或负数据值。 |
| IsMarginVisible | 获取或设置一个标志，用于确定是否向轴添加边距。 |
| IsReversed | 获取或设置一个标志，用于指示轴是否反转。如果设置为反转，则轴上的值按反转排序顺序排列，且轴上值的方向被翻转。 |
| IsStartedFromZero | 获取或设置一个标志，用于指示如果所有数据点值均为正，轴的最小值是否将自动设置为零。如果存在负数据点值，将使用数据点的最小值。 |
| LogarithmBase | 获取或设置对数轴的对数基值。 |
| Minimum | 获取或设置轴的最小值。请注意，如果显式设置此值，必须考虑数据元素的 X 值。如果所有数据点的 X 值均为零，Chart 控件将假设第一个数据点出现在零处。另外，如果显式设置了 Minimum 值，则将忽略 IsStartedFromZero 属性。Minimum 值必须小于 Maximum 值。 |
| Maximum | 获取或设置轴的最大值。 |
| ScaleBreakStyle | 获取或设置轴的断轴样式。断轴是 Y 轴上的有意不连续点，最常用于重新分布图表上系列中的数据点。当所绘制单个系列中数据的高值和低值之间存在较大差异时，此功能可提高可读性。断轴不会针对多个系列之间的数据差异绘制。 |
| TextOrientation | 获取或设置轴标题中文本的方向。该属性的值来自 TextOrientation 枚举（Auto, Horizontal, Rotated90, Rotated270, Stacked）。 |
| Title | 获取或设置轴的标题。 |
| TitleAlignment | 获取或设置轴标题的对齐方式。该属性的值来自 StringAlignment 枚举（Near, Center, Far）。 |
| TitleFont | 获取或设置轴的标题字体属性。 |
| TitleForeColor | 获取或设置 Axis 对象标题的文本颜色。可以使用任何有效的 ARGB（alpha、red、green、blue）颜色。 |

大多数属性都可以非常轻松地使用。当更改它们的值时，设计界面会立即刷新，因此您可以检查更改的效果。但是，有少数属性需要进一步说明。

## 条带线

条带线用于在 ChartArea 对象上绘制矩形条带，且始终绘制在整个区域上。您可以在图表区域中绘制无限数量的条带线。清单 14-8 显示了设置条带线的示例。

## 清单 14-8：设置条带线的 Windows 窗体代码

```
using System;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;
using System.Drawing;
namespace StripLinesSample
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
    }
    private void Form1_Load(object sender, EventArgs e)
    {
        // --- Set up data points
        var series = chart1.Series[0];
        series.Color = Color.Red;
        series.BorderColor = Color.DimGray;
        series.BorderWidth = 2;
        for (int i = 0; i < 6; i++)
        {
            series.Points.Add(new DataPoint(10 * i + 10, 5 * i + 5));
        }
        // --- Set up X-axis
        var xAxis = chart1.ChartAreas[0].Axes[(int)AxisName.X];
        xAxis.MinorGrid.Enabled = true;
        xAxis.MinorGrid.Interval = 5;
        xAxis.MinorTickMark.Enabled = true;
        xAxis.MinorTickMark.Interval = 5;
        // --- Set up strip line #1
        var stripLine1 = new StripLine();
        stripLine1.BackColor = Color.LightSalmon;
        stripLine1.Interval = 10;
        stripLine1.IntervalOffset = 6;
        stripLine1.StripWidth = 3;
        stripLine1.Text = "#1";
```
