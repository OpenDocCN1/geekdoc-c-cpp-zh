

如果你也想打印 `std::array`，可以提供第三个重载，但函数参数类型应该是什么？对于 `std::array`，你需要将类型和数组中的元素数量指定为模板参数。你看，这变得复杂了。

std::span 定义于 <span>，在此处派上用场，因为它允许你编写一个可与向量、C 风格数组以及任意大小的 std::array 协同工作的单个函数。以下是使用 span 实现的 print() 单一实现：

```cpp
void print(span<int> values)
{
    for (const auto& value : values) { print(" ", value); }
    print("\n");
}
```

请注意，正如第 2 章中的 string_view 一样，span 的拷贝开销很小；它基本上只包含指向序列中第一个元素的指针和元素数量。span 永远不会拷贝数据！因此，它通常按值传递。

创建 span 有多个构造函数。例如，可以创建一个包含给定向量、std::array 或 C 风格数组中所有元素的 span。也可以通过传递第一个元素的地址以及希望包含在 span 中的元素数量，来创建仅包含容器一部分的 span。

可以使用 subspan() 成员函数从现有 span 创建子视图。其第一个参数是 span 中的偏移量，第二个参数是要包含在子视图中的元素数量。还有两个名为 first() 和 last() 的额外成员函数，分别返回包含前 n 个元素或后 n 个元素的 span 子视图。

span 拥有一些与 vector 相似的成员函数，包括 begin()、end()、rbegin()、rend()、front()、back()、operator[]、data()、size() 和 empty()。

以下代码片段演示了调用 print(span) 函数的几种方式：

```cpp
vector v { 11, 22, 33, 44, 55, 66 };
// Pass the whole vector, implicitly converted to a span.
print(v);
// Pass an explicitly created span.
span mySpan { v };
print(mySpan);
// Create a subview and pass that.
span subspan { mySpan.subspan(2, 3) };
print(subspan);
// Pass a subview created in-line.
print({ v.data() + 2, 3 });

// Pass an std::array.
array<int, 5> arr { 4, 4, 3, 2, 1 };
print(arr);
print({ arr.data() + 2, 3 });

// Pass a C-style array.
int carr[] { 9, 8, 7, 6, 5 };
print(carr); // The entire C-style array.
print({ carr + 2, 3 }); // A subview of the C-style array.
```

输出如下：

```
11 22 33 44 55 66
11 22 33 44 55 66
33 44 55
33 44 55
5 4 3 2 1
3 2 1
9 8 7 6 5
7 6 5
```

与提供字符串只读视图的 string_view 不同，span 可以对底层元素提供读写访问。请记住，span 只包含指向序列中第一个元素的指针和元素数量；也就是说，span 永远不会拷贝数据！因此，修改 span 中的元素实际上会修改底层序列中的元素。如果不希望这样，可以创建 const 元素的 span。例如，print() 函数没有理由修改给定 span 中的任何元素。我们可以按以下方式防止此类修改：

```cpp
void print(span<const int> values)
{
    for (const auto& value : values) { print("{} ", value); }
    println("{}");
}
```

> 注意 编写接受 const vector<T>& 的函数时，考虑改为接受 span<const T>，以便该函数可以处理来自向量、数组、C 风格数组等的数据序列的视图和子视图。如果函数接受 vector<T>&，请考虑接受 span<T>，除非该函数需要向向量添加或删除元素。

## mdspan

std::mdspan 定义于 <mdspan>，与 std::span 类似，但允许你在连续数据序列上创建多维视图。与 span 一样，mdspan 不拥有数据，因此拷贝开销很小。mdspan 有四个模板类型参数：

- ElementType：底层元素的类型。
- Extents：维度的数量及其大小，是 std::extents 的一个特化。
- LayoutPolicy：指定如何将多维索引转换为底层连续数据序列中一维索引的策略。你可以实现所需的任何布局策略，例如分块布局、希尔伯特曲线等。以下标准策略可用：
  - layout_right：行主序多维数组布局，其中最右侧维度的步幅为 1。这是默认策略。
  - layout_left：列主序多维数组布局，其中最左侧维度的步幅为 1。
  - layout_stride：具有用户定义步幅的布局映射。
