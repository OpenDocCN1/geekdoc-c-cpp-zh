

请记住，迭代器对表示一个半开区间，而 `insert()` 在迭代器位置所指向的元素之前添加元素。因此，你可以像这样将 `vectorTwo` 的全部内容插入到 `vectorOne` 的末尾：

```
vectorOne.insert(vectorOne.end(), vectorTwo.begin(), vectorTwo.end());
```

> 诸如 `insert()` 和 `erase()` 之类以向量范围作为参数的方法，假设起始迭代器和结束迭代器引用同一容器中的元素，并且结束迭代器引用的元素位于起始迭代器或之后。如果不满足这些前提条件，这些方法将无法正确工作！

## 算法复杂度与迭代器失效

在向量中插入或删除元素会导致所有后续元素向上或向下移动，以便为受影响的元素腾出空间或填补其留下的空缺。因此，这些操作的时间复杂度为线性。此外，在操作之后，所有指向插入或删除点或后续位置的迭代器都会失效。迭代器不会“神奇地”移动以跟上向量中向上或向下移动的元素。

还要记住，`vector` 的内部重新分配可能导致所有引用 `vector` 中元素的迭代器失效，而不仅仅是那些引用插入或删除点之后元素的迭代器。有关详细信息，请参见下一节。

## vector 内存分配方案

`vector` 会自动分配内存来存储你插入的元素。请记住，`vector` 的要求规定元素必须位于连续内存中，就像标准 C 风格数组一样。由于不可能请求在当前内存块末尾追加额外内存，因此每次 `vector` 分配更多内存时，都必须在单独的内存位置分配一个新的、更大的内存块，并将所有元素复制/移动到新内存块中。这个过程很耗时，因此 `vector` 实现会尝试通过在必须进行重新分配时分配比所需更多的空间来避免这种情况。这样一来，它们就可以避免在每次插入元素时都重新分配内存。

此时一个显而易见的问题是：作为 `vector` 的客户端，你为什么要关心它在内部如何管理内存？你可能会认为抽象原则应该允许你忽略 `vector` 内存分配方案的内部细节。不幸的是，有两个原因说明你需要了解它的工作原理：

- 效率。`vector` 分配方案可以保证元素插入操作的摊销时间复杂度为常数。大多数情况下该操作为常数时间，但偶尔（如果需要重新分配）会是线性时间。如果你担心效率，可以控制 `vector` 何时执行重新分配。
- 迭代器失效。重新分配会使所有引用 `vector` 中元素的迭代器失效。

因此，向量接口允许你查询和控制向量的重新分配。如果你不显式控制重新分配，应该假设所有插入都会导致重新分配，从而使所有迭代器失效。

## 大小与容量

向量提供两个方法来获取其大小信息：`size()` 和 `capacity()`。`size()` 方法返回向量中的元素数量，而 `capacity()` 返回在不重新分配的情况下可以容纳的元素数量。因此，在不导致重新分配的情况下可以插入的元素数量为 `capacity() - size()`。

> 你可以使用 `empty()` 方法查询向量是否为空。向量可以为空但拥有非零容量。

## 预留容量

如果你不关心效率或迭代器失效，就从不需要显式控制向量内存分配。但是，如果你希望程序尽可能高效，或者希望保证迭代器不会失效，可以强制向量预先分配足够的空间来容纳其所有元素。当然，你需要知道它将容纳多少个元素，这有时是无法预测的。

预先分配空间的一种方法是调用 `reserve()`。该方法分配足够的内存来容纳指定数量的元素。下一节展示了 `reserve()` 方法的示例。

> 为元素预留空间会更改容量，但不会更改大小。也就是说，它不会实际创建元素。不要访问超过向量大小的元素。

预先分配空间的另一种方法是在构造函数中或使用 `resize()` 方法指定你希望向量存储多少个元素。这种方法实际上会创建一个该大小（以及可能的该容量）的向量。

## vector 示例：轮询类

计算机科学中一个常见的问题是将请求分配给有限的资源列表。例如，一个简单的操作系统可以维护一个进程列表，并为每个进程分配一个时间片（例如，100ms）以让进程执行部分工作。时间片用完后，操作系统会挂起该进程，并给列表中的下一个进程分配一个时间片来执行部分工作。解决这个问题的最简单算法之一是轮询调度。当最后一个进程的时间片用完时，调度器会重新从第一个进程开始。例如，在有三个进程的情况下，第一个时间片分配给第一个进程，第二个分配给第二个进程，第三个分配给第三个进程，第四个又回到第一个进程。循环将以这种方式无限期继续下去。

假设你决定编写一个通用的轮询调度类，可用于任何类型的资源。该类应支持添加和删除资源，并应支持按顺序循环遍历资源以获取下一个资源。你可以直接使用 STL 向量，但编写一个封装类通常很有帮助，它能更直接地为你的特定应用程序提供所需的功能。以下示例展示了一个带有注释说明代码的 RoundRobin 类模板。此示例使用了模板的基本功能。模板在第 11 章中通过 MyArray 类模板示例介绍。在继续学习此 RoundRobin 示例之前，请确保先理解该节内容。模板在第 19 章中有更详细的讨论，但对于此示例，第 11 章的简要介绍足以理解它。首先，以下是类定义：

```
// Class template RoundRobin
// Provides simple round-robin semantics for a list of elements.
template <typename T>
class RoundRobin
{
    public:
    // Client can give a hint as to the number of expected elements for
    // increased efficiency.
    RoundRobin(int numExpected = 0);
    virtual ~RoundRobin();
    // Appends elem to the end of the list. May be called
    // between calls to getNext().
    void add(const T& elem);
    // Returns the first element in the list that is equal (with operator==) to elem.
    // May be called between calls to getNext().
    void remove(const T& elem);
    // Returns the next element in the list, starting with the first,
    // and cycling back to the first when the end of the list is
    // reached, taking into account elements that are added or removed.
    T& getNext() throw(std::out_of_range);
    protected:
    typedef vector<T> mElems;
    typedef typename std::vector<T>::iterator mCurElem;
    private:
    // Prevent assignment and pass-by-value.
    RoundRobin(const RoundRobin& src);
    RoundRobin& operator=(const RoundRobin& rhs);
};
```

RoundRobin/RoundRobin.h 的代码片段

如你所见，公共接口很简单：只有三个方法加上构造函数和析构函数。资源存储在名为 mElems 的向量中。迭代器 mCurElem 始终指向 mElems 中在轮询方案中应使用的下一个元素。请注意在声明 mCurElem 的行前使用 typename 关键字。到目前为止，你只见过该关键字用于指定模板参数，但它还有另一种用法。你必须指定

