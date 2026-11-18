
reference top() { return c.back(); }
const_reference top() const { return c.back(); }
void push(const value_type& x) { c.push_back(x); }
void push(value_type&& x) { c.push_back(std::move(x)); }
template <class... Args> void emplace(Args&&... args) { c.emplace_back(std::forward<Args>(args)...); }
void pop() { c.pop_back(); }
void swap(stack& s) noexcept(noexcept(swap(c, s.c))) { using std::swap; swap(c, s.c); }
};

template <class T, class Container>
bool operator==(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator!=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Allocator>
void swap(stack<T, Allocator>& x, stack<T, Allocator>& y);
template <class T, class Container, class Alloc>
struct uses_allocator<stack<T, Container>, Alloc>
: uses_allocator<Container, Alloc>::type {};

### 23.6.5.3 stack 构造函数 [stack.cons]

- explicit stack(const Container& cont);

  1 效果：用 cont 初始化 c。

- explicit stack(Container&& cont = Container());

  2 效果：用 std::move(cont) 初始化 c。

### 23.6.5.4 带分配器的 stack 构造函数 [stack.cons.alloc]

- 1 如果 uses_allocator<container_type, Alloc>::value 为 false，本小节中的构造函数不参与重载决议。

```
template <class Alloc>
explicit stack(const Alloc& a);
```

- 2 效果：用 a 初始化 c。

```
template <class Alloc>
stack(const container_type& cont, const Alloc& a);
```

- 3 效果：将 cont 作为第一个参数、a 作为第二个参数来初始化 c。

```
template <class Alloc>
stack(container_type&& cont, const Alloc& a);
```

- 4 效果：将 std::move(cont) 作为第一个参数、a 作为第二个参数来初始化 c。

```
template <class Alloc>
stack(const stack& s, const Alloc& a);
```

- 5 效果：将 s.c 作为第一个参数、a 作为第二个参数来初始化 c。

```
template <class Alloc>
stack(stack&& s, const Alloc& a);
```

- 6 效果：将 std::move(s.c) 作为第一个参数、a 作为第二个参数来初始化 c。

### 23.6.5.5 stack 运算符 [stack.ops]

```
template <class T, class Container>
bool operator==(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 1 返回：x.c == y.c。

```
template <class T, class Container>
bool operator!=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 2 返回：x.c != y.c。

```
template <class T, class Container>
bool operator<(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 3 返回：x.c < y.c。

```
template <class T, class Container>
bool operator<=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 4 返回：x.c <= y.c。

```
template <class T, class Container>
bool operator>(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 5 返回：x.c > y.c。

```
template <class T, class Container>
bool operator>=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 6 返回：x.c >= y.c。

### 23.6.5.6 stack 专用算法 [stack.special]

```
template <class T, class Container>
void swap(stack<T, Container>& x, stack<T, Container>& y) noexcept(noexcept(x.swap(y)));
```

- 1 效果：x.swap(y)。

## 24 迭代器库 [iterators]

### 24.1 总则 [iterators.general]

1 本章描述了 C++ 程序可用于对容器（第 23 章）、流（27.7）和流缓冲区（27.6）执行迭代的组件。

2 以下小节描述了迭代器要求，以及迭代器原语、预定义迭代器和流迭代器的组件，如表 104 所总结。

表 104 — 迭代器库摘要

| 小节 | 头文件 |
| :--- | :--- |
| 24.2 要求 | |
| 24.4 迭代器原语 | `<iterator>` |
| 24.5 预定义迭代器 | |
| 24.6 流迭代器 | |

### 24.2 迭代器要求 [iterator.requirements]

#### 24.2.1 总则 [iterator.requirements.general]

1 迭代器是指针的一种推广，它允许 C++ 程序以统一的方式处理不同的数据结构（容器）。为了能够构建在不同类型数据结构上正确且高效工作的模板算法，该库形式化了不仅包括迭代器的接口，还包括其语义和复杂性假设。所有输入迭代器 `i` 都支持表达式 `*i`，其结果为某种对象类型 `T` 的值，称为迭代器的 _值类型_。所有输出迭代器都支持表达式 `*i = o`，其中 `o` 是某种类型的值，该类型属于可写入到特定迭代器类型 `i` 的类型集合，即 _可写入_ 类型。对于所有使得表达式 `(*i).m` 定义良好的迭代器 `i`，都支持表达式 `i->m`，其语义与 `(*i).m` 相同。对于每个定义了相等性的迭代器类型 `X`，都存在一个相应的有符号整数类型，称为迭代器的 _差类型_。

2 由于迭代器是指针的抽象，其语义是 C++ 中指针语义的大部分推广。这确保了每个接受迭代器的函数模板也能与普通指针一起使用。本国际标准根据定义在其上的操作定义了五类迭代器：_输入迭代器_、_输出迭代器_、_前向迭代器_、_双向迭代器_ 和 _随机访问迭代器_，如表 105 所示。

表 105 — 迭代器类别之间的关系

| 随机访问 → 双向 → 前向 → 输入 → 输出 |
| :--- |

3 前向迭代器满足输入迭代器的所有要求，并在需要输入迭代器的地方可用；双向迭代器也满足前向迭代器的所有要求，并在需要前向迭代器的地方可用；随机访问迭代器也满足双向迭代器的所有要求，并在需要双向迭代器的地方可用。

进一步满足输出迭代器要求的迭代器称为 *可变迭代器*。不可变迭代器称为 *常量迭代器*。

正如指向数组的普通指针保证存在指向数组最后一个元素之后的指针值一样，对于任何迭代器类型，都存在指向相应序列最后一个元素之后的迭代器值。这些值称为 *尾后* 值。对于迭代器 `i`，若表达式 `*i` 已定义，则其值称为 *可解引用*。库从不假设尾后值是可解引用的。迭代器还可以具有与任何序列不关联的奇异值。[*示例：* 对于未初始化指针 `x` 的声明（如 `int* x;`），`x` 必须始终被视为具有指针的奇异值。—— *示例结束*] 大多数表达式在奇异值上的结果都是未定义的；唯一的例外是销毁持有奇异值的迭代器、将非奇异值赋给持有奇异值的迭代器，以及对于满足 `DefaultConstructible` 要求的迭代器，使用值初始化的迭代器作为复制或移动操作的源。[*注意：* 此保证不适用于默认初始化，尽管这种区别仅对具有平凡默认构造函数的类型（如指针或持有指针的聚合体）有意义。—— *注意结束*] 在这些情况下，奇异值会像任何其他值一样被覆盖。可解引用的值始终是非奇异的。

如果存在有限次应用表达式 `++i` 使得 `i == j`，则称迭代器 `j` 可从迭代器 `i` *可达*。如果 `j` 可从 `i` 达到，则它们引用同一序列的元素。

库中大多数对数据结构操作的算法模板都使用范围作为接口。范围是一对指定计算起始和结束的迭代器。范围 `[i,i)` 是空范围；一般而言，范围 `[i,j)` 指向数据结构中从 `i` 所指元素开始、直到但不包括 `j` 所指元素的元素。范围 `[i,j)` 有效的充要条件是 `j` 可从 `i` 达到。库函数在无效范围上的应用结果是未定义的。

所有迭代器类别仅要求给定类别可在常数时间（摊还）内实现的函数。因此，迭代器要求表中没有复杂性列。

销毁迭代器可能会使先前从该迭代器获得的指针和引用失效。

*无效迭代器* 是可能是奇异的迭代器。267

在以下各节中，`a` 和 `b` 表示类型 `X` 或 `const X` 的值，`difference_type` 和 `reference` 分别指代类型 `iterator_traits<X>::difference_type` 和 `iterator_traits<X>::reference`，`n` 表示 `difference_type` 的值，`u`、`tmp` 和 `m` 表示标识符，`r` 表示 `X&` 的值，`t` 表示类型 `T` 的值，`o` 表示可写入输出迭代器的某种类型的值。[*注意：* 对于迭代器类型 `X` 必须存在 `iterator_traits<X>` 的一个实例化（24.4.1）。—— *注意结束*]

#### 24.2.2 迭代器 [iterator.iterators]

*迭代器* 要求构成了迭代器概念分类学的基础；每个迭代器都满足 *迭代器* 要求。这一组要求指定了对迭代器进行解引用和递增的操作。大多数算法还需要额外的操作来读取（24.2.3）或写入（24.2.4）值，或提供更丰富的迭代器移动集合（24.2.5、24.2.6、24.2.7）。

- 类型 `X` 满足 *迭代器* 要求，当且仅当：
  - `X` 满足 `CopyConstructible`、`CopyAssignable` 和 `Destructible` 要求（17.6.3.1），且类型 `X` 的左值可交换（17.6.3.2），并且
  - 表 106 中的表达式有效并具有指示的语义。

267) 此定义也适用于指针，因为指针是迭代器。对已失效的迭代器进行解引用的效果是未定义的。
