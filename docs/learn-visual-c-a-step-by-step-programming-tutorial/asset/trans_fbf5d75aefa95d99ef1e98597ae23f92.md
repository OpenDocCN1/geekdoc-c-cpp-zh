

1995年后的出席人数增加非常显著。这是西雅图月降雨量的柱状图（基值为零）（同样，请注意“冬季”柱子有多大）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_871_0.png)

是的，这也是用 Visual C# 创建的。

FillRectangle 图形方法可用于绘制柱状图。生成垂直柱状图的步骤如下：

- 生成 n 个要绘制的数据点。将此数据存储在数组 y[n] 中（基于 0 的数组）。
- 确定每个柱子的宽度，以图形对象的宽度为参考。我通常在每个柱子之间留出一些空间。
- 选择一个基值（柱子底部的值）。这通常是零。
- 对于每个柱子，根据柱宽和当前绘制的柱子确定水平位置。使用 FillRectangle 绘制每个柱子（如需，可选取唯一的标识颜色）。柱子高度从基值开始，到相应的 y 值结束。

此时，我们可以编写代码来实现绘制折线图和柱状图的通用方法。但是，有一个问题。这个问题与图形对象使用的客户端坐标有关。让我举例说明。假设我们想要绘制一个由四个笛卡尔点描述的非常简单的折线图：

```
x = 0, y = 2
x = 2, y = 7
x = 5, y = 11
x = 6, y = 13
```

![](img/da3db8c23c9184c7b36b2733f0aad18a_871_1.png)

给定如下：

在此图中，水平轴值（x）从 0 开始，最大值为 6。垂直轴值（y）的最小值为 2，最大值为 13。并且，y 向上增加。

请回顾，图形对象的客户端坐标原点位于左上角 (0, 0)。最大 x 值为 ClientSize.Width - 1，最大 y 值为 ClientSize.Height - 1，且 y 向下增加。因此，为了绘制我们的数据，我们需要先计算每个“用户坐标”中的 (x, y) 对如何适应由 ClientSize.Width 和 ClientSize.Height 属性指定的图形对象尺寸。这是一个简单的坐标转换计算。

## 坐标转换

在图形对象中绘图使用客户端坐标（以像素为单位，整数类型）。用于绘制折线图和柱状图的数据通常以一些具有物理意义的单位（英寸、度、美元）表示，我们将其称为用户坐标。为了绘制折线图或柱状图，我们需要能够从用户坐标转换为客户端坐标。我们将分别处理每个轴（水平和垂直）。

客户端坐标中的水平轴（xClient 轴）宽度为 ClientSize.Width 像素。最左侧像素位于 xClient = 0，最右侧位于 xClient = ClientSize.Width - 1。xClient 从左向右增加：

![](img/da3db8c23c9184c7b36b2733f0aad18a_875_0.png)

假设我们用户坐标中的水平数据（xUser 轴）从左侧的最小值 xMin 到右侧的最大值 xMax。因此，用户坐标水平轴上的第一个像素将是 xMin，最后一个将是 xMax：

![](img/da3db8c23c9184c7b36b2733f0aad18a_875_1.png)

有了这两个图示，我们可以使用简单的比例计算给定 xUser 值对应的 xClient 值，即将轴上某点到最小值的距离除以总距离。此过程也称为线性插值。这些比例关系如下：

```
(xUser - xMin) / (xMax - xMin) = (xClient - 0) / (ClientSize.Width - 1 - 0)
```

求解 xClient 得到从水平轴上的用户值（xUser）到绘图客户端值的所需转换：xClient = (xUser - xMin)(ClientSize.Width - 1)/(xMax - xMin)。你可以看到在每个极值处这都是正确的。当 xUser = xMin 时，xClient = 0。当 xUser = xMax 时，xClient = ClientSize.Width - 1。

现在，我们找出垂直轴的相应转换。我们将两个轴并排放置：

![](img/da3db8c23c9184c7b36b2733f0aad18a_875_2.png)

以便于比较：

客户端坐标中的垂直轴（yClient 轴）高度为 ClientSize.Height 像素。最顶端像素位于 yClient = 0，底部位于 yClient = ClientSize.Height - 1。yClient 从上向下增加。我们用户坐标中的垂直数据（yUser 轴）从底部的最小值 yMin 到顶部的最大值 yMax。因此，用户坐标垂直轴上的顶部像素将是 yMax，底部将是 yMin（请注意，我们的用户轴是向上增加，而非向下）。

