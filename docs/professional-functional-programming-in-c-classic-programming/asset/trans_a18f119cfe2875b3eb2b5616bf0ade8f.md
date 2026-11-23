

必须是函数中执行的最后一个调用。如果尾调用是对函数自身的调用，则该函数被称为尾递归。以下是一个不带返回值的递归尾调用示例：

```
static void Recurse(int x) {
    Console.WriteLine("Value: " + x);
    if (x == 100000000)
        return;
    Recurse(x + 1);
}
```

尾调用之后不会再发生任何事情。此示例迭代到 100000000，在本书中以序列形式展示有点太多了——而且，如果以 32 位应用程序运行，你可以观察到 StackOverflowException 导致程序运行结束：

```
...
Value: 32189
Value: 32190
Value: 32191
Value: 32192
Value: 32193
Value: 32194
Value: 32195
Process is terminated due to StackOverflowException.
```

如果只迭代到 4，序列将如下所示：

```
Main Program
Recurse(1)
    Is x == 4? => No
    Recurse(2)
        Is x == 4? => No
        Recurse(3)
            Is x == 4? => No
            Recurse(4)
                Is x == 4? => Yes
                Recurse(3) => nothing happens...
                Recurse(2) => nothing happens...
                Recurse(1) => nothing happens...
            Back in the main program
```

不难看出，在这种情况下，也可以在不改变任何函数调用结果的前提下遵循该序列：

```
Main Program
Recurse(1)
    Is x == 4? => No
    Recurse(2)
        Is x == 4? => No
        Recurse(3)
            Is x == 4? => No
            Recurse(4)
                Is x == 4? => Yes
            Back in the main program
```

该序列跳过了回溯调用迭代的步骤。这就是尾调用优化的理念。编译器可以识别出正在执行尾调用的情况（递归调用是函数中发生的最后一件事）。在这种情况下，不需要执行栈操作，最终的返回可以被解释为直接跳回整个调用序列的原始发起点。优化消除了大量函数调用的开销，并消除了调用序列较长时出现栈溢出的问题。

关于 .NET 平台和 C# 语言中尾调用优化的情况有点令人困惑。CLR（公共语言运行时）通过 IL 中的特殊 tail 指令支持尾调用优化。C# 编译器不会生成该指令，尽管例如 F# 编译器会生成。.NET 环境的执行基础结构提供了另一个可以执行此类优化的点，即将 IL 转换为本机汇编代码的 JIT 编译器。当启用 JIT 编译器优化时（默认情况下仅在 Visual Studio 的 Release 生成模式下），64 位 JIT 编译器可以执行其自身的尾调用优化，但不幸的是，32 位 JIT 编译器不能。从某种意义上说，让 JIT 编译器执行此步骤是一件好事，因为它平等地覆盖所有 .NET 语言。但是，32 位和 64 位版本的行为不同这一事实，使得 C# 不像 F# 那样在语言级别支持尾调用优化变得相当令人遗憾。

## 累加器传递风格

累加器传递风格提供了一种构建递归算法的方法，使其在最简单的实现无法使用尾调用的情况下也能采用尾调用。请考虑此函数：

```
static int CalcLengthSimple<T>(FCSColl::List<T> list) {
    return list.IsEmpty ? 0 :
        1 + CalcLengthSimple(list.Tail);
}
```

此处使用了一个特殊的 List<T> 类，将在第 16 章中详细介绍。目前需要知道的重要一点是，它有两个属性：Head（包含列表的第一个元素）和 Tail（是 List<T> 的一个实例）。List<T> 指的是列表的其余部分，即除了 Head 中的元素之外的所有元素。

示例递归函数计算列表的长度，利用长度可以定义为一个元素加上 Tail 属性返回的剩余列表长度这一事实。此递归的基准情况是空列表，其长度为 0。该实现不是尾递归的，因为每个递归调用的返回值都用于加法表达式中。

现在看看这种替代实现：

```
static int CalcLengthAccumulator<T>(FCSColl::List<T> list, int accumulator) {
    return list.IsEmpty ?
        accumulator :
        CalcLengthAccumulator(list.Tail, accumulator + 1);
}
```

