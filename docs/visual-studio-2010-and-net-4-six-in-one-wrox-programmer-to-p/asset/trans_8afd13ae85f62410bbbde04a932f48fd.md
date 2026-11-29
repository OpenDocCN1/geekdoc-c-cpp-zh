

## 清单 24-1（续）

```csharp
((Excel.Range)excel.Cells[1, 2]).Value2 = "Memory Usage";
var processes = Process.GetProcesses()
    .OrderByDescending(p => p.WorkingSet64)
    .Take(10);
int i = 2;
foreach (var p in processes)
{
    ((Excel.Range)excel.Cells[i, 1]).Value2 = p.ProcessName;
    ((Excel.Range)excel.Cells[i, 2]).Value2 = p.WorkingSet64;
    i++;
}

Excel.Range range = (Excel.Range)excel.Cells[1, 1];
Excel.Chart chart = (Excel.Chart)excel.ActiveWorkbook.Charts.Add(
    Type.Missing, // --- Before
    excel.ActiveSheet, // --- After
    Type.Missing, // --- Count
    Type.Missing); // --- Type
chart.ChartWizard(
    range.CurrentRegion, // --- Source
    Type.Missing, // --- Gallery
    Type.Missing, // --- Format
    Type.Missing, // --- PlotBy
    Type.Missing, // --- CategoryLabels
    Type.Missing, // --- SeriesLabels
    Type.Missing, // --- HasLegend
    "Memory Usage in " + Environment.MachineName, // --- Title
    Type.Missing, // --- CategoryTitle
    Type.Missing, // --- ValueTitle
    Type.Missing, // --- SeriesTitle
    Type.Missing); // --- ObjectTitle
chart.ChartType = Excel.XlChartType.xl3DColumn;
chart.CopyPicture(Excel.XlPictureAppearance.xlScreen,
    Excel.XlCopyPictureFormat.xlBitmap,
    Excel.XlPictureAppearance.xlScreen);

var word = new Word.Application();
word.Visible = true;
object template = Type.Missing;
object newTemplate = Type.Missing;
object docType = Type.Missing;
object visible = Type.Missing;
word.Documents.Add(
    ref template,
    ref newTemplate,
    ref docType,
    ref visible);
word.Selection.Paste();
}
}
```

这个程序非常简单，即使大约有 70 行代码。Main 方法创建一个 Excel 工作表，并设置一个包含进程名称和内存使用量的两列表格。通过对 Process.GetProcesses 进行 LINQ 查询，它按内存消耗量获取前十个进程。该方法将进程信息放入 Excel 表格，然后使用 Charts.Add 方法创建一个漂亮的三维柱形图，并将其复制到剪贴板。最后，代码创建一个新的 Word 文档，并将图表粘贴到文档正文中。

此时，您可以按 Ctrl+F5 生成并运行此应用程序。您会看到 Excel 和 Word 闪烁几秒钟，然后 Word 会显示类似图 24-2 中图表的结果。

![](img/82380937858cf194794c233587bd3c1e_1110_0.png)

图 24-2：该应用程序在 Microsoft Office 中显示图表

## 令人沮丧的问题

尽管与其提供的价值相比，上述代码看起来简单而简短，但它充满了语法噪声。如果您碰巧使用 Visual Basic 创建了该应用程序，它会更短，并且没有这些噪声。

首先也是最显眼的是，代码大量使用 Type.Missing 实例。它们作为 COM 方法可选参数的占位符存在。在这段简短代码中，您可以数出 17 处它们的出现，总共 204 个不必要的字符。ChartWizard 方法的调用包含 11 个参数，其中只有 2 个使用了非默认值。在这里，您必须传递九个 `Type.Missing` 实例才能使代码编译通过。

另一段令人恼火的代码是设置 Excel 单元格值的地方，如下所示：

```csharp
((Excel.Range)excel.Cells[1, 1]).Value2 = p.ProcessName;
((Excel.Range)excel.Cells[1, 2]).Value2 = p.WorkingSet64;
```

这个简单的操作就必须如此“噪音”吗？首先，您必须将单元格背后的对象转换为 `Excel.Range` 实例，然后通过 `Value2` 属性设置其值。如果您以前从未在 C# 中使用过 Excel，可能需要一点时间才能熟悉这种风格。这种风格绝对谈不上“直观”。

请看调用 `Documents.Add` 方法的代码。它接受的四个参数必须以 `ref` 形式传递。

```csharp
object template = Type.Missing;
object newTemplate = Type.Missing;
object docType = Type.Missing;
object visible = Type.Missing;
word.Documents.Add(
    ref template,
    ref newTemplate,
    ref docType,
    ref visible);
```

这并非因为被调用的方法即将修改它们。（`Type.Missing` 是不可变的。）`Add` 方法就是以这种方式实现的，您别无选择，只能按原样使用。为了调用此方法，您必须创建四个类型为 `System.Object` 的临时变量，并将 `Type.Missing` 赋值给它们。整个努力的目的就是能够按引用传递参数。

