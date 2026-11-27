

```cpp
assert(a1.m == -5 && a2.m == 5);
}
— end example]
```

## 17.5.3.3 NullablePointer 要求

可空指针类型是支持空值的指针类似类型。类型 P 满足 NullablePointer 要求，当：

- P 满足 EqualityComparable、DefaultConstructible、CopyConstructible、CopyAssignable 和 Destructible 的要求。
- 类型 P 的值可交换（17.5.3.2），
- 表 28 所示的表达式有效并具有指示的语义，且
- P 满足本小节的所有其他要求。

类型 P 的值初始化对象生成该类型的空值。空值仅与其自身等价。类型 P 的默认初始化对象可能具有不确定的值。[注：涉及不确定值的操作可能导致未定义行为。—— 结束注]

类型 P 的对象 p 可以上下文转换为 bool（第 4 条）。其效果等同于在 p 的位置求值 p != nullptr。

NullablePointer 要求中的任何操作都不得通过异常退出。

在表 28 中，u 表示一个标识符，t 表示类型 P 的非 const 值，a 和 b 表示类型（可能为 const）P 的值，np 表示类型（可能为 const）std::nullptr_t 的值。

| 表达式 | 返回类型 | 操作语义 |
|---|---|---|
| P u(np); P u = np; | | 后条件：u == nullptr |
| P(np) | | 后条件：P(np) == nullptr |
| t = np | P& | 后条件：t == nullptr |
| a == b | 可上下文转换为 bool | !(a == b) |
| a != np | 可上下文转换为 bool | a == P() |
| np == a | 可上下文转换为 bool | !(a == np) |
| np != a | 可上下文转换为 bool | !(a == np) |

## 17.5.3.4 哈希要求

类型 H 满足哈希要求，当：

- 它是函数对象类型（20.14），
- 它满足 CopyConstructible 和 Destructible 的要求（17.5.3.1），且
- 表 29 所示的表达式有效并具有指示的语义。

给定 Key 是类型 H 的函数对象的参数类型，在表 29 中，h 是类型（可能为 const）H 的值，u 是类型 Key 的左值，k 是可转换为类型（可能为 const）Key 的类型的值。

### 表 29 — 哈希要求 [hash]

| 表达式 | 返回类型 | 要求 |
| :--- | :--- | :--- |
| h(k) | size_t | 返回的值在程序运行期间仅取决于参数 k。[注：因此，对于给定的程序执行，使用相同 k 值的所有 h(k) 求值都会产生相同的结果。—— 结束注] [注：对于两个不同的值 t1 和 t2，h(t1) 和 h(t2) 相等的概率应非常小，接近 1.0 / numeric_limits<size_t>::max()。—— 结束注] |
| h(u) | size_t | 不得修改 u。 |

## 17.5.3.5 分配器要求

库描述了一组分配器的标准要求，分配器是封装有关分配模型信息的类类型对象。此信息包括指针类型的知识、差值类型、此分配模型中对象大小的类型，以及用于它的内存分配和释放原语。所有字符串类型（第 21 条）、容器（第 23 条）（数组除外）、字符串缓冲区和字符串流（第 27 条）以及 match_results（第 28 条）都以分配器为参数进行参数化。

2 类模板 allocator_traits（20.10.8）为所有分配器类型提供统一接口。表 30 描述了通过分配器操作的类型。表 31 描述了对分配器类型（因此也对用于实例化 allocator_traits 的类型）的要求。如果表 31 的最后一列为给定表达式指定了默认值，则该要求为可选。在标准库 allocator_traits 模板中，分配器未提供的可选要求将由指定的默认表达式替换。allocator_traits 的用户特化可以提供不同的默认值，并可以为不同于主模板的要求提供默认值。在表 30 和表 31 中，move 和 forward 的使用始终分别指 std::move 和 std::forward。

### 表 30 — 描述性变量定义

