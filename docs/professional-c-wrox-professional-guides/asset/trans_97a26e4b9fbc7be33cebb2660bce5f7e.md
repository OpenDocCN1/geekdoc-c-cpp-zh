

时间。一个解决方案是使用模板元编程，它在第 20 章中有详细讨论，并附带了一个如何打印元组值的示例。

## 摘要

本章概述了 C++ 标准中未包含在其他章节中的附加功能。你学习了如何使用 `std::function` 创建函数指针。本章还概述了用于定义编译时有理数的新 `ratio` 模板、Chrono 库和随机数生成库。本章最后讨论了元组，元组是 pair 的泛化。

第 17 章通过展示如何自定义和扩展 STL 提供的功能，结束了对 C++ 标准库和标准模板库的讨论。

## 自定义和扩展 STL

## 本章内容

- 分配器是什么
- 迭代器适配器是什么
- 如何扩展 STL
  - 如何编写自己的算法
  - 如何编写自己的容器
  - 如何编写自己的迭代器

前面的章节表明，STL 是一个功能强大的通用容器和算法集合。迄今为止涵盖的信息对于大多数应用程序应该已经足够。然而，那些章节仅展示了库的基本功能。STL 可以根据你的喜好进行自定义和扩展。例如，你可以将迭代器应用于输入和输出流；编写自己的容器、算法和迭代器；甚至可以为容器指定自己的内存分配方案。本章主要通过开发一个新的 STL 容器：哈希映射，来对这些高级功能进行初步介绍。

> 本章并非胆小者所宜！内容深入探讨了 C++ 语言中一些最复杂且语法令人困惑的领域。如果你对前面章节中的基本 STL 容器和算法感到满意，可以跳过本章。然而，如果你真正想要理解 STL，而不仅仅是使用它，那么请给本章一个机会。你应该对第 18 章中的运算符重载内容感到熟悉，并且由于本章大量使用模板，在继续之前，你也应该对第 19 章中的模板内容感到熟悉！

## 分配器

每个 STL 容器都将 `Allocator` 类型作为模板参数，默认值通常就足够了。例如，`vector` 模板定义如下：

```cpp
template <class T, class Allocator = allocator<T> > class vector;
```

然后，容器构造函数允许你指定类型为 `Allocator` 的对象。这些额外参数允许你自定义容器分配内存的方式。容器执行的每次内存分配都是通过调用 `Allocator` 对象的 `allocate()` 方法来完成。相反，每次释放都是通过调用 `Allocator` 对象的 `deallocate()` 方法来完成。标准库提供了一个名为 `allocator` 的默认 `Allocator` 类，它将这些方法实现为 operator `new` 和 operator `delete` 的包装器。

如果你希望程序中的容器使用自定义内存分配和释放方案，可以编写自己的 `Allocator` 类。使用自定义分配器有多种原因。例如，如果底层分配器性能不可接受，可以构建替代方案。或者，如果内存碎片是一个问题（大量不同的分配和释放在内存中留下无法使用的小空隙），可以创建一个单一类型对象的“池”，称为内存池。当必须分配 OS 特定功能（例如共享内存段）时，使用自定义分配器允许在这些共享内存段中使用 STL 容器。使用自定义分配器比较复杂，如果不小心，可能会出现许多问题，因此不应轻率对待。

任何提供 `allocate()`、`deallocate()` 以及其他几个必需方法和 `typedef` 的类都可以用来替代默认的 `allocator` 类。然而，根据我们的经验，此功能很少使用，因此我们从本书中省略了详细信息。有关更多详细信息，请参阅附录 B 中列出的关于 C++ 标准库的书籍之一。

## 迭代器适配器

标准库提供了四个 `iterator adapters`：构建在其他迭代器之上的特殊迭代器。你将在第 29 章了解更多关于适配器设计模式的内容。目前，只需欣赏这些迭代器能为你做什么。所有四个迭代器适配器都在 `<iterator>` 头文件中声明。

> 你也可以编写自己的迭代器适配器。有关详细信息，请参阅附录 B 中列出的关于标准库的书籍之一。

## 反向迭代器

STL 提供了一个 `reverse_iterator` 类，它以反向遍历双向迭代器或随机访问迭代器。STL 中每个可逆容器（碰巧是标准中的每个容器）都提供一个 `typedef reverse_iterator` 和名为 rbegin() 和 rend() 的方法。rbegin() 方法返回一个从容器最后一个元素开始的 reverse_iterator，rend() 返回一个从容器第一个元素开始的 reverse_iterator。对 reverse_iterator 应用 operator++ 会对底层容器迭代器调用 operator--，反之亦然。例如，从头到尾遍历集合可以按以下方式进行：