## 消除痛苦

托管语言团队找到了解决这些令人沮丧问题的方法。该解决方案现在已成为 C# 4.0 语言规范的一部分，由多个特性组成，这些特性将在本章后面详细介绍。

创建一个新的控制台应用程序并将其命名为 `PainWithOfficeRemoved`。将项目中的 `Program.cs` 文件更改为清单 24-2 中所示的内容。生成并运行项目。

![](img/82380937858cf194794c233587bd3c1e_1111_0.png)

## 清单 24-2：从 Program.cs 中移除了语法噪声

```csharp
using System;
using System.Linq;
using System.Diagnostics;
using Excel = Microsoft.Office.Interop.Excel;
using Word = Microsoft.Office.Interop.Word;
namespace PainWithOfficeRemoved
{
    class Program
    {
        static void Main(string[] args)
        {
            var excel = new Excel.Application();
            excel.Visible = true;
            excel.Workbooks.Add();
            excel.Cells[1, 1].Value = "Process Name";
            excel.Cells[1, 2].Value = "Memory Usage";

            var processes = Process.GetProcesses()
                .OrderByDescending(p => p.WorkingSet64)
                .Take(10);

            int i = 2;
            foreach (var p in processes)
            {
                excel.Cells[i, 1].Value = p.ProcessName;
                excel.Cells[i, 2].Value = p.WorkingSet64;
                i++;
            }

            var range = excel.Cells[1, 1];
            var chart = excel.ActiveWorkbook.Charts.Add(After: excel.ActiveSheet);
            chart.ChartWizard(
                Source: range.CurrentRegion,
                Title: "Memory Usage in " + Environment.MachineName);
            chart.ChartType = Excel.XlChartType.xl3DColumn;
            chart.CopyPicture(Excel.XlPictureAppearance.xlScreen,
                Excel.XlCopyPictureFormat.xlBitmap,
                Excel.XlPictureAppearance.xlScreen);
            var word = new Word.Application();
            word.Visible = true;
            word.Documents.Add();
            word.Selection.Paste();
        }
    }
}
```

如您所见，它的工作方式与清单 24-1 中的完全相同。但是，这个版本没有令人恼火的语法噪声。

从清单 24-2 中您可以立即发现，根本没有 Type.Missing 实例！向 Excel 单元格写入值的工作方式与您预期的一致。请看 Charts.Add 和 ChartWizard 方法。您可以看到参数是通过参数名称传递的。在清单 24-2 中，没有使用显式类型的变量声明。

现在，让我们看看幕后，并研究使这种简化成为可能的改进。

## 动态查找

C# 开发人员熟悉这样一个事实：在编译过程中，类型和操作会被严格检查。编译器生成 Microsoft 中间语言（MSIL）代码，通过调用方法显式执行这些操作。这种方法的好处是彻底的检查提高了操作安全性；不好的方面是其僵化。

编程语言的宇宙中还有另一个星系：动态语言。编译器只对类型及其操作进行少量检查；大部分检查被推迟到运行时执行相应操作时进行。

除了动态语言之外，还有脚本语言和对象模型（例如，Microsoft Office 功能上的 COM 对象、Visual Studio 中的 DTE 对象模型、Internet Explorer 中的 HTML DOM 等等），它们也会在运行时检查操作。

在这个复杂的世界中，这些工具和语言应该能够互操作，以便提供增强的开发人员性能。当今非常流行的脚本工具和语言（如 JScript、PowerShell 和许多其他语言），以及动态语言（如 Python 或 Ruby），都为对象提供了一种统一的方法，并且它们独立于对象的来源及其幕后工作方式。这些工具专注于最重要的事情：提供使用对象所利用功能的最简单、最直观的方式。

长期以来，C# 无法与这些语言和工具的灵活性竞争。但情况不再如此。

## 动态绑定

C# 的新版本提供了动态绑定，作为一种统一的方法来动态选择和执行操作。无论特定对象是来自 COM（通过互操作性）、IronRuby、IronPython、HTML DOM 还是任何其他动态上下文，操作都可以统一地应用于各种对象。运行时将此责任从开发人员身上移开，它将确定给定操作对特定对象意味着什么。

这种方法可以大大简化您的代码（只需比较清单 24-1 和清单 24-2 中的主方法），并为您提供巨大的灵活性。然而，编译器假设这些动态对象支持任何操作，这种行为有两个缺点：

- 只有在运行时才会发现特定对象不支持某个操作，您将得到一个错误。这与静态类型形成对比，在静态类型中，编译器会给出错误消息。

- 运行时检查会带来一种性能损失。

在许多情况下，这些缺点不会带来任何损失，因为提供操作的对象本身就不会有静态类型。当然，也有需要在安全性和简洁性之间做出权衡的情况。如果简洁性很重要，可以通过适当的软件开发程序（如单元测试和代码审查）来加强安全性。

动态绑定在 C# 4.0 中作为一种显式机制实现，您可以选择是否要利用这种行为。当您将已知且运行的 C# 3.0 代码移植时

