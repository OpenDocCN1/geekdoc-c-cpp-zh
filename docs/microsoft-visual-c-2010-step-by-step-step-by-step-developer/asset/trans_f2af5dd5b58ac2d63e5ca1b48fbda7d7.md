

这段代码是原始 for 循环的并行等价物。它遍历从 0 到 pixelWidth / 2 – 1（包含）的值。每次调用都使用任务运行。（每个任务可能运行多次迭代。）Parallel.For 方法只有在其创建的所有任务都完成工作后才结束。请记住，Parallel.For 方法期望最后一个参数是一个接受单个整数参数的方法。它会传递当前循环索引作为参数来调用此方法。在此示例中，calculateData 方法不匹配所需的签名，因为它接受两个参数：一个整数和一个字节数组。出于此原因，代码使用 lambda 表达式来定义一个具有适当签名的匿名方法，该方法充当适配器，使用正确的参数调用 calculateData 方法。

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。
- 8. 显示 Windows 任务管理器，如果当前未显示“性能”选项卡，请单击它。
- 9. 返回“图形演示”窗口，并单击“绘制图形”。在 Windows 任务管理器中，记录生成图形期间的 CPU 使用率最大值。当图形出现在“图形演示”窗口中时，记录生成图形所需的时间。重复此操作多次以获取平均值。
- 10. 关闭“图形演示”窗口，并最小化 Windows 任务管理器。

您应该注意到，该应用程序的运行速度与之前使用 Task 对象的版本相当（可能略快，具体取决于您可用的 CPU 数量），并且 CPU 使用率峰值达到 100%。

## 不应使用 Parallel 类的情况

您应该意识到，尽管外观如此，并且 Microsoft 的 Visual Studio 开发团队竭尽全力，Parallel 类并非魔法；您不能不加考虑地使用它，只期望您的应用程序突然运行得快得多并产生相同的结果。Parallel 类的目的是并行化代码中计算密集且独立的区域。

上一段中的关键短语是“计算密集”和“独立”。如果您的代码不是计算密集型的，并行化它可能不会提高性能。下一个练习向您展示，您在确定何时使用 Parallel.Invoke 构造来并行执行方法调用时应当谨慎。

## 确定何时使用 Parallel.Invoke

- 1. 返回 Visual Studio 2010，如果 GraphWindow.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。
- 2. 检查 calculateData 方法。

内部 `for` 循环包含以下语句：

```
plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)));
plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)));
```

这两条语句设置 `data` 数组中对应于传入的两个参数所指定的点的字节。请记住，图形的点围绕 X 轴反射，因此 `plotXY` 方法既针对 X 坐标的正值也针对负值被调用。这两条语句看起来是并行化的良好候选者，因为无关哪一个先运行，并且它们设置 `data` 数组中的不同字节。

- 3. 修改这两条语句，并将它们包装在 `Parallel.Invoke` 方法调用中，如下所示。请注意，两个调用现在都包装在 lambda 表达式中，并且第一个 `plotXY` 调用末尾的分号已替换为逗号，第二个 `plotXY` 调用末尾的分号已被删除，因为这些语句现在是参数列表：

```
Parallel.Invoke(
    () => plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2))),
    () => plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)))
);
```

- 4. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。
- 5. 在“图形演示”窗口中，单击“绘制图形”。记录生成图形所需的时间。重复此操作多次以获取平均值。

您可能会发现，出乎意料的是，应用程序运行时间要长得多。它可能比以前慢多达 20 倍。

- 6. 关闭“图形演示”窗口。

此时您可能会问：“哪里出了问题？为什么应用程序变慢了这么多？”答案在于 `plotXY` 方法。如果您再次查看此方法，您会发现它非常简单：

```
private void plotXY(byte[] data, int x, int y)
{
    data[x + y * pixelWidth] = 0xFF;
}
```

此方法中几乎没有任何耗时的操作，它绝对不是计算密集型代码。事实上，它非常简单，以至于创建任务、在单独的线程上运行此任务并等待任务完成的开销，远大于直接运行此方法的成本。额外的开销每次调用方法可能仅占几毫秒，但您应该牢记此方法运行的次数；该方法调用位于嵌套循环中并被执行成千上万次，因此所有这些微小的开销成本都会累加。一般规则是，只有在值得时才使用 Parallel.Invoke。将 Parallel.Invoke 保留给计算密集型操作。

如前所述，使用 Parallel 类时的另一个关键考虑因素是操作应当是独立的。例如，如果您尝试使用 Parallel.For 来并行化迭代不独立的循环，结果将是不可预测的。要了解我的意思，请查看以下程序：

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace ParallelLoop
{
    class Program
    {
        private static int accumulator = 0;

        static void Main(string[] args)
        {
            for (int i = 0; i < 100; i++)
            {
                AddToAccumulator(i);
            }
            Console.WriteLine("Accumulator is {0}", accumulator);
        }

        private static void AddToAccumulator(int data)
        {
            if ((accumulator % 2) == 0)
            {
                accumulator += data;
            }
            else
            {
                accumulator -= data;
            }
        }
    }
}
```

此程序遍历 0 到 99 的值，并依次用每个值调用 AddToAccumulator 方法。AddToAccumulator 方法检查 accumulator 变量的当前值，如果它是偶数，则将参数的值添加到 accumulator 变量；否则，它会减去参数的值。在程序结束时，将显示结果。您可以在文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 27\ParallelLoop 文件夹中的 ParallelLoop 解决方案中找到此应用程序。如果您运行此程序，输出的值应为 -100。

为了提高此简单应用程序的并行程度，您可能会想用 Parallel.For 替换 Main 方法中的 for 循环，如下所示：

```
static void Main(string[] args)
{
    Parallel.For(0, 100, AddToAccumulator);
    Console.WriteLine("Accumulator is {0}", accumulator);
}
```

但是，无法保证为运行 AddToAccumulator 方法的各种调用而创建的任务会按任何特定顺序执行。（该代码也不是线程安全的，因为运行任务的多个线程可能会尝试同时修改 accumulator 变量。）AddToAccumulator 方法计算的值取决于保持的顺序，因此此修改的结果是应用程序每次运行时可能会生成不同的值。在此简单情况下，您可能实际上不会看到计算值有任何差异，因为 AddToAccumulator 方法运行非常快，.NET Framework 可能会选择使用同一线程按顺序运行每个调用。但是，如果您对 AddToAccumulator 方法进行以下以粗体显示的更改，您将获得不同的结果：

```
private static void AddToAccumulator(int data)
{
    if ((accumulator % 2) == 0)
    {
        accumulator += data;
        Thread.Sleep(10); // wait for 10 milliseconds
    }
    else
    {
        accumulator -= data;
    }
}
```

Thread.Sleep 方法只是导致当前线程等待指定的时间段。此修改模拟线程执行额外处理，并影响 .NET Framework 调度任务的方式，这些任务现在在不同的线程上运行，从而导致不同的顺序。

一般规则是，只有在能保证循环的每次迭代都是独立的，并且已彻底测试代码时，才使用 Parallel.For 和 Parallel.ForEach。类似的考虑适用于 Parallel.Invoke；只有在方法调用是独立的且应用程序不依赖于它们按特定顺序运行时，才使用此构造来进行方法调用。

## 从任务返回值

到目前为止，您看到的所有示例都使用 Task 对象来运行执行一段工作但不返回值的代码。但是，您可能还希望运行一个返回值的方法

