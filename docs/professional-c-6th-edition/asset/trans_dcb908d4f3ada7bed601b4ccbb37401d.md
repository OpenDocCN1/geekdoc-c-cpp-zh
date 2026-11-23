

如果你希望程序中的容器使用自定义内存分配和释放方案，可以编写自己的 `Allocator` 类。使用自定义分配器有多种原因。例如，如果底层分配器的性能不可接受，则有替代方案。当必须分配特定于操作系统的功能（例如共享内存段）时，使用自定义分配器允许在这些共享内存段中使用标准库容器。使用自定义分配器比较复杂，如果不小心，会有许多潜在问题，因此不应轻率对待。

任何提供 `allocate()`、`deallocate()` 以及其他几个必需成员函数和类型别名的类，都可以用来替代默认分配器类。

此外，标准库具有 *多态内存分配器* 的概念。基本上，如果容器的分配器被指定为模板类型参数，则问题在于两个相似但具有不同分配器类型的容器是完全不同的类型。例如，`vector<int, A1>` 和 `vector<int, A2>` 是不同的，因此例如不能相互赋值。

多态内存分配器定义在 `std::pmr` 命名空间的 `<memory_resource>` 中，有助于解决此问题。类 `std::pmr::polymorphic_allocator` 是一个合适的 `Allocator` 类，因为它满足所有分配器要求，例如具有 `allocate()` 和 `deallocate()` 成员函数。`polymorphic_allocator` 的分配行为取决于构造时给定的内存资源，而不取决于任何模板类型参数。因此，不同的 `polymorphic_allocator` 在分配和释放内存时可能表现完全不同，尽管它们都具有相同的类型，即 `polymorphic_allocator`。标准提供了一些内置内存资源，可用于初始化多态内存分配器：`synchronized_pool_resource`、`unsynchronized_pool_resource` 和 `monotonic_buffer_resource`。标准库还提供模板类型别名，例如 `std::pmr::vector<T>` 对应 `std::vector<T, std::pmr::polymorphic_allocator<T>>`。`std::pmr::vector<T>` 仍然与 `std::vector<T>` 是不同的类型，不能从 `std::vector<T>` 赋值。但是，与一个内存资源关联的 `std::pmr::vector<T>` 与与另一个内存资源关联的第二个 `std::pmr::vector<T>` 对象是相同的类型，并且可以从后者赋值。

然而，根据我的经验，自定义分配器和多态内存分配器都是日常编码中相当高级且很少使用的功能。我自己从未使用过它们，因此详细讨论超出了本书的范围。有关更多信息，请参阅附录 B“注释书目”中专门介绍 C++ 标准库的书籍之一。

## 扩展标准库

标准库包含许多可用于应用程序的有用容器、算法和迭代器。但是，任何库都不可能包含所有潜在客户可能需要的所有实用程序。因此，最好的库是可扩展的：它们允许客户端调整和添加基本功能，以获得所需的确切功能。标准库本质上是可扩展的，因为其基本结构将数据与操作数据的算法分离开来。你可以通过提供符合标准库指南的迭代器来编写可与标准库算法协同工作的自定义容器。同样，你可以编写可与标准容器的迭代器协同工作的自定义算法。请记住，不允许将自定义容器和算法放入 std 命名空间。

> 注意 本书通常采用以下命名约定：函数和成员函数名称不带任何下划线，且名称中每个单词的首字母大写，第一个单词除外，例如：getIndex()。但是，本章讨论的是扩展标准库，因此采用标准库使用的命名约定。这意味着函数和成员函数名称全部小写，单词之间用下划线分隔，例如 get_index()。类名称也采用标准库命名约定。

## 为何扩展标准库？

