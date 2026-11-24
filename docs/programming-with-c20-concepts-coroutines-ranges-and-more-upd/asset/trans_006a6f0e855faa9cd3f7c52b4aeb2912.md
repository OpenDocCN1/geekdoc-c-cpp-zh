

[[likely]] 和 [[unlikely]] 正是用武之地。我们可以保持排序顺序，只标记最可能的情况，如清单 11.7 所示。

```
switch(value) {
    case 0: puts("Hello"); break;
    [[likely]] case 1: puts("World"); break;
    case 2: puts("C++"); break;
}
```

没有理由将其他情况标记为 unlikely。这些属性就像布尔值一样，要么设置，要么不设置。无法指定两个或多个 [[likely]] 或 [[unlikely]] 属性之间的顺序。因此，只在控制流路径中用该属性标记主导语句。

一般来说，尽量用属性标记通向最可能语句（或语句）的 *路径*。

## 11.2.2 no_unique_address

此时，我希望你记住我们在 §8.3（第 235 页）中讨论过的内容：聚合类不再允许有用户声明的构造函数。否则，它们就不再是聚合类了。如果我们想要一个可默认构造但不可复制的聚合类，该怎么办？

```
struct Resources {
    int
        fileDescriptor;
    std::string messageID;

    // Ensure not copyable, but move works
    Resources()
        = default;
    Resources(const Resources&)
        = delete;
    Resources(Resources&&)
        = default;
};

int main() {
    Resources r1{3, "buffer"};
    // Resources r2{r1}; // Does not compile
}
```

在清单 11.8（第 292 页）中，我们有聚合类 Resources；而在 C++17 中，Resources 是聚合类，但按照新的 C++20 规则，它不再是了。不过，我们先来看看 Resources 的设计思想。正如类型名称所示，Resources 持有一些独占资源。因此，Resources 不应该被复制。复制一个文件描述符意味着什么？在这种情况下允许复制绝对不是个好主意。在 [A] 中，我们看到一种从 C++17 及之前就沿用的典型模式：删除复制操作，并默认默认构造函数和移动构造函数。这样一来，移动语义得以保留。这是一种合理的做法。我经常看到使用宏来达成此目的并减少重复。我们无法创建一个基类 NotCopyable 并让 Resources 从它派生，因为在对象创建时我们需要列出 NotCopyable 的初始化器。

> **空基类优化 (EBO)**
>
> EBO 这个术语指的是一种技术：类 A 从另一个类 B 派生。如果 B 不包含任何数据成员且不需要内存，编译器可以优化掉 B 的大小。通常，在 C++ 中，每个对象的大小至少为一。EBO 是一种特殊情况，常用于泛型代码中，当一个类应当能够由用户提供的类型实例化，以反映该类型的属性而不占用额外空间时。传递分配器就是一个这样的示例。

按照 C++20 规则，Resources 不再是聚合类。它包含一个用户声明的复制构造函数，根据 C++20 规则，这使得它不再是聚合类。这是否意味着我们在 C++20 中不再能创建不可复制的聚合类了？

嗯，不完全是以前的方式，但还是有办法的。一个名为 no_unique_address 的新属性应运而生，颇为有趣。它正是为这种情况设计的。其目的是让我们在类中拥有一个不占用内存的类型。因此没有唯一地址。这意味着标记为 no_unique_address 的类型可以具有零大小。有一种称为 EBO 的技术，自 C++ 诞生之初就已存在，与 no_unique_address 相比，它有其缺点。

```
struct NotCopyable {
    NotCopyable() = default;
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable(NotCopyable&&) = default;
};

struct Resources {
    int fileDescriptor;
    std::string messageID;

    [[no_unique_address]] NotCopyable
    nc; A Ensure not copyable, but move works
};

int main()
{
    Resources r1{3, "buffer"};
    // Resources r2{r1}; D Does not compile
}
```

清单 11.9

对于 EBO，我们必须从空基类派生。在很多情况下，这说不通。在清单 11.9（第 293 页）中，Resources 可以从 NotCopyable 派生，而不是拥有一个类型为 NotCopyable 的数据成员 nc。那样的话，EBO 是可行的。然而，这样一来我们就说 NotCopyable 是 Resources 的基类，而实际上并非如此。我们出于效率考虑做出了继承决策，而非因为实际建模了继承关系。所以我们滥用了 EBO，而使用 [[no_unique_address]] 则不再需要这样做。

