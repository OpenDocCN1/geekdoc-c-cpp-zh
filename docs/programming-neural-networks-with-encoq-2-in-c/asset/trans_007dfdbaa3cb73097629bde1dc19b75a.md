
轴) 是 100%。随着距离向正或负方向增加，训练百分比会降低。一旦距离足够大，训练百分比将接近零。

方程 9.3 中有几个常数控制着高斯函数的形状。常数 a 决定高斯函数的峰值，即高度。常数 b 决定高斯函数的中心。常数 c 决定曲线的宽度。变量 x 表示当前神经元距离 BMU 的距离。

上述高斯函数仅适用于一维输出数组。如果要使用二维输出网格，应使用高斯函数的二维形式。方程 9.4 展示了高斯函数的二维形式。

## 方程 9.4：二维高斯函数

```
f(x, y) = ae^{-\left(\frac{(x-b_1)^2}{2c_1^2} + \frac{(y-b_2)^2}{2c_2^2}\right)}
```

二维高斯函数的图形形式如图 9.3 所示。

## 图 9.4：二维高斯函数

![](img/ca527e33755705ea7936d7eb25387bb5_279_0.png)

高斯函数的二维形式采用单个峰值变量，但您可以为曲线的位置和宽度指定不同的值。该方程不需要对称。

您可能在想如何为神经网络设置高斯常数。峰值几乎总是 1。如果出于某种原因，您希望单方面降低训练效果，可以将峰值设置为低于 1 的值。然而，这更多是学习率的作用。中心几乎总是 0，因为您希望将曲线居中于原点。如果您更改了中心，那么除了 BMU 之外的神经元将获得完整的学习。您不太可能想这样做。对于多维高斯函数，您可能会将所有中心设置为 0，以真正将曲线居中于原点。

这就留下了高斯函数的宽度。宽度应设置为略小于网格或数组整个宽度的值。然后应逐渐减小宽度。宽度应单调递减，就像学习率一样。

## 强制获胜者

Encog SOM 竞争训练的一个可选功能是强制获胜者的能力。默认情况下，Encog 不会强制获胜者。但是，可以为 SOM 训练启用此功能。强制获胜者会尝试确保每个输出神经元至少在一个训练样本中获胜。这可以导致获胜者分布更均匀。然而，它也可能使数据偏斜，因为它在某种程度上“工程化”了神经网络。因此，默认情况下它是禁用的。

## 计算错误

在反向传播训练中，我们可以通过检查神经网络的当前误差来衡量训练的成功。在 SOM 中没有直接误差，因为没有预期输出。然而，Encog 接口 ITrain 公开了一个误差属性。该属性确实返回 SOM 误差的估计值。

误差被定义为任何 BMU 的“最差”，即最长的欧几里得距离。随着学习的进展，应尽量减小此值。这大致近似了 SOM 训练的效果。

## 在 Encog 中实现颜色 SOM

我们现在将看到颜色匹配 SOM 是如何实现的。该示例在 **SOMColors 窗体** 中实现。该类执行两个主要功能。首先，权重矩阵以颜色显示。其次，创建一个后台线程来训练 SOM。此示例如清单 9.1 所示。

### 清单 9.1：SOM 颜色

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Threading;
using Encog.Neural.Networks.Synapse;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Training.Competitive;
using Encog.Neural.Networks.Training.Competitive.Neighborhood;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util.Randomize;
using Encog.Util.MathUtil;

namespace SOMColors
{
    public partial class SOMColors : Form
    {
        public const int CELL_SIZE = 8;
        public const int WIDTH = 50;
        public const int HEIGHT = 50;

        private ISynapse synapse;

        private BasicNetwork network;
        private CompetitiveTraining train;
        private NeighborhoodGaussianMulti gaussian;
        private IList<INeuralData> samples;
        private int iteration;

        public SOMColors()
        {
            InitializeComponent();

            this.network = CreateNetwork();
            this.synapse =
            network.GetLayer(BasicNetwork.TAG_INPUT).Next[0];
            this.gaussian = new NeighborhoodGaussianMulti(
            SOMColors.WIDTH, SOMColors.HEIGHT);
            this.train = new CompetitiveTraining(
            this.network, 0.01, null, gaussian);
            train.ForceWinner = false;

            samples = new List<INeuralData>();
            for (int i = 0; i < 5; i++)
            {
                INeuralData data = new BasicNeuralData(3);
                data.Data[0] = RangeRandomizer.Randomize(-1, 1);
                data.Data[1] = RangeRandomizer.Randomize(-1, 1);
                data.Data[2] = RangeRandomizer.Randomize(-1, 1);
                samples.Add(data);
            }
        }
    }
}
}
this.train.SetAutoDecay(100, 0.8, 0.003, 30, 5);
}

