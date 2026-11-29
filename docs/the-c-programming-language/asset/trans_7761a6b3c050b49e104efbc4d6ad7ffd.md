
### 13.3.1 最后

将资源表示为带有析构函数的类的对象所需的规范困扰了一些人。一次又一次，人们发明了“finally”语言构造，用于编写任意代码在异常后进行清理。此类技术通常不如 RAII，因为它们是临时性的，但如果你真的想要临时方案，RAII 也能提供。首先，我们定义一个类，它将从其析构函数中执行任意操作。

```cpp
template<typename F>
struct Final_action {
    Final_action(F f): clean{f} {}
    ~Final_action() { clean(); }
    F clean;
};
```

“finally 操作”作为参数提供给构造函数。接下来，我们定义一个函数，它方便地推导出一个操作的类型：

```cpp
template<class F>
Final_action<F> finally(F f)
{
    return Final_action<F>{f};
}
```

最后，我们可以测试 finally()：

```cpp
void test()
    // handle undisciplined resource acquisition
    // demonstrate that arbitrary actions are possible
{
    int* p = new int{7};               // probably should use a unique_ptr (§5.2)
    int buf = (int*)malloc(100*sizeof(int));  // C-style allocation

    auto act1 = finally([&]{  delete p;
                              free(buf);          // C-style deallocation
                              cout << "Goodbye, Cruel world!\n";
                           }
                       );

    int var = 0;
    cout << "var = " << var << '\n';

    // nested block:
    {
        var = 1;
        auto act2 = finally([&]{ cout << "finally!\n"; var=7; });
        cout << "var = " << var << '\n';
    } // act2 is invoked here

    cout << "var = " << var << '\n';
} // act1 is invoked here
```

这产生了：

```text
var = 0
var = 1
finally!
var = 7
Goodbye, Cruel world!
```

此外，由 **p** 和 **buf** 分配并指向的内存会被适当地 **删除** 和 **释放**。

通常，将守护代码放在它所保护对象的定义附近是个好主意。这样，我们一眼就能看出什么被视为资源（即使是临时性的），以及在其作用域结束时要做些什么。与将 **RAII** 用于资源句柄相比，**finally**() 操作与其所操纵的资源之间的联系仍然是临时且隐式的，但使用 **finally**() 远胜于在块中到处散布清理代码。

基本上，**finally**() 对块所做的事情，就像 **for** 语句的递增部分对 **for** 语句所做的事情一样（§9.5.2）：它在块的顶部指定最终操作，那里容易看到，并且从规范的角度来看，它在逻辑上属于那里。它说明退出作用域时要做什么，从而免得程序员试图在控制流可能退出作用域的许多潜在位置中的每一处都编写代码。

## 13.4 强制不变式

当函数的前置条件（§12.4）未满足时，函数无法正确执行其任务。类似地，当构造函数无法建立其类不变式（§2.4.3.2，§17.2.1）时，对象不可用。在这些情况下，我通常会抛出异常。然而，有些程序不能选择抛出异常（§13.1.5），而且人们对如何处理前置条件（以及类似条件）失败有不同看法：

- *对此直接说“不”：* 满足前置条件是调用者的职责，如果调用者没有做到，就让错误结果发生——最终，这些错误会通过改进设计、调试和测试从系统中消除。
- *终止程序：* 违反前置条件是一个严重的设计错误，在存在此类错误时程序不得继续。希望整个系统能够从某个组件（该程序）的失败中恢复——最终，此类失败可能通过改进设计、调试和测试从系统中消除。

为什么会有人选择这些替代方案之一？第一种方法通常与性能需求有关：系统地检查前置条件可能导致对逻辑上不必要的条件进行重复测试（例如，如果调用者已正确验证数据，那么被调用的数千个函数中的数百万次测试可能在逻辑上是多余的）。性能代价可能相当大。为了获得这种性能，在测试期间忍受反复崩溃可能是值得的。显然，这假设你最终会消除系统中所有关键的前置条件违规。对于某些系统，通常完全受单一组织控制，这可能是一个现实的目标。

程序终止被认为是可接受的。例如，如果很容易使用使重复失败不太可能的输入和参数重新运行程序，那么认为程序终止是可接受的并非不合理。一些分布式系统就是这样（只要终止的程序只是完整系统的一部分），我们为自己使用而编写的许多小程序也是如此。

