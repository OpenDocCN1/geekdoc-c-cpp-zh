

## 扩展标准库

标准库包含许多可在应用程序中使用的有用容器、算法和迭代器。然而，任何库都不可能包含所有潜在客户端可能需要的所有实用工具。因此，最好的库是可扩展的：它们允许客户端调整和扩展基本功能，以获得所需的精确功能。标准库本质上是可扩展的，因为其基本结构将数据与操作数据的算法分离开来。您可以通过提供符合标准库指南的迭代器来编写可与标准库算法协同工作的自定义容器。同样，您可以编写可与标准容器的迭代器协同工作的自定义算法。请注意，不允许将自定义容器和算法放入 std 命名空间。

## 为何扩展标准库？

如果您在 C++ 中编写算法或容器，可以选择遵循标准库约定，也可以不遵循。对于简单的容器和算法，遵循标准库要求可能不值得额外付出努力。然而，对于您打算重用的实质性代码，这份努力是有回报的。首先，其他 C++ 程序员更容易理解代码，因为您遵循了既定的接口指南。其次，您可以将容器或算法与标准库的其他部分（算法或容器）一起使用，而无需提供特殊的 hack 或适配器。最后，这将迫使您采用开发健壮代码所需的必要严谨性。

## 编写标准库算法

第 18 章介绍了标准库的一组有用算法，但您不可避免地会在程序中遇到需要新算法的情况。发生这种情况时，编写可与标准库迭代器协同工作的自定义算法通常并不困难，就像标准算法一样。

```
find_all()
```

假设您想在给定范围内查找所有匹配谓词的元素。find() 和 find_if() 算法是最可能的候选者，但每个算法仅返回指向一个元素的迭代器。您可以使用 copy_if() 查找匹配给定谓词的所有元素，但它会用找到元素的副本填充输出。如果您想避免副本，可以将 copy_if() 与 back_insert_iterator 配合用于 vector<reference_wrapper<T>>，但这不会为您提供找到元素的位置。事实上，没有标准算法可以获取所有匹配谓词的元素的迭代器。但是，您可以编写名为 find_all() 的此功能的自定义版本。

第一项任务是定义函数原型。您可以遵循 copy_if() 确立的模型，即一个带有三个模板类型参数的函数模板：输入迭代器类型、输出迭代器类型和谓词类型。函数的参数是输入序列的起始迭代器和结束迭代器、输出序列的起始迭代器以及一个谓词对象。与 copy_if() 类似，该算法返回输出序列中的一个迭代器，该迭代器指向输出序列中最后一个存储元素之后的位置。以下是原型：

```
template <typename InputIterator, typename OutputIterator, typename Predicate>
OutputIterator find_all(InputIterator first, InputIterator last,
OutputIterator dest, Predicate pred)
```

另一种选择是省略输出迭代器，并返回输入序列中的一个迭代器，该迭代器遍历输入序列中的所有匹配元素。这将要求您编写自己的迭代器类，本章后面将对此进行讨论。

下一项任务是编写实现。find_all() 算法遍历输入序列中的所有元素，对每个元素调用谓词，并将匹配元素的迭代器存储在输出序列中。以下是实现：

```
template <typename InputIterator, typename OutputIterator, typename Predicate>
OutputIterator find_all(InputIterator first, InputIterator last,
OutputIterator dest, Predicate pred)
{
    while (first != last) {
        if (pred(*first)) {
            *dest = first;
            ++dest;
        }
        ++first;
    }
    return dest;
}
```

与 copy_if() 类似，该算法仅覆盖输出序列中的现有元素，因此请确保输出序列足够大以容纳结果，或使用 back_insert_iterator 之类的迭代器适配器，如以下代码所示。找到所有匹配元素后，代码会计算找到的元素数量，即 matches 中的迭代器数量。然后，它遍历结果并打印每个元素。

```
vector<int> vec{ 3, 4, 5, 4, 5, 6, 5, 8 };
vector< vector<int>::iterator > matches;
find_all(begin(vec), end(vec), back_inserter(matches),
         [](int i){ return i == 5; });
cout << "Found " << matches.size() << " matching elements: " << endl;
for (const auto& it : matches) {
    cout << *it << " at position " << (it - cbegin(vec)) << endl;
}
```

输出如下：

