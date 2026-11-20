

彼此，但这并不总是容易，甚至可能根本不可能。可以并行运行的子任务通常称为线程。

线程之间的任何相互依赖都会对并行执行造成严重限制。共享资源是一种常见的限制。并行执行且访问公共资源的子任务，最好的情况是会减慢执行速度——可能比串行执行还要慢——最坏的情况是会产生错误结果或导致程序挂起。一个简单的例子是被两个或多个线程访问和更新的共享变量。如果一个线程在另一个线程检索值以进行更新后，将结果存储在变量中，那么第一个线程存储的结果将丢失，结果也将不正确。更新文件时也会出现同样的问题。

那么，哪些应用程序可能从使用多个处理器中受益，其典型特征是什么？首先，这些应用程序将涉及需要大量处理器时间的操作，以秒而非毫秒来衡量。其次，大量计算将涉及某种循环。第三，计算将涉及可以分离为独立但重要的计算单元的操作，这些单元可以相互独立地执行。

## 并行模式库简介

在 `ppl.h` 头文件中定义的并行模式库（PPL）为你提供了在应用程序中实现并行处理的工具，这些工具定义在 `Concurrency` 命名空间中。PPL 为并行处理定义了三种设施：

- 用于并行操作的算法模板
- 用于管理共享资源的类模板
- 用于管理和分组并行任务的类模板

通常，PPL 对工作单元或任务进行操作，该单元由函数对象或更典型的 Lambda 表达式定义。你不必担心创建执行线程或将工作分配给特定处理器，因为通常 PPL 会自动处理这些问题。你需要做的是确保你的代码组织得当，以便进行并行执行。

## 并行处理算法

PPL 提供了三种用于在多核上启动并行执行的算法：

- `parallel_for` 算法相当于一个 `for` 循环，它并行执行循环迭代。
- `parallel_for_each` 算法并行对 STL 容器执行重复操作。
- `parallel_invoke` 算法并行执行两个或多个独立任务的集合。

这些算法定义为模板，但我不会深入探讨模板本身的定义细节。如果你感兴趣，可以查看 `ppl.h` 头文件。让我们仔细看看如何使用每个算法。

## 使用 parallel_for 算法

parallel_for 算法在由函数对象或 Lambda 表达式指定的单个任务上执行并行循环迭代。循环迭代由整数索引控制，该索引在每次迭代时递增，直到达到给定限制，就像普通的 for 循环一样。执行工作的函数对象或 Lambda 表达式必须只有一个参数；当前索引值将在每次迭代中作为对应于该参数的参数传递。由于操作的并行性质，迭代不会按任何特定顺序执行。

parallel_for 算法有两个版本。第一个版本的形式是：

```
parallel_for(start_value, end_value, function_object);
```

这将执行由第三个参数指定的任务，索引值从 start_value 运行到 end_value-1，默认增量为 1。前两个参数必须是相同的整数类型。如果不是，你会得到编译时错误。如我所说，由于迭代是并行执行的，它们不会按顺序执行。这意味着函数对象或 Lambda 表达式的每次执行必须相互独立，结果不得依赖于按特定顺序执行任务。

下面是一个展示 parallel_for 算法工作原理的片段：

```
const size_t count(100000);
long long squares[count];
Concurrency::parallel_for(static_cast<size_t>(0), count, [&squares](size_t n)
{ squares[n] = (n+1)*(n+1); });
```

每个循环迭代的计算任务由 Lambda 表达式定义，它是第三个参数。捕获子句只是通过引用访问 squares 数组。该函数计算 n+1 的平方，其中 n 是传递给 Lambda 的当前索引值，并将结果存储在 squares 数组的第 n 个元素中。这将对从 0 到 count-1 的 n 值执行，如前两个参数所指定。请注意第一个参数的强制转换。因为 count 是 size_t 类型，如果没有它，代码将无法编译。因为 0 是 int 类型的字面量，如果没有强制转换，编译器将无法决定是使用 int 类型还是 size_t 类型作为 parallel_for 算法模板的类型参数。

虽然这个片段展示了如何应用 parallel_for 算法，但在这种情况下性能提升可能不大，事实上，你可能会发现运行速度比串行操作更慢。示例中每次迭代的计算非常短，而且不可避免地存在每次迭代将任务分配给处理器的开销。这种开销可能会严重削弱相对较短计算中任何执行时间减少。你也不应被这个简单的例子误导，认为实现并行处理的使用是微不足道的，并且可以简单地用 parallel_for 算法替换 for 循环。如你在本章后面将看到的，在更现实的情况下可能会出现各种各样的复杂问题。

虽然使用 parallel_for 算法时索引必须始终是递增的，但你可以在正在执行的函数内部安排递减的索引值：

```
const size_t count(100000);
long long squares[count];
Concurrency::parallel_for(static_cast<size_t>(0), count,
 [squares, &count](size_t n)
 { squares[count-n-1] = (n+1)*(n+1); } );
```

在这里，传递给 Lambda 的索引值的平方将以递减序列存储在数组中。

parallel_for 算法的第二个版本具有以下形式：

```
parallel_for(start_value, end_value, increment, pointer_to_function);
```

在这里，第二个参数指定从 start_value 迭代到 end_value-1 时使用的增量，因此这提供了大于 1 的步长。第二个参数必须为正，因为 parallel_for 算法中只允许递增的索引值。前三个参数必须全部是相同的整数类型。下面是使用这种形式的 parallel_for 算法的片段：

```
size_t start(1), end(300001), step(3);
vector<double> cubes(end/step + 1);
Concurrency::parallel_for(start, end, step, [cubes](int n)
 { cubes[(n-1)/3] = static_cast<double>(n)*n*n; } );
```

这段代码计算从 1 到 300001 的整数的立方，步长为 3，并将值存储在 cubes 向量中。因此，将存储 1、4、7、10 等等直到 299998 的立方。当然，由于这是并行操作，这些值可能不会按顺序存储在向量中。

请注意，对 STL 容器的操作不是线程安全的，因此在并行操作中使用它们时必须格外小心。在这里，有必要在向量中预先分配足够的空间来存储操作结果。如果你使用 push_back() 函数来存储值，代码将崩溃。

因为 parallel_for 是一个模板，你需要小心确保 start_value、end_value 和 increment 参数是相同的类型。如果混合使用字面量和变量，很容易出错。例如，以下代码无法编译：

```
size_t end(300001);
vector<double> cubes(end/3 + 1);
Concurrency::parallel_for(1, end, 3, [cubes](size_t n)
 { cubes.push_back(static_cast<double>(n)*n*n); } );
```

这无法编译是因为第一个和第三个参数的字面量是 int 类型，而 count 是 size_t 类型。其效果是编译器找不到兼容的模板实例。

## 使用 parallel_for_each 算法

parallel_for_each 算法的工作方式与 parallel_for 类似，但该函数作用于 STL 容器。要执行的迭代次数由一对迭代器确定。该算法的形式是：

```
Concurrency::parallel_for_each(start_iterator, end_iterator, function_object);
```

