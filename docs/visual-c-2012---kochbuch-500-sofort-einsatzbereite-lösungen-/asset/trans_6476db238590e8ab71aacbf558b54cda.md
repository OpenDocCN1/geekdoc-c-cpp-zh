

注意：优先采用变体1的 delay 方法，因为它为应用程序提供了执行必要功能的机会。仅当前程序流程（事件过程等）被中断，其他事件（例如 Timer 或 MouseClick）仍可继续触发。

## R264 执行数值积分

为了在时域描述模拟系统并通过数值方法进行仿真，必须通过求和来近似积分，通过构造差商来近似微分。为此，最简单的方法是所谓的矩形近似（也称为欧拉矩形规则）。

## 矩形近似基础

矩形近似之所以得名，是因为输出量呈矩形波形。该方法的基础是通过差商来近似微分：

```
\dot{x}_A(t) = \lim_{T_A \to 0} \frac{x_A(t) - x_A(t - T_A)}{T_A} \qquad \text{(Rückwärtsdifferenz)}
```

或者

```
\dot{x}_A(t) = \lim_{T_A \to 0} \frac{x_A(t + T_A) - x_A(t)}{T_A} \qquad \text{(Vorwärtsdifferenz)}
```

正向/反向差分的名称指的是所需的值对。在反向差分中，使用当前值和前一个值。

以一阶低通滤波器为例，将演示如何创建数学算法。

起点是传递函数的微分方程：

```
T_s \cdot \dot{x}_A(t) + x_A(t) = x_q(t) \qquad \text{Gleichung I}
```

其中

```
\dot{x}_A(t) = \frac{dx_A(t)}{dt} = \lim_{\Delta t \to 0} \frac{dx_A(t)}{\Delta t}
```

当将 \(\Delta t\) 替换为 \(T_A\) 并遵守条件 \(T_A \le 0,1 \cdot T_X\)（\(T_X\) 为传递函数的最小时间常数）时，可以使用以下简化：

\(x_A(t) = \frac{x_s(t) - x_s(t - T_A)}{T_A}\) 公式 II

将公式 II 代入公式 I 并变形求 \(X_A\)，得到以下关系：

\(x_A = \frac{T_A \cdot x_t + T_s \cdot x_A(t - T_A)}{T_A + T_s}\) 公式 III

使用此公式，可以确定所有离散时间点 \(n * T_A\) 处系统的输出值。在此过程中，始终引用前一个值。由于这种仿真不存在“负时间”，因此初始值定义如下：

\(X_E = 0\) ；适用于 \(t < 0\)  
\(X_A = 0\) ；适用于 \(t < 0\)

下图显示了输出信号 \(X_A\) 随时间变化的典型过程（百分比），符合欧拉矩形规则。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_809_0.png)

与实际行为相比的偏差很明显，尤其是在输出量剧烈变化时。可以通过减小采样时间（步长）来改进，但这会带来更高的计算开销。

## 示例程序

在 t = 0 时，一个 RC 低通滤波器由阶跃函数（直流电压源 E）驱动：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_810_0.png)

系统的时间常数如下：

\(T_X = RC = 100\,\Omega \cdot 10^{-6}\,\text{As/V} = 10^{-4}\,\text{s} = 0,1\,\text{ms}\)

采样时间（以下称为步长）取大约小一个数量级的值：

\(T_A = 0.1 \cdot T_X = 0,01\,\text{ms}\)

与 \(X_E\) 和 \(X_A\) 对应的物理量是输入电压 E 和输出电压 U(t)。由于一阶建立过程在约为其时间常数十倍的值后可视为完成，因此结束时间设定为：

\(T_E = 1\,\text{ms}\)

## 界面

要以最简单的方式重现上述示例，只需在窗体上放置一个列表视图（List-View，两列）和一个按钮（参见测试运行时图）。

## 源代码

下图显示了程序流程图（PAP）：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_811_0.png)

```
...
public partial class Form1 : Form
{
...
    private void button1_Click(object sender, EventArgs e)
    {
        double u;
        listView1.Items.Clear();
        double R = 100;    // 100 Ohm
        double C = 0.000001; // 1 Mikrofarad
        double te = 0.001;   // 1 Millisekunde
        double dt = 0.00001; // Schrittweite = 0.01 ms
        double uk = 0;       // entspricht Vorgängerwert
        double t = 0;
        do
        {
            u = (1 / R + C / dt * uk) / (1 / R + C / dt);
            listView1.Items.Add(new ListViewItem(new string[] {
                t.ToString("0.000000"), u.ToString("0.000") }));
            uk = u; // speichert Vorgängerwert
            t += dt; // Zeitinkrement
        } while (t < te);
    }
}
```

## 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_812_0.png)

## R265 编程帮助文件

专业的 C# 应用程序，如同任何其他 Windows 程序一样，都需要一个帮助文件。在本示例中，您将学习如何使用 Microsoft HTML Help Workshop 创建此类帮助文件。

在随后的示例 R266 “在 Visual C# 应用程序中嵌入帮助文件”中，您将了解其余内容。

## HTML Help Workshop

此复杂的创作工具可帮助您制作 HTML 帮助文件：

- 创建项目文件 (.hhp)
- 格式化帮助页面 (.htm, .html)
- 创建内容文件 (.hhc)
- 索引文件（在主题之间导航）
- 嵌入图像和多媒体文件
- 定义帮助窗口和样式
- 编译帮助文件 (.chm)
- 测试和调试帮助文件

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_813_0.png)

您可以从以下地址下载 HTML Help Workshop：

链接：http://go.microsoft.com/fwlink/?linkid=14188

以下说明旨在帮助您入门。

> 注意：我们不会进一步介绍 HTML 页面的创建，为此有许多免费或共享软件工具可供选择。

## 以示例为例的操作

“鞋匠的孩子穿最烂的鞋”，HTML 帮助的帮助文档也同样有些令人困惑。这里尝试提供一个更好的入门：

- 使用 HTML 编辑器（例如 Word 或 Microsoft FrontPage Express）编写各个帮助页面。插入热点或超链接，使每个页面都可访问。
- 打开 Microsoft HTML Workshop (hhw.exe)。
- 在“项目”对话框中选择 File/New 命令。
- 此时，一个向导会主动提供其服务。在带有“转换 WinHelp 项目”选项的对话框中，您可以无视它，仅在您想要将已存在的旧帮助项目 (.hpj) 转换为新 HTML 格式时才勾选复选框。这对迁移用户尤其有帮助，因为通过比较原始项目文件与转换后的项目文件，许多问题不言而喻。
- 通过“浏览”按钮指定您的 .hhp 项目文件。最好将其放在与 .htm 文件相同的目录中（例如 Garten.hhp）。
- 选择 Htm-Files 选项，因为您已经创建了 HTML 文件。
- 在下一个窗口中，通过 Add 添加 .htm 文件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_814_0.png)

