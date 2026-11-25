

## 21.2.1 函数对象的抽象视图

我们这里有一种机制，允许一个“函数”随身携带它所需的数据。显然，函数对象为我们提供了一种非常通用、强大且方便的机制。考虑一下函数对象的更一般概念：

```
class F { // abstract example of a function object
    S s; // state
    public:
    F(const S& ss):s(ss) { /* establish initial state */ }
    T operator()(const S& ss) const
    {
        // do something with ss to s
        // return a value of type T (T is often void, bool, or S)
    }

    const S& state() const { return s; } // reveal state
    void reset(const S& ss) { s = ss; } // reset state
};
```

类 F 的对象在其成员 s 中保存数据。如果需要，函数对象可以拥有许多数据成员。说某物保存数据的另一种说法是它“具有状态”。当我们创建一个 F 时，可以初始化该状态。随时可以读取该状态。对于 F，我们提供了一个操作 state() 来读取该状态，以及另一个操作 reset() 来写入它。但是，在设计函数对象时，我们可以自由提供任何我们认为合适的访问其状态的方式。当然，我们可以使用普通的函数调用表示法直接或间接调用函数对象。我们定义 F 在被调用时接受一个参数，但我们可以定义具有任意所需参数数量的函数对象。

在 STL 中，使用函数对象是参数化的主要方法。我们使用函数对象来指定在搜索中（§21.2.1）要查找的内容，用于定义排序标准（§21.2.2），用于在数值算法中（§21.3）指定算术运算，用于定义值相等的含义（§21.1.3），以及更多用途。使用函数对象是灵活性和通用性的主要来源。

函数对象通常非常高效。特别是，将小函数对象按值传递给模板函数通常会带来最佳性能。原因很简单，但对于更习惯于将函数作为参数传递的人来说却令人惊讶：通常，传递函数对象会产生比传递函数小得多且更快的代码！只有当对象很小（例如零、一或两个字的数据）或按引用传递，并且函数调用运算符很小（例如，使用 < 的简单比较）并定义为内联（例如，其定义在类本身内）时，这才成立。本章中的大多数示例都遵循此模式。小而简单的函数对象高性能的基本原因是它们保留了足够的类型信息，以便编译器生成最优代码。即使是优化器不够复杂的旧编译器，也可以为 Larger_than 中的比较生成简单的“大于”机器指令，而不是调用函数。调用函数通常比执行简单比较操作要慢 10 到 50 倍。此外，函数调用的代码比简单比较的代码大几倍。

## 21.2.2 类成员上的谓词

正如我们所见，标准算法与基本类型（如 int 和 double）的元素序列配合使用效果良好。然而，在许多领域，类值容器要常见得多。考虑一个在许多领域应用中至关重要的示例：按多个标准对记录进行排序：

```
struct Record {
    string name;        // standard string for ease of use
    char addr[24];      // old style to match database layout
    // ...
};
```

```
vector<Record> vr;
```

有时我们想按名称对 vr 进行排序，有时我们想按地址对其进行排序。除非我们能优雅且高效地同时做到这两点，否则我们的技术实际价值有限。幸运的是，这样做很容易。我们可以写

```
// ...
ranges::sort(vr, Cmp_by_name{});    // sort by name
// ...
ranges::sort(vr, Cmp_by_addr{});    // sort by addr
// ...
```

Cmp_by_name 是一个函数对象，它通过比较两个 Record 的 name 成员来比较它们。Cmp_by_addr 是一个函数对象，它通过比较两个 Record 的 addr 成员来比较它们。为了允许用户指定此类比较标准，标准库排序算法接受一个可选的第三个参数来指定排序标准。Cmp_by_name{} 为 sort() 创建一个 Cmp_by_name 以用于比较 Record。这看起来还可以——意味着我们不介意维护看起来像这样的代码。现在我们要做的就是定义 Cmp_by_name 和 Cmp_by_addr：

```
// different comparisons for Record objects:
```

```
struct Cmp_by_name {
    bool operator()(const Record& a, const Record& b) const
    { return a.name < b.name; }
};
```

```
struct Cmp_by_addr {
    bool operator()(const Record& a, const Record& b) const
    { return strncmp(a.addr, b.addr, 24) < 0; }   // Huh?
};
```

Cmp_by_name 类非常明显。函数调用运算符 operator() 只是使用标准字符串的 < 运算符来比较名称字符串。但是，Cmp_by_addr 中的比较很丑陋。这是因为我们选择了一种丑陋的地址表示：一个 24 个字符的数组（未以空字符结尾）。我们部分是为了展示函数对象如何用于隐藏丑陋且容易出错的代码而选择它，部分是因为这种特定的表示曾经被作为一个挑战呈现给我：“一个 STL 无法处理的丑陋且重要的现实世界问题。”好吧，STL 可以处理。比较函数使用 C（和 C++）标准库函数 strncmp()，它比较固定长度的字符数组，如果第二个字符串在词典顺序上位于第一个字符串之后，则返回负数。如果您需要这种晦涩的比较，请查阅它。

## 21.2.3 Lambda 表达式

在程序的一个位置定义函数对象（或函数），然后在另一个位置使用它可能很乏味。特别是，如果我们想要执行的操作非常容易指定、易于理解，并且永远不再需要，这会很麻烦。在这种情况下，我们可以使用 Lambda 表达式（§13.3.3）。思考 Lambda 表达式的最佳方式可能是将其视为定义函数对象（带有 operator() 的类）并立即创建其对象的简写表示法。例如，我们本可以写

```
...
ranges::sort(vr, [](const Record& a, const Record& b) { return a.name < b.name; });
...
ranges::sort(vr, [](const Record& a, const Record& b) { return strncmp(a.addr, b.addr, 24) < 0; });
...
```

在这种情况下，我们想知道命名函数对象是否会产生更易于维护的代码。也许 Cmp_by_name 和 Cmp_by_addr 有其他用途。

但是，考虑 §21.1.3 中的 find_if 示例。在那里，我们需要将一个操作作为参数传递，并且该操作需要随身携带数据：

```
void f(list<double>& v, int x)
{
    auto p = ranges::find_if(v, [](double a) { return a>31; });
    if (p!=v.end()) {
        // ... we found a value > 31 ...
    }

    auto q = ranges::find_if(v, [&](double a) { return a>x; });
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    ...
}
```

与局部变量 x 的比较使 Lambda 版本很有吸引力。特别是，不需要在两个地方查看就能理解发生了什么，这非常有帮助。当唯一的操作没有明显的简单名称时，这可能很重要。

[], [&] 和 [=] 称为 Lambda 捕获：

- []: 如果 [ 和 ] 之间没有任何内容，Lambda 就像普通函数一样：它可以访问其参数、其自己的局部变量以及全局（命名空间）作用域中的名称（§7.3）。
- [&]: 如果使用 [&]，Lambda 还可以使用其定义所在作用域（即其封闭作用域）中的名称。现在它表现得像一个局部函数。
- [=]: 你甚至可以要求访问封闭作用域中变量的副本：[=]。

还有更微妙的捕获方式，但那些超出了本书的范围。

