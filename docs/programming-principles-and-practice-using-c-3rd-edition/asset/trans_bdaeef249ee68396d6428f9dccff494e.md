

![](img/6af7720f6819df1efc73b9c641320024_602_0.png)

集合有什么用？说来也巧，有很多问题都要求我们记住是否见过某个值。跟踪哪些水果可用（与价格无关）是一个例子；构建字典是另一个。略有不同的用法是拥有一组“记录”；也就是说，元素是可能包含“大量”信息的对象——我们只需使用一个成员作为键。例如：

```
struct Fruit {
 string name;
 int count;
 double unit_price;
 Date last_sale_date;
};
```

```
struct Fruit_order {
 bool operator()(const Fruit& a, const Fruit& b) const
 {
 return a.name<b.name;
 }
 };
```

```
set<Fruit, Fruit_order> inventory; // use Fruit_order(x,y) to compare Fruits
```

再次，我们看到使用函数对象（§21.2）可以显著增加STL组件有用的问题范围。

由于set没有值类型，它也不支持下标访问（operator[]）。我们必须改用“列表操作”，例如insert()和erase()。不幸的是，map和set也不支持push_back()——原因显而易见：决定新值插入位置的是set，而不是程序员。请改用insert()。例如：

```
inventory.insert(Fruit("quince", 5));
inventory.insert(Fruit("apple", 200, 0.37));
```

set相对于map的一个优势是，你可以直接使用迭代器获得的值：解引用运算符返回元素类型的值：

```
for (auto p = inventory.begin(); p!=inventory.end(); ++p)
 cout << *p << '\n';
```

当然，前提是你已为Fruit定义了<<。或者我们也可以等价地写成：

```
for (const auto& x : inventory)
 cout << x << '\n';
```

## 20.6 容器概览

STL提供了相当多的容器：

| 容器 | 描述 |
| --- | --- |
| vector | 连续分配的元素序列；将其用作默认容器 |
| list | 双向链表；当需要在不移动现有元素的情况下插入和删除元素时使用 |
| forward_list | 单向链表；用于大部分为空的列表 |
| deque | 列表和vector的混合体；在对算法和机器架构具有专家级知识之前不要使用 |
| map | 平衡有序树；当需要按值访问元素时使用（§20.2） |
| multimap | 平衡有序树，其中键可以有多个副本；当需要按值访问元素时使用 |
| unordered_map | 哈希表；map的优化版本；当需要高性能且能设计良好哈希函数时用于大型映射（§20.3） |
| unordered_multimap | 哈希表，其中键可以有多个副本；multimap的优化版本；当需要高性能且能设计良好哈希函数时用于大型映射 |
| set | 平衡有序树；当需要跟踪单个值时使用（§20.5） |
| multiset | 平衡有序树，其中键可以有多个副本；当需要跟踪单个值时使用 |
| unordered_set | 类似于unordered_map，但只有值，没有（键，值）对 |
| unordered_multiset | 类似于unordered_multimap，但只有值，没有（键，值）对 |

你可以在书籍和在线文档中查阅关于这些容器及其用途的大量额外信息。

你觉得被欺骗了吗？你觉得我们应该向你解释关于容器及其用途的一切吗？这根本不可能。标准设施太多，有用的技术太多，有用的库太多，你无法一次性全部吸收。编程是一个太过丰富的领域，没有人能了解所有设施和技术——它也可以是一门高尚的艺术。作为程序员，你必须养成在需要时主动查找关于语言设施、库和技术的新信息的习惯。编程是一个动态且快速发展的领域，因此仅仅满足于你已知和熟悉的东西，就是落后的配方。“查一下”是许多问题的完全合理的答案，随着你的技能增长和成熟，它将越来越经常成为答案。

另一方面，你会发现，一旦你理解了vector、list、map以及第21章介绍的标准算法，你就会发现其他STL和STL风格的容器很容易使用。你还会发现，你具备理解非STL容器及使用它们的代码的基本知识。

什么是容器？你可以在上述所有来源中找到STL容器的定义。这里我们只给出一个非正式的定义。STL容器

