

表 84 — 可逆容器要求

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
|---|---|---|---|
| `X::reverse_iterator` | 值为 T 的迭代器类型 | `reverse_iterator<iterator>` | 编译期 |
| `X::const_reverse_iterator` | 值类型为 T 的常量迭代器类型 | `reverse_iterator<const_iterator>` | 编译期 |
| `a.rbegin()` | `reverse_iterator; 对于常量 a 为 const_reverse_iterator` | `reverse_iterator(end())` | 常数 |
| `a.rend()` | `reverse_iterator; 对于常量 a 为 const_reverse_iterator` | `reverse_iterator(begin())` | 常数 |
| `a.crbegin()` | `const_reverse_iterator` | `const_cast<X const&>(a).rbegin()` | 常数 |
| `a.crend()` | `const_reverse_iterator` | `const_cast<X const&>(a).rend()` | 常数 |

11 除非另有规定（参见 26.2.6.1、26.2.7.1、26.3.8.4 和 26.3.11.5），本章定义的所有容器类型均满足以下附加要求：
- 如果在插入单个元素时，`insert()` 或 `emplace()` 函数抛出异常，则该函数无副作用。
- 如果 `push_back()`、`push_front()`、`emplace_back()` 或 `emplace_front()` 函数抛出异常，则该函数无副作用。
- `erase()`、`clear()`、`pop_back()` 或 `pop_front()` 函数均不抛出异常。
- 返回的迭代器的拷贝构造函数或赋值运算符均不抛出异常。
- `swap()` 函数不抛出异常。
- `swap()` 函数不会使任何指向被交换容器元素的引用、指针或迭代器失效。[_注意：_`end()` 迭代器不指向任何元素，因此可能会失效。——_结束注意_]

12 除非另有规定（无论是显式规定还是通过定义依赖其他函数的函数），调用容器成员函数或将容器作为参数传递给库函数，均不会使该容器内对象的迭代器失效，也不会改变其值。

13 一个 _连续容器_ 是支持随机访问迭代器（27.2.7）且其成员类型 `iterator` 和 `const_iterator` 为连续迭代器（27.2.1）的容器。

14 表 85 列出了部分容器类型提供而另一些未提供的操作。对于提供所列操作的容器，除非另有说明，否则应实现表 85 中描述的语义。

表 85 — 可选容器操作

| 表达式 | 返回类型 | 操作语义 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- | :--- |
| a < b | 可转换为 bool | lexicographical_compare(a.begin(), a.end(), b.begin(), b.end()) | 要求：对 T 的值定义了 <。< 是全序关系。 | 线性 |
| a > b | 可转换为 bool | b < a | | 线性 |
| a <= b | 可转换为 bool | !(a > b) | | 线性 |
| a >= b | 可转换为 bool | !(a < b) | | 线性 |

[_注意：_算法 lexicographical_compare() 在第 28 章中定义。——_结束注意_]

本章和 24.3.2 中定义的除 array 外的所有容器均满足分配器感知容器的附加要求，如表 86 所述。

给定分配器类型 A 和容器类型 X，其中 X 的 value_type 与 T 相同，allocator_type 与 allocator_traits<A>::rebind_alloc<T> 相同，以及给定类型 A 的值 m、类型 T* 的指针 p、类型（可能是 const）T 的表达式 v 和类型 T 的 rv rv，定义以下术语。如果 X 不是分配器感知容器，则以下术语定义为仿佛 A 为 allocator<T> —— 无需创建分配器对象，且不会实例化用户对 allocator<T> 的特化：

- (15.1) — T 可默认插入到 X 中意味着以下表达式正确构造：
  allocator_traits<A>::construct(m, p)

- (15.2) — 如果 X 的元素通过求值以下表达式进行初始化，则该元素被默认插入：
  allocator_traits<A>::construct(m, p)
  其中 p 是 X 内为该元素分配的未初始化存储的地址。

- (15.3) — T 可移动插入到 X 中意味着以下表达式正确构造：
  allocator_traits<A>::construct(m, p, rv)
  且其求值导致以下后置条件成立：*p 的值等同于求值前 rv 的值。[_注意：_rv 仍是有效对象。其状态未指定。——_结束注意_]

- (15.4) — T 可复制插入到 X 中意味着，除了 T 可移动插入到 X 中之外，以下表达式正确构造：
  allocator_traits<A>::construct(m, p, v)
  且其求值导致以下后置条件成立：v 的值保持不变且等同于 *p。

