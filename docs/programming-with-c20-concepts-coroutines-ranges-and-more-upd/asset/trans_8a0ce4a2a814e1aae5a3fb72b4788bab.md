

```
<source>:3:8: note: candidate constructor (the implicit default constructor) not viable: requires 0 arguments, but 2 were provided
1 error generated.
Compiler returned: 1
```

让我多次困惑，回想自己哪里出错了。这个错误是因为在内部初始化 Point 时，make_unique 使用圆括号来初始化新创建的对象。你可以将其简化为以下代码行：

```
const auto* pt = new Point(4, 5);
```

问题在于 C++17 及更早版本的规则不允许对聚合初始化使用圆括号，而这里正是一个聚合。初始化列表缺少圆括号使得编写泛型完美转发函数变得不可能。

### 泛型完美转发

如果你希望在 C++17 之前编写一个泛型完美转发函数，可以在 `constexpr if` 中使用 `std::is_constructible`。在 true 分支中可以使用圆括号，而在 false 分支中则使用花括号。然而，缺点是现在很难判断调用的是哪个构造函数，是常规构造函数还是接受 `std::initializer_list` 的构造函数。

我见过一些案例，人们错误地从该信息中得出结论，认为应该为自己的类型提供一个构造函数。这确实有效，但原因不对。带有用户提供构造函数的类型不再是聚合。

C++20 支持从圆括号列表进行聚合初始化。这使得清单 8.21 中的代码无需额外调整即可工作。它确实几乎像带花括号的初始化列表一样初始化聚合。例外是允许收窄转换。我们可以说，圆括号初始化的作用保持不变。我们只是获得了更多可以使用它的地方。话虽如此，C++20 中最令人困惑的声明分析问题仍然存在。

在第 238 页的清单 8.22 中，你可以看到 C++20 中不同初始化形式及其结果的概览。

```cpp
struct Point {
    int y;
    int x;
    int z;
};

struct Nested {
    int i;
    Point pt;
};

struct LifeTimeExtension {
    int&& r;     // A Notice the r-value reference
};

// 1 Initialization of an aggregate
Point bPt{2, 3, 5};
Point pPt{2, 3, 5};   // C Since C++20

// D Initialization of an array
int bArray[] {2, 3, 5};
int pArray[]{2, 3, 5}; // E Since C++20

Nested bNested{
    9,
    {3, 4, 5};   // F Initialization of nested aggregate with nested braces
// Nested pNested{9, {3, 4, 5}}; // G Nested parentheses are a different thing

Point bDesignated{.y = 3};   // H Designated initializers works
// Point pDesignated(.y=9); // I Designated initializers are not supported

// Point bNarrowing{3.5}; // J Does not allow narrowing
Point pNarrowing(3.5);   // K Allows narrowing

Point bValueInit();   // L Default or zero initialization
Point pValueInit();   // M Still a function declaration

38 ① Initialization of a built-in type
39 int bBuiltin(4);
40 int pBuiltin(4);
41
42 LifeTimeExtension bTemporary(4); ① Ok
43 LifeTimeExtension pTemporary(4); ② Dangling reference
```

## 8.3.2 带有用户声明构造函数的聚合

在本章开头，我们看到了 C++20 中聚合的定义，因此你可能会好奇本小节。细心的读者已经注意到，在 C++20 中，带有用户声明构造函数的结构体或类，以及联合体，不再符合聚合的条件。我们正面临一个破坏性变更。在 C++17 中，带有用户声明构造函数的类、结构体或联合体被归类为聚合。请考虑以下代码，并记住我们讨论的是 C++17，即你现有的代码库：

```
1 struct NotDefaultConstructible {
2   int x;
3
4   ① Prevent default construction
5   NotDefaultConstructible() = delete;
};
```

