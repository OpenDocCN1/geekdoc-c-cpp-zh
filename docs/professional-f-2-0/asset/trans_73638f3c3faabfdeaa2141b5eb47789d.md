

如果，然而，目标是了解所有达到饮酒年龄的人，那么查找操作将希望获取所有年龄大于或等于 21 的 Person。因为这可能是任意数量的 Person，并且需要全部返回，因此最好将其作为另一个数组返回：

```
let drinkers =
    Array.filter (fun (it : Person) -> it.Age >= 21) people
```

当然，所有超过 21 岁的人都值得喝一杯啤酒，而这需要应用到数组中的每个元素上：

```
Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer {0}!", it.FirstName))
drinkers
```

当这种函数式风格与管道运算符（在第 13 章中讨论）一起使用，将这些操作串联起来时，其真正的威力便显而易见了：

```
people |> Array.filter (fun (it : Person) -> it.Age >= 21)
|> Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer, {0}!",
    it.FirstName))
```

当过滤和迭代函数被命名后，代码几乎变成了自然语言：

```
people |> Array.filter isADrinker |> Array.iter haveABeer
```

或者，可以为过滤和迭代操作中涉及的函数命名，以使其更具可读性：

```
let isADrinker (ar : Person array) =
    Array.filter (fun (p : Person) -> p.Age >= 21) ar
let haveABeer (ar : Person array) =
    Array.iter (fun (p : Person) ->
        System.Console.WriteLine("Have a beer, {0}!",
        p.FirstName))
people |> isADrinker |> haveABeer
```

当然，所有这些操作同样适用于数组或列表，只需将类型描述符转换为使用 Person list 而非 Person array，或者在某些情况下完全省略类型描述符，让 F# 推断类型即可。

F# 像大多数函数式语言一样，以这种方式处理集合时无出其右。大多数 C# 和 VB 开发人员在使用 LINQ 一段时间后，会发现 LINQ 中内置的许多完全相同的概念在 F#（以及其他函数式语言）中也存在。更深层次地，如果初学 F# 的程序员想要体验几个令人震撼的时刻，他们应该回到旧的 SQL 代码中，用元组替换列，用元组列表替换表，并看看在 F# 中使用函数进行列表访问和操作有多快感觉几乎与标准 SQL 操作（SELECT、INSERT、UPDATE、DELETE）相同。

关于在关系数据库中使用 F# 的更多内容将在第 19 章中介绍。

## 序列

序列，根据 F# 语言的正式定义，只是 .NET 平台上定义的 IEnumerable 类型的同义词。因此，每当 F# 函数跨集合生成迭代器时，它通常是序列类型。然而，由于函数式语言有着使用生成器（产生值的函数，包括看似无限大或惰性计算的函数）作为其他函数值来源的丰富历史，F# 为序列类型（seq）提供了一套比 .NET 开发人员预期的更广泛的函数库。

默认情况下，序列类型只是一个值生产者；换句话说，当获取序列时，序列本身并不知道它持有并将返回什么值——相反，它内部有知道如何生成下一个预期值的代码。出于这个原因，序列通常被认为是惰性的，这意味着它们不会初始化以包含最终将生成的所有值。*

*这并非函数式程序员使用“惰性”一词时所想的完全相同，但这是一个相关概念，对于不习惯函数式术语的程序员来说，这感觉相当惰性。

相比之下，获取序列最简单的方法是创建一个，使用 seq 关键字和一段代码块，每次序列被要求生成一个值时都会产生一个结果，如下所示：

```
let x = seq { for i = 1 to 10 do yield i }
```

需要注意的是，序列尚未生成任何值——x 只是一个值生成器，每次被要求生成值时，它都会执行 for 构造的下一个分支。这意味着序列内部的循环根本不是一个循环，而是一系列可执行语句——与看似显而易见的情况相反，并没有一组等待返回的 10 个整数集合。

当我们在序列循环中加入一些明显的副作用时，这会变得更加明显，例如：

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
```

运行时，屏幕上不会出现这样的“Generating”行，因为到目前为止，序列仅已被创建，而未被要求生成值。Console.WriteLine 操作不会发生，直到序列被要求生成一个值，例如当我们将序列转换为 IEnumerable 并询问其当前值时：

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
let yEnum = y.GetEnumerator()
if yEnum.MoveNext() then
    System.Console.WriteLine(yEnum.Current)
```

一旦调用 MoveNext()，就会在屏幕上生成“Generating 1”，因为正是在那个时刻，序列被要求生成其第一个值。不会生成其他值，因为只需要那个特定的值——任何未来的值都将按需等待生成。

请注意，可以通过从序列的 GetEnumerator() 方法获取新的 IEnumerable，或者简单地在不同的 Seq 模块调用中使用序列，随时“重置”序列。但是，重要的是要意识到，保存序列“当前状态”的是 `IEnumerator`，而不是序列本身。

这意味着 F# 可以允许其他语言会认为是“不可能”的序列，例如永不终止的序列。想象一下，我们有一个程序需要多次模拟掷三个六面骰子。这可以通过一个生成 3 到 18（包含）之间随机数的无限序列来近似。我们可以概括创建它的函数，以生成任何最小值和最大值之间的随机数：

```
let randomNumberGenerator minVal maxVal =
    let randomer =
        new System.Random()
    seq {
        while (true) do
            yield (randomer.Next(maxVal - minVal) + minVal)
    }

let diceRolls = (randomNumberGenerator 3 18) |> Seq.take 6
Seq.iter
    (fun (roll : int) ->
        System.Console.WriteLine("You rolled a " +
            roll.ToString()))
diceRolls
```

（有关编写函数的详细信息，请参见第 13 章。）此代码使用 `Seq.take` 函数从序列中获取前六个值，这些值应在 3 到 18 之间，然后将生成的六个“掷骰子”序列交给 `Seq.iter` 函数，以便将每个掷骰子打印到控制台。

在第 4 章中，我们看到 for 循环可以用范围表达式初始化，这使得以顺序步进格式遍历数字集合变得相当容易。事实证明，范围表达式是一种序列表达式，因此表达式 `seq { 0 .. 2 }` 生成一个由值 0、1 和 2 组成的序列。但是——这个表达式与我们之前看到的列表或数组示例之间的区别在于，如前面所讨论的，序列尚未生成这些值，但将按需生成。

> 顺便提一下，范围表达式的这种行为实际上对任何用户定义的类型都开放，而不仅仅是数值。任何定义了成员方法 (...) 和 (...) 的类型，如第 8 章关于定义运算符方法的章节中所讨论，都可以在范围表达式中使用。

将序列与“for 推导”结合是一件微不足道且自然的事情，如下所示：

```
let squares = seq { for i in 0 .. 10 -> (i, i*i) }
```

这将生成一个由 0 到 10 的数字及其平方组成的 `int * int` 元组序列；但同样，序列的惰性特性意味着 `for` 循环的主体尚未执行，而是正在等待被要求提供第一个值。

