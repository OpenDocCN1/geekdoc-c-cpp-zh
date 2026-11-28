
本页故意留空

## 第 5 章
实用工具

本章介绍 C++ 标准库的通用实用工具。这些实用工具是小型且简单的类、类型或函数，用于执行经常需要的任务：

- 类 pair<> 和类 tuple<>
- 智能指针类（类 shared_ptr<> 和类 unique_ptr）
- 数值限制 [^1]
- 类型特征和类型实用工具
- 辅助函数（例如，min()、max() 和 swap()）
- 类 ratio<> [^1]
- 时钟和计时器
- 一些重要的 C 函数

这些实用工具中的大部分，但并非全部，都在 C++ 标准的第 20 章“通用实用工具”中进行了描述。其余部分则与库中更主要的组件一起描述，要么是因为它们主要与该特定组件一起使用，要么是出于历史原因。例如，一些通用辅助函数定义为 <algorithm> 头文件的一部分，尽管它们在 STL 的意义上不是算法（STL 在第 6 章中描述）。

这些实用工具中的一些也在 C++ 标准库内部使用。例如，每当需要将两个值视为一个单元时，就会使用类型 pair<> —— 例如，如果函数需要返回两个值，或者容器元素是键/值对 —— 并且在需要复杂类型转换的地方会使用类型特征。

[^1]: 有人可能会认为数值限制和类 ratio<> 应该属于第 17 章（涵盖数值内容），但这些类在库的其他部分也有使用，因此我决定在此处描述它们。

### 5.1 对和元组

在 C++98（C++ 标准库的第一个版本）中，提供了一个简单的类来处理不同类型的值对，而无需定义特定类。当标准函数返回值对且容器元素为键/值对时，使用 C++98 类。

TR1 引入了元组类，将此概念扩展到任意但仍然有限数量的元素。实现可移植地允许最多包含十个不同类型元素的元组。

在 C++11 中，元组类使用可变参数模板的概念重新实现（参见第 3.19 节，第 26 页）。现在，有一个用于任意大小异构集合的标准元组类。此外，仍然提供用于两个元素的类 pair，并可以与两个元素的元组结合使用。

然而，C++11 的 pair 类也得到了很大扩展，这在一定程度上展示了 C++ 作为一种语言及其库在 C++11 中获得的增强。

### 5.1.1 对

类 pair 将两个值视为一个单元。该类在 C++ 标准库的多个位置中使用。特别是，容器类 map、multimap、unordered_map 和 unordered_multimap 使用对来管理其元素（这些元素是键/值对）（参见第 7.8 节，第 331 页）。对的其他用法示例是返回两个值的函数，例如 minmax()（参见第 5.5.1 节，第 134 页）。

结构 pair 在 <utility> 中定义，并提供表 5.1 中列出的操作。原则上，你可以创建、复制/赋值/交换和比较 pair。此外，还有 first_type 和 second_type 的类型定义，分别表示第一个值和第二个值的类型。

#### 元素访问

为了处理对的值，提供对相应成员的直接访问。实际上，该类型被声明为 struct 而不是 class，以便所有成员都是公有的：

```
namespace std {
    template <typename T1, typename T2>
    struct pair {
        // member
        T1 first;
        T2 second;
        ...
    };
}
```

| 操作 | 效果 |
| :--- | :--- |
| `pair<T1,T2> p` | 默认构造函数；创建类型为 T1 和 T2 的值对，使用它们的默认构造函数进行初始化 |
| `pair<T1,T2> p(val1, val2)` | 创建类型为 T1 和 T2 的值对，使用 val1 和 val2 进行初始化 |
| `pair<T1,T2> p(rv1, rv2)` | 创建类型为 T1 和 T2 的值对，使用 rv1 和 rv2 进行移动初始化 |
| `pair<T1,T2> p(piecewise_construct, t1, t2)` | 创建类型为 T1 和 T2 的值对，由元组 t1 和 t2 的元素初始化 |
| `pair<T1,T2> p(p2)` | 复制构造函数；将 p 创建为 p2 的副本 |
| `pair<T1,T2> p(rv)` | 移动构造函数；将 rv 的内容移动到 p（可能进行隐式类型转换） |
| `p = p2` | 将 p2 的值赋给 p（自 C++11 起可能进行隐式类型转换） |
| `p = rv` | 将 rv 的值移动赋给 p（自 C++11 起提供；可能进行隐式类型转换） |
| `p.first` | 返回对中的第一个值（直接成员访问） |
| `p.second` | 返回对中的第二个值（直接成员访问） |
| `get<0>(p)` | 等价于 p.first（自 C++11 起） |
| `get<1>(p)` | 等价于 p.second（自 C++11 起） |
| `p1 == p2` | 返回 p1 是否等于 p2（等价于 p1.first==p2.first && p1.second==p2.second） |
| `p1 != p2` | 返回 p1 是否不等于 p2（ !(p1==p2) ） |
| `p1 < p2` | 返回 p1 是否小于 p2（比较 first，如果相等则比较 second） |
| `p1 > p2` | 返回 p1 是否大于 p2（p2<p1） |
| `p1 <= p2` | 返回 p1 是否小于或等于 p2（ !(p2<p1) ） |
| `p1 >= p2` | 返回 p1 是否大于或等于 p2（ !(p1<p2) ） |
| `p1.swap(p2)` | 交换 p1 和 p2 的数据（自 C++11 起） |
| `swap(p1,p2)` | 交换（作为全局函数）（自 C++11 起） |
| `make_pair(val1, val2)` | 返回具有 val1 和 val2 的类型和值的对 |