- AccessorPolicy：指定如何将底层连续数据序列中的一维索引转换为该位置实际元素引用的策略。默认值为 std::default_accessor。

有许多可用的构造函数。其中一个构造函数接受指向连续数据序列的指针作为第一个参数，后跟一个或多个维度范围。作为构造函数参数传递的此类范围称为 *动态范围*。可以使用多维 operator[] 访问数据。`size()` 成员函数返回 `mdspan` 中的元素数量，如果 `mdspan` 为空，则 `empty()` 返回 true。可以使用 `stride(n)` 成员函数查询维度 n 的步幅。可以使用 `extents()` 成员函数查询维度的大小。它返回一个 `std::extents` 实例，你可以在其上调用 `extent(n)` 来查询维度 n 的大小。以下是一个示例：

```cpp
template <typename T> void print2Dmdspan(const T& mdSpan)
{
    for (size_t i { 0 }; i < mdSpan.extents().extent(0); ++i) {
        for (size_t j { 0 }; j < mdSpan.extents().extent(1); ++j) {
            print("{} ", mdSpan[i, j]);
        }
        println("");
    }
}
```

```cpp
int main()
{
    vector data { 1, 2, 3, 4, 5, 6, 7, 8 };
    // View data as a 2D array of 2 rows with 4 integers each,
    // using the default row-major layout policy.
    mdspan mddata2 { data.data(), 2, 4 };
    print2Dmdspan(mddata2);
}
```

输出如下：

```
1 2 3 4
5 6 7 8
```

此代码使用默认的行主序布局策略。以下代码片段改用列主序布局策略。因为布局策略是第三个模板类型参数，你也必须指定第一个和第二个模板参数。代码不再将每个维度的大小作为参数传递给构造函数，而是将 `std::extents` 作为第二个模板类型参数传递：

```cpp
mdspan<int, extents<int, 2, 4>, layout_left> data2D { data.data() };
```

现在的输出如下：

```
1 3 5 7
2 4 6 8
```

此 mdspan 定义将所有维度的范围指定为编译时常量，即静态范围。也可以组合静态范围和动态范围。以下示例将第一个维度指定为编译时常量，将第二个维度指定为动态范围。然后，你必须将所有动态范围的大小作为参数传递给构造函数。

```cpp
mdspan<int, extents<int, 2, dynamic_extent>> data2D { data.data(), 4 };
```

输出再次如下：

```
1 2 3 4
5 6 7 8
```

## 容器适配器

除了标准顺序容器外，标准库还提供三个容器适配器：queue、priority_queue 和 stack。每个适配器都是围绕某个顺序容器的包装器。它们允许你更换底层容器，而无需修改其余代码。适配器的目的是简化接口，仅提供适用于栈、队列或优先队列抽象的功能。这些适配器不提供对底层容器的访问，因此是第 4 章“设计专业 C++ 程序”中解释的数据隐藏原则的完美示例。例如，适配器不提供同时擦除多个元素的功能，也不提供迭代器。后者意味着你无法将它们与基于范围的 for 循环或第 20 章讨论的任何标准迭代器算法一起使用。但是，从 C++23 开始，std::format() 和 print() 函数确实支持格式化和打印这些容器适配器的内容。

### queue

queue 容器适配器定义于 <queue>，提供标准的先进先出语义。像往常一样，它被编写为类模板，如下所示：

```cpp
template <typename T, typename Container = deque<T>> class queue;
```

T 模板参数指定你打算在队列中存储的类型。第二个模板参数允许你指定队列适配的底层容器。但是，队列要求顺序容器同时支持 push_back() 和 pop_front()，因此你只有两个内置选择：deque 和 list。对于大多数用途，你可以直接使用默认的 deque。

### queue 操作

队列接口极其简单：只有九个成员函数、一组构造函数和比较运算符。C++23 中的新增内容是一个接受迭代器对 [begin, end) 的构造函数，它构造一个包含给定迭代器范围中元素的队列。push() 和 emplace() 成员函数向队列尾部添加新元素，而 pop() 移除队列头部的元素。C++23 添加了 push_range() 以向队列添加一系列元素。你可以使用 front() 和 back() 分别检索第一个和最后一个元素的引用，而无需移除它们。像往常一样，在 const 对象上调用时，front() 和 back() 返回

