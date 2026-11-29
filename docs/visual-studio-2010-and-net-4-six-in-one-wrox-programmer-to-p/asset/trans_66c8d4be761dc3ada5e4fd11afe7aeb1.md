

## 清单 10-4: DynamicObjectDemo 的 Program.cs 文件

```
using System;

namespace DynamicObjectDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            dynamic env = new DynamicEnvironment(ignoreMissingProperty: true);
            Console.WriteLine(env.Path);
            Console.WriteLine(env.Temp);
            Console.WriteLine(env.NonExisting ?? "<null>");
        }
    }
}
```

代码文件 [Program.cs] 可在 Wrox.com 下载

该程序按预期运行。因为名为 NonExisting 的环境变量不存在，第三行输出将是“<null>”。将 ignoreMissingProperty 值设置为 false，以要求 DynamicEnvironment 在使用未知属性时引发异常。现在运行程序将引发 RuntimeBinderException（如图 10-6 所示），告知您无法解析 NonExisting 属性。

![](img/82380937858cf194794c233587bd3c1e_452_0.png)

## 图 10-6: 引发 RuntimeBinderException

> 此示例非常简单，并不真正健壮。例如，它无法解析 USERNAME 或 MACHINENAME，因为这些无法通过 Environment.GetEnvironmentVariable 方法获取。请尝试此示例，并通过扩展缺失功能来使其更有用！

## 类型等效性

.NET 4 大大改进了 COM 互操作性。从 CLR 的角度来看，最重要的功能是类型等效性。它要求在不部署应用程序所协作的 COM 组件的 PIA 的情况下部署应用程序。此功能在 CLR 级别实现，除了支持“无 PIA 部署”之外，还提供了创建具有松散类型耦合和版本恢复能力的应用程序的能力。

若要与某个 COM 接口互操作，必须使用封装该接口功能的 .NET 类型。手动构建这些包装类型非常费力，尤其是当你有数百个 COM 接口时（例如，使用 Microsoft Office 自动化模型的情况）。PIA 是从 COM 接口生成的 .NET 程序集，以便促进强类型互操作性。对于大型对象模型，相关的 PIA 也很大，因此这些程序集很容易使应用程序体积膨胀。当它们独立于应用程序分发时，还可能导致版本问题。

无 PIA 功能允许你在设计时继续使用 PIA，而无需在运行时将其保留。相反，C# 编译器会将程序实际使用的 PIA 的小部分直接追加到其程序集中。在运行时，不需要加载 PIA。

## 具有类型等效性的无 PIA 示例

让我们创建一个简单示例来帮助理解类型等效性的概念。此应用程序将创建 Word 文档并向其中插入一些文本和表格。

启动 Visual Studio 2010 并创建名为 TypeEquivalenceDemo 的新 C# 控制台应用程序项目。将名为 WordHelper 的新 C# 类库项目添加到解决方案中，并从 TypeEquivalenceDemo 添加对此项目的引用。

此示例将使用 Word 自动化，因此必须为两个项目添加 Microsoft.Office.Interop.Word 互操作程序集（PIA）的引用。在使用“添加引用”对话框时，你可能会看到此程序集的多个实例。选择版本号为 12.0.0.0 的一个。当你在解决方案资源管理器中选择引用的程序集时，可以看到其 Embed Interop Types 属性设置为 true，如图 10-7 所示。

![](img/82380937858cf194794c233587bd3c1e_453_0.png)

## 图 10-7: Embed Interop Types 已设置为 True

此属性值是使用无 PIA 功能的关键。在生成期间，编译器会检查 Microsoft.Office.Interop.Word 程序集，收集调用方直接或间接接触的所有类型，并将它们编译到应用程序程序集中。

将 WordHelper 中的 Class1.cs 重命名为 TableHelper.cs，并将清单 10-5 中的代码复制到此文件。

## 清单 10-5: TableHelper.cs

```
using System;
using Word = Microsoft.Office.Interop.Word;

namespace WordHelper
{
    public static class TableHelper
    {
        public static void InsertTable(Word.Application wordApp, int rows, int columns)
        {
            wordApp.ActiveDocument.Tables.Add(
                Range: wordApp.Selection.Range,
                NumRows: rows,
                NumColumns: columns,
                DefaultTableBehavior: Word.WdDefaultTableBehavior.wdWord9TableBehavior,
                AutoFitBehavior: Word.WdAutoFitBehavior.wdAutoFitFixed);
        }

        public static Type WordType
        {
            get { return typeof(Word.Application); }
        }
    }
}
```

代码文件 [TableHelper.cs] 可在 Wrox.com 下载

将 TypeEquivalenceDemo 项目中 Program.cs 文件的内容更改为清单 10-6 所示的内容。