private BasicNetwork CreateNetwork()
{
    BasicNetwork result = new BasicNetwork();
    SOMPattern pattern = new SOMPattern();
    pattern.InputNeurons = 3;
    pattern.OutputNeurons = SOMColors.WIDTH
        * SOMColors.HEIGHT;
    result = pattern.Generate();
    result.Reset();
    return result;
}

private void updateTimer_Tick(object sender, EventArgs e)
{
    this.iteration++;
    if (this.iteration > 100)
        this.updateTimer.Enabled = false;

    int idx = (int)(ThreadSafeRandom.NextDouble()
        *samples.Count);
    INeuralData c = samples[idx];

    this.train.TrainPattern(c);
    this.train.AutoDecay();

    DrawMap();
}

private int ConvertColor(double d)
{
    double result = 128 * d;
    result += 128;
    result = Math.Min(result, 255);
    result = Math.Max(result, 0);
    return (int)result;
}

private void DrawMap()
{
    Graphics g = this.CreateGraphics();
    for(int y = 0; y < HEIGHT; y++)
    {
        for(int x = 0; x < WIDTH; x++)
        {
            int index = (y*WIDTH)+x;
            int red = ConvertColor(this.synapse.WeightMatrix
                [0, index]);
            int green = ConvertColor(this.synapse.WeightMatrix
                [1, index]);
            int blue = ConvertColor(this.synapse.WeightMatrix
                [2, index]);
            Color c = Color.FromArgb(red, green, blue);
            Brush brush = new SolidBrush(c);
            g.FillRectangle(brush, x * CELL_SIZE,
                y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
        }
    }
    g.Dispose();
}
}
```

我们现在将检查此示例的工作原理。

## 显示权重矩阵

要显示权重矩阵，必须将权重转换为颜色。ConvertColor 函数非常重要。它将包含 -1 到 +1 范围的 double 值转换为 RGB 组件所需的 0 到 255 范围。神经网络处理 -1 到 +1 远比 0 到 255 好。因此，需要此归一化。

```
private int ConvertColor(double d)
{
    double result = 128 * d;
    result += 128;
    result = Math.Min(result, 255);
    result = Math.Max(result, 0);
    return (int)result;
}
```

数字 128 是 0 和 255 之间的中点。我们将结果乘以 128 使其进入适当范围，然后加上 128 以偏离中点。我们确保结果在适当范围内。

使用 **ConvertColor** 方法，窗体可以正确绘制 SOM 的状态。此函数的输出将是神经网络中所有权重的颜色图。所有 2,500 个输出神经元都显示在网格上。它们的颜色由该输出神经元与三个输入神经元之间的权重决定。这三个权重被视为 RGB 颜色分量。此处显示 **DrawMap** 方法。

```
private void DrawMap()
{
    Graphics g = this.CreateGraphics();
    for(int y = 0; y < HEIGHT; y++)
    {
        for(int x = 0; x < WIDTH; x++)
        {
            int index = (y*WIDTH)+x;
            int red = ConvertColor(this.synapse.WeightMatrix
                [0, index]);
            int green = ConvertColor(this.synapse.WeightMatrix
                [1, index]);
            int blue = ConvertColor(this.synapse.WeightMatrix
                [2, index]);
            Color c = Color.FromArgb(red, green, blue);
            Brush brush = new SolidBrush(c);
            g.FillRectangle(brush, x * CELL_SIZE,
                y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
        }
    }
    g.Dispose();
}
```

我们首先遍历所有 50 行和列。

```
Graphics g = this.CreateGraphics();
for(int y = 0; y < HEIGHT; y++)
{
    for(int x = 0; x < WIDTH; x++)
    {
```

我们希望将输出神经元视为二维网格中的位置。然而，它们都存储为一维数组。我们必须从二维 **x** 和 **y** 值计算当前的一维索引。

```
int index = (y*WIDTH)+x;
```