## 11.3 using 枚举

自 C++11 起，枚举类一直是一项有价值的特性。与普通枚举不同，枚举类的值定义在枚举的命名空间中。这有助于我们保持全局命名空间的整洁。枚举类带来的一个要求是，枚举常量需要加上枚举名称作为前缀，从而构建命名空间。在很多情况下，这是正确的做法。不过，想象一下，你需要编写一段代码，在狭窄的作用域内访问这样一个枚举类的多个甚至全部枚举常量。假设你有一个包含 Read、Write 和 Execute 值的枚举类 Permission。对于一个简单的 to_string 函数，你必须重复三次枚举名称。清单 11.10 展示了这样的实现。

```
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    case Permission::Read: return "Read";
    case Permission::Write: return "Write";
    case Permission::Execute: return "Execute";
    }
    return "unknown";
}
```

仅有三个值时，就已经没什么好欢呼的了。如果有更多的枚举常量，那就真的很烦人了。与枚举类的其他用法相比，主要区别在于：这次作用域非常狭窄，仅限于 switch 内部。通常，在 C++ 中，你可以使用 using 来使命名空间中的所有元素在该作用域内可见。不幸的是，直到 C++17，这对枚举类都不被允许。在 C++20 中现在可以了，这使你能够将清单 11.10 中所示的代码重构为使用新特性的版本，即将所有枚举常量拉入 switch 的作用域，如清单 11.11 所示。

```
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    using enum Permission;  A New use of using
    case Read: return "Read";
    case Write: return "Write";
    case Execute: return "Execute";
    }
    return "unknown";
}
```

一如既往，使用 using 时要小心，并确保只拉入真正需要的内容。枚举类的巨大优势在于，枚举常量位于一个专用命名空间中。

## 11.4 条件式 explicit

C++20 消除的另一个不一致之处是 explicit 的用法。在 C++20 之前，我们只能声明特定的构造函数或转换运算符是 explicit 的。还记得 noexcept 接受一个条件来表达函数是否为 noexcept 吗。虽然这听起来有点奇怪，但在泛型代码中非常有帮助，例如，函数的 noexcept 行为取决于参数类型。让我们来看看在 C++20 中可以对 explicit 做什么。

### 11.4.1 编写行为良好的包装器

请看清单 11.12 中的代码。它展示了两个类 A 和 B。在 A 中，你可以看到它带有一个显式转换构造函数和一个非显式转换运算符，两者都使用 B。现在，如果有一个接受类型 A 的函数 Fun，则该函数可以用 A 对象调用，但不能用 B 对象调用。

```
struct B {};

struct A {
    A() = default;
    explicit A(const B&); // Marked explicit
    operator B() const;
};

void Fun(A a);

void Use()
{
    Fun(A{});
    // Fun(B{}); // Will not compile due to explicit ctor
}
```

沿用泛型代码的示例，想象你正在编写一个 Wrapper，它应该包装任何类型并模拟被包装类型的行为。清单 11.13 展示了这种方法。

```
template<typename T>
struct Wrapper {
    template<typename U>
    Wrapper(const U&);
};

void Fun(Wrapper<A> a);  Takes Wrapper<A> now

void Use()
{
    Fun(A{});
    Fun(B{});  Does compile!
}
```

首先，Wrapper 是一个类模板，带有一个转换构造函数，允许使用可转换为被包装类型的类型来创建 Wrapper。为了测试这个方案，Fun 现在接受 Wrapper<A> 而不是普通的 A，如清单 11.14 所示。

乍一看可能不像能通过测试，但现在 Fun 可以用 B 对象调用了。问题是，即使有了 Concepts，我们也需要编写两个转换构造函数：一个标记为 explicit，另一个不标记。通过使用 std::is_convertible_v，我们可以将调用导向匹配的转换构造函数。然而，这需要糟糕的代码重复，而这对每种情况都是必须的，包括转换运算符。C++20 让这变得清晰且易于编写，如清单 11.14 所示。

```
template<typename T>
struct Wrapper {
    template<typename U>
    explicit(not std::is_convertible_v<U, T>) Wrapper(const U&);
};
```

