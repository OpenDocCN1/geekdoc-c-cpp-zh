

但 await 之后的所有内容都会安排在任务完成时执行。await 实际上将方法切分为两部分，同时仍然使用易于理解的语法。

你会从之前的代码语法中注意到，await 关键字还会从 Task<Score> 中提取值。我们不必调用 Task.Result 来获取它。如果方法返回泛型 Task<TResult>，则 await 关键字会为你完成此操作。换句话说，它会在任务完成时从任务中提取承诺的值。

如果方法只返回 Task（即不带承诺值的非泛型版本），你仍然可以对其使用 await。它只需作为语句而非赋值语句来构造即可。

```
Console.WriteLine("Before await.");
await SomeMethodThatReturnsTask();
Console.WriteLine("After await.");
```

await 关键字不能随处使用。它只能在标记有 async 关键字的方法内部调用。你可以看到我在之前的代码中添加了它：

```
public async void GrabHighScores()
```

async 关键字可以附加到返回类型为 void、Task 或 Task<TResult> 的方法上。

- 返回类型为 void 的异步方法意味着“发射即忘”特性；你不关心它何时完成，只关心它是否异步发生。
- 返回类型为 Task 的异步方法意味着你关心它何时完成，包括在任务完成后安排后续操作（使用 await），但任务本身不返回任何有意义的数据。
- 返回泛型 Task<TResult> 的异步方法意味着任务返回一个值（它在完成时承诺一个值），并允许你在任务完成时获取该值。

异步编程可能很棘手。本章希望已在很大程度上揭开了它的神秘面纱，但还有许多我们甚至尚未考虑的边界情况。（例如，在处理异步编程时，如何最好地处理异常？）成为异步编程专家需要时间和实践。但希望，我们已经为那次特定的冒险迈出了正确的第一步。

## C# 中的其他功能

- **概述**
- 本章涵盖大量杂项高级主题。本章的目的是确保你知道它们的存在。
- yield return 生成一个枚举器，而无需创建类似 List 的容器。
- const 和 readonly 定义无法更改的编译时和运行时常量。
- unsafe 关键字允许你使用指针并与非 .NET 代码进行互操作。
- 特性允许你将元数据应用于类型及其成员。
- nameof 运算符获取类型或成员的字符串表示形式。
- 位移运算符允许你在数据中操作单个位。
- 反射允许你在程序运行时检查代码。
- IDisposable 允许你在对象被垃圾回收前在其上运行自定义逻辑。
- C# 定义了多种预处理器指令，用于向编译器提供指令。
- C# 通常可以自动推断局部变量的类型（`var x = 1;`）
- 可空类型允许值类型采用 null 值。
- 你可以从命令提示符读取命令行参数。
- 你可以在类型之间创建自定义的用户定义转换。

在本章中，我们将快速浏览各种尚未讨论过的功能和技巧。其中一些非常有用，但不足以单独成章。其他一些不太有用，因此我们只会介绍基础知识，如果你有需要，可以自行深入探索。

本章内容很多，我不指望你一夜之间成为全能大师。有些主题如此庞大，足以写成书籍。许多主题只适用于某些人，而不适用于所有人。

本章有两个真正的目的。一个是让你了解 C# 的可能性。另一个是让你在看到这些内容时，而不是完全被其困惑，至少能说：“嘿，我记得读过关于这个的东西！”

你不一定*需要*本章的内容来编写 C# 程序。我们迄今为止涵盖的一切都能派上很大用场。本章将帮助串联一些零散的知识点。

## 迭代器和 Yield 关键字

早在第 13 章，我们首次介绍了 foreach 循环。在第 24 章中，我们介绍了 IEnumerable<T> 接口，并指出任何实现 IEnumerable<T>（或非泛型变体 IEnumerable）的内容都可以在 foreach 循环中使用。请记住，IEnumerable 简单来说就是任何可以逐个检查容器或集合中多个值的东西。这种能力使得实现此接口的类型成为迭代器。

除了直接简单地实现 IEnumerable 之外，你还可以使用 yield 关键字定义迭代器。这看起来大致如下：

```
class IteratorExample : IEnumerable<int>
{
    public IEnumerable<int> GetEnumerator()
    {
        for (int index = 0; index < 10; index++)
            yield return index;
    }

    IEnumerable IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

这段代码的大部分现在应该都能理解。我们只是实现 IEnumerable<int> 接口，这要求我们拥有你看到的 GetEnumerator 方法。并且由于 IEnumerable<T> 接口派生自非泛型 IEnumerable 接口，我们还需要定义第二个方法，它只是简单地调用第一个方法。

你可能会觉得奇怪的部分是 yield return。在迭代过程中，该方法会被多次调用，每次都会返回下一个“生成”的项。与普通 return 语句不同，当我们使用 yield return 时，我们的意思是：“在此处暂停并返回此值，但当你回来时，从这里重新开始。”这非常强大。例如：

```
public IEnumerable<int> GetEnumerator()
{
    yield return 0;
    yield return 1;
    yield return 4;
    yield return 6;
}
```

有趣的是，编译器并不是简单地将所有生成的值转换为列表。它是一次发生一个的。这意味着你理论上可以创建一个永不结束的迭代器：

```
public IEnumerable<int> GetEnumerator()
{
    int number = 0;
    while(true)
    {
        yield return number;
        number++;
    }
}
```

调用代码可以永远继续调用迭代器，或者在完成任务时停止。

yield return 语法不能随处使用，只能在返回 IEnumerator<T> 或（稍后我们将看到）IEnumerable<T> 及其非泛型对应项的方法内部使用。

## 命名迭代器

实现迭代器的第二种方法。与其实现 IEnumerable<T> 接口并添加 GetEnumerator 方法不同，你可以创建一个返回 IEnumerable<T> 的方法。然后你可以随时在 foreach 循环中使用此方法。这种方法允许你为单个数据集合类拥有多个迭代器，并允许这些方法带有参数：

```
class Counter
{
    public IEnumerable<int> CountUp(int start, int end)
    {
        int current = start;
        while (current < end)
        {
            yield return current;
            current++;
        }
    }

    public IEnumerable<int> CountDown(int start, int end)
    {
        int current = start;
        while (current > end)
        {
            yield return current;
            current--;
        }
    }
}
```

然后你可以这样调用这些迭代器：

```
Counter counter = new Counter();

foreach (int number in counter.CountUp(5, 50))
    Console.WriteLine(number);

foreach (int number in counter.CountDown(100, 90))
    Console.WriteLine(number);
```

## 常量

我们花了很多时间讨论变量。顾名思义，变量的内容可以……嗯……变化。但有时我们想要为某事赋值并防止它再次更改。C# 提供了两种解决方法：const 和 readonly 关键字。

如果你用其中任何一个标记变量，那么以后将不允许更改变量的值。两者之间有一个值得在此概述的微妙差别。让我们先来看看 const 关键字。在本书中，我们多次使用了 Math.PI。如果我们要编写自己的 Math.PI 变量，我们将使用 const 关键字，它看起来大致如下：