有了这两个图示，我们可以使用线性插值计算给定 yUser 值对应的 yClient 值。计算如下：

(yUser - yMin) / (yMax - yMin) = (yClient - (ClientSize.Height - 1)) / (0 - (ClientSize.Height - 1))

求解 yClient 得到从垂直轴上的用户值（yUser）到绘图客户端值的所需转换（这需要一点代数知识，但很简单）：yClient = (yMax - yUser) (ClientSize.Height - 1)/(yMax - yMin)。同样，检查极值。当 yUser = yMin 时，yClient = ClientSize.Height - 1。当 yUser = yMax 时，yClient = 0。看起来没问题。

每当需要在图形对象中绘制真实的物理数据时，我们都需要进行坐标转换。在这些笔记中，我们使用两个通用方法来进行转换。首先，对于水平轴，我们使用 xUserToxClient。该函数有四个输入参数：p 承载图形对象的面板控件、xUser 值、最小用户值 xMin 和最大值 xMax。所有值均为 double 数据类型。该函数返回客户端坐标（int 类型）：public int xUserToxClient(Panel p, double xUser, double xMin, double xMax) { return((int) ((p.ClientSize.Width - 1) * (xUser - xMin) / (xMax - xMin))); }

对于垂直轴，我们使用 yUserToyClient。该函数有四个输入参数：p 承载图形对象的面板控件、yUser 值、最小用户值 yMin 和最大值 yMax。所有值均为 double 数据类型。该函数返回客户端坐标（int 类型）：public int yUserToyClient(Panel p, double yUser, double yMin, double yMax) { return((int) ((p.ClientSize.Height - 1) * (yMax - yUser) / (yMax - yMin))); }

有了坐标转换能力，我们现在可以开发通用的折线图和柱状图方法，类似于为饼图开发的方法。创建折线图的修改后步骤如下：

- 生成 n 个要绘制的笛卡尔数据对。将水平值存储在数组 x[n] 中，相应的垂直值存储在数组 y[n] 中（均为基于 0 的数组）。
- 遍历所有 n 个点以确定 x 和 y 的最小值和最大值。
- 再次遍历所有 n 个点。对于每个点，将 x 和 y 值转换为客户端坐标，然后使用 DrawLine 函数将当前点与前一个点连接起来。

这段代码是一个通用类（LineChart），用于在面板控件中绘制折线图。它包含了两个坐标转换函数。你应该能识别上面列出的每个步骤（大部分涉及查找最小值和最大值）。构造函数的参数为：p，承载图表的面板控件；n，要绘制的点数；x，水平值数组；y，垂直值数组。x 和 y 数组的类型为 double。构造完成后，使用 Draw 方法以线条颜色 c 在 p 中绘制折线图。

```
class LineChart
{
    private int[] xClient;
    private int[] yClient;
    public LineChart(System.Windows.Forms.Panel p, int n, double[] x, double[] y) {
        // Constructs a line chart - pairs of (x, y) coordinates
        // p - panel control to draw plot
        // n - number of points to plot
        // x - array of x points (lower index is 0, upper index is n-1) // y - array of y points (lower index is 0, upper index is n-1) // need at least two points to plot
        if (n < 2)
        {
            return;
        }
        // find minimums and maximums
        double xMin, xMax;
        double yMin, yMax; xMin = x[0]; xMax = x[0];
        yMin = y[0]; yMax = y[0];
        for (int i = 1; i < n; i++)
        {
            if (x[i] < xMin)
            xMin = x[i];
            if (x[i] > xMax)
            xMax = x[i];
            if (y[i] < yMin)
            yMin = y[i];
            if (y[i] > yMax)
            yMax = y[i];
        }
        // Extend Y values a bit so bars are not right on borders yMin = (double)((1 - 0.05 * Math.Sign(yMin)) * yMin);
        yMax = (double)((1 + 0.05 * Math.Sign(yMax)) * yMax);
        // get client coordinates
        xClient = new int[n];
        yClient = new int[n];
        for (int i = 0; i < n ; i++)
        {
        }
    }
}

