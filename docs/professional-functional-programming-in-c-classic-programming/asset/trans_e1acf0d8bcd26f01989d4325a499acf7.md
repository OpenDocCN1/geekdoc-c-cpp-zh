

关于优化有一条客观的智慧，它说过早优化几乎总是个坏主意。另一方面，“过早”并不是一个明确定义的时间点。无论如何，这并不否定本章介绍的技术；它只是提出了何时应用，而不是是否应用的问题。

在第 9 章中，类型 Lazy<T> 被用作一种缓存，以防止对同一计算进行多次求值。还提到，纯函数式编程语言 Haskell 对其非严格求值方法使用了类似的技术。那么，将这种缓存视为一种优化策略，仅在彻底测试和性能分析证明未优化算法表现不佳后才应用，这是否正确呢？在某些情况下，缓存技术似乎也可以被视为一种算法选择，而非优化。本章讨论的函数式方法可以“内联”使用，这样它们就不会渗透到算法中。另一方面，C# 不像 Haskell 那样提供高效且自动的实现。归根结底，这个两难问题没有最终答案。在 C# 中，缓存是一个选项，而在 Haskell 中则不是，而且实现方式在多个方面有所不同。对于 C# 程序员来说，这应该是一种需要谨慎使用的技术，无论是作为在原始实现之后应用的优化，还是作为算法选择。

## 预计算

预计算是一种大多数程序员以某种形式都熟悉的技术。例如，三角函数计算对 3D 动画非常重要。同时，它们的计算开销相对较高。因此，通常会使用类似的技术：

```csharp
static void ImperativePrecomputation() {
    double[] sines = new double[360];
    for (int i = 0; i < 360; i++) {
        sines[i] = Math.Sin(i);
    }
}
// Now your algorithm is just going to look up the sine
// values in "sines" instead of having to calculate them.
```

这里首先执行的计算与使用结果的实际算法之间有着清晰的分离。在实践中，面向对象编程中通常使用一个类来封装预计算和使用结果的算法。下面是一个这样的类，它预计算三角函数并使用结果来旋转（二维）点：

```csharp
public class PointRotator {
    public PointRotator() {
        InitLookups();
    }

    float[] sines, cosines;

    private void InitLookups() {
        sines = new float[360];
        cosines = new float[360];
        for (int i = 0; i < 360; i++) {
            sines[i] = (float)Math.Sin(ToRad(i));
            cosines[i] = (float)Math.Cos(ToRad(i));
        }
    }

    public PointF RotatePointWithLookups(PointF sourcePoint,
        double angle) {
        double polarLength = Math.Sqrt(Square(sourcePoint.X) +
            Square(sourcePoint.Y));
        double polarAngle = ToDeg(Math.Atan(sourcePoint.Y / sourcePoint.X));
        int newAngleInt = (int)Math.Round(polarAngle + angle);
        float cartesianX = (float)polarLength * Cos(newAngleInt);
        float cartesianY = (float)polarLength * Sin(newAngleInt);
        return new PointF(cartesianX, cartesianY);
    }

    private int NormalizeAngle(int angle) {
        return ((angle % 360) + 360) % 360;
    }

    private float Cos(int angle) {
        return cosines[NormalizeAngle(angle)];
    }

    private float Sin(int angle) {
        return sines[NormalizeAngle(angle)];
    }

    static double Square(double x) { return x * x; }
    static double ToRad(double deg) { return deg * Math.PI / 180.0; }
    static double ToDeg(double rad) { return rad / (Math.PI / 180.0); }
}
```

代码片段 PointRotator.cs

这里的关键不在于点旋转计算本身，如果你是图形程序员，可能会发现有更高效的方法来完成同样的事情。有趣的细节在于，该类如何使用预计算的正弦和余弦查找表。在这种情况下，这是精度与性能的权衡，与按需计算这些值的实现相比，该实现实际上节省了三分之一的处理时间。

就其提供的功能而言，这个示例相当复杂。它使用两个不同的查找表和两个函数来访问这些表。稍后你将看到如何以函数式风格实现这一点，但首先请考虑下面的示例，这是一个更简单的预计算案例：

