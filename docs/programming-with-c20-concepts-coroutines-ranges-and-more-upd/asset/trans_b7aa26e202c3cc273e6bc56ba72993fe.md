

存在未定义行为（UB）。但是，只有当参数是指针或引用，或者 `getNamedLogger` 将参数作为指针或引用存储时，这才重要。

`getNamedLogger` 的实现会按传入的方式存储参数。指针将作为指针存储，以此类推。为了降低因指针或引用导致的 UB 风险，我们可以禁止将它们作为 `getNamedLogger` 的参数。我们可以将此限制放在 `getNamedLogger` 本身，也可以放在 lambda 上。这里，我们将其放在最窄的作用域中，即 lambda 本身。更具体地说，我们希望在 lambda 的尾随 requires 子句中限制 `Origins`。要检查的类型特征是 `is_pointer`。在此例中，`Origins` 是一个参数包，因此我们需要对包中的每个参数应用该检查。因此，我们可以使用 `std::disjunction`，这是一个自 C++17 起可用的类型特征。它对传递给它的所有参数执行逻辑 OR 操作。

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [..._origins = std::forward<Origins>(
        origins)]<typename... Ts>(Ts&&... args)
A Trailing requires with disjunction and is_pointer to limit Origins
to no pointers
requires(
    not std::disjunction_v<std::is_pointer<Origins>...>)
{
    print(_origins..., std::forward<Ts>(args)...);
};
}
```

日志记录通常需要快速。但是，格式化浮点数通常不是。出于这个原因，让我们将 `getNamedLogger` 限制为仅接受非浮点数的参数。不同之处在于，这次限制必须应用于调用 lambda 时传递给它的参数，即 `Ts`。这次，我们也必须将限制放在 lambda 上，因为在创建时它的参数是未知的。这仍然给我们留下了两个选择。别忘了我们讨论的是 C++。我们可以使用类型约束来约束 `Ts`，或者使用 requires 子句。

```
return [... origins = std::forward<Origins>(origins)]
<typename... Ts>
Requires-conjunction with disjunction of is_floating_point to limit Ts
requires(not std::disjunction_v<
    std::is_floating_point<Ts>...>) (
Ts&&... args)
Trailing requires with disjunction and is_pointer to limit Origins to
no pointers
requires(not std::disjunction_v<std::is_pointer<Origins>...>)
{
    print(origins..., std::forward<Ts>(args)...);
};
```

另一种方案，使用类型约束，也是可行的。STL 中有一个名为 floating_point 的概念，这几乎就是我们想要的。遗憾的是，我们需要一个 not_floating_point 概念。让我们创建一个并将其命名为 NotFloatingPoint。我们可以使用 floating_point 概念并对其取反，或者使用我们之前在 requires 子句中使用的 is_floating_point。不过，这次使用概念更简单。该概念会自动应用于包中的每个参数。我们无需亲自处理，可以舍弃 std::disjunction。

```
template<typename T>
concept NotFloatingPoint = not std::is_floating_point_v<T>;
```

一旦有了 NotFloatingPoint 概念，剩下要做的就是将 lambda 模板头中的 typename 替换为该概念，然后就完成了。

```
return [... origins = std::forward<Origins>(origins)]
Type-constraint NotFloatingPoint to restrict all parameters not to be floats
<NotFloatingPoint... Ts>(Ts &&... args) requires(
not std::disjunction_v<std::is_pointer<Origins>...>)
{
    print(origins..., std::forward<Ts>(args)...);
};
```

如你所见，我们可以像对待普通模板一样将 Concepts 应用于 lambda。借助它们，我们可以约束 lambda，禁止浮点类型和指针作为参数。得益于 Concepts，我们不需要承诺使用单一类型或基类。

## 表 7.1：Lambda 捕获

| Capture | Description | 11 | 14 | 17 | 20 |
|---|---|---|---|---|---|
| [] | 空 lambda | ✓ | ✓ | ✓ | ✓ |
| [foo] | 拷贝 foo | ✓ | ✓ | ✓ | ✓ |
| [&foo] | foo 作为引用 | ✓ | ✓ | ✓ | ✓ |
| [=] | 拷贝 lambda 体中使用的所有变量 | ✓ | ✓ | ✓ | ✓ |
| [&] | lambda 体中使用的所有变量作为引用 | ✓ | ✓ | ✓ | ✓ |
| [this] | 围绕类的数据和成员作为引用 | ✓ | ✓ | ✓ | ✓ |
| [*this] | 围绕类的数据和成员作为深拷贝 | | | ✓ | ✓ |
| [=, *this] | 拷贝 lambda 体中使用的所有变量，this 作为深拷贝 | | | ✓ | ✓ |
| [=, this] | 拷贝 lambda 体中使用的所有变量，this 按引用 | | | | ✓ |
| [y = x] | 创建 y 作由 x 初始化的新变量 | | ✓ | ✓ | ✓ |
| [&y = x] | 创建 y 作由 x 初始化的新引用变量 | | ✓ | ✓ | ✓ |
| [...y = pack] | 创建 y 作由一个包初始化的新包 | | | | ✓ |

C++20 使 lambda 更加强大。一些限制被解除了，使 lambda 越来越像一等公民。捕获被进一步细化，Concepts 与它们集成良好。表 7.1 总结了可能的捕获及其引入的标准。

## 速记笔记

- C++20 使 lambda 更好地融入语言。
- 归功于带有模板头的 lambda，lambda 参数的完美转发非常简洁。
- 由于允许在 lambda 初始化捕获中使用参数包展开，甚至捕获包也可以完美转发。
- lambda 与 Concepts 的交互方式与 C++ 中的其他每个元素相同。

## 第 8 章

### 聚合体：指定初始化器及其他

初始化是 C++ 中一个庞大的话题。初始化对象的方式有时似乎无穷无尽。在课堂上关于如何正确初始化对象的讨论同样广泛。C++11 旨在通过引入所谓的花括号统一初始化来解决这个问题。遗憾的是，有些事情仍然无法工作或导致令人惊讶的结果。C++20 又迈出了一步，使初始化形式更加一致，并且希望对初学者更友好。

### 8.1 什么是聚合体

聚合体是主要由其他类型组成的数组或类。由于这是其主要目的，根据 C++20，它只能具有：

- 用户声明的构造函数。请注意，根据此规则，也无法创建带有标记为 explicit 的默认转换构造函数的聚合体；
- 仅公共非静态数据成员；
- 仅非虚函数的基类和函数1。

聚合体可以具有基类这一事实是 C++17 带给我们的更新。

C++14 还带来了另一项放宽。从那时起，聚合体可以为非静态数据成员提供等式或花括号初始化器，使我们能够直接在聚合体中初始化成员，如下面的清单所示：

```
struct Aggregate {
int a = 5;  4 Equal in-class initializer
int b{7};   5 Braced in-class initializer
};
```

### 8.1 C++11：用户提供的 vs. 用户声明的

用户提供的特殊成员和用户声明的特殊成员有什么区别？如果我们只是使用 =default 来保留默认构造函数，则特殊成员函数是用户声明的。一旦我们也提供了实现，它就称为用户提供的。

```
struct UserProvided {
UserProvided()
{ /* ... */ }
};

