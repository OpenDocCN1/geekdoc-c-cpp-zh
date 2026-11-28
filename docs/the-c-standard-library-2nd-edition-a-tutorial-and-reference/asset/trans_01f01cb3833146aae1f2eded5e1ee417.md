

## 8.10 分配器支持

- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

`container::container` (const CompFunc& cmpPred, const Allocator* alloc)

- 创建一个新的空容器，使用 cmpPred 作为排序标准，alloc 作为内存模型。
- 排序标准必须定义严格弱序（参见第 7.7 节，第 314 页）。
- 由 set、multiset、map、multimap 提供。

`container::container` (size_type bnum, const Hasher& hasher, const KeyEqual& eqPred, const Allocator* alloc)

- 创建一个新的空容器，至少包含 bnum 个桶，使用 hasher 作为哈希函数，eqPred 用于判定相等值的标准，alloc 作为内存模型。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

`container::container` (initializer-list, const Allocator* alloc)

- 创建一个新容器，使用内存模型 alloc，并由 initializer-list 的元素进行初始化。
- 自 C++11 起可用。
- 由 vector、deque、list、forward list、string 提供。

`container::container` (initializer-list, const CompFunc& cmpPred, const Allocator* alloc)

- 创建一个容器，具有排序标准 cmpPred，使用内存模型 alloc，并由 initializer-list 的元素进行初始化。
- 排序标准必须定义严格弱序（参见第 7.7 节，第 314 页）。
- 自 C++11 起可用。
- 由 set、multiset、map、multimap 提供。

`container::container` (initializer-list, size_type bnum, const Hasher& hasher, const KeyEqual& eqPred, const Allocator* alloc)

- 创建一个容器，至少包含 bnum 个桶，使用 hasher 作为哈希函数，eqPred 用于判定相等值的标准，alloc 作为内存模型，并由 initializer-list 的元素进行初始化。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

`container::container` (const container& c, const Allocator* alloc)
`container::container` (container&& c, const Allocator* alloc)

- 创建一个新容器，使用内存模型 alloc，并用现有容器 c 的复制/移动元素进行初始化。
- 对 c 中的每个元素调用复制/移动构造函数。
- 对于第二种形式，此调用后，*c* 是有效的但具有未指定的值。
- 自 C++11 起可用。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

`container::container` (size_type num, const T& value, const Allocator& alloc)

- 创建一个包含 *num* 个元素并使用内存模型 *alloc* 的容器。
- 元素是 *value* 的副本。
- T 是容器元素的类型。注意，对于字符串，*value* 是按值传递的。
- 由 vector、deque、list、forward list、string 提供。

`container::container` (InputIterator beg, InputIterator end,
                   const Allocator& alloc)

- 创建一个容器，由范围 [*beg,end*) 中的所有元素初始化，并使用内存模型 *alloc*。
- 此函数是成员模板（参见第 3.2 节，第 34 页）。因此，源范围的元素可以是任何可转换为容器元素类型的类型。
- 由 vector、deque、list、forward list、string 提供。

`container::container` (InputIterator beg, InputIterator end,
                   const CompFunc& cmpPred, const Allocator& alloc)

- 创建一个容器，具有排序标准 *cmpPred*，由范围 [*beg,end*) 中的所有元素初始化，并使用内存模型 *alloc*。
- 此函数是成员模板（参见第 3.2 节，第 34 页）。因此，源范围的元素可以是任何可转换为容器元素类型的类型。
- 排序标准必须定义 *严格弱序*（参见第 7.7 节，第 314 页）。
- 由 set、multiset、map、multimap 提供。

`container::container` (InputIterator beg, InputIterator end,
                   size_type bnum, const Hasher& hasher,
                   const KeyEqual& eqPred, const Allocator& alloc)

- 创建一个容器，至少包含 *bnum* 个桶，*hasher* 用作哈希函数，*eqPred* 用作判定相等值的标准，*alloc* 用作内存模型，并由范围 [*beg,end*) 中的所有元素初始化。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

# 第 9 章

## STL 迭代器

本章详细介绍迭代器。内容包括迭代器类别、迭代器特定操作、迭代器适配器和用户定义的迭代器。

## 9.1 迭代器的头文件

所有容器都定义自己的迭代器类型，因此使用容器迭代器不需要特殊的头文件。但是，`<iterator>` 头文件引入了若干特殊迭代器（例如反向迭代器）的定义以及一些辅助迭代器函数。某些实现会为任何容器包含此头文件以定义其反向迭代器类型。然而，这不可移植。因此，当您需要超出普通容器迭代器及其类型的内容时，应包含此头文件。

