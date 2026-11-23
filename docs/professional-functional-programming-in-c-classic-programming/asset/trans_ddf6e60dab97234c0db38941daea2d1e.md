

```csharp
Bind(l => Functional.Filter(o => o.Date > new DateTime(2010, 7, 1), l).ToLogger(
    "Got list with {0} items, filtering...", l.Count())).
    Bind(l => l.Average(o => o.Value).ToLogger(
    "Calculating average for list with remaining {0} items...", l.Count()));

Console.WriteLine("Result: " + average.Value);
Console.WriteLine(" ------- Log Output:");
Console.Write(average.LogOutput());
}
```

从 Order 对象列表开始，步骤序列调用 Bind 两次，先执行使用 Functional.Filter 的过滤操作，再执行 LINQ Average 函数来计算 2010 年 7 月 1 日之后的平均订单值。每个步骤都会调用 ToLogger() 并传入一些信息，这些信息会在 Logger Monad 的帮助下存储起来以供后续评估。累积的输出稍后从 LogOutput 函数中检索——在演示代码中，这与检索计算实际结果的过程清晰分离。以下是演示代码的输出：

```
Result: 50.5333333333333333333333333333
------- Log Output:
Starting with a list of 6 orders
Got list with 6 items, filtering...
Calculating average for list with remaining 3 items...
```

## 语法糖

当然可以让 Logger API 变得更好用一些。首先，你可以尝试为 bind 操作想一个更好的名称。在设计单子时，命名函数使其在单子所做的事情的上下文中有意义总是有利的。Bind 只是一个通用名称，很少有意义。

另一方面，不幸的是在 C# 中无法更改 API 的语义——你始终需要像示例中那样链式调用、传入 lambda 表达式等等——并非每个程序员都觉得这些易于阅读或编写。

在将单子应用于日常场景时，Haskell 和甚至 F# 等语言具有很大优势，因为它们有特殊语法。在 Haskell 中，链式调用是使用前面提到的 >>= 运算符构建的，这会产生一个稍微容易理解的序列。此外，还有一种针对简单块结构的特殊去语法糖支持：在用 do{ ... } 封装的块中编写一系列命令，编译器会自动插入 >>= 调用来创建链式调用。F# 通过其工作流语法提供相同的功能。这两种语言还拥有所描述机制的许多变体，以增加灵活性和易用性。

在 C# 中，这种去语法糖语法只存在于一个地方，即 LINQ。编译器理解 LINQ 表达式语法，并将其翻译为对扩展方法的调用（有关详细信息请参见第 21 章）。C# 语言规范描述了查询表达式模式，该模式总结了编译器为 LINQ 执行去语法糖过程时使用的所有方法。这是 C# 最接近类型类（typeclasses）的地方，而去语法糖是不可扩展的。

## 使用 SELECTMANY 进行绑定

查看 System.Linq.Enumerable 类提供给 LINQ 的各种函数，你可能会注意到 SelectMany 方法的一个特定重载：

```csharp
public static IEnumerable<TResult> SelectMany<TSource, TResult>(
    this IEnumerable<TSource> source, Func<TSource, IEnumerable<TResult>> selector);
```

SelectMany 是查询表达式模式中指定的方法之一，但这并不是那个特定的重载。事实上，这个重载根本没有被文档记录为由去语法糖过程使用。你可以自由地自己调用它，但编译器不会为你执行此操作。这个重载很有趣，因为它与单子 Bind 具有完全相同的签名，假设你的单子名为 IEnumerable。

以下代码行实现了一个操作，它接受两个 Maybe<int> 值并尝试将它们相加——当然，这只有在两个值都不为空时才有效：

```csharp
var result1 = 5.ToMaybe().
    Bind<int>(v => Maybe<int>.Empty.Bind<int>(v2 => (v + v2).ToMaybe()));
```

可以轻松地将一个具有 Bind 签名的 SelectMany 实现添加到 MaybeHelpers 类中：

```csharp
public static Maybe<R> SelectMany<T, R>(this Maybe<T> m, Func<T, Maybe<R>> g) {
    return m.Bind(g);
}
```

结果，现在可以使用 SelectMany 而不是 Bind，如下所示：

