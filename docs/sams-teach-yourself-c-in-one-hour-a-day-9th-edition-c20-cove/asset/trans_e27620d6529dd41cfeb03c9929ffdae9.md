

for 已经存在于 vector 中。

- 3. Jack 在 eBay 上出售罐子。为了帮助他进行包装和运输，请编写一个程序，让他可以输入每件物品的尺寸，将它们存储在 vector 中，并在屏幕上打印出来。

- 4. 编写一个应用程序，将 deque 初始化为以下三个字符串："Hello"、"Containers are cool" 和 "C++ is evolving"。你必须使用一个泛型函数来显示这些字符串，该函数适用于任何类型的 deque。你的应用程序需要演示 C++11 引入的列表初始化的使用，以及 C++14 引入的运算符 ""`。

## 第 18 课 STL list 和 forward_list

标准模板库（STL）提供了一个双向链表：模板类 `std::list`。链表的主要优点是元素的插入和删除速度快且为常数时间。C++ 还支持一个单向链表，即类 `std::forward_list`，它只能单向遍历。

在本课中，你将学习

- 如何实例化 `list` 和 `forward_list`
- 如何使用 STL 列表类，包括元素的插入和删除
- 如何反转和排序元素

## std::list 的特性

链表是一组节点的集合，每个节点除了包含一个值或感兴趣的对象外，还指向下一个节点；也就是说，每个节点都链接到下一个节点和前一个节点，如图 18.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_496_0.png)

### 图 18.1 双向链表的可视化表示。

STL 对 `list` 类的实现允许在列表的开头、结尾或中间进行常数时间插入。

> **提示**
>
> 要使用类 `std::list`，请包含头文件 `<list>`：
>
> ```cpp
> #include <list>
> ```

## 基本列表操作

std 命名空间中的模板类 `list` 是一个泛型实现，在使用其任何有用的成员函数之前，需要先进行模板实例化。

## 实例化 std::list 对象

对 `list` 进行模板实例化需要指定你想在列表中收集的对象类型。因此，列表的初始化如下所示：

```
std::list<int> linkInts; // list containing integers
std::list<float> listFloats; // list containing floats
std::list<Tuna> listTunas; // list containing objects of type Tuna
```

要声明指向列表中元素的迭代器，你将使用

```
std::list<int>::const_iterator elementInList;
```

如果你需要一个可用于修改值或调用非 const 函数的迭代器，请使用 `iterator` 而不是 `const_iterator`。

由于 `std::list` 的实现提供了一组重载构造函数，你甚至可以创建初始化为包含你选择的若干元素的列表，每个元素都初始化为一个值，如清单 18.1 所示。

### 输入

### 清单 18.1 实例化 std::list 的不同形式，指定元素数量和初始值

```
0: #include <list>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // instantiate an empty list
8:     list<int> linkInts;
9:
10:     // instantiate a list with 10 integers
11:     list<int> listWith10Integers(10);
12:
13:     // instantiate a list with 4 integers, each value 99
14:     list<int> listWith4IntegerEach99(4, 99);
15:
16:     // create an exact copy of an existing list
17:     list<int> listCopyAnother(listWith4IntegerEach99);
18:
19:     // a vector with 10 integers, each 2017
20:     vector<int> vecIntegers(10, 2017);
21:
22:     // instantiate a list using values from another container
23: list<int> listContainsCopyOfAnother(vecIntegers.cbegin(),
24: vecIntegers.cend());
25:
26: return 0;
27: }
```

### 输出

该代码片段不产生任何输出

### 分析

该程序不产生任何输出，并演示了在创建整数列表时应用各种重载构造函数。第 8 行创建一个空列表，而第 11 行创建一个包含 10 个整数的列表。第 14 行保存一个名为 listWith4IntegerEach99 的列表，该列表包含 4 个整数，每个都初始化为值 99。第 17 行创建一个与另一个列表内容完全相同的列表。第 20 至 24 行令人惊讶且好奇！它们实例化一个包含 10 个整数的 vector，每个整数都包含值 2017，然后实例化一个列表（在第 23 行），该列表包含从 vector 复制的元素，使用由 vector::cbegin() 和 vector::cend() 返回的 const 迭代器。清单 18.1 还演示了 vector 如何帮助解耦一个容器的实现与另一个容器的实现，使你能够使用它们的泛型功能，通过从 vector 获取的值来实例化一个列表，如第 23 行和第 24 行所示。

> **注释**
>
> 将清单 18.1 与第 17 课“STL 动态数组类”中的清单 17.1 进行比较，你会注意到不同类型容器的实例化方式有着显著的相似性。你使用 STL 容器编程越多，就会看到越多可重用的模式，也会越容易。

## 在列表前端或后端插入元素

与 deque 类似，使用列表时，你通过成员方法 push_front() 在前端（或顶部，取决于你的视角）插入元素。你通过成员方法 push_back() 在末尾插入元素。这两个方法各接受一个输入参数，即要插入的值：

```
linkInts.push_back(-1);
linkInts.push_front(2001);
```

清单 18.2 演示了在整数列表上使用这两个方法的效果。

### 输入

### 清单 18.2 使用 push_front() 和 push_back() 在列表中插入元素

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:     for(auto element = container.cbegin();
8:          element != container.cend();
9:          ++element)
10:         cout << *element << ' ';
11:
12:     cout << endl;
13: }
14:
15: int main()
16: {
17:     std::list<int> linkInts { -101, 42 };
18:
19:     linkInts.push_front(10);
20:     linkInts.push_front(2011);
21:     linkInts.push_back(-1);
22:     linkInts.push_back(9999);
23:
24:     DisplayContents(linkInts);
25:
26:     return 0;
27: }
```

