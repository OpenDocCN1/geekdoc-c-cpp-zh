

## 打印元组

With a lambda expression you can use a version of DoWork() that accepts more than one parameter:

```cpp
void DoWork2(string str, int i)
{
    cout << "DoWork2(" << str << ", " << i << ")" << endl;
}

int main()
{
    Loop<2>::Do([] (int i) { DoWork2("TestStr", i); });
}
```

该代码首先实现一个接受 string 和 int 的函数。main() 函数使用 lambda 表达式在每次迭代中调用 DoWork2()，将固定字符串 "TestStr" 作为第一个参数。如果你编译并运行此代码，输出如下：

```
DoWork2(TestStr, 1)
DoWork2(TestStr, 2)
```

此示例使用模板元编程来打印 std::tuple 的各个元素。元组在第 20 章中解释。它们允许你存储任意数量的值，每个值都有其特定的类型。元组具有固定大小和固定值类型，在编译时确定。但是，元组没有任何内置机制来遍历其元素。以下示例展示了如何使用模板元编程在编译时遍历元组的元素。

与模板元编程的常见情况一样，此示例再次使用模板递归。tuple_print 类模板有两个模板参数：元组类型和一个整数，该整数初始化为元组的大小。然后它在构造函数中递归实例化自身，并在每次调用时递减该整数。tuple_print 的偏特化在该整数达到 0 时停止递归。main() 函数展示了如何使用此 tuple_print 类模板。

```cpp
template<typename TupleType, int n>
class tuple_print
{
    public:
        tuple_print(const TupleType& t) {
            tuple_print<TupleType, n - 1> tp(t);
            cout << get<n - 1>(t) << endl;
        }
};

template<typename TupleType>
class tuple_print<TupleType, 0>
{
    public:
        tuple_print(const TupleType&) { }
};
```

```cpp
int main()
{
    using MyTuple = tuple<int, string, bool>;
    MyTuple t1(16, "Test", true);
    tuple_print<MyTuple, tuple_size<MyTuple>::value> tp(t1);
}
```

如果你查看 main() 函数，可以看到使用 tuple_print 模板的那行代码看起来有点复杂，因为它要求元组的精确类型和元组的大小作为模板参数。通过引入一个自动推导模板参数的辅助函数模板，可以大大简化这一点。简化后的实现如下：

```cpp
template<typename TupleType, int n>
class tuple_print_helper
{
public:
    tuple_print_helper(const TupleType& t) {
        tuple_print_helper<TupleType, n - 1> tp(t);
        cout << get<n - 1>(t) << endl;
    }
};
```

```cpp
template<typename TupleType>
class tuple_print_helper<TupleType, 0>
{
public:
    tuple_print_helper(const TupleType&) {}
};
```

```cpp
template<typename T>
void tuple_print(const T& t)
{
    tuple_print_helper<T, tuple_size<T>::value> tph(t);
}
```

```cpp
int main()
{
    auto t1 = make_tuple(167, "Testing", false, 2.3);
    tuple_print(t1);
}
```

此处所做的第一个更改是将原始的 tuple_print 类模板重命名为 tuple_print_helper。然后代码实现了一个名为 tuple_print() 的小函数模板。它将元组的类型作为模板类型参数，并将元组本身的引用作为函数参数。该函数的主体实例化 tuple_print_helper 类模板。main() 函数展示了如何使用此简化版本。由于你不再需要知道元组的精确类型，可以将 make_tuple() 与 auto 一起使用。对 tuple_print() 函数模板的调用非常简单：

```cpp
tuple_print(t1);
```

你不需要指定函数模板参数，因为编译器可以从提供的参数中自动推导出它。

## constexpr if

C++17 引入了 constexpr if。这些是在编译时而非运行时执行的 if 语句。如果 constexpr if 语句的某个分支从未被执行，则它永远不会被编译。这可以用于简化许多模板元编程技术，并且对于 SFINAE（本章后面讨论）也很有用。

例如，你可以使用 constexpr if 来简化先前打印元组元素的代码，如下所示。请注意，不再需要模板递归的基本情况，因为递归是通过 constexpr if 语句停止的。

```cpp
template<typename TupleType, int n>
class tuple_print_helper
{
public:
    tuple_print_helper(const TupleType& t) {
        if constexpr(n > 1) {
            tuple_print_helper<TupleType, n - 1> tp(t);
        }
        cout << get<n - 1>(t) << endl;
    }
};
```

