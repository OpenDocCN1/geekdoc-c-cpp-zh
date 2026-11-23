

第一个函数针对不同参数数量的重载使用 `Func<T, R>`、`Func<T1, T2, R> ... Func<T1, ..., R>` 作为其类型。没有重载显式接受表示柯里化格式函数的嵌套 `Func` 类型。这是因为基本类型 `Func<T, R>` 涵盖了这些情况——在柯里化格式函数的情况下，泛型类型参数 `R` 本身就是一个 `Func` 类型。

## 高级偏函数应用

偏函数应用在第 8 章中已有所涉及，但那里描述的用例相当简单。在函数构建的整体语境下，偏函数应用值得更多关注。

提醒一下，柯里化是将多参数函数转换为单参数函数链的步骤。它实现了偏函数应用，即向柯里化格式的函数传递少于完整参数集的技术，以便从现有函数创建新函数。

第 12 章展示了标准高阶函数，对这些函数应用偏函数应用会创造许多有趣的机会。这些函数倾向于将算法作为其参数之一接收，形式为匿名函数，然后继续将其应用于元素列表。偏函数应用使得基于这些高阶函数创建非常有用的辅助函数变得容易，方法是先应用算法，留待以后再处理数据。下面是一个对序列中所有整数值求平方的函数的简单示例：

```
var curriedMap =
    Functional.CurryConverter<int, int, IEnumerable<int>, IEnumerable<int>>(Functional.Map<int, int>);

var squareList = curriedMap(x => x * x);

var list = new int[] { 2, 3, 4 };
var squaredList = squareList(list);
foreach (var item in squaredList)
    Console.Write("{0} ", item);
Console.WriteLine();
```

柯里化的 Map 函数是使用 Functional.Curry 辅助函数创建的。不幸的是，调用并不简单。C# 语言的限制使得这比应有的难度大得多，因为匿名函数不能是泛型的（因此对 Functional.Map 进行了 int 和 int 的预类型化），且类型推断无法推断对泛型 Curry 方法调用的类型（因此必须在调用中显式给出类型参数）。继续阅读以了解如何至少部分地绕过这些问题。

下一步是这里最有趣的一步；它通过应用第一个参数从 curriedMap 创建一个新函数 squareList。该参数是执行实际平方计算的 lambda 表达式。这就是前面提到的算法。squareList 现在是一个接受原始 Map 函数剩余参数的函数，即要处理的 int 序列。在示例代码中，现在构建了一个 int 值数组并将其传递给 squareList，计算出平方值的结果列表。

前面讨论的类型推断问题基于这样一个事实：C# 不推断方法的类型。例如，这个简单的情况在 C# 中是无效的：

```
int Square(int x) {
    return x * x;
}
...
var square = Square;
```

然而，这样做是完全有效的：

```
Func<int, int> Square = x => x * x;
var square = Square;
```

C# 这个设计决策似乎没有非常充分的理由。在关于该问题的讨论中，有时会提到要推断的类型并不完全明确——例如，在某些情况下可能是 `Expression<Func<int, int>>` 而不是 `Func<int, int>`。但是在引用完全实现的 Square 函数的代码片段中，情况并非如此，因为表达式仅适用于语句体 lambda 表达式。还有许多情况下，面对其他替代方案时，类型推断只是使用默认假设，因此在某些情况下限制匿名函数的推断似乎相当武断，或者至少过于限制。很明显，C# 团队正在做出一些决策，以防止未来语言扩展出现问题——例如，表达式支持任何类型主体的 lambda 表达式——但同样也是事实，其他语言在类似情况下的类型推断系统比 C# 工作得更好。

匿名函数的类型推断仅在匿名函数的类型至少显式指定过一次的情况下有效。可以通过将此规范发生的位置从程序员最常编写的代码中移开来获益——例如，移入更改频率较低的库中。在这方面，FCSlib 提供了一系列与标准高阶函数（以及其他几个函数）对应的辅助函数，这些函数返回预类型化的委托，用于柯里化和偏函数应用。

使用其中一个辅助函数，创建用于处理 int 类型的柯里化 Map 函数的那一行可以重写如下：

```
var curriedMap = Functional.Curry(Functional.MapDelegate<int, int>());
```

FCSlib 中的 MapDelegate 函数如下所示：

```
public static Func<Converter<T, R>, IEnumerable<T>, IEnumerable<R>> MapDelegate<T, R>() {
    return Map<T, R>;
}
```

使用这种方法，显式指定匿名函数类型的代码现在是 FCSlib 的一部分，大大简化了调用代码。

现在，考虑使用 FoldL 函数的偏函数应用示例：

```
var curriedFoldL = Functional.Curry(Functional.FoldLDelegate<int, int>());
var sumList = curriedFoldL((r, v) => r + v)(0);
```

在这个示例中，从 Functional.FoldL 创建了一个新函数 sumList，通过应用折叠算法和起始值，并保持列表参数打开。

与 Map 函数不同，FoldL 有三个参数，因此 Curry 返回的函数链有三个元素：两个返回另一个函数的函数和一个返回最终结果的函数。在这种情况下，其中两个参数实际上被立即应用，只留下一个打开。这使得 Curry 返回的格式略显低效，因为它涉及实际上未使用的中间匿名函数。另一方面，只应用算法并留下两个参数打开可能更有意义：

```
var sumList = curriedFoldL((r, v) => r + v);
var result = sumList(0)(list);
```

这里更加明显——sumList 是一个函数链，调用时会产生开销，并且涉及两个参数列表的有些不同寻常的语法。

函数柯里化可以出于各种原因执行，在某些情况下，有必要将整个参数列表拆分为与参数列表具有相同元素数量的函数链。但是，当柯里化应用于促进偏函数应用时，通常不需要链中的所有元素。相反，可以直接应用一个或多个参数，而无需中间的完整柯里化。为此，FCSlib 提供了名为 Apply 的函数的多个重载。以下是其中一个重载，可用于 FoldL：

```
public static Func<T2, Func<T3, TR>> Apply<T1, T2, T3, TR>(
    Func<T1, T2, T3, TR> function, T1 arg)
{
    return (arg2, arg3) => function(arg, arg2, arg3);
}
```

FCSlib 提供的重载涵盖不同的 Func 类型以及 Action 类型，最多支持九个参数，以及应用最多 n-1 个参数的所有情况，其中 n 是函数的总参数数。因此，可以将 FoldL 的应用重写为以下任一形式：

```
var sumList = Functional.Apply(
Functional.FoldLDelegate<int, int>(), (r, v) => r + v, 0);
var sumList = Functional.Apply(
Functional.FoldLDelegate<int, int>(), (r, v) => r + v);
```

结果相同：一个新函数，其中已应用一个或两个参数，其余参数保持打开。在后一种情况下，调用语法变回只有一个参数列表的更自然形式：

```
var result = sumList(0, list);
```

