

## 前言

- 第14章讲解.NET下的文件访问。
- 第15章包含大量围绕XML问题域的配方。
- 第16章致力于ADO.NET下数据库访问的各种方面。
- 第17章包含大量配方，阐释了ASP.NET下Web编程的（几乎）所有方面。
- 第18章包含一些有用的配方，旨在帮助入门Microsoft Reporting Services技术。
- 第19章是这本食谱的压轴之作。在更大的实用示例应用程序中，展示了各种编程技术的关联。

## 下载与执行

本书的所有配方，您可以从以下地址下载：

链接：http://www.doko-buch.de

在跟随配方操作时，请注意以下事项：

- 将配方复制到硬盘。如果您单击解决方案文件（*.sln），Visual Studio通常会自动打开，相应的示例将加载到开发环境中，您可以在那里使用F5键编译并启动它。
- 少数数据库项目使用绝对路径名称，您在编译示例前必须先对其进行调整。
- 部分示例需要安装Microsoft SQL Server Express LocalDB以及Microsoft Internet Information Server（ASP.NET）。
- 若要使用WinRT项目，您必须在任何情况下在Windows 8上运行Visual Studio 2012。
- 请注意随部分示例附带的Liesmich.txt文件，它们会提醒您特殊问题。

## 与作者联系

没有人是完美的，因此作者也无法排除，在这1500多页中可能混入了这样或那样的错误，或者重要的东西被简单地遗漏了。

**注意：** 即使您发现了"小毛病"——我们对所有有理有据的意见和批评表示感谢！

如果您对本书有建议或疑问，欢迎通过我们的网站与我们联系：

**链接：** www.doko-buch.de

编程只能通过不断尝试示例来学习。因此，我们祝您——除了必要的毅力之外——在成为成功的C#程序员的道路上，也能收获无数令人喜悦的"恍然大悟"时刻！

Walter Doberenz 和 Thomas Gevinnus

Wintersdorf 和 Frankfurt/O.，2013年1月

## 小型C#初学者速成课

在Windows时代到来之前，编写的程序会为每一次数据输入和输出在屏幕窗口（控制台）中生成一行新文本。这种行为是一种遗产，源于当时只有电传打字机可用于计算机输入输出功能的时代。

但是，即使在今天，对于新手来说，在最初的步骤中使用那古老的控制台技术通常也是有意义的。这样，他就可以专注于最初的要点，即C#命令的逻辑，而不会被Windows界面令人窒息的多样性所分散注意力。

以下六个绝对初学者示例系列首先使用控制台应用程序来演示一些基本的C#语言元素。最后两个示例则展示了向现代Windows编程的过渡。

> **注意：** "小型C#速成课"绝不能替代入门C#文献的学习（例如，请参阅我们的书[Visual C# 2012 – 基础与专家知识]），而应仅被视为补充。

### R1 应用EVA原则

无论道路多么遥远，都始于第一步！因此，起初一个简单的示例就足够了。

### 任务描述

依次输入三个正整数。程序应找出其中最大的数并显示结果。

### 解决方案建议

下图显示了程序流程的一个建议（算法）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_30_0.png)

您可以从中识别出程序的众所周知的EVA原则，其中指令按以下顺序执行：

- 输入，
- 处理，
- 输出

### 编程

像上图所示的程序流程图（PAP）虽然今天有些过时，但对于初学者来说，它可以非常有用，以便更好地理解C#程序的逻辑。

在Visual Studio的启动页上选择链接*新建/项目...*。将打开"新建项目"对话框。左侧选择模板*Visual C#*，中间选择项目类型*控制台应用程序*。窗口底部可见的*名称*和*解决方案名称*输入框可以保留默认设置*ConsoleApplication1*。在指定了*位置*（即应保存项目的目录）后，将出现源代码编辑器窗口，其中已经预制了一个代码框架。您将在*Main*方法中添加您自己的代码（在两个花括号之间）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_31_0.png)

请不要多想，根据以下C#清单补充代码（以"//"开头的注释也可以省略）：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Maximum von drei Zahlen"); // Überschrift
            Console.WriteLine(); // Leerzeile
            int a, b, c, max; // Variablendeklaration
            Console.WriteLine("Geben Sie die erste Zahl ein!");
            a = Convert.ToInt32(Console.ReadLine()); // Eingabe a
            max = a; // Initialisieren von max
            Console.WriteLine("Geben Sie die zweite Zahl ein!");
            b = Convert.ToInt32(Console.ReadLine()); // Eingabe von b
            if (b > max) max = b; // Bedingung
            Console.WriteLine("Geben Sie die dritte Zahl ein!");
            c = Convert.ToInt32(Console.ReadLine()); // Eingabe c
            if (c > max) max = c; // Bedingung
            Console.WriteLine("Das Maximum ist " + max.ToString()); // Ergebnisausgabe
            Console.ReadLine(); // Programm wartet auf die Enter-Taste, um zu beenden
        }
    }
}
```

### 测试

编译程序（F5键）并确认其功能正常：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_32_0.png)

注意：按回车键结束应用程序。

### 备注

对于初学者，这里再次汇总了一些在此示例中应用的重要C#基础知识：

- C#程序以Main方法开始，它大致代表程序的入口点。
- 每个C#程序由一系列语句组成。大小写存在显著差异！
- 每条C#语句以分号（;）结束，换行符无关紧要。
- 程序开头的using语句便于访问一些默认包含的重要程序库。
- 以双斜杠（//）开头的语句仅是注释，对程序流程无意义。
- 在程序开始前（或一个自包含部分开始前），必须声明所有所需变量，即必须确定它们的名称和数据类型。
- "变量初始化"一词指的是赋予一个初始值。
- ReadLine和WriteLine是最简单的输入/输出语句，但您只应在控制台应用程序中使用它们。命令词的后缀..Line会导致换行。
- if语句（如果...那么...）是一个分支命令，它根据条件执行一条语句。

### R2 定义和初始化数组

前一个示例的主要缺点在于限制为三个数字输入。

### 任务描述

扩展程序，使其能够输入灵活数量的值！

### 解决方案建议

下图PAP中所示的算法假设，数字值不再存储在单独的变量a、b、c中，而是存储在一个数组中。请将这样的数组想象成一个带有单独隔间的书架，其中可以存放任意大小的数字值。隔间标有1、2、3...书架隔间的数量为Nmax。这个常数应足够大，以便为最大数量N的数字值留有足够的余量。