函数签名已更改，以包含额外的 accumulator 参数。从某种意义上说，该参数承担了返回值的工作。在函数的每次迭代中，accumulator 包含到该点为止计算出的列表长度。只要列表不为空，就会执行递归调用，accumulator 递增，并传递列表的其余部分。在链条的某个点上，该余下部分将被发现为空，accumulator 中的值将作为最终结果返回。

在此实现中，对 CalcLengthAccumulator 的递归调用是尾调用，因为该调用返回后不会再发生其他事情。当然，accumulator 需要在初始调用时进行初始化，如下所示：

```
int length = CalcLengthAccumulator(list, 0);
```

函数需要 accumulator 的种子值，且种子应为零才能获得有效结果，这可以被视为实现细节，不应对外部调用者可见。可以创建一个包装器实现，它使用内部函数进行递归。具体做法如下：

```
static int CalcLengthAccWrapper<T>(FCSColl::List<T> list) {
    Func<FCSColl::List<T>, int, int> accumulator = null;
    accumulator = (l, acc) => l.IsEmpty ? acc : accumulator(l.Tail, acc + 1);
    return accumulator(list, 0);
}
```

要使 lambda 表达式递归，请使用先将 accumulator 变量赋值为 null，然后在引用变量名时将其重新定义为自身的技巧。

accumulator lambda 表达式与前面示例中的函数 CalcLengthAccumulator 具有相同的实现，但现在它隐藏在一个签名与初始 CalcLengthSimple 函数相同的包装器函数内部。accumulator 是一个尾递归函数，因此可以从编译器可能执行的任何尾调用优化中受益。

最后，为了进行比较，以下是使用累加器传递风格实现的阶乘计算：

```
static int RecFactAcc(int x) {
    Func<int, int, int> acc = null;
    acc = (val, accVal) => val == 0 ? accVal : acc(val - 1, accVal * val);
    return acc(x, 1);
}
```

## 继续传递风格

继续传递风格（CPS）是一种可用于与累加器传递风格相同目的的技术：允许使用尾调用实现递归算法。CPS 往往会产生相当绕脑筋的逻辑，但值得一试，因为你可以重构复杂算法以使用尾调用。本节中的示例不会过于深入，因为尾调用优化的限制意味着 C# 中的递归永远不会成为像在完整函数式语言中那样无所不能的工具，但它们应该足以帮助你开始自己的尝试。（关于 CPS 有大量资料，如果你想进一步探讨这个主题，除了递归之外，还可以用它做很多事情。）

为了简单介绍，请看这个函数：

```
static int Times3(int x) {
    return x * 3;
}
```

该函数执行的明显任务是将输入值乘以 3。不那么明显的任务在于 return 语句。以这种方式实现函数非常自然，以至于你几乎不会注意到自己在这样做，但使用 return 语句返回值这一步骤会影响算法实现的整体结构。例如，要计算 5 乘以 3 的结果并在控制台输出，你会这样做：

```
Console.WriteLine(Times3(5));
```

关键在于，由于 C# 中返回值的语法工作方式，你通过嵌套将调用链接在一起。从数学意义上讲，这很直观，但从命令式语言常见的顺序观点来看，这根本不直观——整个表达式中最内层的部分实际上首先被计算，然后才是最外层部分。

继续传递风格一词中的 continuation 指的是在过程或计算的任何给定点上，计算的“其余部分”，甚至在更大算法的上下文中是进程的“其余部分”。因此，在计算 5 乘以 3 的结果的点上，continuation 就是将该结果输出到控制台的操作。

例如，以下是一个本身包含多个步骤的表达式：a * (b + c)。使用函数调用语法，你可以在 C# 中将其写为 Mult(a, Add(b, c))。输出结果（作为任何在计算出结果后使用结果的操作的占位符）是一个额外步骤。步骤序列如下：

- 1. 将 b 和 c 相加。
- 2. 将结果乘以 a。
- 3. 输出结果。

在执行步骤 1 时，continuation 是步骤 2 和 3 的序列。在执行步骤 2 时，continuation 是步骤 3。

以继续传递风格实现 Times3 函数意味着向函数传递一个表示 continuation 的参数。实际上，即使使用 CPS 的函数也可以有用地拥有返回值，但对于此示例，return 语句将被替换为对 continuation 的调用。以下是实现：

```
static void Times3CPS(int x, Action<int> continuation) {
    continuation(x * 3);
}

