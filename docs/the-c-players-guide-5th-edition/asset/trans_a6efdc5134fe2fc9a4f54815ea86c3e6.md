

检查异常对象的其他属性。以下使用虚构的 CodedError 异常。

```
try { DoStuff(); }
catch (CodedErrorException e) when (e.ErrorCode == ErrorCodes.ConnectionFailure)
{
    ...
}
```

此 catch 块仅在 CodedErrorException 的 ErrorCode 属性为 ErrorCodes.ConnectionFailure 时才会执行。

## 挑战：Exepti 的游戏 100 XP

在 Exepti 岛上，你找到了 Exepti 村，自从“未编码者”到来以来，这里鲜有幸福与欢乐。Exepti 人过去曾玩一种名为“Cookie 异常”的游戏。村长 Noit Pecxe 承诺，如果你能在程序中重现他们古老的传统，Exepti 的勇士们将加入你对抗“未编码者”。Noit 还会将“异常勋章”赠予你。

玩“Cookie 异常”需要收集九块巧克力碎片饼干和一块燕麦葡萄干饼干。将饼干混合后放入一个黑暗的房间，两名玩家看不见饼干。每位玩家轮流随机挑选一块饼干塞进嘴里，而不看它是美味的巧克力碎片饼干还是难吃的燕麦葡萄干饼干。如果选错了并吃下燕麦葡萄干饼干，则该玩家输掉。如果对手吃下燕麦葡萄干饼干，则该玩家获胜。

### 目标：

- 游戏将在 0 到 9 之间（包含 0 和 9）随机选取一个数字，代表燕麦葡萄干饼干。

- 游戏将允许玩家轮流选取 0 到 9 之间的数字。

- 如果玩家重复选取一个已经使用过的数字，程序应让他们重新选择。提示：如果使用 List<int> 存储之前选过的数字，可以使用其 Contains 方法来判断某个数字是否已被使用。

- 如果选中的数字与游戏最初选取的数字匹配，应抛出异常，终止程序。请至少运行一次程序以观察其崩溃。

- 添加 try/catch 块来处理异常并显示结果。

- 回答这个问题：你是创建了自定义异常类型，还是使用了现有类型？你选择这样做的原因是什么？

- 回答这个问题：你可以不使用异常来编写这个程序，但要求为了学习目的必须使用异常。如果没有这个要求，你会使用异常吗？为什么或为什么不？

## 第 36 级

## 委托

### 速通

- 委托是一个存储方法的变量，允许将方法像对象一样传递。

- 定义委托如下：`public delegate float NumberDelegate(float number);`；这标识了新委托类型的返回类型和参数列表。

- 为委托变量赋值如下：`NumberDelegate d = AddOne;`

- 调用委托变量中存储的方法：`d(2)`，或 `d.Invoke(2)`。

- Action、Func 和 Predicate 是预定义的泛型委托类型，足够灵活，以至于你很少需要从头构建新的委托类型。

- 如果需要，委托可以引用多个方法，每个方法将依次被调用。

### 委托基础

委托是一个保存方法或函数引用的变量。此功能允许你将可执行代码块像简单数据一样传递。这可能看起来不算什么，但却是一个颠覆性的特性。委托本身功能强大，同时也是许多其他强大 C# 特性的基础。

让我们看看它们帮助解决哪类问题。假设你有这样一个方法，它接收一个数字数组，并生成一个新数组，其中每个元素都加 1。如果传入数组 [1, 2, 3, 4, 5]，结果将是 [2, 3, 4, 5, 6]。

```
int[] AddOneToArrayElements(int[] numbers)
{
    int[] result = new int[numbers.Length];
    for (int index = 0; index < result.Length; index++)
        result[index] = numbers[index] + 1;
    return result;
}
```

如果我们还需要一个减 1 的方法呢？这不算什么：

```
int[] SubtractOneFromArrayElements(int[] numbers)
{
    int[] result = new int[numbers.Length];
    for (int index = 0; index < result.Length; index++)
        result[index] = numbers[index] - 1;
    return result;
}
```

这两个方法除了计算新数组值的代码外完全相同。你可以创建这两个方法并了事，但这并不理想。这是一大段重复代码。如果需要修复 bug，你得在两个地方都修改。

我们或许可以添加另一个参数来指定要改变数字的量：

