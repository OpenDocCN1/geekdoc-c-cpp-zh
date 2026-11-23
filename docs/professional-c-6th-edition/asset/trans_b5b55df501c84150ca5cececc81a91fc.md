

| 成员函数 | 描述 | 最坏情况复杂度 |
|---|---|---|
| 析构函数 | 销毁容器中剩余的任何元素，并释放其堆分配的内存（如果有） | 线性 |
| `iterator begin();`<br>`const_iterator begin() const;` | 返回指向容器中第一个元素的迭代器或 `const` 迭代器 | 常数 |
| `iterator end();`<br>`const_iterator end() const;` | 返回指向容器中最后一个元素之后位置的迭代器或 `const` 迭代器 | 常数 |
| `const_iterator cbegin() const;` | 与 `begin() const` 相同 | 常数 |
| `const_iterator cend() const;` | 与 `end() const` 相同 | 常数 |
| `operator==` | 比较两个容器的比较运算符 | 线性 |
| `void swap(Container&) noexcept;` | 将传递给成员函数的容器的内容与调用该成员函数的对象进行交换 | 常数 |
| `size_type size() const;` | 返回容器中的元素数量 | 常数 |
| `size_type max_size() const;` | 返回容器可以容纳的最大元素数量 | 常数 |
| `bool empty() const;` | 返回容器是否包含任何元素 | 常数 |

如前所述，directed_graph 实现遵循零规则（参见第 9 章）；也就是说，它不需要显式的拷贝/移动构造函数、拷贝/移动赋值运算符或析构函数。

以下代码片段显示了 size()、max_size() 和 empty() 成员函数的声明。与迭代器相关的成员函数 begin()、end()、cbegin() 和 cend() 将在下一节关于编写迭代器的内容中介绍。

```
export template <typename T>
class directed_graph
{
    public:
    [[nodiscard]] size_type size() const noexcept;
    [[nodiscard]] size_type max_size() const noexcept;
    [[nodiscard]] bool empty() const noexcept;
    // Other member functions omitted for brevity.
};
```

这三个成员函数的实现很简单，因为它们可以简单地转发到同名的 m_nodes 容器成员函数。请注意，size_type 是类模板中定义的类型别名之一。由于它是类模板的成员，实现中的此类返回类型必须使用 typename directed_graph<T> 完全限定。

```
template <typename T>
typename directed_graph<T>::size_type directed_graph<T>::size() const noexcept
{
    return m_nodes.size();
}
```

```
template <typename T>
typename directed_graph<T>::size_type directed_graph<T>::max_size() const noexcept
{
    return m_nodes.max_size();
}
```

```
template <typename T>
bool directed_graph<T>::empty() const noexcept
{
    return m_nodes.empty();
}
```

directed_graph 的当前实现具有 operator[]，用于根据索引访问节点。该运算符与 vector 的 operator[] 一样，不执行任何边界检查。传递越界索引可能导致应用程序崩溃。与 vector 一样，directed_graph 可以通过 at() 成员函数进行扩展，该函数执行边界检查，并在传递的索引越界时抛出 std::out_of_range 异常。以下是定义：

```
const_reference at(size_type index) const;
```

实现只是转发到 m_nodes 向量：

```
template <typename T>
typename directed_graph<T>::const_reference directed_graph<T>::at(size_type index) const
{
    return m_nodes.at(index).value();
}
```

## 编写迭代器

最重要的容器要求是迭代器支持。为了与泛型算法协同工作，每个容器都必须提供一种迭代器类型，用于访问容器中的元素。你的迭代器通常应提供重载的 operator++、*、-> 和 ==，以及根据其特定行为可能需要的一些其他操作。只要你的迭代器提供基本的迭代操作，一切都应该没问题。

关于你的迭代器需要做出的第一个决定是它将是哪种类型：前向、双向、随机访问或连续。双向迭代器支持似乎是 directed_graph 迭代器的一个不错选择。这意味着你还必须提供 operator--。另一个选择是为 directed_graph 实现随机访问迭代器，这涉及添加运算符 +、+=、-、-=、<、>、<=、>= 和 []。这可能是练习编写迭代器的一个好练习。有关随机访问迭代器要求的更多详细信息，请参阅第 17 章。

第二个决定是如何对容器中的元素进行排序。directed_graph 是未排序的，因此按排序顺序进行迭代将不高效。符合标准库的容器的重要一点是，从 begin() 到 end() 遍历其元素将每个元素访问一次；仅仅因为它是一个序列，并不意味着它是一个特定的序列。因此，directed_graph 迭代器可以简单地按节点添加到图中的顺序逐个遍历节点。这与 std::unordered_set 的迭代方式相同。

第三个决定是如何在内部表示你的迭代器。表示通常很大程度上取决于容器的内部实现。迭代器的第一个目的是引用容器中的单个元素。在 directed_graph 的情况下，所有节点都存储在 m_nodes 向量中，因此 directed_graph 迭代器可以是对引用相关元素的向量迭代器的包装器。

一旦你选择了实现，就必须决定对结束迭代器使用一致的表示。请回顾，结束迭代器实际上应该是“越过末尾”标记：即对引用容器中最后一个元素的迭代器应用 ++ 后到达的迭代器。directed_graph 迭代器可以使用 m_nodes 向量的结束迭代器作为其结束迭代器。

最后，容器需要同时提供 iterator 和 const_iterator 类型别名。此实现将这两个类型别名都定义为 const_directed_graph_iterator_impl 类模板。原因是图中一旦放入值就无法更改。这遵循与 std::set 相同的原则。

如果你确实需要为自己的数据结构提供单独的 iterator 和 const_iterator 类型，请记住，迭代器必须可转换为 const_iterator。

## const_directed_graph_iterator_impl 类模板

鉴于前一节中做出的决定，是时候定义 const_directed_graph_iterator_impl 类模板了。首先要注意的是，每个 const_directed_graph_iterator_impl 对象都是特定 directed_graph 实例化的迭代器。为了提供这种一对一映射，const_directed_graph_iterator_impl 也必须是一个类模板，其模板类型参数称为 DirectedGraph。

主要问题是如何符合双向迭代器要求。请回顾，任何表现得像迭代器的东西都是迭代器。你的迭代器不需要从另一个类派生才能有资格成为双向迭代器。但是，如果你希望你的迭代器能被泛型算法使用，就必须指定其特性。第 17 章解释说，iterator_traits 是一个类模板，为每种迭代器类型定义五个类型别名：value_type、difference_type、iterator_category、pointer 和 reference。iterator_traits 类模板的默认实现只是直接从迭代器本身获取这五个类型别名。因此，你可以直接为你的迭代器定义这些类型别名。const_directed_graph_iterator_impl 是一个双向迭代器，因此你将 bidirectional_iterator_tag 指定为迭代器类别。其他合法的迭代器类别包括 input_iterator_tag、output_iterator_tag、forward_iterator_tag、random_access_iterator_tag 和 contiguous_iterator_tag。连续迭代器是一种随机访问迭代器，其相邻元素在内存中也是相邻的。对于 const_directed_graph_iterator_impl，元素类型（value_type）是 typedef DirectedGraph::value_type。

