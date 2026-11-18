

## 表 31 — 分配器要求（续）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 默认值 |
| :--- | :--- | :--- | :--- |
| `a1 != a2` | `bool` | 与 `!(a1 == a2)` 相同 | |
| `a == b` | `bool` | 与 `a == Y::rebind<T>::other(b)` 相同 | |
| `a != b` | `bool` | 与 `!(a == b)` 相同 | |
| `X u(a);` | | 不得通过异常退出。后置条件：`u == a` | |
| `X u(b);` | | 不得通过异常退出。后置条件：`Y(u) == b`, `u == X(b)` | |
| `X u(std::move(a));` | | 不得通过异常退出。后置条件：`u` 等于 `a` 的先前值。 | |
| `X u(std::move(b));` | | 不得通过异常退出。后置条件：`u` 等于 `X(b)` 的先前值。 | |
| `a.construct(c, args)` | `(未使用)` | 效果：在 `c` 处构造类型 `C` 的对象 `(void)c`。`C::forward<Args>(args)...` | `::new` |
| `a.destroy(c)` | `(未使用)` | 效果：销毁 `c` 处的对象 | `c->~C()` |
| `a.select_on_container_copy_construction()` | `X` | 通常返回 `a` 或 `X()` | `return a;` |
| `X::propagate_on_container_copy_assignment` | 与 `true_type` 或 `false_type` 相同或派生自它们 | 仅当客户端容器被复制赋值时，类型 `X` 的分配器应被复制时才为 `true_type`。参见下文的注释 B。 | `false_type` |
| `X::propagate_on_container_move_assignment` | 与 `true_type` 或 `false_type` 相同或派生自它们 | 仅当客户端容器被移动赋值时，类型 `X` 的分配器应被移动时才为 `true_type`。参见下文的注释 B。 | `false_type` |
| `X::propagate_on_container_swap` | 与 `true_type` 或 `false_type` 相同或派生自它们 | 仅当客户端容器被交换时，类型 `X` 的分配器应被交换时才为 `true_type`。参见下文的注释 B。 | `false_type` |
| `X::is_always_equal` | 与 `true_type` 或 `false_type` 相同或派生自它们 | 仅当对于类型 `X` 的任意两个（可能为 const）值 `a1`、`a2`，表达式 `a1 == a2` 保证为真时才为 `true_type`。 | `is_empty<X>::type` |

注释 A：上表中的成员类模板 `rebind` 实际上是一个 `typedef` 模板。[注释：一般来说，如果名称类模板绑定到 `SomeAllocator<T>`，则 `Allocator::rebind<U>::other` 与 `SomeAllocator<U>` 是同一类型，其中 `SomeAllocator<T>::value_type` 是 `T` 且 `SomeAllocator<U>::value_type` 是 `U`。—— 结束注释] 如果 `Allocator` 是形式为 `SomeAllocator<T, Args>` 的类模板实例化，其中 `Args` 是零个或多个类型参数，且 `Allocator` 未提供 `rebind` 成员模板，则标准 `allocator_traits` 模板默认使用 `SomeAllocator<U, Args>` 代替 `Allocator::rebind<U>::other`。对于不是上述形式的模板实例化的分配器类型，不提供默认值。

- 注释 B：如果 `X::propagate_on_container_copy_assignment::value` 为 `true`，则 `X` 应满足 `CopyAssignable` 要求（表 26），且复制操作不得抛出异常。如果 `X::propagate_on_container_move_assignment::value` 为 `true`，则 `X` 应满足 `MoveAssignable` 要求（表 25），且移动操作不得抛出异常。如果 `X::propagate_on_container_swap::value` 为 `true`，则类型 `X` 的左值应可交换（20.5.3.2），且交换操作不得抛出异常。

- 分配器类型 `X` 应满足 `CopyConstructible` 要求（20.5.3.1）。`X::pointer`、`X::const_pointer`、`X::void_pointer` 和 `X::const_void_pointer` 类型应满足 `NullablePointer` 要求（20.5.3.3）。这些指针类型上的任何构造函数、比较函数、复制操作、移动操作或交换操作不得通过异常退出。`X::pointer` 和 `X::const_pointer` 还应满足随机访问迭代器（27.2.7）和连续迭代器（27.2.1）的要求。