- (15.5) — T 可原地构造到 X 中，来自零个或多个参数 args，意味着以下表达式正确构造：
  allocator_traits<A>::construct(m, p, args)

- (15.6) — T 可从 X 擦除意味着以下表达式正确构造：
  allocator_traits<A>::destroy(m, p)

[_注意：_容器调用 allocator_traits<A>::construct(m, p, args) 在 p 处使用 args 构造元素，且 m == get_allocator()。分配器中的默认构造将调用 ::new(void*)p T(args)，但特化分配器可选择不同的定义。——_结束注意_]

16 在表 86 中，X 表示使用类型 A 的分配器且 value_type 为 T 的分配器感知容器类，u 表示一个变量，a 和 b 表示类型 X 的非 const 左值，t 表示类型 X 的左值或 const 右值，rv 表示类型 X 的非 const 右值，m 是类型 A 的值。

表 86 — 分配器感知容器要求

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| allocator_type | A | 要求：allocator_type::value_type 与 X::value_type 相同。 | 编译期 |
| get_allocator() | A | | 常数 |
| X() X u; | | 要求：A 是默认可构造的。后置条件：u.empty() 返回 true。u.get_allocator() == A() | 常数 |
| X(m) X u(m); | | 后置条件：u.empty() 返回 true，u.get_allocator() == m | 常数 |
| X(t, m) X u(t, m); | | 要求：T 可复制插入到 X 中。后置条件：u == t，u.get_allocator() == m | 线性 |
| X(rv) X u(rv); | | 后置条件：u 将拥有与本次构造前 rv 相同的元素；u.get_allocator() 的值应与本次构造前 rv.get_allocator() 的值相同。 | 常数 |
| X(rv, m) X u(rv, m); | | 要求：T 可移动插入到 X 中。后置条件：u 将拥有与本次构造前 rv 相同的元素或其副本，u.get_allocator() == m | 如果 m == rv.get_allocator() 则为常数，否则为线性 |
| a = t | X& | 要求：T 可复制插入到 X 中且可复制赋值。后置条件：a == t | 线性 |

表 86 — 分配器感知容器要求（续）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| a = rv | X& | 要求：如果 allocator_traits<allocator_type>::propagate_on_container_move_assignment::value 为 false，则 T 可移动插入到 X 中且可移动赋值。a 的所有现有元素要么被移动赋值，要么被销毁。后置条件：a 应等于本次赋值前 rv 的值。 | 线性 |
| a.swap(b) | void | 交换 a 和 b 的内容。 | 常数 |

17 某些容器成员函数和推导指南的行为取决于类型是否符合输入迭代器或分配器的资格。实现确定某类型不能作为输入迭代器的程度未指定，但至少积分类型不得符合输入迭代器资格。同样，实现确定某类型不能作为分配器的程度未指定，但至少类型 A 不得符合分配器资格，除非其同时满足以下两个条件：
- (17.1) — 限定 ID A::value_type 有效且表示一个类型（17.8.2）。
- (17.2) — 表达式 declval<A&>().allocate(size_t{}) 在作为未求值操作数时正确构造。

## 26.2.3 容器数据竞争

1 为避免数据竞争（20.5.5.9），实现应将以下函数视为 const：begin, end, rbegin, rend, front, back, data, find, lower_bound, upper_bound, equal_range, at 以及，除关联容器或无序关联容器外，operator[]。

2 尽管有 20.5.5.9 的规定，但当同一容器中不同元素的包含对象内容被并发修改时，实现必须避免数据竞争，vector<bool> 除外。

3 [_注意：_对于大小大于一的 vector<int> x，x[1] = 5 和 *x.begin() = 10 可并发执行而不会发生数据竞争，但 x[0] = 5 和 *x.begin() = 10 并发执行可能导致数据竞争。作为一般规则的例外，对于 vector<bool> y，y[0] = true 可能与 y[1] = true 发生竞争。——_结束注意_]

## 26.2.3 序列容器

1 序列容器将一组相同类型的有限对象组织成严格的线性排列。库提供四种基本序列容器：vector, forward_list, list, 和 deque。此外，array 作为序列容器提供，由于其元素数量固定，仅提供有限的序列操作。库还提供容器适配器，便于从基本序列容器种类（或用户可能定义的其他序列容器种类）构建抽象数据类型，例如栈或队列。

2 序列容器为程序员提供不同的复杂度权衡，并应相应使用。vector 或 array 是应默认使用的序列容器类型。list 或 forward_list

