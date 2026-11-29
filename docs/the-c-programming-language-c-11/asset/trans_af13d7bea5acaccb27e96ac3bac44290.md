

## 24.4.1 公理

与数学一样，公理是我们无法证明的东西。它是我们假设为真的东西。

在模板参数要求的上下文中，我们用“公理”这一含义来指代语义属性。我们使用公理来声明类或算法关于其输入集的假设。无论公理如何表达，它都代表了算法或类关于其参数的预期假设。一般来说，我们无法测试公理是否对某个类型的值成立（这就是我们称它们为公理的原因之一）。此外，公理只需要对算法实际使用的值成立。例如，算法可以小心避免解引用空指针或复制浮点数 NaN。如果是这样，它可以拥有要求指针可解引用且浮点数值可复制的公理。或者，公理可以采用一般假设编写：奇异值（例如，NaN 和 nullptr）违反某些前置条件，因此无需考虑。

C++目前没有表达公理的方式，但就概念而言，我们可以将概念的想法比设计文档中的注释或文本更具体一些。考虑一下我们如何表达类型为 regular 的一些关键语义要求：

```cpp
template<typename T>
bool Copy_equality(T x)        // semantics of copy construction
{
    return T(x)==x;            // a copy compares equal to what it is a copy of
}
```

```cpp
template<typename T>
bool Copy_assign_equality(T x, T& y)    // semantics of assignment
{
    return y==x;        // The result of an assignment compares equal to the source of the assignment
}
```

换句话说，复制操作会创建副本。

```cpp
template<typename T>
bool Move_effect(T x, T& y)    // semantics of move
{
    return (x==y ? T(std::move(x))==y : true) && can_destroy(y);
}
```

```cpp
template<typename T>
bool Move_assign_effect(T x, T& y, T& z)    // semantics of move assignment
{
    return (y==z ? (x==std::move(y), x==z) : true) && can_destroy(y);
}
```

换句话说，移动操作产生的值与移动操作源之前比较相等的值相等，且移动操作的源可以被销毁。

这些公理表示为可执行代码。我们可以用它们进行测试，但最重要的是，表达它们比仅仅写注释需要更深入的思考。得出的公理表述比“普通英语”中的表述更精确。基本上，我们可以使用一阶谓词逻辑来表达此类伪公理。

## 24.4.2 多参数概念

当查看单参数概念并将其应用于类型时，这看起来很像是在进行常规类型检查，而概念是类型的类型。这只是故事的一部分，但仅仅是一部分。通常，我们发现参数类型之间的关系对于正确的规范和使用至关重要。考虑标准库 `find()` 算法：

```cpp
template<typename Iter, typename Val>
Iter find(Iter b, Iter e, Val x);
```

`Iter` 模板参数必须是输入迭代器，我们可以（相对）容易地为该概念定义约束检查模板。

目前为止一切良好，但 `find()` 关键依赖于将 `x` 与序列 `[b,e)` 中的元素进行比较。我们需要指定需要比较；也就是说，我们需要声明 `Val` 和输入迭代器的值类型是可相等比较的。这需要 `Equality_comparable` 的两参数版本：

```cpp
template<typename A, typename B>
constexpr bool Equality_comparable(A a, B b)
{
    return Common<T, U>()
        && Totally_ordered<T>()
        && Totally_ordered<U>()
        && Totally_ordered<Common_type<T,U>()
        && Has_less<T,U>() && BooleanLess_result<T,U>()
        && Has_less<U,T>() && BooleanLess_result<U,T>()
        && Has_greater<T,U>() && BooleanGreater_result<T,U>()
        && Has_greater<U,T>() && BooleanGreater_result<U,T>()
        && Has_less_equal<T,U>() && BooleanLess_equal_result<T,U>()
        && Has_less_equal<U,T>() && BooleanLess_equal_result<U,T>()
        && Has_greater_equal<T,U>() && BooleanGreater_equal_result<T,U>()
        && Has_greater_equal<U,T>() && BooleanGreater_equal_result<U,T>();
};
```

对于一个简单概念来说，这相当冗长。然而，我希望明确说明所有运算符及其使用的对称性，而不是将复杂性掩埋在泛化之中。

基于此，我们可以定义 `find()`：

```cpp
template<typename Iter, typename Val>
Iter find(Iter b, Iter e, Val x)
{
    static_assert(Input_iterator<Iter>(), "find() requires an input iterator");
    static_assert(Equality_comparable<Value_type<Iter>,Val>(),
        "find()'s iterator and value arguments must match");

    while (b!=e) {
        if (*b==x) return b;
        ++b;
    }
    return b;
}
```