如果你打算在 C++ 中编写算法或容器，可以选择遵循标准库约定，也可以不遵循。对于简单的容器和算法，遵循标准库要求可能不值得额外付出努力。但是，对于你打算重用的大量代码，这项努力是值得的。首先，因为你遵循了既定的接口指南，代码会更容易被其他 C++ 程序员理解。其次，你可以将容器或算法与标准库的其他部分（算法或容器）一起使用，而无需提供特殊的 hack 或适配器。最后，这将迫使你采用开发健壮代码所需的必要严谨性。

## 编写标准库算法

第 16 章和第 20 章描述了标准库的一组有用算法，但你不可避免地会在程序中遇到需要新算法的情况。发生这种情况时，通常不难编写自己的算法，使其像标准算法一样与标准库迭代器协同工作。

## find_all

假设你想在给定范围内查找所有匹配谓词的元素，包括它们的位置。find() 和 find_if() 算法是最可能的候选者，但每个都只返回指向单个元素的迭代器。你可以使用 copy_if() 查找所有匹配给定谓词的元素，但它会用找到元素的副本填充输出，因此你会丢失它们的位置。如果你想避免副本，可以将 copy_if() 与 back_insert_iterator（参见第 17 章“理解迭代器和范围库”）一起用于 vector<reference_wrapper<T>>，但这也不会给你找到元素的位置。事实上，没有标准算法可以获取所有匹配谓词的元素的迭代器。但是，你可以编写名为 find_all() 的此功能的自定义版本。

在本节中，我们将查看遵循旧式无约束算法模型的 find_all() 实现。一旦该实现可用，我们将看到如何通过添加对投影等功能的支持，将其扩展和调整以遵循现代受约束算法模型。

第一项任务是定义函数原型。你可以遵循 copy_if() 确立的模型，即一个具有三个模板类型参数的函数模板：输入迭代器类型、输出迭代器类型和谓词。函数的参数是输入序列的起始和结束迭代器、输出序列的起始迭代器以及一个谓词对象。与 copy_if() 一样，该算法返回输出序列中的一个迭代器，即输出序列中最后一个元素之后的一个位置。当然，在现代 C++ 代码中，建议为模板类型参数添加适当的约束，因此让我们遵循这一建议。以下是原型：

```cpp
template <forward_iterator ForwardIterator,
    output_iterator<ForwardIterator, OutputIterator,
    indirect_unary_predicate<ForwardIterator, Predicate>
OutputIterator find_all(ForwardIterator first, ForwardIterator last,
    OutputIterator dest, Predicate pred);
```

forward_iterator 概念指定迭代器必须可解引用且可递增，等等。output_iterator<ForwardIterator> 概念要求迭代器是接受 ForwardIterator 类型值的输出迭代器。indirect_unary_predicate 概念是一组预定义的要求，算法可以使用它来指定一元谓词参数的要求。它被称为“间接”，因为要求是应用于其模板类型参数（在此例中为 ForwardIterator）所引用的类型，而不是应用于 ForwardIterator 本身。

另一种设计选择是省略输出迭代器，并返回输入序列中的一个迭代器，该迭代器遍历输入序列中所有匹配的元素。这将要求你编写自己的迭代器类，本章后面将讨论此问题。

下一项任务是编写实现。find_all() 算法遍历输入序列中的所有元素，使用 invoke() 在每个元素上调用谓词，并将匹配元素的迭代器存储在输出序列中。以下是实现：

```cpp
template <forward_iterator ForwardIterator,
    output_iterator<ForwardIterator, OutputIterator,
    indirect_unary_predicate<ForwardIterator, Predicate>
OutputIterator find_all(ForwardIterator first, ForwardIterator last,
    OutputIterator dest, Predicate pred)
{
    while (first != last) {
        if (invoke(pred, *first)) {
            *dest = first;
            ++dest;
        }
        ++first;
    }
    return dest;
}
```

与 copy_if() 类似，该算法只会覆盖输出序列中的现有元素，因此请确保输出序列足够大以容纳结果，或使用诸如之类的迭代器适配器