结构体 NotDefaultConstructible 通过其名称和 ④ 中的删除默认构造函数向我们表明，这种类型的对象不可默认构造。这里名称和行为是同步的。编写此类代码的一个原因是防止用户在栈上创建未初始化的对象，打算稍后正确初始化对象。然而，随后某些值被遗忘，你会花上一天或更长时间去追踪一个非常奇怪的 bug，其行为会随栈上的随机值而不断略有变化。这并非时间的合理利用。经过这样的追踪后，我们得出了 NotDefaultConstructible。实际上，我们不能给所有类型都取这个名字，但我在这里喜欢稍微夸张一下。比类型名称更重要的是 ⑤ 中的删除默认构造函数。以下是两个在栈上创建 NotDefaultConstructible 类型对象且不显式初始化 x 的尝试。看看它并回答问题，你认为 ⑥ 做什么？

```
// NotDefaultConstructible ndc1;  This statement does not compile as intended

// What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

举手，谁认为 ndc2 理应不应该编译通过？我们已经竭尽全力让它在编译时失败，那还可能出什么问题呢？嗯，根据 C++17 中聚合的规则，带花括号的初始化找到了一种方式来默认初始化 ndc2。但是，你说，总有 C++98 的技巧，将特殊成员设为私有。下面的代码现在肯定不会编译通过，对吧？

```
struct NotDefaultConstructible {
    int x;

private:
    // Prevent default construction
    NotDefaultConstructible() = delete;
};

// NotDefaultConstructible ndc1;  This statement does not compile as intended

// What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

那么，你真的认为它不会编译通过，还是说这更多是一种愿望？是后者。即使有一个被删除的私有构造函数，G 仍然会初始化 ndc2。你问为什么？因为在 C++17 中，聚合的带花括号初始化可以绕过被删除的构造函数。我就不赘述完整的规则了。就当我说的没错。情况就是这样。类型名称对编译器无关紧要这一点是公认的，但我们尝试删除默认构造函数对圆括号有效而对带花括号的初始化无效，这只是令人遗憾。这种 C++17 行为在我之前的培训课上引发了许多惊讶的表情或笑声。

这种行为尤其不幸，因为人们曾说每个人都应该使用带花括号的初始化，也称为统一初始化，它应该始终有效。

嗯，从某种角度来看，我们可以说它在 C++17 中确实如此。C++20 采取了措施修复了这种奇怪的情况，这不具备向后兼容性。如果你不小心在代码库中有这样的代码，它在 C++20 中将不再工作，你会得到一个编译错误。

C++20 的行为使两种初始化形式产生相同的结果，这更加一致。此外，C++20 缩小了圆括号和带花括号初始化之间的差距。其做法是，在 C++20 中，类型 NotDefaultConstructible 不再是聚合。

## 8.4 聚合的类模板参数推导

## 8.2 C++17：类模板参数推导

CTAD 是 C++17 引入的一项特性，它使编译器能够像推导函数模板参数一样推导类模板参数。在下面的清单中，我们可以创建一个 `std::vector` 而无需自己指定向量类型。编译器会从用于初始化 `std::vector` 的参数中推导类型：

```
1  Using std::vector without specifying a type
2  const std::vector a{2, 3, 4};
```

想象一下，你正在从 C++ 代码中使用 POSIX 函数。假设我们想使用 `open` 来打开一个文件。`open` 调用可能因各种原因失败，包括文件不存在或进程没有打开文件的权限。所有这些条件都由返回值指示，如果 `open` 调用失败则返回 -1，否则返回有效的文件描述符。如果 `open` 调用失败，有些情况下我们想知道确切原因。如果是这样，我们必须检查全局变量 `errno`。自 C++11 起，`errno` 是线程安全的，这减少了多线程程序中的问题数量。

但是，如果我们不想在整个代码库中到处使用 POSIX API，又该如何将结果和 `errno` 值传递到调用栈上层呢？假设我们想创建一个抽象函数 `Open`，它在 POSIX 平台上调用 `open`。`Open` 返回类型的一种方法是提供一个由以下内容组成的聚合：

