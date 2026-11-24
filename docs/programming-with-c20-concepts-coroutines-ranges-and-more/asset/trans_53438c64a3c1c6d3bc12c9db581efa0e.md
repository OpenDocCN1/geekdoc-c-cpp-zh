

```
15 }
```

接口很清晰。错误信息切中要害。我与之交谈过的很多人都说，概念的重要之处在于它们能缩短错误信息。我同意。对我来说，最令人信服的理由是能够表达类型必须遵守的接口，从而消除大量这些小错误，这些小错误会导致按页膨胀的错误输出。但是，如果我们在某个地方搞错了接口，错误信息比以往任何时候都更有帮助。第 61 页的清单 1.47 示例可能是我会一遍又一遍犯的错误，有了概念，我会对简短的错误信息感到高兴。还有其他用例，我将不再需要猜测，并且第一次就能把接口做对。那么我就不需要简短的错误信息了。

## 1.15 现有概念

既然你已经学习了如何定义自己的概念，我想指出，没有必要自己发明所有概念。STL 自带 31 个预定义的常用概念。它们是 <concepts> 头文件的一部分。其中大部分是现有类型萃取的概念定义，same_as 使用 std::is_same_v。这些预定义概念考虑了子含规则，如我们在 §1.13.1（第 50 页）中讨论的那样，并带有 requires 辅助工具，以避免因参数交换而产生不同的结果。第 63 页的表 1.3 列出了标准中定义的并随 STL 提供的概念。

### 表 1.3：C++20 中的现有概念

| 算术概念 | 类型概念 | 构造概念 |
|---|---|---|
| integral | same_as | assignable_from |
| signed_integral | derived_from | swappable_with |
| unsigned_integral | convertible_to | destructible |
| floating_point | common_reference_with | constructible_from |
| | common_with | default_initializable |
| | | move_constructible |
| | | copy_constructible |

| 对象概念 | 可调用概念 | 比较概念 |
|---|---|---|
| movable | invocable | equality_comparable |
| copyable | regular_invocable | equality_comparable_with |
| semiregular | predicate | totally_ordered |
| regular | relation | strict_weak_order |
| | equivalence_relation | |

## 速记

- constexpr 函数可以在嵌套要求中调用，但参数不得来自 requires 表达式的参数列表。
- 概念始终产生布尔值，而非类型。
- 如果编译器能从左到右推导，编译器会注入缺失的模板实参。
- constexpr 函数可以在嵌套要求中调用，但参数不得来自 requires 表达式的参数列表。
- 请记住，requires 子句和 requires 表达式是两回事。
- 始终测试你的要求。否则，你得到的错误很难追溯到根本原因。

- C++20 允许 auto 作为函数参数。这样的函数将成为函数模板。参数可以受概念约束。这种语法称为简洁语法。
- 尾随 requires 子句有助于创建条件方法，甚至特殊成员，而无需代码开销。
- 有了 C++20，我们可以给所有 auto 出现的地方加上概念前缀。
- 模板头中的每个 typename 或 class 都可以用概念替换。
- 概念可以是对象的接口定义。
- 子含规则仅适用于概念。它们可以互相消费。然而，所有表达式都是原子约束。

## 第 2 章：协程：可挂起函数

协程是一种可以挂起自身的函数。协程一词自 1958 年由 Melvin Conway [2] 首次提出以来，在计算机科学中已被广泛采用。只是 C++ 花了很长时间才将协程作为语言特性加入。在本章中，我们将探讨协程是什么，以及它们如何影响和改变我们（可以）编写代码的方式。

### 2.1 常规函数及其控制流

在探讨协程之前，让我们先看看常规函数及其控制流。因为，说实话，我们在 C++ 中编写了大量没有协程的代码，所以为了理解协程的用途以及它们在哪些方面可以改进我们的代码，我们需要先了解常规函数的局限性。

请考虑以下示例，并简要思考一下这段小代码有什么问题？

```
for(int i = 0; i < 5; ++i) { UseCounterValue(i); }
```

我们都可能得出各种不同的结论，各自会有不同的做法。但是，我希望你同意，这段代码的一个问题是在创建数字和将它们传递给函数之间缺乏分离。换句话说，我们将生成和使用混合在一起了。通过观察更广泛的图景，即 UseCounterValue 稍后再次被调用的情况，问题会更加明显：

```
for(int i = 0; i < 5; ++i) { UseCounterValue(i); }

// other code

for(int i = 5; i < 10; ++i) { UseCounterValue(i); }
```

现在我们不得不写两次 for 循环，并且必须正确设置边界。考虑到计算机科学中最常见的问题是 off-by-one 错误，这听起来并不容易。

从更一般的角度来看，这段代码揭示了我们有一个从 1 到 N 生成数字的算法。然后，我们在 UseCounterValue 中使用生成的数据。这种分离将改进我们的代码，因为我们可以重用 for 循环。此外，分离会使代码更健壮。

我们有哪些替代方案？嗯，我们可以使用带 init-capture 的 lambda，但要让 lambda 只运行到 5 很困难。另一种替代方案是编写一个将可调用对象作为参数的函数模板。这样我们就可以将使用部分传递给生成器。但那时不容易看出这个可调用对象接受什么参数。另一种方法是使用一个带有静态变量的函数，该变量存储当前计数器值并在返回期间递增该值。然后我们使用这个 counter 函数，并将返回值传递给 UseCounterValue。下面是一个可能的实现：

```
int counter()
{
    static int i{0};
    return i++;
}

void UseCounter()
{
    for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); };

    // other code
    for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); };

}
```

这可行，但这个解决方案远非理想。我们只能将 counter 用于一个算法，因为它单调递增，并且我们无法重置 counter 的内部值。即使我们添加某种重置机制，counter 在多线程上下文中也永远无法使用。理想情况下，算法的生成器应该能够在挂起处恢复，并保留其状态。我们还可以生成同一生成器的成千上万个实例，它们都从相同的初始值开始，并跟踪各自的状态。这种带状态保留的挂起与恢复正是协程所提供的。

### 2.2 什么是协程

我们刚刚了解了常规函数及其局限性。现在是时候看看协程能为我们做什么，换句话说，什么是可恢复函数。第 68 页的图 2.1 显示了常规函数和协程控制流之间控制流的差异。如我们所见，常规函数总共只执行一次。相比之下，协程可以挂起自身并返回给调用者。这可以发生多次，协程还可以调用另一个协程。

### 2.2.1 使用协程生成序列

与其拥有一种不可中断的控制流（其中需要某种回调机制来向调用者发出变化信号），不如使用协程来挂起和恢复它们。下面是这样一个实现：

```
IntGenerator Returning a coroutine object
counter(int start, int end)
```

![](img/bbaff37bce544830ce49dff9e08d5e59_68_0.png)

### 图 2.1：常规函数与协程之间控制流的差异。

```cpp
{
while(start < end) {
    co_yield start; // Yielding a value and giving control back to the caller
    ++start;
}
}

void UseCounter()
{
    auto g = counter(1, 5);
}
// This sequence runs from 1 to 5
    for(auto i : g) { UseCounterValue(i); }
}
```

如我们所见，A 并不简单地返回一个 int。IntGenerator 返回某个协程对象。我们稍后会讨论这一点。首先，还有其他事情我们需要理解。在 B 中，我们可以看到协程为我们带来了新关键字，在这里是 co_yield。通过这种将生成与使用分离的编写方式，我们甚至可以使用一个很好的基于范围的 for 循环来遍历 counter 给我们的值。那些已经熟悉其他已支持协程语言的人