- 拥有一个元素序列 [begin();end())。
- 提供复制所有元素的复制操作。
- 提供移动所有元素的移动操作。
- 将其元素类型命名为 value_type。
- 拥有名为 iterator 和 const_iterator 的迭代器类型。迭代器提供 *、++（前缀和后缀）、== 和 !=，并具有适当的语义。list 的迭代器还提供 — 用于在序列中向后移动；这称为双向迭代器。vector 的迭代器还提供 — [、+ 和 –，并称为随机访问迭代器（§20.7.1）。
- 提供 insert() 和 erase()、front() 和 back()、push_back() 和 pop_back()、size()、swap() 等；vector 和 map 还提供下标访问（例如 operator []）。
- 提供比较运算符（==、<=、<、> 和 >=）来比较元素。容器对 <、<=、> 和 >= 使用字典序；也就是说，它们按顺序从第一个元素开始比较其元素。

forward_list 是一个仅提供正向迭代器而不提供更多功能的容器示例。也就是说，我们可以从头到尾遍历 forward_list，但不能反向遍历。

![](img/6af7720f6819df1efc73b9c641320024_604_0.png)

例如：

```
forward_list<double> lst = {0.0,1.1,2.2,3.3};
for (auto p = lst.begin(); p!=lst.end(); ++p) // OK (but verbose)
    cout << *p << '\n';
for (auto p = lst.end(); p!=lst.begin(); --p) // error: can't go backwards (no --)
    cout << *p << '\n';
for (const int x : lst) // OK
    cout << x << '\n';
size_t sz = lst.size(); // error: a forward_list doesn't have size()
int sz = 0;
for (auto p = lst.begin(); p!=lst.end(); ++p) // OK
    ++sz;
```

为什么没有 size()？由于不存储大小，forward_list 可以表示为指向其第一个节点（如果有的话）的单个指针。这种最小大小很重要，因为 forward_list 的常见用例是需要成千上万个通常为空的容器。如果你想知道 forward_list 的元素数量，只需计数即可。

请注意，在示例中我们遍历了 lst 三次。输入迭代器和正向迭代器的区别在于，你可以使用正向迭代器反复遍历序列。

### 20.6.1 几乎容器

某些数据类型提供了标准容器所需的大部分功能，但并非全部。我们有时将这些称为“几乎容器”。其中最有趣的有：

| T[N] | 内置数组；没有 size() 或其他成员函数；当有选择时，优先使用 vector、string 或 array 等容器，而非内置数组。 |
| --- | --- |
| array | 固定大小的数组，不受大多数与内置数组相关问题的影响（§20.6.2）。 |
| string | 仅保存字符，但提供有用于文本操作的操作，例如连接（+ 和 +=）；优先使用标准 string 而非其他字符串。 |
| valarray | 带有数学向量操作的数值向量，但有许多限制以鼓励高性能实现；仅在进行大量向量运算时使用。 |

此外，许多人和许多组织已经生产出符合标准容器要求，或几乎符合的容器。

如果不确定，请使用 vector。除非你有充分的理由不使用，否则请使用 vector。

### 20.6.2 array

我们反复指出了内置数组的弱点：它们会在稍有诱因下隐式转换为指针，不能使用赋值进行复制，不知道自己的大小，等等（§16.1）。我们也指出了它们的主要优势；它们几乎完美地模拟物理内存。为了兼得两者之长，标准库提供了 array<T,N>，它“知道”自己的大小是 N（§16.4.2）。例如，我们可以编写 §19.3.2 中 high() 示例的 array 版本：

```
void f()
{
    array<double,6> arr = { 0.0, 1.1, 3.3, 5.5, 2.2, 4.4 };
    auto p = high(arr.begin(), arr.end());
    cout << "the highest value was " << *p << '\n';
}
```

请注意，我们在编写 high() 时并未考虑 array。能够对数组使用 high() 只是同时遵循两者标准约定的简单结果。

在序列中查找最大元素是常见需求，因此标准库提供了一个版本。我们甚至可以说：

```
auto p = ranges::max_element(arr); // p is an iterator to the highest value element in arr
```

鉴于 array<T,N> 知道其元素数量，我们可以（并且确实）提供赋值、==、!= 等，就像 vector 一样。

