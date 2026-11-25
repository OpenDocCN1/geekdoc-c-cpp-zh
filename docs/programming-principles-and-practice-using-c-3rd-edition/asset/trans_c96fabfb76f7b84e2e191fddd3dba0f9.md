

从所提供的操作可以看出，无论在哪里可以使用输出迭代器或输入迭代器，都可以使用前向迭代器。双向迭代器也是前向迭代器，随机访问迭代器也是双向迭代器。从图形上看，我们可以这样表示迭代器类别：

![](img/6af7720f6819df1efc73b9c641320024_610_0.png)

请注意，由于迭代器类别不是类，因此这个层次结构不是使用派生实现的类层次结构。有表示这些迭代器类别的概念（§18.1.3）。

对于每个迭代器类别，都有一个对应的范围类别。例如：

```
template< input_iterator In >
    // ill simplified
    In find(In b, In e);
```

```
template< random_access_iterator R >
    ranges::iterator_t<R> find(R r);
```

自然地，由于 R 是 input_range，其迭代器（称为 iterator_t<R>）是 input_iterator。你可能会问，当我们无法指向输入末尾时，如何拥有一个输入范围，但迭代器的概念足够灵活，可以处理“从输入开始到输入结束”的想法（§20.6.4）。

## 20.7.2 输出范围

标准库提供输出迭代器，但不幸的是不提供输出范围。这很遗憾，因为输出范围可以用于捕获范围错误。输出范围就像一个跟踪我们正在向其中写入哪个元素的输出迭代器。考虑这个想法的简单实现：

```
template< ranges::range R >
class Output_range {
    public:
        using value_type = ranges::range_value_t<R>;
        using difference_type = int;

        Output_range(R r) : b{r.begin()}, e{ r.end() }, p{ b } { }

        Output_range& operator++() { check_end(); ++p; return *this; }
        Output_range operator++(int) { check_end(); auto t{ *this }; ++p; return t; }
        value_type& operator*() const { check_end(); return *p; }
    private:
        void check_end() const { if (p == e) throw Overflow(); }
        ranges::iterator_t<R> b;
        ranges::iterator_t<R> e;
        ranges::iterator_t<R> p;
};
```

显然，与使用普通迭代器相比，这有代价，但范围错误也常常会带来代价。

这并非“工业级”或“ISO C++ 标准库质量”，但它实际上适用于多种用途：

```
vector<int> v = {0,1,2,3,4,5};
vector<int> v1(10);
vector<int> v2(5);
ranges::copy(v, Output_range{v1}); // copies v into v1
ranges::copy(v, Output_range{v2}); // throws Range_error
```

STL 是一个可扩展的框架。有时我们必须扩展它才能得到想要的东西。然而，这很少是初学者的任务。

Output_range 实际上是一个跟踪其正在迭代的范围的迭代器，因此我们本可以将其称为 Checked_iterator。

## 练习