```
int[] ChangeArrayElements(int[] numbers, int amount)
{
    int[] result = new int[numbers.Length];
    for (int index = 0; index < result.Length; index++)
        result[index] = numbers[index] + amount;
    return result;
}
```

要实现加法和减法，我们可以调用 **ChangeArrayElements(numbers, +1)** 和 **ChangeArrayElements(numbers, -1)**。但我们能获得的灵活性有限。如果我们想要一个类似的方法，将每个元素翻倍或计算每个元素的平方根，该怎么办？

为了给调用方法提供最大的灵活性，我们可以要求它提供一个方法来使用，而不是添加特定的数字。

通过示例更容易说明这一点。让我们先定义方法 **AddOne**、**SubtractOne** 和 **Double**：

```
int AddOne(int number) => number + 1;
int SubtractOne(int number) => number - 1;
int Double(int number) => number * 2;
```

这些方法具有相同的参数列表（一个 **int** 参数）和相同的返回类型（也是 **int**）。这种相似性至关重要；正是它使它们可以互换。

下一步是通过定义委托类型为这种模式命名：

```
public delegate int NumberDelegate(int number);
```

这定义了一个新类型，就像定义新的枚举或类一样。定义新的委托类型需要返回类型、名称和参数列表。从这个意义上说，它看起来像方法声明，只是多了 **delegate** 关键字。

使用委托类型的变量可以存储方法以供使用。但方法必须匹配委托的返回类型和参数类型才能工作。类型为 **NumberDelegate** 的变量可以存储任何具有 **int** 返回类型和单个 **int** 参数的方法。幸运的是，**AddOne**、**SubtractOne** 和 **Double** 都满足这些条件。这意味着我们可以创建一个可以存储对其中任何一个引用的变量。

使用委托分为三个部分：创建该类型的变量、为其赋值，然后使用它。

任何变量都可以使用委托作为其类型，就像我们看到的枚举和类一样。我们可以创建一个参数类型为 NumberDelegate 的方法，这将允许方法的调用者在合适的时候提供要调用的不同方法：

```
int[] ChangeArrayElements(int[] numbers, NumberDelegate operation) { ... }
```

要使用委托调用 ChangeArrayElements，我们指定要使用的方法名称：

```
ChangeArrayElements(new int[] { 1, 2, 3, 4, 5 }, AddOne);
```

注意没有括号！如果有括号，我们将调用该方法并传递其返回值。相反，我们是按名称传递方法本身。

如果方法是实例方法，你可以指定对象及其方法：

```
SomeClass thing = new SomeClass();
ChangeArrayElements(new int[] { 1, 2, 3, 4, 5 }, thing.DoIt);
```

C# 编译器足够智能，能够跟踪委托必须存储对实例（thing）的引用，并知道要调用哪个方法（DoIt）。

在极少数情况下，编译器可能难以理解你在做什么。在这种情况下，你可能需要更正式地写类似这样的代码：

```
ChangeArrayElements(new int[] { 1, 2, 3, 4, 5 }, new NumberDelegate(AddOne));
```

不过，这种情况不应该经常发生。

让我们看看 ChangeArrayElements 如何使用这个委托类型的变量。因为委托保存对方法的引用，你最终会想要调用该方法。有两种方法可以做到这一点。第一种如下所示：

```
int[] ChangeArrayElements(int[] numbers, NumberDelegate operation)
{
    int[] result = new int[numbers.Length];
    for (int index = 0; index < result.Length; index++)
        result[index] = operation(numbers[index]);
    return result;
}
```

你可以使用括号调用委托变量中的方法。调用委托类型变量中的方法看起来像典型的方法调用，只是大小写可能不同。（C# 中大多数方法以大写字母开头。大多数参数则不是。）

第二种方法是使用委托的 Invoke 方法：

```
result[index] = operation.Invoke(numbers[index]);
```

就实际用途而言，这两者是一样的，但第二种选项允许你使用简单的 operation?.Invoke(numbers[index]) 来检查 null。

通过查看这段代码，你可以明白为什么委托被称为委托。ChangeArrayElements 知道如何遍历数组并构建新数组，但它不理解如何从旧值计算新值。它期望其他人来完成这项工作，并在时机成熟时，将该工作委托给委托对象。

