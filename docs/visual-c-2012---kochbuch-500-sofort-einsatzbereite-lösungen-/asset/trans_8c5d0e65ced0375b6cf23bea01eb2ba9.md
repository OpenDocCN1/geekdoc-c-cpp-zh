

```
}
    return Convert.ToDouble(aMethod.Invoke(obj, new Object[] { x }));
    }
}
```

## Form1 源代码

```
public partial class Form1 : Form
{
    ....
}
```

我们重写窗体的 OnPaint 方法，因此即使窗口暂时被遮挡，图表也会不断重新创建：

```
protected override void OnPaint(PaintEventArgs e)
{

```

为了保持源代码清晰且不分散对主要内容的注意力，我们在此优化了函数 y = sin(x)/x 的图表初始设置：

```
Single x = -40;
Single y = 0;
Single xold = x;
Single yold = y;
Single scaleX = this.Width/(2*x);
Single scaleY = -(this.Height-20) / 2;
Single incr = 80f / this.Width;
Pen p = new Pen(Color.Black, 2);
```

不要忘记分配一个 Graphics 对象，图表将绘制在其上：

```
Graphics g = e.Graphics;
```

移动坐标系：

```
g.TranslateTransform(this.Width / 2, this.Height / 2);
```

绘制坐标轴：

```
g.DrawLine(Pens.Red, -this.Width, 0, this.Width, 0);
g.DrawLine(Pens.Red, 0, -this.Height, 0, this.Height);
```

优化显示：

```
g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
```

计算并输出函数：

```
for (int i = 0; i < this.Width; i++)
{
    if (x == 0) x = 0.00001f;
    y = Convert.ToSingle(Calculator.X.Calc(textBox1.Text, x));
x += incr;
}
```

```
g.DrawLine(p, x * scaleX, y * scaleY, xold * scaleX, yold * scaleY);
    xold = x;
    yold = y;
    }
    base.OnPaint(e);
}
```

以下事件处理程序负责将十进制逗号转换为十进制点，并在按下 Enter 键后重新绘制窗体：

```
private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
{
    if (e.KeyChar == ',') e.KeyChar = '.';
    else if (e.KeyChar == (Char)Keys.Enter)
    {
        this.Refresh();
        e.Handled = true;
    }
}
```

## 测试

程序启动后立即显示函数 sin(x)/x 的图表。即使窗口暂时被遮挡，图形也会迅速重新构建，因为只需编译一次。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1495_0.png)

修改公式表达式并按 Enter 键完成。在刚性坐标系允许合适显示的前提下，可以进行有趣的实验：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1496_0.png)

### 备注

- 通过添加用于增量、比例因子、刻度划分等的更多控件，可以对程序进行细化，从而实现几乎任意函数的最佳显示。
- 与 Calculator 类相比，专用类 CalculatorX 的优势在于它允许在更改参数 x 的情况下进行重复计算，而无需重新生成程序集。这意味着显著的性能提升。
- 相比之下，Calculator 类保留了用于任意表达式和任意数量参数的通用性优势，因此特别适合执行一次性的复杂计算。

## R500 实践多层设计

以简单的“人事管理”为例，我们将展示如何使用 Microsoft 事件模式，最优地结构化和编程用户界面、业务逻辑与数据之间的协作。

起初，您可能会惊讶于这种实现与您以往习惯有多么根本的不同。但一旦理解了原理，您就会豁然开朗，并在未来的项目中离不开这个模式。

作为入门，推荐以下配方：

- R276 实现设计模式
- R277 实现 Microsoft 事件模式

用于观察者模式！

## 数据结构

> 注意：每个程序的核心是其数据！

无论设计模式如何，每个项目的起点都应该是底层数据结构。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1497_0.png)

## CPerson 类

CPerson 类定义了具有四个属性的单个人。

> Serializable 特性是将此类的实例序列化到文件中的前提（参见 CPersistenz 类）：
> 
> [Serializable]
> public class CPerson
> {

为简单起见，所有属性均自动实现：

```
public string VorName
{ get; set; }

public string NachName
{ get; set; }

public string Geburt
{ get; set; }

public bool Student
{ get; set; }
}
```

## CDaten 类

这个中心类（我们观察者模式的主题）封装了应用程序的数据。

```
public class CDaten
{
```

一个完全正常的数组¹用作数据存储，即用于容纳 CPerson 类的对象：

```
private CPerson[] pliste;
```

数组的长度：

```
private int pmax;
```

位置计数器：

```
private int pos = 0;
```

虽有些不同寻常，但对于我们的小示例来说十分合理：完整的数据存储在此作为 CDaten 类的属性进行分配：

```
public CPerson[] Datenliste
{
    get { return pliste; }
    set
    {
        pliste = value;
    }
```

顺便还会确定数据存储可以容纳的记录数量：

```
}
    pmax = pliste.Length;
}
```

...

至此，类的数据特定部分结束。

稍后我们将向 CDaten 类添加一些补充，严格来说这些补充应当被移出到一个属于实际业务逻辑的独立类中。但这里我们不必过于拘泥！

## 事件定义

现在我们可以为我们的事件模式奠定基础。是的，这项工作是必要的，但不幸的是有些麻烦，不过经过一些实践后很快就会变得得心应手。

## 定义事件类型

首先必须确定事件类型（一个委托）。根据 Microsoft 约定，命名应与事件名称加上后缀 `Handler` 对应。但我们想要用不同名称声明多个相同类型的事件，因此无法遵循此建议。相反，我们约定使用非正式名称 `MyEventHandler`。

声明在全局进行（与类定义处于同一级别），并确定与此事件相关的所有事件处理程序的签名：

```
public delegate void MyHandler(object sender, MyEventArgs e);
```

MyEventHandler 的类型图：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1499_0.png)

根据 MS 约定，委托签名始终包含两个参数，第一个名为 `sender`，是对触发事件的对象的引用。该参数的类型为 `System.Object`，意图是委托可能绑定到应用程序中任何对象的任何方法。

第二个参数的名字仅为 `e`，它使对象（主题）能够向另一个对象（观察者）传递任意数量的与事件相关的数据。如果不需要此类信息，则使用 `System.EventArgs` 类的实例作为占位符即可。否则，如在我们的示例中，必须派生自 `EventArgs` 的类。

## 从 EventArgs 派生 MyEventArgs 类

根据 MS 约定，要派生的类名称应与事件名称加上后缀 EventArgs 对应。但是，正如前面所述，我们想要定义多个相同类型的事件，因此改为约定使用通用名称 MyEventArgs。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1500_0.png)

```
public class MyEventArgs: EventArgs
{

```

事件可以传递任意信息。我们希望同时传递一个 CPerson 对象和一个特定的整数参数，后者用于指定有关 CPerson 对象处理的详细信息。这样一来，正如您将看到的，我们的程序只需一个事件类型，就能省去不少编写工作。

```
private object _person;
private object _info;
```

在构造函数中，将上述状态变量赋值：

```
public MyEventArgs(object ps, object info)
{
    _person = ps;
    _info = info; // Boxing
}
```

接下来定义要在参数 e 中传递的属性：

在 UI 和数据类之间交换的 CPerson 对象（拆箱）：

```
public CPerson Person
{