### 输出

2011 10 -101 42 -1 9999

### 分析

第 17 行展示了针对 int 类型的列表模板实例化，并使用列表初始化语法（{ ... }）来确保 linkInts 构造时包含两个整数（-101 和 42）。第 19 至 22 行演示了 push_front() 和 push_back() 的用法。作为 push_front() 参数提供的值将占据列表的第一个位置，而通过 push_back() 发送的值则占据最后一个位置。输出通过泛型模板函数 DisplayContents() 显示列表的内容，展示了插入元素的顺序（并表明它们并非按插入顺序存储）。

### 注释

清单 18.2 中第 4 至 13 行的 DisplayContents() 是清单 17.6 中方法 `DisplayVector()` 的更通用版本（注意参数列表的变化）。虽然 `DisplayVector()` 仅适用于 `vector`，将存储在 vector 中的元素类型泛化，但 `DisplayContents()` 真正具有泛型性，支持多种容器类型。

你可以使用 vector、列表或 deque 作为参数来调用清单 18.2 中的 `DisplayContents()` 版本，它将正常工作。

## 在列表中间插入元素

std::list 可以在常数时间内在集合中间插入元素。这是通过成员函数 insert() 完成的。

list::insert() 成员函数通常以以下三种形式使用：

- 形式 1：
  `iterator insert(const_iterator position, const T& value)`

在这里，insert 函数将插入位置作为第一个参数，将要插入的值作为第二个参数。该函数返回一个指向列表中最近插入元素的迭代器。

- 形式 2：
  `void insert(const_iterator position, size_type n, const T& value)`

该函数将插入位置作为第一个参数，将要插入的值作为最后一个参数，并在变量 n 中指定元素数量。

- 形式 3：
  ```cpp
  template <class InputIterator>
  void insert(const_iterator pos, InputIterator f, InputIterator l)
  ```

这个重载变体是一个模板函数，除了位置外，还接受两个输入迭代器，用于标记要插入到列表中的集合的边界。请注意，输入类型 InputIterator 是一个模板参数化类型，因此可以指向任何集合的边界——无论是数组、vector 还是另一个列表。

清单 18.3 演示了 list::insert() 函数这些重载变体的用法。

### 输入

### 清单 18.3 在列表中插入元素的各种方法

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
```

