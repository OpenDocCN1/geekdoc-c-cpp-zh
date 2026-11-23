

> 警告 传递给并行算法的回调不得抛出任何未捕获的异常。这样做将触发对 std::terminate() 的调用，从而终止应用程序。

对于使用 parallel_unsequenced_policy 或 unsequenced_policy 执行的算法，对回调的函数调用可以交错；也就是说，它们是未排序的。这有助于编译器对代码进行向量化。然而，这也意味着对函数回调可以执行的操作有很多限制。例如，它不能分配/释放内存、获取互斥锁、使用非无锁的 std::atomics（参见第 27 章，“使用 C++17 进行多线程编程”，以及更多内容）。对于其他标准策略，函数调用是排序的，但顺序不确定。此类策略不对函数回调可以执行的操作施加限制。

并行算法不会采取任何措施来防止数据竞争和死锁，因此在并行执行算法时，避免它们是你的责任。数据竞争和死锁预防在多线程编程的背景下在第 27 章中有详细讨论。

算法的并行重载不是 constexpr，即使非并行重载是。

算法某些并行重载的返回类型与非并行重载相比可能略有不同。例如，for_each() 的非并行重载返回提供的回调，而并行重载不返回任何内容。请查阅你喜欢的标准库参考文档，以获取所有算法的完整概述，包括它们的参数和返回类型，适用于并行和非并行重载。

> 注意 处理大型数据集或需要对数据集中的每个单独元素执行大量工作时，使用算法的并行重载来提高性能。

不过请记住，使用算法的并行重载并不能保证其执行速度会比非并行重载更快。例如，在处理少量元素时，由于并行化带来的开销，并行重载可能实际上更慢。另一个例子是，当你的容器不支持随机访问迭代器时。为了决定针对特定用例使用并行重载还是顺序重载，你必须对两者进行性能分析并选择性能最好的一个。第 29 章，“编写高效 C++”，讨论了性能分析。

## 数值处理算法

你已经见过一个数值处理算法的示例：accumulate()。以下各部分给出了一些更多数值算法的示例。

### iota

`iota()` 算法定义在 `<numeric>` 中，它从指定值开始生成指定范围内的一系列值，并应用 `operator++` 来生成每个后续值。以下示例展示了如何在整数向量上使用此算法，但它适用于任何实现了 `operator++` 的元素类型。

```
vector<int> values(10);
iota(begin(values), end(values), 5);
println!("{}", values);
```

输出如下：

5, 6, 7, 8, 9, 10, 11, 12, 13, 14

### 归约算法

标准库有四个 `reduce algorithms`：`accumulate()`、`reduce()`、`inner_product()` 和 `transform_reduce()`，均定义在 `<numeric>` 中。`accumulate()` 算法在本章前面已讨论。所有 `reduce` 算法都会反复对给定范围或两个给定范围中的两个元素应用运算符，直到只剩下一个值。这些算法也被称为 `accumulate`、`aggregate`、`compress`、`inject` 或 `fold` 算法。

### reduce

`std::accumulate()` 是少数不支持并行执行的算法之一。相反，你需要使用 `std::reduce()` 来计算广义和，并可选择并行执行。

例如，以下代码计算两次相同的和，一次使用 `accumulate()`，一次使用 `reduce()`。后者运行并行和向量化版本，因此在大型输入范围上可能快得多。两者都需要范围的起始迭代器和结束迭代器，以及一个初始值，本示例中为 `0`。

```
vector<int> values { 1, 3, 6, 4, 6, 9 };
int result1 { accumulate(begin(values), cend(values), 0) };
int result2 { reduce(execution::par_unseq, cbegin(values), cend(values), 0) };
```

一般来说，`accumulate()` 和 `reduce()` 对元素范围 `[x_0, x_n]` 计算以下和，给定初始值 `Init` 和给定二元运算符 `Θ`：

Init Θ x_0 Θ x_1 Θ ... Θ x_{n-1}

默认情况下，`accumulate()` 的二元运算符是 `operator+`，而 `reduce()` 的二元运算符是 `std::plus`。

### inner_product

`inner_product()` 计算两个序列的内积。例如，以下示例中的内积计算为 `(1*9) + (2*8) + (3*7) + (4*6)`，结果为 70：

```
vector<int> v1 { 1, 2, 3, 4 };
vector<int> v2 { 9, 8, 7, 6 };
println!("{}", inner_product(cbegin(v1), cend(v1), cbegin(v2), 0));
```

`inner_product()` 可以接受两个额外参数，即计算中使用的两个二元运算符，默认分别为 `operator+` 和 `operator*`。

`inner_product()` 是另一个不支持并行执行的算法。如果需要并行执行，请使用下文讨论的 `transform_reduce()`。

### transform_reduce

