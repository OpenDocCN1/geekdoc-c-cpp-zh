
这些语言中的迭代构造是尾递归的语法糖）。因为这些语言是无副作用的，只要没有构造尝试使用尚未计算的值，它们的构造就可以按任意顺序或并发地求值。劳伦斯利弗莫尔国家实验室开发的 Sisal 实现使用了广泛的编译器分析来识别适合并行执行的有前途的构造。它还在数据对象上使用了标签，以指示对象的值是否已计算。当编译器无法保证在运行时需要值之前该值已被计算时，生成的代码会使用标签位进行同步，空转或阻塞直到它们被正确设置。Sisal 的开发者声称（1992 年），他们的语言和编译器在性能上可与并行 Fortran 相媲美 [Can92]。

自动并行化，最初针对向量机，随后针对通用机，是 1980 年代和 1990 年代的主要研究课题。它在结构良好的数据并行程序上取得了相当大的成功，主要用于科学应用，并且大部分（但并非全部）使用 Fortran。然而，在更通用、结构不规则的程序中自动识别线程级并行性证明是难以捉摸的，针对消息传递硬件的编译也是如此。该领域的研究仍在继续，并已扩展到 Matlab 和 R 等语言。

## Future

### 示例 13.50 future 构造 Multilisp

隐式同步也可以在不进行编译器分析的情况下实现。Scheme 的 Multilisp [Hal85, MKH91] 方言允许程序员将任何函数求值封装在特殊的 future 构造中：

```
(future (my-function my-args))
```

在纯函数式程序中，future 在语义上是中性的：假设所有求值都终止，程序行为将与 (my-function my-args) 出现而没有周围调用时完全相同。然而，在实现中，future 安排由单独的控制线程求值嵌入函数。父线程继续执行，直到它实际尝试使用 my-function 的返回值，此时它会等待 future 的执行完成。如果函数的两个或多个参数被封装在 future 中，则参数的求值可以并行进行：

```
(parent (future (child1 args1)) (future (child2 args2)))
```

### 示例 13.51 C# 中的 Future

Multilisp 中没有额外的同步机制：future 本身是该语言对 Scheme 的唯一扩展。许多随后的语言和系统都将 future 作为更大功能集的一部分提供。使用 C# 的任务并行库 (TPL)，我们可以编写

```
var description = Task.Factory.StartNew(() => GetDescription());
var numberInStock = Task.Factory.StartNew(() => GetInventory());
...
Console.WriteLine("We have " + numberInStock.Result
+ " copies of " + description.Result + " in stock");
```

静态库类 Task.Factory 用于生成 future，在 C# 中称为“任务”。Create 方法支持泛型类型推断，允许我们传递与 Func<T>（返回 T 的函数）兼容的委托，适用于任何 T。我们在此将委托指定为 lambda 表达式。如果 GetDescription 返回 String，则 description 将为 Task<string> 类型；如果 GetInventory 返回 int，则 numberInStock 将为 Task<int> 类型。

Java 标准库提供类似的设施，但缺乏委托、属性（如 Result）、类型推断（var）和自动装箱（GetInventory 返回的 int），使语法相当繁琐。Java 还要求程序员将新创建的 Future 传递给显式创建的 Executor 对象，该对象负责运行它们。Scala 为 future 提供了与 C# 同样简单的语法，语义更加丰富。

C++11 中也提供了 future，它们设计为与 lambda 表达式、对象闭包以及各种线程和异步（延迟）计算机制互操作。也许最简单的用例是使用泛型 async 函数，它接受一个函数 f 和参数列表 a1, ..., an，并返回一个 future，该 future 最终将产生 f(a1, ..., an)：

```
string ip_address_of(const char* hostname) {
    // do Internet name lookup (potentially slow)
}
...
```

### 示例 13.52 C++11 中的 Future

## 设计与实现

### 13.9 无副作用和隐式同步

在部分命令式程序中（如 Multilisp、C#、Scala 等），程序员必须小心，确保 future 的并发执行不会影响程序正确性。表达式 (parent (future (child1 args1)) (future (child2 args2))) 如果 child1 和 child2 的求值相互依赖，或者 parent 的求值依赖于 child1 和 child2 除返回值之外的任何方面，则可能产生不可预测的行为。这种行为可能非常难以调试。Sisal 和 Haskell 等语言通过仅允许无副作用程序来避免该问题。

从关键意义上讲，纯函数式语言非常适合并行执行：它们消除了表达式之间的所有实际连接——所有反依赖和输出依赖（第 C-17.6 节）——剩下的只有实际数据流。性能方面仍有两个主要障碍：（1）函数式程序高效代码生成的标准挑战（第 11.8 节），以及（2）需要识别哪些潜在的并行代码片段足够大且足够独立，以值得承担线程创建和隐式同步的开销。

```
auto query = async(ip_address_of, "www.cs.rochester.edu");
...
cout << query.get() << "\n"; // prints "192.5.53.208"
```

这里变量 query（我们使用 auto 关键字声明）将被推断为 future<string> 类型。

从某种意义上说，Multilisp 的 future 构造类似于 Scheme 的内置 delay 和 force（第 6.6.2 节）。然而，future 支持并发，而 delay 支持惰性求值：它推迟嵌入函数的求值，直到已知需要返回值为止。在 Scheme 中，对延迟表达式的任何使用都必须被 force 包围。相比之下，Multilisp future 上的同步是隐式的——没有 force 的类似物。

C++ async 的一个更复杂的变体（未在示例 13.52 中使用）允许程序员坚持 future 在单独的线程中运行——或者，它保持未求值直到调用 get（此时它将在调用线程中执行）。当按示例所示使用 async 时，实现选择留给运行时系统——就像在 Multilisp 中一样。

## 并行逻辑编程

几位研究者指出，Prolog 等逻辑语言的回溯搜索也适合并行化。有两种可能的策略。第一种是并行追求规则右侧的子目标。这种策略称为 AND 并行性。逻辑中变量一旦初始化，随后就不会被修改，这一事实确保了 AND 的并行分支不会相互干扰。第二种策略称为 OR 并行性；它并行追求替代解析。由于它们通常会使用不同的统一，OR 的分支必须使用变量的单独副本。在类似图 12.1 的搜索树中，AND 并行性和 OR 并行性在交替级别创建新线程。

OR 并行性是投机性的：由于只需要一个分支成功，其他分支所做的工作在某种意义上是浪费的。然而，当目标无法满足时（在这种情况下必须搜索整个树），或者当以不同方式满足目标所需的执行时间差异很大时（在这种情况下一次探索多个分支会减少找到第一个解的预期时间），OR 并行性效果很好。AND 和 OR 并行性在 Prolog 中都有问题，因为它们未能遵循语言语义要求的确定性搜索顺序。Prolog [Che92] 支持 AND 和 OR 并行性，是并行 Prolog 方言中最著名的。