表 5.1. 对的操作

例如，要实现一个将值对写入流的通用函数模板，必须这样编程：[^2]

[^2]: 请注意，此输出运算符在 ADL（参数相关查找）不起作用的地方无法工作（有关详细信息，请参见第 15.11.1 节，第 812 页）。

```
// generic output operator for pairs (limited solution)
template <typename T1, typename T2>
std::ostream& operator << (std::ostream& strm,
                           const std::pair<T1,T2>& p)
{
    return strm << "[" << p.first << "," << p.second << "]";
}
```

此外，自 C++11 起，可用类元组接口（参见第 5.1.2 节，第 68 页）。因此，你可以使用 tuple_size<> 获取元素数量，使用 tuple_element<>::type 获取特定元素的类型，并可以使用 get<>() 访问 first 或 second：

```
typedef std::pair<int,float> IntFloatPair;
IntFloatPair p(42,3.14);

std::get<0>(p) // yields p.first
std::get<1>(p) // yields p.second
std::tuple_size<IntFloatPair>::value // yields 2
std::tuple_element<0,IntFloatPair>::type // yields int
```

#### 构造函数和赋值运算符

默认构造函数创建一个值对，其值由其类型的默认构造函数初始化。由于语言规则，显式调用默认构造函数也会初始化基本数据类型，例如 int。因此，声明

```
std::pair<int,float> p; // initialize p.first and p.second with zero
```

使用 int() 和 float() 初始化 p 的值，两者都产生零。有关基本类型显式初始化规则的说明，请参见第 3.2.1 节，第 37 页。

复制构造函数既有针对相同类型对的版本，也有作为成员模板的版本，在需要隐式类型转换时使用。如果类型匹配，则调用正常的隐式生成的复制构造函数。例如：

```
void f(std::pair<int,const char*>);
void g(std::pair<const int,std::string>);
...
void foo() {
    std::pair<int,const char*> p(42,"hello");
    f(p); // OK: calls implicitly generated copy constructor
    g(p); // OK: calls template constructor
}
```

[^3]: 模板构造函数不会隐藏隐式生成的复制构造函数。有关此主题的更多详细信息，请参见第 3.2 节，第 36 页。

自 C++11 起，使用仅具有非 const 复制构造函数的类型的 pair<> 将不再编译：[^4]

```
class A
{
public:
    ...
    A(A&); // copy constructor with nonconstant reference
    ...
};

std::pair<A, int> p; // Error since C++11
```

自 C++11 起，赋值运算符也作为成员模板提供，以便可以进行隐式类型转换。此外，支持移动语义——移动 first 和 second 元素。

#### 分段构造

类 pair<> 提供三个构造函数，用于用初始值初始化 first 和 second 成员：

```
namespace std {
template <typename T1, typename T2>
struct pair {
    ...
    pair(const T1& x, const T2& y);
    template<typename U, typename V> pair(U&& x, V&& y);
    template <typename... Args1, typename... Args2>
    pair(piecewise_construct_t,
         tuple<Args1...> first_args,
         tuple<Args2...> second_args);
    ...
};
}
```

前两个构造函数提供通常的行为：为 first 传递一个参数，为 second 传递一个参数，包括支持移动语义和隐式类型转换。但是，第三个构造函数有点特殊。它允许传递两个元组——具有不同类型的可变数量元素的对象（参见第 5.1.2 节，第 68 页）——但以不同的方式处理它们。通常，通过传递一个或两个元组，前两个构造函数允许初始化一个对，其中 first 和/或 second 是元组。但是，第三个构造函数使用元组将它们的元素传递给 first 和 second 的构造函数。要强制此行为，必须将 std::piecewise_construct 作为额外的第一个参数传递。例如：

[^4]: 感谢 Daniel Krügler 指出这一点。