```cpp
template<typename T>
void tuple_print(const T& t)
{
    tuple_print_helper<T, tuple_size<T>::value> tph(t);
}
```

现在你甚至可以摆脱类模板本身，并用一个名为 tuple_print_helper 的简单函数模板替换它：

```cpp
template<typename TupleType, int n>
void tuple_print_helper(const TupleType& t) {
    if constexpr(n > 1) {
        tuple_print<TupleType, n - 1>(t);
    }
    cout << get<n - 1>(t) << endl;
}
```

```cpp
template<typename T>
void tuple_print(const T& t)
{
    tuple_print_helper<T, tuple_size<T>::value>(t);
}
```

这可以进一步简化。两种方法可以合并为一种，如下所示：

```cpp
template<typename TupleType, int n = tuple_size<TupleType>::value>
void tuple_print(const TupleType& t) {
    if constexpr(n > 1) {
        tuple_print<TupleType, n - 1>(t);
    }
    cout << get<n - 1>(t) << endl;
}
```

它仍然可以像以前一样调用：

```cpp
auto t1 = make_tuple(167, "Testing", false, 2.3);
tuple_print(t1);
```

## 使用带折叠的编译时整数序列

C++ 使用 `std::integer_sequence` 支持编译时整数序列，该序列定义在 `<utility>` 中。模板元编程的一个常见用例是生成编译时索引序列，即类型为 `size_t` 的整数序列。为此，可用辅助 `std::index_sequence`。你可以使用 `std::index_sequence_for` 生成与给定参数包长度相同的索引序列。

元组打印机可以使用可变参数模板、编译时索引序列和 C++17 折叠表达式来实现，如下所示：

```cpp
template<typename Tuple, size_t... Indices>
void tuple_print_helper(const Tuple& t, index_sequence<Indices...>)
{
    ((cout << get<Indices>(t) << endl), ...);
}

template<typename... Args>
void tuple_print(const tuple<Args...>& t)
{
    tuple_print_helper(t, index_sequence_for<Args...>());
}
```

它仍然可以像以前一样调用：

```cpp
auto t1 = make_tuple(167, "Testing", false, 2.3);
tuple_print(t1);
```

通过此调用，`tuple_print_helper()` 函数模板中的一元右折叠表达式展开为以下内容：

```cpp
((cout << get<0>(t) << endl),
 (cout << get<1>(t) << endl),
 (cout << get<2>(t) << endl),
 (cout << get<3>(t) << endl)));
```

## 类型特性

类型特性允许你在编译时根据类型做出决策。例如，你可以编写一个要求类型派生自某个类型、或可转换为某个类型、或为整型等的模板。C++ 标准为此定义了几个辅助类。所有与类型特性相关的功能都定义在 `<type_traits>` 头文件中。类型特性分为不同的类别。以下列表给出了每个类别中可用类型特性的一些示例。有关完整列表，请参阅标准库参考，参见附录 B。

- Primary type categories
  - is_void
  - is_integral
  - is_floating_point
  - is_pointer
  - ...

- Type properties
  - is_const
  - is_literal_type
  - is_polymorphic
  - is_unsigned
  - is_constructible
  - is_copy_constructible
  - is_move_constructible
  - is_assignable
  - is_trivially_copyable
  - is_swappable*
  - is_nothrow_swappable*
  - has_virtual_destructor
  - has_unique_object_representations*
  - ...

- Reference modifications
  - remove_reference
  - add_lvalue_reference
  - add_rvalue_reference

- Pointer modifications
  - remove_pointer
  - add_pointer

- Composite type categories
  - is_reference
  - is_object
  - is_scalar
  - ...

- Type relations
  - is_same
  - is_base_of
  - is_convertible
  - is_invocable*
  - is_nothrow_invocable*
  - ...

- const-volatile modifications
  - remove_const
  - add_const
  - ...

- Sign modifications
  - make_signed
  - make_unsigned

- Array modifications
  - remove_extent
  - remove_all_extents

- Logical operator traits
  - conjunction*
  - disjunction*
  - negation*

- Other transformations
  - enable_if
  - conditional
  - invoke_result*
  - ...