- 设 `x1` 和 `x2` 分别表示（可能不同）类型 `X::void_pointer`、`X::const_void_pointer`、`X::pointer` 或 `X::const_pointer` 的对象。那么，`x1` 和 `x2` 是等值指针值，当且仅当 `x1` 和 `x2` 均可显式转换为类型 `X::const_pointer` 的两个相应对象 `p1` 和 `p2`，转换过程仅使用这四种类型的一系列 `static_cast`，且表达式 `px1 == px2` 求值为 `true`。

- 设 `w1` 和 `w2` 表示类型 `X::void_pointer` 的对象。那么对于表达式

  `w1 == w2`
  `w1 != w2`

  其中一个或两个对象可替换为类型 `X::const_void_pointer` 的等值对象，语义不变。

- 设 `p1` 和 `p2` 表示类型 `X::pointer` 的对象。那么对于表达式

  `p1 == p2`
  `p1 != p2`
  `p1 < p2`
  `p1 <= p2`
  `p1 > p2`
  `p1 >= p2`
  `p1 - p2`

  其中一个或两个对象可替换为类型 `X::const_pointer` 的等值对象，语义不变。

- 分配器可限制其实例化所针对的类型及其 `construct` 或 `destroy` 成员可被调用的参数。如果某类型无法与特定分配器一起使用，则分配器类或对 `construct` 或 `destroy` 的调用可能无法实例化。

[示例：以下是支持满足表 31 要求的最小接口的分配器类模板：

```
template <class Tp>
struct SimpleAllocator {
  typedef Tp value_type;
  SimpleAllocator(ctor args);
};

template <class T> SimpleAllocator(const SimpleAllocator<T>& other);

Tp* allocate(std::size_t n);
void deallocate(Tp* p, std::size_t n);
};
template <class T, class U>
bool operator==(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
template <class T, class U>
bool operator!=(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
— 结束示例]
```

10 如果分配器不支持特定超对齐类型关联的对齐方式，则为该类型实例化分配器可能会失败。分配器也可能静默忽略请求的对齐方式。[注释：此外，针对该类型的成员函数 `allocate` 可能通过抛出 `bad_alloc` 类型的对象而失败。—— 结束注释]

## 20.5.3.5.1 分配器完整性要求 [allocator.requirements.completeness]

1 如果 `X` 是类型 `T` 的分配器类，则无论 `T` 是否为完整类型，`X` 还应满足分配器完整性要求：

- (1.1) — `X` 是完整类型，且
- (1.2) — 除 `value_type` 外，`allocator_traits<X>`（23.10.8）的所有成员类型均为完整类型。

## 20.5.4 对程序的约束 [constraints]

### 20.5.4.1 概述 [constraints.overview]

1 本节描述了使用 C++ 标准库设施的 C++ 程序的限制。以下小节规定了程序对命名空间的使用（20.5.4.2.1）、对各种保留名称的使用（20.5.4.3）、对头文件的使用（20.5.4.4）、将标准库类用作基类（20.5.4.5）、定义替换函数（20.5.4.6）以及在执行期间安装处理程序函数（20.5.4.7）的约束。

### 20.5.4.2 命名空间使用 [namespace.constraints]

#### 20.5.4.2.1 命名空间 std [namespace.std]

1 除非另有规定，否则如果 C++ 程序向命名空间 `std` 或 `std` 内部的命名空间添加声明或定义，则其行为未定义。仅当声明依赖于用户定义的类型，且该特化满足原始模板的标准库要求并且未被明确禁止时，程序才可向命名空间 `std` 添加任何标准库模板的模板特化。176)

- 2 如果 C++ 程序声明了以下内容，则其行为未定义：

  - (2.1) — 标准库类模板的任何成员函数的显式特化，或
  - (2.2) — 标准库类或类模板的任何成员函数模板的显式特化，或
  - (2.3) — 标准库类或类模板的任何成员类模板的显式或偏特化，或
  - (2.4) — 任何标准库类模板的推导指南。

仅当声明依赖于用户定义类型的名称，且实例化满足原始模板的标准库要求时，程序才可显式实例化标准库中定义的模板。

176) 任何实例化其他库模板的库代码都必须做好准备，以便能够与满足本文档最低要求的任何用户提供的特化恰当地协同工作。

