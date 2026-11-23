

你应该能认出代码的部分内容——前几行执行的数学变量初始化与之前包含在方法 CalculateImage 中的相同。之后，情况发生了变化。只有两个函数调用，分别调用名为 calculator 的静态类中的函数。CalcArea 接收一些宽度和高度信息以及数学值的封装，并返回结果。CalcArea 的返回类型是 IEnumerable<PointResult>，换句话说，是结果值的惰性枚举。第二个函数调用，即 CalcImage，接收这些结果并将其转换为图像表示，然后在 UI 中使其可见。

为了清晰起见，此应用程序的实现没有任何线程化 UI 更新功能或类似的花哨功能。它只是展示了如何使用新的函数式 Mandelbrot 计算 API。该 API 本身包含在解决方案的项目 FunctionalMandelbrot 中。

该项目中的文件 Calculator.cs 包含了你刚才看到的那些函数的实现。以下是 Calculator.CalcArea：

```csharp
public static IEnumerable<PointResult> CalcArea(int width, int height,
    CalcInfo calcInfo) {
    var points = PointSequence(width, height);
    return Functional.Map(p => CalcPoint(p, calcInfo), points);
}
```

给定宽度和高度以及 CalcInfo 数学值后，CalcArea 生成一个点序列，然后使用 Map 函数为点序列中的每个元素调用 CalcPoint，并返回该调用的一系列结果。以下是 PointSequence：

```csharp
public static IEnumerable<Point> PointSequence(int width, int height) {
    for (int y = 0; y < height; y++)
        for (int x = 0; x < width; x++)
            yield return new Point(x, y);
}
```

此函数使用循环生成一个点序列，表示由宽度和高度定义的区域中的所有像素。对于此函数，还有几种其他实现变体可供考虑，包括使用第 13 章中介绍的通用 Sequence 函数，或将循环替换为递归。

在此情况下，特意决定不使用 Sequence，因为在 C# 中这种场景下它不是最优的。Sequence 的编写目的是从前一个值计算每个值。以下是其再次展示的实现：

```csharp
public static IEnumerable<T> Sequence<T>(Func<T, T> getNext, T startVal,
    Func<T, bool> endReached) {
    if (getNext == null)
        yield break;
    yield return startVal;
    T val = startVal;
    while (endReached == null || !endReached(val)) {
        val = getNext(val);
        yield return val;
    }
}
```

使用单独的委托来计算下一个值并确定任何特定值是否表示序列的结束。作为比较，以下是基于 Sequence 的 PointSequence 函数的实现：

```csharp
public static IEnumerable<Point> PointSequenceUsingSequenceFunction(int width,
    int height) {
    return Functional.Sequence<Point>(
        p => {
            p.X < width - 1 ?
                new Point(p.X + 1, p.Y) :
                p.Y < height - 1 ?
                    new Point(0, p.Y + 1) :
                    Point.Empty
        },
        new Point(0, 0),
        p => p.X == width - 1 && p.Y == height - 1
    )
}
```

可以通过将三元表达式替换为 if 子句，然后必然地将表达式主体 lambda 表达式替换为语句主体实现，以更冗长的方式编写这一点。事实仍然是，借助命令式循环构造，序列生成的这种算法表现得更加优雅。

以下也是使用递归的 PointSequence 的理论实现：

```csharp
public static IEnumerable<Point> TheoreticalPointSequenceWithRecursion(int width,
    int height, int x, int y) {
    if (x < width && y < height)
        yield return new Point(x, y);
    if (x < width - 1)
        return TheoreticalPointSequenceWithRecursion(width, height, x + 1, y);
    else if (x < height - 1)
        return TheoreticalPointSequenceWithRecursion(width, height, 0, y + 1);
}
```

此实现仅用于比较目的。它不起作用，原因有二。更明显的一个原因是正在生成的序列可能的长度，加上 C# 缺乏尾调用优化支持。该序列很容易有几十万个项目长，这远超在没有尾递归的情况下能够优雅处理的范围。

第二个原因是，这个函数在 C# 中甚至无效，因为它在同一个函数中使用了 yield return 和 return。C# 编译器不接受这种情况。结果，这两个 return 行中的每一个都必须替换为一个 foreach 循环，该循环从递归调用获取结果，对其进行迭代，并逐个 yield return 每个值。

```csharp
foreach (var p in TheoreticalPointSequenceWithRecursion(width, height, x + 1, y))
    yield return p;
```

> 第 13 章介绍了 Sequence，第 12 章介绍了 Map，第 5 章介绍了迭代器和 yield return。

当然，这种方法使得尾递归不可能，因为每个返回值都必须在返回后立即单独处理。理论上，C# 编译器可以解开所有这些并将其转换为一个可工作的单一迭代器，但不支持此功能。

关于 PointSequence 实现的最后一点说明是，可以使用范围（无论是第 13 章中描述的范围，甚至是 Enumerable.Range 返回的范围）以及 Functional.Map 或 LINQ 的 Select 方法来创建这样的序列。此处的讨论并非旨在详尽无遗——一如既往，做同一件事有很多种方法。

回到 CalcArea 实现，那里使用的第二个函数是 CalcPoint。以下是它：

```csharp
private static PointResult CalcPoint(Point point, CalcInfo calcInfo) {
    var iterations = Iterator(calcInfo.XStart + point.X * calcInfo.XStep,
        calcInfo.YStart + point.Y * calcInfo.YStep);
    return new PointResult(point, ColorFromIterations(iterations));
}
```

此函数很简单。它使用 Iterator 函数计算给定点的数学结果，然后调用 ColorFromIterations 将结果映射为颜色，并在 PointResult 实例中返回一个包装精美的结果信息块。

Iterator 是此类中的最后一个有趣的函数：

```csharp
private static int Iterator(double x, double y) {
    double tx = 0, ty = 0;
    int iteration = 0;
    while ((tx * tx + ty * ty) < (2 * 2) &&
        iteration < MAX_ITERATION) {
        double ttx = tx * tx - ty * ty + x;
        ty = 2 * tx * ty + y;
        tx = ttx;
        iteration++;
    }
    return iteration;
}
```

你会从最初的示例中认出这段代码；它与那里使用的内部循环完全对应。在此项目的重构工作中，选择在此处停止并保持每点计算的原始格式。这意味着，此函数中的循环是可以并行化的最小元素（意思是，针对不同 x 和 y 值的多个循环可以并行运行，而不是同一循环的不同迭代）。这是一个有意的决定，因为在并行化中，不仅要实现尽可能大的块数量，还要将每个块的大小保持在一定的最小值，因为如果每个块中完成的工作相对微不足道，生成和管理大量工作块的开销可能会变得过大。最后，即使没有决定将一个像素定义为并行化考虑的最小单位，我也会注意到，在迭代本身中，每次运行都依赖于上一次运行——它之所以被称为迭代，不是没有原因的！