在指定泛型算法时，多参数概念尤其常见和有用。这也是你发现概念数量最多、最需要指定新概念（而不是从常见概念目录中挑选“标准概念”）的领域。定义良好的类型之间的变化似乎比算法对其参数的要求之间的变化要有限一些。

## 24.4.3 值概念

概念可以对一组模板参数表达任意（语法）要求。特别是，模板参数可以是整数值，因此概念可以接受整数参数。例如，我们可以编写约束检查来测试值模板参数是否较小：

```cpp
template<int N>
constexpr bool Small_size()
{
    return N<=8;
}
```

一个更现实的例子是，数值参数只是其中之一的概念。例如：

```cpp
constexpr int stack_limit = 2048;

template<typename T, int N>
constexpr bool Stackable() // T is regular and N elements of T can fit on a small stack
{
    return Regular<T>() && sizeof(T)*N<=stack_limit;
}
```

这实现了“足够小以进行栈分配”的概念。它可能这样使用：

```cpp
template<typename T, int N>
struct Buffer
{ ... };

template<typename T, int N>
void fct()
{
    static_assert(Stackable<T,N>(),"fct() buffer won't fit on stack");
    Buffer<T,N> buf;
    ... ...
}
```

与类型的基本概念相比，值概念往往较小且临时。

## 24.4.4 约束检查

本书使用的约束检查可以在本书的支持网站上找到。它们不是标准的一部分，我希望将来它们会被适当的语言机制取代。然而，它们对于思考模板和类型设计很有用，并反映了标准库中的事实概念。它们应该放在单独的命名空间中，以避免干扰可能的未来语言特性和概念思想的替代实现。我使用命名空间 Estd，但那可能是一个别名（§14.4.2）。以下是一些你可能会发现有用的约束检查：

- Input_iterator<Xs>：X 是一个我们只能使用一次来遍历序列的迭代器（使用 `++` 向前遍历），每个元素只读取一次。
- Output_iterator<Xs>：X 是一个我们只能使用一次来遍历序列的迭代器（使用 `++` 向前遍历），每个元素只写入一次。
- Forward_iterator<Xs>：X 是一个我们可以用来遍历序列的迭代器（使用 `++` 向前遍历）。这是单链表（例如，forward_list）自然支持的。
- Bidirectional_iterator<Xs>：X 是一个我们可以向前（使用 `++`）和向后（使用 `--`）移动的迭代器。这是双链表（例如，list）自然支持的。
- Random_access_iterator<Xs>：X 是一个我们可以用来遍历序列（向前和向后）并使用下标访问元素、使用 `+=` 和 `==` 进行定位的迭代器。这是数组自然支持的。
- Equality_comparable<X, Y>：X 和 Y 可以使用 `==` 和 `!=` 进行比较。
- Totally_ordered<X>：X 是 Equality_comparable，并且 X 可以使用 `<`、`<=`、`>` 和 `>=` 进行比较。
- Semiregular<Xs>：Xs 可以被复制、默认构造、在自由存储上分配，并且没有小的烦人技术限制。
- Regular<X>：X 是 Semiregular 并且可以使用相等性进行比较。标准库容器要求其元素是 regular。
- Ordered<X>：X 是 Regular 和 Totally_ordered。除非你显式提供比较操作，否则标准库关联容器要求其元素是 ordered。
- Assignable<X, Y>：一个 Y 可以使用 `=` 赋值给 X。
- Predicate<F, X>：一个 F 可以针对 X 被调用并产生一个 bool。
- Streamable<Xs>：一个 X 可以使用 iostreams 进行读取和写入。
- Movable<Xs>：一个 X 可以被移动；也就是说，它具有移动构造函数和移动赋值。此外，一个 X 是可寻址的且可销毁的。
- Copyable<X>：一个 X 是 Movable 并且也可以被复制。
- Convertible<X, Y>：一个 X 可以被隐式转换为 Y。
- Common<X, Y>：X 和 Y 可以明确地转换为一个称为 Common_type<X, Y> 的公共类型。这是语言规则中关于 `?:` 操作数兼容性的形式化（§11.1.3）。例如，Common_type<Base*, Derived> 是 Base*，Common_type<int, long> 是 long。
- Range<Xs>：一个可以被 range-for 使用的 X（§9.5.1），也就是说，X 必须提供成员 x.begin() 和 x.end()，或非成员等价物 begin(x) 和 end(x)，并具有所需的语义。

显然，这些定义是非正式的。在大多数情况下，这些概念基于标准库类型谓词（§35.4.1），并且 ISO C++ 标准提供了正式定义（例如，§iso.17.6.3）。

