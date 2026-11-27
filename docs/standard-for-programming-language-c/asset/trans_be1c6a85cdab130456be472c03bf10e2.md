

由构造函数、插入和擦除的规则定义。

6 begin() 返回指向容器中第一个元素的迭代器。end() 返回容器的尾后迭代器值。如果容器为空，则 begin() == end()。

7 在表达式

`i == j`
`i != j`
`i < j`
`i <= j`
`i >= j`
`i > j`
`i - j`

中，i 和 j 表示容器迭代器类型的对象，其中一个或两个都可以替换为指向同一元素的容器 const_iterator 类型的对象，语义不变。

8 除非另有规定，本子句中定义的所有容器均使用分配器（参见 17.5.3.5）获取内存。[Note: 特别是，容器和迭代器不存储对分配元素的引用，除非通过分配器的指针类型，即作为类型 P 或 pointer_traits<P>::template rebind<unspecified> 的对象，其中 P 是 allocator_traits<allocator_type>::pointer。— end note] 这些容器类型的拷贝构造函数通过对被拷贝容器所属的分配器调用 allocator_traits<allocator_type>::select_on_container_copy_construction 来获取分配器。移动构造函数通过从被移动容器所属的分配器进行移动构造来获取分配器。这种分配器的移动构造不得通过异常退出。这些容器类型的所有其他构造函数均接受 const allocator_type& 参数。[Note: 如果构造函数调用使用可选分配器参数的默认值，则分配器类型必须支持值初始化。— end note] 此分配器的副本用于这些构造函数和所有成员函数在每个容器对象的生命周期内或直到分配器被替换为止执行的任何内存分配和元素构造。分配器只能通过赋值或 swap() 来替换。仅当 allocator_traits<allocator_type>::propagate_on_container_copy_assignment::value、allocator_traits<allocator_type>::propagate_on_container_move_assignment::value 或 allocator_traits<allocator_type>::propagate_on_container_swap::value 在相应容器操作的实现中为 true 时，分配器替换才通过拷贝赋值、移动赋值或分配器交换来执行。在本子句中定义的所有容器类型中，成员 get_allocator() 返回用于构造容器的分配器的副本，或者如果该分配器已被替换，则返回最近替换的副本。

9 对于非 array 的标准容器类型的容器 a 和 b，表达式 a.swap(b) 应交换 a 和 b 的值，而不得对单个容器元素调用任何移动、拷贝或交换操作。a 和 b 属于的任何 Compare、Pred 或 Hash 类型的左值应可交换，并应通过按 17.5.3.2 所述调用 swap 来交换。如果 allocator_traits<allocator_type>::propagate_on_container_swap::value 为 true，则 allocator_type 类型的值应可交换，并且 a 和 b 的分配器也应通过按 17.5.3.2 所述调用 swap 来交换。否则，不得交换分配器，除非 a.get_allocator() == b.get_allocator()，否则行为未定义。交换前指向一个容器中元素的每个迭代器在交换后应指向另一个容器中的同一元素。交换前值为 a.end() 的迭代器在交换后是否具有值 b.end() 是未指定的。

10 如果容器的迭代器类型属于双向或随机访问迭代器类别（24.2），则该容器称为可逆容器，并满足表 84 中的附加要求。

### 表 84 — 可逆容器要求

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `X::reverse_iterator` | 值类型为 T 的迭代器类型 | `reverse_iterator<iterator>` | 编译时 |
| `X::const_reverse_iterator` | 值类型为 T 的常量迭代器类型 | `reverse_iterator<const_iterator>` | 编译时 |
| `a.rbegin()` | `reverse_iterator`；常量 a 为 `const_reverse_iterator` | `reverse_iterator(end())` | 常数时间 |
| `a.rend()` | `reverse_iterator`；常量 a 为 `const_reverse_iterator` | `reverse_iterator(begin())` | 常数时间 |
| `a.crbegin()` | `const_reverse_iterator` | `const_cast<X const&>(a).rbegin()` | 常数时间 |
| `a.crend()` | `const_reverse_iterator` | `const_cast<X const&>(a).rend()` | 常数时间 |