| 变量 | 定义 |
| :--- | :--- |
| T, U, C | 任何 cv-未限定对象类型（3.9） |
| X | 类型 T 的分配器类 |
| Y | 类型 U 的相应分配器类 |
| XX | 类型 allocator_traits<X> |
| YY | 类型 allocator_traits<Y> |
| a, a1, a2 | 类型 X 的左值 |
| u | 正在声明的变量的名称 |
| b | 类型 Y 的值 |
| c | 类型 C* 的指针，通过它间接引用有效 |
| p | 类型 XX::pointer 的值，通过调用 a1.allocate 获得，其中 a1 == a |
| q | 从值 p 转换获得的类型 XX::const_pointer 的值。 |
| w | 从值 p 转换获得的类型 XX::void_pointer 的值 |
| x | 从值 q 或值 w 转换获得的类型 XX::const_void_pointer 的值 |
| y | 从 YY::allocate 的结果值转换获得的类型 XX::const_void_pointer 的值，或者类型（可能为 const）std::nullptr_t 的值。 |
| n | 类型 XX::size_type 的值。 |
| Args | 模板参数包 |
| args | 具有模式 Args&& 的函数参数包 |

### 表 31 — 分配器要求

| 表达式 | 返回类型 | 断言/注释（前置/后置条件） | 默认 |
| :--- | :--- | :--- | :--- |
| X::pointer | | | T* |
| X::const_pointer | | X::pointer 可转换为 X::const_pointer | pointer_traits<X::pointer>::rebind<const T> |
| X::void_pointer Y::void_pointer | | X::pointer 可转换为 X::void_pointer。X::void_pointer 和 Y::void_pointer 是同一类型。 | pointer_traits<X::pointer>::rebind<void> |
| X::const_void_pointer Y::const_void_pointer | X::pointer、X::const_pointer 和 X::void_pointer 可转换为 X::const_void_pointer。X::const_void_pointer 和 Y::const_void_pointer 是同一类型。 | | pointer_traits<X::pointer>::rebind<const void> |
| X::value_type | 与 T 相同 | | |
| X::size_type | 无符号整数类型 | 可表示分配模型中最大对象大小的类型。 | make_unsigned_t<X::difference_type> |
| X::difference_type | 有符号整数类型 | 可表示分配模型中任意两个指针之差的类型。 | pointer_traits<X::pointer>::difference_type |
| typename X::template rebind<T>::other | Y | 对于所有 U（包括 T），Y::template rebind<U>::other 是 X。 | 参见下文的注 A。 |
| *p | T& | | |
| *q | const T& | *q 指向与 *p 相同的对象 | |
| p->m | 类型 T::m | 要求：(*p).m 定义良好。等价于 (*p).m | |
| q->m | 类型 T::m | 要求：(*q).m 定义良好。等价于 (*q).m | |
| static_cast<X::pointer>(w) | X::pointer | static_cast<X::pointer>(w) == p | |
| static_cast<const X::const_pointer>(x) | X::const_pointer | static_cast<const X::const_pointer>(x) == q | |
| a.allocate(n) | X::pointer | 为 n 个类型 T 的对象分配内存，但不构造对象。allocate 可能抛出适当的异常。[注：如果 n == 0，返回值未指定。—— 结束注] | |
| a.allocate(n, y) | X::pointer | 与 a.allocate(n) 相同。y 的用途未指定，但旨在作为局部性的辅助。 | a.allocate(n) |
| a.deallocate(p, n) | (未使用) | 要求：p 应为先前调用 allocate 返回且未被中间调用 deallocate 使其失效的值。n 应与用于获取此内存的 allocate 调用传递的值匹配。抛出：无。 | |
| a.max_size() | X::size_type | 可有意义地传递给 X::allocate() 的最大值 | numeric_limits<size_type>::max()/sizeof(value_type) |
| a1 == a2 | bool | 仅当从每个分配的存储可以通过另一个释放时返回 true。operator== 应为自反、对称和传递，且不得通过异常退出。 | |
| a1 != a2 | bool | 与 !(a1 == a2) 相同 | |
| a == b | bool | 与 a == Y::rebind<T>::other(b) 相同 | |
| a != b | bool | 与 !(a == b) 相同 | |
| X u(a); X u(a); X u = a; | | 不得通过异常退出。后条件：u == a | |