```
Found 3 matching elements:
5 at position 2
5 at position 4
5 at position 6
```

## 迭代器特性

某些算法实现需要关于其迭代器的附加信息。例如，它们可能需要知道迭代器所指元素的类型，以便存储临时值，或者它们可能想知道迭代器是双向迭代器还是随机访问迭代器。

C++ 提供了一个名为 iterator_traits 的类模板，允许您查找此信息。您使用感兴趣的迭代器类型实例化 iterator_traits 类模板，并访问五个类型别名之一：value_type、difference_type、iterator_category、pointer 或 reference。例如，以下函数模板声明了一个临时变量，其类型为 IteratorType 类型迭代器所指的类型。请注意在 iterator_traits 行前使用 typename 关键字。每当您访问基于一个或多个模板参数的类型时，都必须显式指定 typename。在此示例中，模板参数 IteratorType 用于访问 value_type 类型。

```
#include <iterator>

template <typename IteratorType>
void iteratorTraitsTest(IteratorType it)
{
    typename std::iterator_traits<IteratorType>::value_type temp;
    temp = *it;
    cout << temp << endl;
}
```

可以使用以下代码测试此函数：

```
vector<int> v( 5 );
iteratorTraitsTest( v.begin() );
```

使用此代码，iteratorTraitsTest() 中的变量 temp 的类型为 int。输出为 5。

在此示例中，可以使用 auto 关键字来简化代码，但这不会向您展示如何使用 iterator_traits。

## 编写标准库容器

C++ 标准包含一份要求列表，任何容器都必须满足这些要求才能有资格成为标准库容器。

此外，如果您希望容器是顺序容器（如 vector）、有序关联容器（如 map）或无序关联容器（如 unordered_map），则必须符合补充要求。

编写新容器时，我的建议是先编写基本容器，遵循标准库的一般规则（例如将其设为类模板），但暂时不必过分担心标准库符合性的具体细节。开发基本实现后，您可以添加迭代器和方法，使其能够与标准库框架协同工作。本章采用这种方法来开发一个哈希映射。

> 警告 建议使用标准 C++ 无序关联容器，也称为哈希表，而不是实现自己的容器。这些无序关联容器在第 17 章中有说明，分别称为 unordered_map、unordered_multimap、unordered_set 和 unordered_multiset。本章中的 hash_map 仅用于演示编写标准库容器。

## 基本哈希映射

C++11 添加了对哈希表的支持，在第 17 章中有讨论。然而，C++11 之前不包括哈希表。与提供对数插入、查找和删除时间的标准库 map 和 set 不同，哈希表在平均情况下提供常数时间插入、删除和查找，最坏情况下为线性时间。哈希表不按排序顺序存储元素，而是将每个元素哈希或映射到特定的桶中。只要存储的元素数量不显著多于桶的数量，并且哈希函数在桶之间均匀分布元素，插入、删除和查找操作都以常数时间运行。

> 注意 本节假设您熟悉哈希数据结构。如果您不熟悉，请参阅第 17 章，其中包含关于哈希表的讨论，或附录 B 中列出的标准数据结构教材之一。

本节实现了一个简单但功能完整的 hash_map。与 map 类似，hash_map 存储键/值对。事实上，它提供的操作与 map 提供的几乎相同，但性能特征不同。

此 hash_map 实现使用链式哈希（也称为开放哈希），并不试图提供诸如 rehashing 之类的高级功能。第 17 章在无序关联容器部分解释了链式哈希的概念。

## 哈希函数

编写 hash_map 时的首要选择是如何处理哈希函数。回顾那句格言：良好的抽象使简单情况变得简单，使困难情况成为可能，一个良好的 hash_map 接口允许客户端指定自己的哈希函数和桶数量，以便为其特定工作负载自定义哈希行为。另一方面，没有意愿或能力编写良好哈希函数并选择桶数量的客户端，仍然应该能够在不这样做的情况下使用该容器。一种解决方案是允许客户端在 hash_map 构造函数中提供哈希函数和桶数量，但也提供默认值。在此实现中，哈希函数是一个简单的函数对象，仅包含一个函数调用运算符。该函数对象基于其哈希的键类型进行模板化，以支持模板化的 hash_map 容器。可以使用模板特化为某些类型编写自定义哈希函数。以下是基本哈希函数对象：

```
template <typename T>
class hash
{