## 清单 10-6: Program.cs

```
using System;
using WordHelper;
using Word = Microsoft.Office.Interop.Word;

namespace TypeEquivalenceDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            var word = new Word.Application();
            word.Visible = true;
            word.Documents.Add();
            word.Selection.TypeText(Text: "This is a table");
            TableHelper.InsertTable(word, 3, 2);
            Console.WriteLine("Equality: {0}",
                typeof(Word.Application) == TableHelper.WordType);
            Console.WriteLine("Equivalence: {0}",
                typeof(Word.Application).IsEquivalentTo(TableHelper.WordType));
        }
    }
}
```

代码文件 [Program.cs] 可在 Wrox.com 下载

运行此应用程序时，它将完全按照你根据源代码所假设的方式运行——它将创建 Word 文档并插入“This is a table”文本，随后是一个包含三行两列的表格。有趣的是，此任务是如何完成的。由于无 PIA 模式，Microsoft.Office.Interop.Word 程序集中表示 Word 互操作性类型的少数类型已添加到 TypeEquivalenceDemo 和 WordHelper 两个程序集中。这样的类型是 Word.Application。

但是，如果在两个独立程序集中有两个 Word.Application 类型声明（由编译器创建），.NET Framework 公共类型系统会将它们视为独立且不相关的类型。在这种情况下，当调用定义在 WordHelper 程序集且期望也在该处定义的 Word.Application 类型的 TableHelper.InsertTable 时，如何传递在 TypeEquivalenceDemo 程序集中定义的 Word.Application 实例？

## 等效性而非相等性

在 CLR 4.0 之前的任何 CLR 中，完成上述任务都是不可能的。但是，由于类型等效性功能，在 CLR 4.0 中可行。在幕后，你可以运行以下代码行：

```
TableHelper.InsertTable(word, 3, 2);
```

这将导致以下代码编译：

```
TableHelper.InsertTable((Word.Application)word, 3, 2);
```

在此代码中，Word.Application 强制转换使用在 WordHelper 程序集中生成的类型。类型等效性功能意味着 CLR 能够成功执行指定的强制转换。

清单 10-6 中 Main 方法的最后两条语句比较两个 Word.Application 类型的相等性（使用“等于”运算符）和等效性（使用 Type.IsEquivalentTo 方法）。第一次比较结果为 false，第二次结果为 true，如图 10-8 所示。

![](img/82380937858cf194794c233587bd3c1e_455_0.png)

## 图 10-8: 相等性比较结果

## CLR 中的等效性

如前所述，CLR 4.0 支持将 COM 类型的类型信息直接嵌入到托管程序集中，而不是从互操作程序集获取该类型信息。编译器生成简洁的代码，嵌入的类型信息仅包括托管程序集实际使用的类型和成员。由于这种行为，两个程序集可能对同一 COM 类型有非常不同的视图。每个程序集都有一个不同的 System.Type 对象来表示其对 COM 类型的视图。

从 CLR 的角度来看，类型等效性意味着从一个程序集传递到另一个程序集的 COM 对象可以强制转换为接收程序集中的相应托管类型。

CLR 仅对 COM 类型支持等效性，并且作为限制，仅对接口、结构、枚举和委托支持。因此，类不受此行为影响。当满足以下条件时，两个 COM 类型被视为等效类型：

- 两个类型都是接口，或都是结构，或都是枚举，或都是委托。
- 两个类型都是 COM 导入类型。
- 如果它们是接口，则应使用 ComImportAttribute 和 GuidAttribute 特性进行装饰。
- 它们定义所在的程序集（通常是两个独立的程序集）具有 ImportedFromTypeLibAttribute 或 PrimaryInteropAssemblyAttribute 特性。
- 这些类型的 GuidAttribute 值相等。

在生成过程中，编译器会检测类型是否在假设类型等效性的上下文中使用。在这种情况下，它会检查条件是否满足。在出现问题的情况下，编译器会引发相应的错误消息。

编译器会使用 TypeIdentifierAttribute 和 CompilerGeneratedAttribute 特性装饰编译后的类型声明。

> 就本文撰写时而言，.NET Framework 和 Visual Studio 2010 的 Beta 2 版本可用。MSDN 文档与类型等效性的实际操作之间存在一些矛盾，主要关于 TypeIdentifierAttribute 的作用。先前描述的条件可能会更改。请查看当前 MSDN 文档中关于“类型等效性和嵌入互操作类型”的内容。

## 并行计算

在过去 15 年中，计算机 CPU 发展迅速，根据摩尔定律，其计算能力每 18 个月翻一番。这在显卡和 GPU 上尤其引人注目，其中性能改进甚至超过了摩尔定律。长期以来，