## 9.2 迭代器类别

迭代器是可以通过从普通指针改编的通用接口遍历序列元素的对象（参见第 6.3 节，第 188 页）。迭代器遵循纯抽象概念：表现得像迭代器的任何东西都是迭代器。然而，迭代器具有不同的能力。这些能力很重要，因为某些算法需要特殊的迭代器能力。例如，排序算法需要能够执行随机访问的迭代器，否则运行时间会很差。出于此原因，迭代器有不同的类别（图 9.1）。这些类别的能力列于表 9.1，并在以下小节中讨论。既能读又能写的迭代器称为可变迭代器（例如，可变前向迭代器）。

### 9.2.1 输出迭代器

输出迭代器只能带写访问向前移动。因此，您只能逐个元素分配新值。您不能使用输出迭代器两次遍历同一范围。事实上，它

![](img/8a9501e41ef5a1a81950dd243b7e272b_462_0.png)

图 9.1. 迭代器类别

| 迭代器类别 | 能力 | 提供者 |
|---|---|---|
| 输出迭代器 | 向前写入 | Ostream, inserter |
| 输入迭代器 | 向前读取一次 | Istream |
| 前向迭代器 | 向前读取 | Forward list, unordered containers |
| 双向迭代器 | 向前和向后读取 | List, set, multiset, map, multimap |
| 随机访问迭代器 | 随机访问读取 | Array, vector, deque, string, C-style array |

表 9.1. 迭代器类别的能力

甚至不能保证在不递增迭代器的情况下两次赋值。目标是以下述方式将值写入“黑洞”：

```
while (...) {
    *pos = ...;    // assign a value
    ++pos;         // advance (prepare for the next assignment)
}
```

表 9.2 列出了输出迭代器的有效操作。运算符 * 的唯一有效用法是在赋值语句的左侧。

输出迭代器不需要比较操作。您无法检查输出迭代器是否有效或“写入”是否成功。您只能写入、写入、再写入值。通常，写入的结束由特定输出迭代器的额外要求定义。

| 表达式 | 效果 |
| :--- | :--- |
| `*iter = val` | 将 `val` 写入迭代器所指位置 |
| `++iter` | 向前移动（返回新位置） |
| `iter++` | 向前移动（返回旧位置） |
| `TYPE(iter)` | 复制迭代器（复制构造函数） |

*表 9.2. 输出迭代器的操作*

通常，迭代器可以读取和写入值。出于此原因，所有读取迭代器可能具有额外的写入能力。在这种情况下，它们称为 *可变* 迭代器。

纯输出迭代器的典型示例是向标准输出（例如屏幕或打印机）写入的迭代器。如果使用两个输出迭代器向屏幕写入，第二个单词跟在第一个后面，而不是覆盖它。插入迭代器是输出迭代器的另一个典型示例。插入迭代器是将值插入容器的迭代器。如果分配一个值，则插入它。如果随后写入第二个值，则不会覆盖第一个值；只是也插入它。插入迭代器在 *第 9.4.2 节，第 454 页* 中讨论。

容器提供的所有 `const_iterators` 及其成员函数 `cbegin()` 和 `cend()` 都不是输出迭代器，因为它们不允许您写入迭代器所指位置。

### 9.2.2 输入迭代器

输入迭代器只能带读访问逐个元素向前移动。因此，它们逐个元素返回值。*表 9.3* 列出了输入迭代器的操作。

| 表达式 | 效果 |
| :--- | :--- |
| `*iter` | 提供对实际元素的读访问 |
| `iter->member` | 提供对实际元素成员的读访问 |
| `++iter` | 向前移动（返回新位置） |
| `iter++` | 向前移动 |
| `iter1 == iter2` | 返回两个迭代器是否相等 |
| `iter1 != iter2` | 返回两个迭代器是否不相等 |
| `TYPE(iter)` | 复制迭代器（复制构造函数） |

*表 9.3. 输入迭代器的操作*

输入迭代器只能读取元素一次。因此，如果复制一个输入迭代器并让原始迭代器和副本向前读取，它们可能遍历不同的值。

所有引用要处理的值的迭代器都具有输入迭代器的能力。然而，通常它们可能具有更多能力。纯输入迭代器的典型示例是从标准输入（通常是键盘）读取的迭代器。同一个值不能读取两次。一旦从输入流读取一个单词，下一次读访问将返回另一个单词。