```csharp
var result2 = 5.ToMaybe().SelectMany<int, int>(
    v => Maybe<int>.Empty.SelectMany<int, int>(
    v2 => (v + v2).ToMaybe()));
Console.WriteLine("Result 2: " +
    (result2.HasValue ? result2.Value.ToString() : "None"));
```

如果 LINQ 会将查询表达式翻译为对这个 SelectMany 重载的调用，那将很棒。不幸的是，如前所述，情况并非如此。但这里有一个具有不同签名的 SelectMany 实现，也可以为 Maybe 单子实现：

```csharp
public static Maybe<R> SelectMany<T, TCollection, R>(
    this Maybe<T> source,
    Func<T, Maybe<TCollection>> collectionSelector,
    Func<T, TCollection, R> resultSelector) {
    if (source.IsEmpty)
        return Maybe<R>.Empty;
    var x = source.Bind(collectionSelector);
    if (x.IsEmpty())
        return Maybe<R>.Empty;
    var r = resultSelector(source.Value, x.Value);
    return r.ToMaybe();
}
```

重要的区别是，这是去语法糖过程使用的一个重载，适用于你的查询表达式使用两个 from 子句的情况。就像在这段代码中：

```csharp
var result3 =
    from x in 5.ToMaybe()
    from y in Maybe<int>.Empty
    select (x + y);
Console.WriteLine("Result 3: " +
    (result3.HasValue ? result3.Value.ToString() : "None"));
```

```csharp
var result4 =
    from x in Maybe<int>.Empty
    from y in 5.ToMaybe()
    select (x + y);
Console.WriteLine("Result 4: " +
    (result4.HasValue ? result4.Value.ToString() : "None"));
```

```csharp
var result5 =
    from x in 5.ToMaybe()
    from y in 7.ToMaybe()
    select (x + y);
Console.WriteLine("Result 5: " +
    (result5.HasValue ? result5.Value.ToString() : "None"));
```

这些块中的每一个都执行一个加法操作，该操作适用于 maybe<int> 值。前两个返回 Maybe<int>.Empty，最后一个返回值为 12 的 Maybe<int>。通过将单子模式实现适应 LINQ 实现的机制，你可以在一定程度上利用标准的去语法糖过程。

但这并不能让你走得很远。为 LINQ 实现的语法是为了使查询数据的用例直观而构建的，关键字被选择为与 SQL 接近。这种语法不太适合更通用的单子，即使在演示中也是勉强为之。在其他情况下，试图将给定的单子挤进 LINQ 给定的模具中是没有意义的。

## 摘要

单子是一个有趣的话题，本章让你了解了它们是什么以及它们如何相关。事实是，C# 不太适合使用单子进行编程——某些概念可以被采用，但对于许多目的来说，单子使用起来很麻烦。尽管如此，我还是决定包含本章，因为单子是函数式编程中一个非常重要的理念，你获得的基本理解对你在该领域进行的任何进一步研究都将有用。

## 第四部分

## 将函数式编程付诸实践

- 第 18 章：集成函数式编程方法
- 第 19 章：MapReduce 模式
- 第 20 章：应用函数式模块化
- 第 21 章：使用函数式技术的现有项目

## 集成函数式编程方法

### 本章内容？

- 重构中的函数式方法
- 编写新代码
- 寻找适合函数式编程的候选者

在本书前面部分梳理完所有技术背景后，一个重要的挑战依然存在：将所有这些想法应用到你工作中面临的日常场景中。

这有点类似于学习一门新的编程语言。所有程序员都经历过。第一步是尝试记住一些不熟悉的语法结构，以便在编写代码需要特定元素时能够立刻想到。第二步是开始以那门新语言的方式思考。有时不同的语言有不同的哲学。你能快速想出的特定解决方案可能有效，但同时它可能与同一语言中更有经验的程序员会选择的解决方案非常不同。在极端情况下，语言可能会如此截然不同，以至于没有正确的思维模式就无法取得任何有意义的结果。

将函数式编程理念应用到 C# 看似起初很容易，因为不需要学习新语言的语法基础。语言的元素、工具都很熟悉，所以你可以专注于哲学本身。看起来这应该是一半的工作，但现实并非总是如此。问题在于总有一条退路；旧的、熟悉的方法作为后备始终可用。这是一种诱惑，而且没有什么能强制执行纪律。那些极端的不熟悉语言的情况有一个巨大的