```csharp
static bool IsInListDumb<T>(IEnumerable<T> list, T item) {
    var hashSet = new HashSet<T>(list);
    return hashSet.Contains(item);
}
```

这个案例是关于执行查找的。有一个名为 list 的事物列表，函数 IsInListDumb 应该返回一个 bool 值，指示给定的特定事物是否属于该列表。由于类型 IEnumerable<T> 不太适合此类查找，该函数首先创建一个更适合该目的的数据结构，然后使用它进行实际查找。对 IsInListDumb 的一些调用可能如下所示：

```csharp
static void DumbDemo() {
    string[] strings = {
        "One", "Two", "Three", "Four", "Five",
        "Six", "Seven", "Eight", "Nine", "Ten"
    };

    Console.WriteLine(IsInListDumb(strings, "Three"));
    Console.WriteLine(IsInListDumb(strings, "NotInList"));
}
```

这种方法的问题很明显：函数 IsInListDumb 试图通过使用专用的查找数据结构来提高效率，但它在每次查找时都会计算这个结构，从而抵消了任何积极效果。那么，使用偏函数应用来解决这个问题怎么样呢？请看：

```csharp
var curriedLookup =
    Functional.Curry<IEnumerable<string>, string, bool>(IsInListDumb<string>);

var precomputedLookup = curriedLookup(strings);
Console.WriteLine(precomputedLookup("Three"));
Console.WriteLine(precomputedLookup("NotInList"));
```

首先，检索函数 IsInListDumb 的柯里化版本，类型化为用于字符串。然后使用偏函数应用单独传入 strings 列表。其想法是，strings 列表是预计算高效 HashSet 所需的全部内容。最后，使用新函数 precomputedLookup 执行多次查找。这有效吗？不行。嗯，是的，但它的性能并不比第一次尝试更好。为什么？

尽管使用了偏函数应用，但该函数并未准备好对传入的 list 参数做任何事情——在第二个参数也提供之前都不会。请记住，该函数的柯里化格式如下：

```csharp
list => item => IsInListDumb(list, item)
```

如果加入一些嵌套，会更加清晰：

```csharp
list => (
    item => IsInListDumb(list, item)
)
```

传入 list 后，返回的唯一内容是接受 item 参数的新函数。除此之外没有其他操作，特别是 IsInListDumb 函数本身的功能此时并未触发。那又怎么可能触发呢？请再看一遍代码：

```csharp
static bool IsInListDumb<T>(IEnumerable<T> list, T item) {
    var hashSet = new HashSet<T>(list);
    return hashSet.Contains(item);
}
```

函数体包含两条语句，一条用于构建 HashSet，另一条用于执行查找并返回结果。偏函数应用无法通过魔法将此函数一分为二，在传入第一个参数时执行第一行，而将第二行留到以后。尽管如此，这种错误以前也犯过。事实上，这可能是关于偏函数应用最常见的误解之一。

要找到解决方案，请再看一下这个结构：

```csharp
list => {
    item => IsInListDumb(list, item)
}
```

如前所述，传入第一个参数后不会发生任何事情。那么，在该参数可用时立即让某些事情发生怎么样呢？下面是这个难题的解决方案：

```csharp
static Func<T, bool> CleverListLookup<T>(IEnumerable<T> list) {
    var hashSet = new HashSet<T>(list);
    return item => hashSet.Contains(item);
}
```

这个函数只接受一个参数，或者至少一开始是这样。它立即使用该参数来计算查找所需的 HashSet。然后它返回一个新函数，该新函数接受 item 参数并使用 hashSet 执行查找。有趣的是，该函数的整体签名如下：

```csharp
list => item => bool
```

这与之前的签名完全相同，只不过这次在第一个参数可用时就会有事情发生。为了与之前展示的嵌套带括号的柯里化结构进行比较，这里是相同的抽象语法：

```csharp
list => {
    var hashSet = new HashSet<T>(list);
    item => hashSet.Contains(item);
}
```

使用此函数的方法如下：

```csharp
var lookup = CleverListLookup(strings);
Console.WriteLine(lookup("three"));
Console.WriteLine(lookup("NotInList"));
```

这非常类似于偏函数应用，但可以说，柯里化格式的函数已被“从中间拆分”，并在序列中插入了代码。这就是函数式风格的预计算。