```cpp
for (auto iter = collection.begin(); iter != collection.end(); ++iter) {}
```

可以使用 reverse_iterator 通过调用 rbegin() 和 rend() 从尾到头遍历集合中的元素。请注意，你仍然可以调用 ++iter：

```cpp
for (auto iter = collection.rbegin(); iter != collection.rend(); ++iter) {}
```

reverse_iterator 主要用于 STL 中没有反向工作等价算法的算法。例如，基本的 find() 算法在序列中搜索第一个元素。如果你想查找序列中的最后一个元素，可以改用 reverse_iterator。请注意，当使用 reverse_iterator 调用 find() 等算法时，它也会返回一个 reverse_iterator。你始终可以通过在 reverse_iterator 上调用 base() 方法来从 reverse_iterator 获取底层迭代器。但是，由于 reverse_iterator 的实现细节，base() 返回的迭代器始终指向 reverse_iterator 所引用元素之后的一个元素。

以下是使用 reverse_iterator 的 find() 示例：

![](img/54b594caaf7430c479dc1b5dd490a4e6_628_0.png)

```cpp
// The implementation of populateContainer() is identical to that shown in
// Chapter 13, so it is omitted here.
vector<int> myVector;
populateContainer(myVector);
int num;
cout << "Enter a number to find: ";
cin >> num;
vector<int>::iterator it1;
vector<int>::reverse_iterator it2;
it1 = find(myVector.begin(), myVector.end(), num);
it2 = find(myVector.rbegin(), myVector.rend(), num);
if (it1 != myVector.end()) {
    cout << "Found " << num << " at position " << it1 - myVector.begin()
         << " going forward." << endl;
    cout << "Found " << num << " at position "
         << it2.base() - 1 - myVector.begin() << " going backward." << endl;
} else {
    cout << "Failed to find " << num << endl;
}
```

代码片段来自 IteratorAdapters/ReverseIterators.cpp

程序中的一行需要进一步解释。打印反向迭代器找到的位置的代码如下：

```cpp
cout << "Found " << num << " at position "
     << it2.base() - 1 - myVector.begin() << " going backward." << endl;
```

如前所述，base() 返回一个指向 reverse_iterator 所引用元素之后一个元素的迭代器。为了到达同一个元素，必须减一。

该程序的可能输出如下：

```
Enter a number (0 to quit): 11
Enter a number (0 to quit): 22
Enter a number (0 to quit): 33
Enter a number (0 to quit): 22
Enter a number (0 to quit): 11
Enter a number (0 to quit): 0
Enter a number to find: 22
Found 22 at position 1 going forward.
Found 22 at position 3 going backward.
```

前面的示例定义迭代器如下：

```cpp
vector<int>::iterator it1;
vector<int>::reverse_iterator it2;
it1 = find(myVector.begin(), myVector.end(), num);
it2 = find(myVector.rbegin(), myVector.rend(), num);
```

这样做是为了向你展示 it1 和 it2 的精确类型。当然，使用 auto 关键字，这四行可以压缩为以下两行：

```cpp
auto it1 = find(myVector.begin(), myVector.end(), num);
auto it2 = find(myVector.rbegin(), myVector.rend(), num);
```

## 流迭代器

STL 提供了适配器，允许你将输入和输出流视为输入和输出迭代器。使用这些迭代器，你可以调整输入和输出流，使它们分别在各种 STL 算法中充当源和目标。ostream_iterator 类是一个输出流迭代器。它是一个模板类，将元素类型作为类型参数。其构造函数接受一个输出流和一个字符串，在每个元素之后将其写入流中。ostream_iterator 类使用 operator<< 写入元素。

例如，你可以将 ostream_iterator 与 copy() 算法结合使用，只需一行代码即可打印容器的元素。copy() 的第一个参数是要复制范围的起始迭代器，第二个参数是范围的结束迭代器，第三个参数是目标迭代器：

![](img/54b594caaf7430c479dc1b5dd490a4e6_629_0.png)

```cpp
vector<int> myVector;
for (int i = 0; i < 10; i++) {
    myVector.push_back(i);
}
// Print the contents of the vector.
copy(myVector.begin(), myVector.end(), ostream_iterator<int>(cout, " "));
```

