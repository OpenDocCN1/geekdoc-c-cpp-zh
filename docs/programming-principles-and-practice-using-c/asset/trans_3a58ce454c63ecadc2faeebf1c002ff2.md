

## B.4.2 成员类型

容器定义了一组成员类型：

| Member types |
| --- |
| value_type | 元素类型 |
| size_type | 下标、元素计数等的类型 |
| difference_type | 迭代器差值的类型 |
| iterator | 表现得像 value_type* |
| const_iterator | 表现得像 const value_type* |
| reverse_iterator | 表现得像 value_type* |
| const_reverse_iterator | 表现得像 const value_type* |
| reference | value_type& |
| const_reference | const value_type& |
| pointer | 表现得像 value_type* |
| const_pointer | 表现得像 const value_type* |
| key_type | 键的类型（仅关联容器） |
| mapped_type | 映射值的类型（仅关联容器） |
| key_compare | 比较准则的类型（仅关联容器） |
| allocator_type | 内存管理器的类型 |

## B.4.3 构造函数、析构函数和赋值

容器提供多种构造函数和赋值操作。对于名为 C 的容器（例如 vector<double> 或 map<string,int>），我们有：

| Constructors, destructors, and assignment |
| --- |
| C c; | c 是一个空容器。 |
| C(); | 创建一个空容器。 |
| C(n); | 用 n 个具有默认元素值的元素初始化 c（不适用于关联容器）。 |
| C(n,x); | 用 n 个 x 的副本初始化 c（不适用于关联容器）。 |
| C(b,e); | 用来自 [b,e) 的元素初始化 c。 |
| `C c(c2);` | `c 是 c2 的副本。` |
| `~C()` | `销毁一个 C 及其所有元素（通常隐式调用）。` |
| `c1=c2` | `复制赋值；将 c2 的所有元素复制到 c1；赋值后 c1==c2。` |
| `c.assign(n,x)` | `赋值 n 个 x 的副本（不适用于关联容器）。` |
| `c.assign(b,e)` | `从 [b,e) 赋值。` |

请注意，对于某些容器和某些元素类型，构造函数或元素复制可能会抛出异常。

## B.4.4 迭代器

容器可以看作是按容器迭代器定义的顺序或逆序排列的序列。对于关联容器，顺序基于容器的比较准则（默认为 <）：

| Iterators |
|---|
| `p=c.begin()` | `p 指向 c 的第一个元素。` |
| `p=c.end()` | `p 指向 c 最后一个元素之后的位置。` |
| `p=c.rbegin()` | `p 指向 c 逆序序列的第一个元素。` |
| `p=c.rend()` | `p 指向 c 逆序序列最后一个元素之后的位置。` |

## B.4.5 元素访问

某些元素可以直接访问：

| Element access |
|---|
| `c.front()` | `c 第一个元素的引用` |
| `c.back()` | `c 最后一个元素的引用` |
| `c[i]` | `c 第 i 个元素的引用；未检查的访问（不适用于 list）` |
| `c.at(i)` | `c 第 i 个元素的引用；已检查的访问（仅适用于 vector 和 deque）` |

某些实现（尤其是调试版本）总是执行范围检查，但你不能可移植地依赖它来保证正确性，也不能依赖没有检查来保证性能。如果这些问题很重要，请检查你的实现。

## B.4.6 栈和队列操作

标准 vector 和 deque 在其元素序列的末尾（back）提供高效操作。此外，list 和 deque 在其序列的开头（front）提供等效操作：

| Stack and queue operations |
| :--- |
| c.push_back(x) | 将 x 添加到 c 的末尾。 |
| c.pop_back() | 从 c 中删除最后一个元素。 |
| c.push_front(x) | 将 x 添加到第一个元素之前（仅适用于 list 和 deque）。 |
| c.pop_front() | 从 c 中删除第一个元素（仅适用于 list 和 deque）。 |

请注意，push_front() 和 push_back() 将元素复制到容器中。这意味着容器的大小会增加（增加一个）。如果元素类型的复制构造函数可能抛出异常，push 操作可能会失败。

请注意，pop 操作不返回值。如果它们返回值，抛出异常的复制构造函数可能会严重复杂化实现。使用 front() 和 back()（§B.4.5）来访问栈和队列元素。我们在这里没有记录完整的要求集；随意猜测（如果你猜错了，你的编译器通常会告诉你）并查阅更详细的文档。

## B.4.7 列表操作

容器提供列表操作：