`transform_reduce()` 支持并行执行，可以在单个元素范围或两个范围上执行。在其第一个版本中，对于元素范围 $[x_0, x_n)$，给定初始值 `Init`、给定一元函数 $f$ 和给定二元运算符 $\Theta$（默认为 `std::plus`），它计算以下和：

```
Init \(\Theta f(x_0) \Theta f(x_1) \Theta ... \Theta f(x_{n-1})\)
```

在两个范围上执行时，其行为与 `inner_product()` 相同，只是默认情况下它分别使用二元运算符 `std::plus` 和 `std::multiplies`，而不是 `operator+` 和 `operator*`。

### 扫描算法

`Scan algorithms` 也称为 _前缀和_、_累积和_ 或 _部分和_ 算法。此类算法应用于某个范围后，结果是另一个范围，包含源范围元素的和。

共有五个扫描算法：`exclusive_scan()`、`inclusive_scan()`/`partial_sum()`、`transform_exclusive_scan()` 和 `transform_inclusive_scan()`，均定义在 `<numeric>` 中。

下表显示了 `exclusive_scan()` 和 `inclusive_scan()`/`partial_sum()` 对元素范围 $[x_0, x_n)$ 计算哪些和 $[y_0, y_n)$，给定初始值 `Init`（`partial_sum()` 为 0）和给定二元运算符 $\Theta$：

| EXCLUSIVE_SCAN() | INCLUSIVE_SCAN() / PARTIAL_SUM() |
|---|---|
| $y_0 = \text{Init}$ | $y_0 = \text{Init } \Theta x_0$ |
| $y_1 = \text{Init } \Theta x_0$ | $y_1 = \text{Init } \Theta x_0 \Theta x_1$ |
| $y_2 = \text{Init } \Theta x_0 \Theta x_1$ | ... |
| ... | $y_{n-1} = \text{Init } \Theta x_0 \Theta x_1 \Theta ... \Theta x_{n-1}$ |
| $y_{n-1} = \text{Init } \Theta x_0 \Theta x_1 \Theta ... \Theta x_{n-2}$ | |

`transform_exclusive_scan()` 和 `transform_inclusive_scan()` 都会先对元素应用一元函数，然后再计算广义和，类似于 `transform_reduce()` 在归约前对元素应用一元函数。

请注意，这些扫描算法（`partial_sum()` 除外）可以接受可选的执行策略来并行化其执行。求值顺序是不确定的，而 `partial_sum()` 和 `accumulate()` 保证从左到右。这也是 `partial_sum()` 和 `accumulate()` 无法并行化的原因。

## 受约束算法

大多数算法在 `std::ranges` 命名空间中都有受约束的变体。请查阅你喜欢的标准库参考文档，了解确切哪些受约束算法可用。
这些算法也定义在 `<algorithms>` 和 `<numeric>` 中，但与 `std` 命名空间中的等效非受约束算法不同，受约束变体使用概念（参见第 12 章）来约束其模板类型参数。这意味着如果你传递无效参数，编译器会给出更好的错误消息。例如，`sort()` 算法需要随机访问迭代器。将 `std::list` 迭代器对作为参数传递给 `std::sort()` 可能会导致编译器输出一堆晦涩的错误。使用受约束的 `ranges::sort()` 算法，编译器会告诉你传递的迭代器不是随机访问迭代器。

这些受约束算法的另一个好处是，它们可以对以 `begin` 和 `end` 迭代器对或 `range` 形式给出的元素序列进行操作。此外，它们可以支持投影。范围和投影在第 17 章中讨论。

> 注意 受约束算法目前不支持并行执行，因此不接受并行执行策略作为参数。

让我们看看这些受约束算法的几个示例。

### 受约束的 find

与所有受约束算法一样，受约束算法 `std::ranges::find()` 可以使用一对迭代器或范围作为参数来调用。使用迭代器对调用它的方式与非受约束的 `std::find()` 相同：

```
vector<int> values {1, 2, 3};
auto result { ranges::find(begin(values), cend(values), 2) };
if (result != cend(values)) { println!("{}", *result); }
```

然而，如果你想在容器的所有元素上应用算法（这通常是情况），始终指定 `begin`/`end` 迭代器对来定义序列会非常繁琐。有了范围支持，你只需用单个参数指定一个范围。之前对 `find()` 的调用可以写得更易读且不易出错，如下所示：

```
auto result = ranges::find(values, 2);
```

### 受约束的 generate

这是另一个示例，这次使用受约束的 `std::ranges::generate()` 算法。代码首先创建一个 lambda 表达式，仅返回下一个数字。然后它创建一个包含 10 个整数的 `vector`，并将 `generate()` 算法与 `nextNumber` lambda 表达式一起用于用递增整数填充 `vector`。向量的内容将打印到控制台，随后是 `nextNumber` lambda 表达式的四次额外调用。

```
auto nextNumber { [counter = 0] () mutable { return ++counter; } };
vector<int> values(10);
```