11 除非另有规定（参见 23.2.6.1、23.2.7.1、23.3.8.4 和 23.3.11.5），本子句中定义的所有容器类型均满足以下附加要求：
- (11.1) 如果在插入单个元素时 insert() 或 emplace() 函数抛出异常，则该函数没有效果。
- (11.2) 如果 push_back()、push_front()、emplace_back() 或 emplace_front() 函数抛出异常，则该函数没有效果。
- (11.3) 没有 erase()、clear()、pop_back() 或 pop_front() 函数抛出异常。
- (11.4) 返回的迭代器的拷贝构造函数或赋值运算符不抛出异常。
- (11.5) 没有 swap() 函数抛出异常。
- (11.6) 没有 swap() 函数使指向被交换容器元素的任何引用、指针或迭代器失效。[Note: end() 迭代器不指向任何元素，因此可能会失效。— end note]

12 除非另有规定（无论是显式规定还是通过定义其他函数的函数来规定），调用容器成员函数或将容器作为参数传递给库函数，不得使该容器内对象的迭代器失效，也不得更改其值。

13 连续容器是支持随机访问迭代器（24.2.7）且其成员类型 iterator 和 const_iterator 为连续迭代器（24.2.1）的容器。

14 表 85 列出了为某些容器类型提供但不为其他类型提供的操作。提供所列操作的容器应实现表 85 中描述的语义，除非另有说明。

### 表 85 — 可选容器操作

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| a < b | 可转换为 bool | lexicographical_compare( a.begin(), a.end(), b.begin(), b.end() ) | 要求：< 为 T 的值定义。< 是全序关系。 | 线性 |
| a > b | 可转换为 bool | b < a | | 线性 |
| a <= b | 可转换为 bool | !(a > b) | | 线性 |
| a >= b | 可转换为 bool | !(a < b) | | 线性 |

[Note: 算法 lexicographical_compare() 在第 25 章中定义。— end note]

15 本子句和 21.3.2 中定义的除 array 外的所有容器均满足分配器感知容器的附加要求，如表 86 所述。

给定分配器类型 A 和给定容器类型 X，其 value_type 与 T 相同且 allocator_type 与 allocator_traits<A>::rebind_alloc<T> 相同，以及给定类型 A 的左值 m、类型 T* 的指针 p、类型（可能为 const）T 的表达式 v 和类型 T 的右值 rv，定义以下术语。如果 X 不是分配器感知容器，则以下术语定义为如果 A 是 allocator<T> —— 不需要创建分配器对象，且不会实例化用户对 allocator<T> 的特化：
- (15.1) T 可默认插入到 X 中意味着以下表达式格式正确：allocator_traits<A>::construct(m, p)
- (15.2) 如果 X 的元素通过求值表达式 allocator_traits<A>::construct(m, p) 进行初始化，则该元素被默认插入，其中 p 是 X 内为该元素分配的未初始化存储的地址。
- (15.3) T 可移动插入到 X 中意味着以下表达式格式正确：allocator_traits<A>::construct(m, p, rv) 且其求值导致以下后置条件成立：*p 的值与求值前 rv 的值等效。[Note: rv 仍然是有效对象。其状态未指定 — end note]
- (15.4) T 可拷贝插入到 X 中意味着，除了 T 可移动插入到 X 中之外，以下表达式格式正确：allocator_traits<A>::construct(m, p, v) 且其求值导致以下后置条件成立：v 的值不变且等效于 *p。
- (15.5) T 可从 args 原地构造到 X 中，对于零个或多个参数 args，意味着以下表达式格式正确：allocator_traits<A>::construct(m, p, args)
- (15.6) T 可从 X 擦除意味着以下表达式格式正确：allocator_traits<A>::destroy(m, p)