实际上，许多系统混合使用异常和这两种替代方法。三者都持有共同观点，即前置条件应当被定义并遵守；不同的是如何执行强制，以及是否认为恢复可行。程序结构可能截然不同，取决于（局部）恢复是否是一个目标。在大多数系统中，有些异常被抛出时并不真正期望恢复。例如，我常常抛出异常，以确保进行一些错误日志记录，或在终止或重新初始化进程之前产生一个像样的错误消息（例如，从 `main()` 中的 `catch(...)`）。

人们使用多种技术来表达对期望条件和不变式的检查。当我们想对检查的逻辑原因保持中立时，我们通常使用“断言”一词，常缩写为 *assert*。断言只是一个被假定为 **真** 的逻辑表达式。然而，要使断言不仅仅是一条注释，我们需要一种表达如果它为 **假** 时会发生什么的方式。观察各种系统，我看到在表达断言时存在多种需求：

- 我们需要在编译时断言（由编译器求值）和运行时断言（在运行时求值）之间做出选择。
- 对于运行时断言，我们需要在抛出、终止或忽略之间做出选择。
- 除非某个逻辑条件为 **真**，否则不应生成任何代码。例如，除非逻辑条件为 **真**，否则某些运行时断言不应被求值。通常，逻辑条件类似于调试标志、检查级别，或用于选择要强制执行的断言的掩码。
- 断言不应冗长或难以编写（因为它们可能非常常见）。并非每个系统都需要或支持每种替代方案。

标准提供了两种简单机制：

- 在 `<cassert>` 中，标准库提供了 `assert(A)` 宏，当且仅当宏 `NDEBUG`（“非调试”）未定义时（§12.6.2），它会在运行时检查其断言 **A**。如果断言失败，编译器会写出一条包含（失败的）断言、源文件名和源文件行号的错误消息，并终止程序。
- 语言提供了 `static_assert(A,message)`，它会在编译时无条件检查其断言 **A**（§2.4.3.3）。如果断言失败，编译器会写出 `message`，并且编译失败。

在 `assert()` 和 `static_assert()` 不够用时，我们可以使用普通代码进行检查。例如：

```c++
void f(int n)
{
    // n should be in [1..max]
    if (n < 1 || n > max)
        throw Assert::Error("range problem");
    // ...
}
```

然而，使用这样的“普通代码”往往会掩盖正在测试的内容。我们是在：

- 求值我们进行测试的条件吗？（是的，2-debug_level 部分。）
- 求值一个期望在某些调用中为真、而在其他调用中为假的条件吗？（不，因为我们正在抛出异常——除非有人试图把异常仅仅用作另一种返回机制；§13.1.4.2。）
- 检查一个绝不应失败的前置条件吗？（是的，异常只是我们选择的响应。）

更糟的是，前置条件测试（或不变式测试）很容易分散到其他代码中，因而更难发现，也更容易出错。我们想要的是一种可识别的断言检查机制。下面是一个（可能略微过度精细的）机制，用于表达各种断言以及对失败的各种响应。首先，我定义用于决定何时测试以及断言失败时该做什么的机制：

```cpp
namespace Assert {
    enum class Mode { throw_, terminate_, ignore_ };
    constexpr Mode current_mode = CURRENT_MODE;
    constexpr int current_level = CURRENT_LEVEL;
    constexpr int default_level = 1;

    constexpr bool level(int n)
    { return n<=current_level; }

    struct Error : runtime_error {
        Error(const string& p): runtime_error(p) {}
    };
    // ...
}
```

其思想是，只要断言的“级别”低于或等于 `current_level`，就进行测试。如果断言失败，则使用 `current_mode` 在三种替代方案中选择。`current_level` 和 `current_mode` 是常量，因为除非我们已决定这样做，否则想法是不为断言生成任何代码。可以想象 `CURRENT_MODE` 和 `CURRENT_LEVEL` 在程序的构建环境中设置，可能作为编译器选项。

程序员将使用 `Assert::dynamic()` 来做出断言：

```cpp
namespace Assert {
    // ...

    string compose(const char* file, int line, const string& message)
    { // compose message including file name and line number
        ostringstream os{"(")};
        os << file << ":" << line << ")" << message;
        return os.str();
    }
```