- [1] 定义结构体 Item { string name; int id; double value; // ... }，创建 vector<Item> vi，并从文件中填入十个项目。
- [2] 按名称对 vi 进行排序。
- [3] 按 id 对 vi 进行排序。
- [4] 按 value 对 vi 进行排序；按 value 递减顺序打印（即最大值优先）。
- [5] 插入 Item{ "horse shoe",99,12.34} 和 Item{ "Canon S400", 9988,499.95}。
- [6] 从 vi 中删除（erase）两个按名称标识的 Item。
- [7] 从 vi 中删除（erase）两个按 id 标识的 Item。
- [8] 使用 list<Item> 而不是 vector<Item> 重复此练习。

现在尝试使用 map：

- [1] 定义一个名为 msi 的 map<string,int>。
- [2] 向其中插入十个 (name,value) 对，例如 msi["lecture"]=21。
- [3] 以你选择的某种格式将 (name,value) 对输出到 cout。
- [4] 从 msi 中删除 (name,value) 对。
- [5] 编写一个函数，从 cin 读取值对并将其放入 msi。
- [6] 从输入读取十对并将其输入到 msi。
- [7] 将 msi 的元素写入 cout。
- [8] 输出 msi 中（整数）值的总和。
- [9] 定义一个名为 mis 的 map<int,string>。
- [10] 将 msi 中的值输入到 mis；也就是说，如果 msi 有一个元素 ("lecture",21)，则 mis 应该有一个元素 (21,"lecture")。
- [11] 将 mis 的元素输出到 cout。

## 复习

- [1] 什么是容器？
- [2] STL 提供哪些容器？
- [3] 什么是关联容器？至少举三个例子。
- [4] list 是关联容器吗？为什么不是？
- [5] 什么是哈希函数？
- [6] 二叉树的基本有序属性是什么？
- [7] 树（大致）什么时候被称为平衡？
- [8] map 每个元素占用多少空间？
- [9] vector 每个元素占用多少空间？
- [10] 当有（有序）map 可用时，为什么有人会使用 unordered_map？
- [11] 什么是大 O 表示法？
- [12] set 与 map 有何不同？
- [13] multimap 与 map 有何不同？
- [14] 关联容器与其他容器有何不同？
- [15] 为什么数组不是容器？
- [16] 为什么要给代码计时？
- [17] 如何给一段代码计时？
- [18] 结构化绑定何时能澄清代码？何时会使代码变得晦涩？
- [19] STL 提供哪些容器？
- [20] 什么是迭代器类别？
- [21] STL 提供哪几种迭代器？至少提及八种。
- [22] 随机访问迭代器提供而双向迭代器不提供哪些操作？

## 术语

| 关联容器 | map | 关联数组 | 结构化绑定 |
|---|---|---|---|
| 平衡树 | unordered_map | 大 O 表示法 | duration |
| now() | time_point | clock | date |
| set | container | 准容器 | array |
| istream_iterator | ostream_iterator | 范围 | 迭代器类别 |
| 随机访问迭代器 | 输出范围 | 哈希函数 | ranges:: |

## 习题

- 1. 重写 §20.2 中的单词计数程序，使其不区分大小写，并将标点字符视为空白。
- 2. 在 Fruit 示例（§20.5）中，我们将 Fruits 复制到 set 中。如果我们不想复制 Fruits 呢？我们可以使用 set<Fruit*> 代替。然而，要做到这一点，我们必须为该 set 定义一个比较操作。使用 set<Fruit*, Fruit_comparison> 实现 Fruit 示例。讨论两种实现之间的差异。
- 3. 采用 §20.2 中的单词频率示例，并修改它以按频率顺序（而不是按字典顺序）输出其行。示例行应为 3: C++ 而不是 C++: 3。
- 4. 将整数文件读入 vector。测量读取所需时间。使用 chrono（§20.4）。对 vector 进行排序，并测量排序所需时间。你需要一个大文件才能获得任何有用数据。使用 random（§20.4）生成至少包含一百万个整数的文件。
- 5. 将前一个练习中的整数文件读入 set。测量读取和创建 set 所需时间。
- 6. 用 unordered_set 做前一个练习。这个练习和前两个练习的计时是否符合你的预期？
- 7. 用随机字符串文件重复前三个练习。每个字符串应仅包含字母和数字。每个字符串长度应在 4 到 24 个字符之间。
- 8. 将一系列 (name,height) 对读入 map。名称应表示为字符串，身高应表示为 int。按名称按字典顺序输出这些对。每行打印一个 name : height。
- 9. 按身高递减顺序（最高者优先）输出前一个练习中的这些对。
- 10. 从文本文件中读取行并输出唯一行（每行只输出一次）。提示：将行读入 map，仅当该行之前未出现过时才输出。这是 AWK 程序 {a[$0]++}。
- 11. 构建一个包含等义词的 (英语单词, 西班牙语单词) 对的 map。每个单词都是字符串。从文件中读取这些对，并在屏幕上显示。几十对即可。让用户选择按英语字典顺序或西班牙语字典顺序显示单词。
- 12. 重复前一个练习，但处理单词具有多个含义的情况。例如，(sheet,hoja) 和 (leaf,hoja)。提示：multimap。

## 后记

为应用程序的数据选择合适的数据结构是简化代码和最大化性能的关键。关于此问题已有厚书著述。在此，我们关注几种通常是不错选择的容器类型：map、unordered_map、set、array、string，当然还有 vector。事实上，这些容器相对简单，因此紧凑且快速。广泛的参数化使它们极其灵活。它们的设计和实现技术为开发更具体的容器提供了有用的模式。

