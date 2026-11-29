

## R496 简单 FTP 客户端 1466
- 操作界面 1466
- 列出 FTP 目录 1467
- 通过 FTP 下载文件 1468
- 通过 FTP 上传文件 1469
- 删除 FTP 目录中的文件 1470
- 操作功能 1471
- 程序测试 1472

## R497 求解线性方程组 1473
- 简单理论 1474
- 组件 CTBMatrix 1475
- 用户界面 1477
- 程序测试 1480

## R498 复数计算器 1482
- 什么是复数？ 1482
- 类 CComplexN 的编程 1484
- 测试程序的操作界面 1486
- 测试程序的源代码 1487
- 程序测试 1489

## R499 基于 CodeDOM 的公式计算器 1491
- 计算器的基础版本 1492
- 将程序集保存到硬盘 1497
- 将计算结果显示为图表 1500

## R500 实践多层设计 1505
- 数据结构 1505
- 事件定义 1507
- 事件逻辑 1509
- 用户界面 1511
- 数据持久性 1514
- 模式管理 1515
- 测试与讨论 1517
- 第二个观察者 1519
- 总结 1519

## 索引 1521

## 第二序言

遗憾的是，材料的丰富程度和 Visual Studio 的应用范围已经突破了所有界限（你们肯定也能从我们书籍的页码看出来），因此我们别无选择，只好不得不将一些章节或主题完整地移至包含在价格中的电子书中。

出于时效性考虑，以下主题未能进入印刷版书籍：

- "OOP 速成课程"
- "图形编程" 和 "打印"
- "文件/目录/XML"
- "ADO.NET" 和 "报表服务"
- "ASP.NET 编程"
- 以及 "复杂示例"

尽管如此，你们无需放弃这些内容，反而可以充分利用电子书的所有优势（搜索功能、超链接、彩色插图，不仅如此，还减轻了携带重量的负担）。

对读者来说，这意味着：超过 1500 页关于“C# 编程”的材料，而且只需一本书的价格！

我们希望您对所做的选择感到满意，并且这两本书都能在您的书桌/电脑上找到自己的位置。

## 小型 OOP 速成课程

对于新手——或者从过程式编程转过来的用户——来说，面向对象编程（OOP）的概念确实需要一些适应，并涉及众多新术语和规则。

本食谱系列旨在帮助您入门，包含多个循序渐进的示例程序。目标是提供在 C# 下开发自定义（用户定义）类的易懂入门，并逐步将以下核心概念置于中心位置：

- 类和对象，
- 构造函数和析构函数，
- 属性，
- 继承和多态，
- 事件，
- Microsoft 事件模式。

为了在所有这些枯燥内容中不让乐趣缺失，整个内容将以“赛车”形式以图形方式呈现。

## R271 理解类和对象

我们首先要定义一个名为 CAuto 的类，它在某种程度上是我们对象的“构造规范”。稍后，我们将使用这个类创建两个不同的对象（Auto1、Auto2）。

## 界面

打开一个新的 Windows 窗体应用程序。在 Form1 的下半部分，为即将创建的汽车对象设置三个“驾驶舱”。在下方，在两个框架（groupBox1、groupBox2）中各放置两个按钮（button1 到 button4）。还需要一个计时器控件（timer1）（Enabled = True；Interval = 100）。

## 类 CAuto 的源代码

现在我们必须定义汽车对象的外观（属性）和功能（方法）。虽然相应的类声明也可以放在 Form1 的代码中，但我们希望 CAuto 类可以公开使用，以便以后也能被其他任何程序调用，因此我们将在单独的类文件中创建它。

因此，请通过“项目/添加类...”菜单添加一个新类，虽然它默认名为 Class1，但出于显而易见的原因，我们要将其重命名为 CAuto。

类的框架代码已经准备好，让我们添加四个属性（x、y、va、farbe）和三个方法（Schneller、Bremsen、Zeichnen）：

```csharp
using System.Drawing;

namespace WindowsFormsApplication1
{
    class CAuto
    {
```

三个公共字段，准充当属性：

```csharp
    public int x, y;       // x- und y-Position
    public float va;       // aktuelle Geschwindigkeit
    public Color farbe;    // Lackierung
```

两个模拟汽车运动的方法：

```csharp
    public void Schneller(float dv)
    {
        va += dv;
        if (va > 100) va = 100;
    }

    public void Bremsen(float dv)
    {
        va -= dv;
        if (va <= 0) va = 0;
    }
```

此方法以俯视图绘制一辆汽车：

```csharp
public void Zeichnen(Graphics g, Color colr)
{
    Brush b = new SolidBrush(colr);
    Pen p = new Pen(colr);
    g.FillRectangle(b, x + 10, y + 45, 30, 20); // linkes Hinterrad
    g.FillRectangle(b, x + 10, y + 66, 30, 20); // rechtes Hinterrad
    g.FillRectangle(b, x + 80, y + 10, 30, 15); // linkes Vorderrad
    g.FillRectangle(b, x + 80, y + 66, 30, 20); // rechtes Vorderrad
    g.DrawLine(p, x + 25, y + 25, x + 25, y + 30); // linke Hinterachse
    g.DrawLine(p, x + 25, y + 60, x + 25, y + 65); // rechte Hinterachse
    g.DrawLine(p, x + 95, y + 28, x + 95, y + 35); // linke Vorderachse
    g.DrawLine(p, x + 95, y + 55, x + 95, y + 65); // rechte Vorderachse
    g.DrawLine(p, x + 95, y + 55, x + 95, y + 65); // linke Karosserieseite
    g.DrawLine(p, x + y, x + 30, x + 70, y + 30); // linke Karosserieseite
    g.DrawLine(p, x + 70, y + 30, x + 110, y + 40); // vordere Stoßstange
    g.DrawLine(p, x + 110, y + 40, x + 110, y + 50); // rechte Karosserieseite
    g.DrawLine(p, x + 70, y + 60, x + 60, y + 60); // hintere Stoßstange
    g.DrawLine(p, x + y + 60, x + y + 30); // Cockpit
    g.FillEllipse(b, x + 45, y + 35, 20, 20);
}
```

## Form1 的源代码

```csharp
namespace WindowsFormsApplication1
{
    public partial class Form1 : Form
    {
```

首先，我们声明并创建两个对象变量（Auto1 和 Auto2）：

```csharp
private CAuto Auto1 = new CAuto();
private CAuto Auto2 = new CAuto();
```

我们还在此处设置所需的图形对象和赛道参数：

```csharp
private Graphics g; // Grafikobjekt, auf dem gezeichnet wird
private int xb = 1000; // außerhalb des Sichtbereichs liegender Streckenabschnitt
private int zm; // Lage der Startlinie
```

在窗体的构造函数代码中完成所有其他启动活动：

```csharp
public Form1()
{
    InitializeComponent();
}
```