struct UserDeclared {
UserDeclared() = default;
};
```

### 8.2 指定初始化器

现在我们已经回顾了什么是聚合体，让我们来谈谈 C++20 做的一个有趣的更改。在某种程度上，指定初始化器是 C 兼容性修复，用于 C 和 C++ 一直存在差异的领域。请看下面的示例：

```
struct Point {   // Point is an aggregate
int y;
int x;
int z;
};

const Point p1{ 0, 4 };
```

在此示例中，Point 是一个聚合体。我们可以使用花括号初始化来初始化它，如 p1 所示。清单 8.3 将 Point 的定义与 p1 的声明和初始化放得非常近，但在实际代码中，这种局部性很少见。现在想象一下，Point 定义在头文件中，而你只看到了 p1。你能说出哪个值初始化了哪个成员吗？或者更准确地说，p1 中 y 的值是多少？对于所有认为是 0 的人，请再看一眼代码。我骗了你！我没有按通常的 x、y、z 顺序声明成员，而是使用了 y、x、z！为什么？因为我可以，而且这种事情在现实生活中会发生。我的观点是，我们不能仅通过查看提供的初始化来判断初始化了什么。在技术上，类也是如此，但我们通常使用构造函数。在那里，我们可以修正成员的初始化顺序。

那么我们能做什么呢？编写编码指南是一个步骤，但并不十分有帮助。清单 8.3 的示例只是自然假设未得到满足的一个例子。还有成百上千个这样的例子。

### 8.2.1 C 中的指定初始化器

对于所有曾经用 C 语言编程的人来说，你们知道一个解决方案。C 为结构体提供了指定初始化器。在那里，我们可以编写以下内容：

```
struct Point {   // Point is an aggregate
int y;
int x;
int z;
};

const Point p1{.y = 3, .x = 0, .z = 4};
```