| List operations |
| :--- |
| q=c.insert(p,x) | 在 p 之前添加 x。 |
| q=c.insert(p,n,x) | 在 p 之前添加 n 个 x 的副本。 |
| q=c.insert(p,first,last) | 在 p 之前添加来自 [first,last) 的元素。 |
| q=c.erase(p) | 从 c 中删除 p 处的元素。 |
| q=c.erase(first,last) | 擦除 c 的 [first,last)。 |
| c.clear() | 擦除 c 的所有元素。 |

对于 insert() 函数，结果 q 指向最后插入的元素。对于 erase() 函数，q 指向最后删除元素之后的元素。

## B.4.8 大小和容量

大小是容器中的元素数量；容量是容器在分配更多内存之前可以容纳的元素数量：

| Size and capacity |
|---|
| x.c.size() | x 是 c 的元素数量。 |
| c.empty() | c 是否为空？ |
| x.c.max_size() | x 是 c 可能的最大元素数量。 |
| x.c.capacity() | x 是为 c 分配的空间（仅适用于 vector 和 string）。 |
| c.reserve(n) | 为 c 预留 n 个元素的空间（仅适用于 vector 和 string）。 |
| c.resize(n) | 将 c 的大小更改为 n（仅适用于 vector、string、list 和 deque）。 |

当更改大小或容量时，元素可能会移动到新的存储位置。这意味着迭代器（以及指向元素的指针和引用）可能会失效（例如，指向旧的元素位置）。

## B.4.9 其他操作

容器可以复制（参见 §B.4.3）、比较和交换：

| Comparisons and swap |
|---|
| c1==c2 | c1 和 c2 的所有对应元素是否相等？ |
| c1!=c2 | c1 和 c2 的任何对应元素是否不相等？ |
| c1<c2 | c1 是否在字典序上位于 c2 之前？ |
| c1<=c2 | c1 是否在字典序上位于 c2 之前或等于 c2？ |
| c1>c2 | c1 是否在字典序上位于 c2 之后？ |
| c1>=c2 | c1 是否在字典序上位于 c2 之后或等于 c2？ |
| swap(c1,c2) | 交换 c1 和 c2 的元素。 |
| c1.swap(c2) | 交换 c1 和 c2 的元素。 |

使用运算符（例如 <）比较容器时，其元素使用等效的元素运算符（即 <）进行比较。

## B.4.10 关联容器操作

关联容器提供基于键的查找：

| Associative container operations |
|---|
| c[k] | 引用键为 k 的元素（具有唯一键的容器）。 |
| p=c.find(k) | p 指向第一个键为 k 的元素。 |
| p=c.lower_bound(k) | p 指向第一个键为 k 的元素。 |
| p=c.upper_bound(k) | p 指向第一个键大于 k 的元素。 |
| pair(p1,p2)=c.equal_range(k) | [p1,p2) 是键为 k 的元素。 |
| r=c.key_comp() | r 是键比较对象的副本。 |
| r=c.value_comp() | r 是 mapped_value 比较对象的副本。如果未找到键，则返回 c.end()。 |

equal_range 返回的 pair 的第一个迭代器是 lower_bound，第二个是 upper_bound。你可以这样打印 multimap<string,int> 中所有键为 "Marian" 的元素的值：

```
string k = "Marian";
typedef multimap<string,int>::iterator MI;
pair<MI,MI> pp = m.equal_range(k);
if (pp.first!=pp.second)
    cout << "elements with value " << k << " :\n";
else
    cout << "no element with value " << k << ":\n";
for (MI p = pp.first; p!=pp.second; ++p) cout << p->second << "\n";
```

我们也可以使用：

pair<MI,MI> pp = make_pair(m.lower_bound(k),m.upper_bound(k));

但是，执行时间大约会长一倍。equal_range、lower_bound 和 upper_bound 算法也为排序序列提供（§B.5.4）。pair 的定义在 §B.6.3。

## B.5 算法

<algorithm> 中定义了大约 60 个标准算法。它们都作用于由一对迭代器（用于输入）或单个迭代器（用于输出）定义的序列。

当比较等两个序列时，第一个由一对迭代器 [b,e) 表示，第二个由单个迭代器 b2 表示，它被视为包含算法所需足够元素的序列的开始，例如，与第一个序列一样多的元素：[b2:b2+(e-b))。

某些算法，例如 sort，需要随机访问迭代器，而许多算法，例如 find，仅按顺序读取其元素，因此可以使用前向迭代器。

