

```cpp
#include <set>
#include <iostream>
using namespace std;

int main()
{
    list<int> coll1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    // copy the elements of coll1 into coll2 by appending them
    vector<int> coll2;
    copy (coll1.cbegin(), coll1.cend(), // source
          back_inserter(coll2));        // destination

    // copy the elements of coll1 into coll3 by inserting them at the front
    // - reverses the order of the elements
    deque<int> coll3;
    copy (coll1.cbegin(), coll1.cend(), // source
          front_inserter(coll3));       // destination

    // copy elements of coll1 into coll4
    // - only inserter that works for associative collections
    set<int> coll4;
    copy (coll1.cbegin(), coll1.cend(), // source
          inserter(coll4,coll4.begin())); // destination
}
```

本示例使用所有三种预定义的插入迭代器：

- 后插入迭代器通过调用 `push_back()` 在容器末尾插入元素（将其追加）。例如，通过以下语句，coll1 的所有元素都会被追加到 coll2：

  ```cpp
  copy (coll1.cbegin(), coll1.cend(), // source
        back_inserter(coll2));        // destination
  ```

  当然，后插入迭代器只能用于将 `push_back()` 作为成员函数的容器。在 C++ 标准库中，这些容器是 vector、deque、list 和 string。

- 前插入迭代器通过调用 `push_front()` 在容器开头插入元素。例如，通过以下语句，coll1 的所有元素都会被插入到 coll3：

  ```cpp
  copy (coll1.cbegin(), coll1.cend(), // source
        front_inserter(coll3));       // destination
  ```

  请注意，这种插入方式会反转插入元素的顺序。如果先在前面插入 1，再在前面插入 2，那么 1 会在 2 之后。
  前插入迭代器只能用于将 `push_front()` 作为成员函数的容器。在 C++ 标准库中，这些容器是 deque、list 和 forward_list。

- 通用插入迭代器（或简称插入迭代器）直接在其初始化时作为第二个参数传递的位置前面插入元素。通用插入迭代器会以新值和新位置为参数调用 `insert()` 成员函数。请注意，除 array 和 forward_list 之外的所有预定义容器都有这样的 `insert()` 成员函数。因此，这是关联容器和无序容器唯一的预定义插入迭代器。

但请等一下。传递一个位置来插入新元素，对于关联容器和无序容器来说听起来似乎不太有用，对吧？在关联容器中，位置取决于元素的值，而在无序容器中，元素的位置是未定义的。解决方案很简单：对于关联容器和无序容器，位置被视为开始查找正确位置的提示。但是，容器可以自由地忽略它。第 9.6 节，第 471 页，描述了一个对关联容器和无序容器更有用的用户定义迭代器。

表 6.1 列出了插入迭代器的功能。更多详细信息在第 9.4.2 节，第 454 页中描述。

| 表达式 | 插入迭代器类型 |
| :--- | :--- |
| `back_inserter(container)` | 使用 `push_back(val)` 按相同顺序追加 |
| `front_inserter(container)` | 使用 `push_front(val)` 在前面以逆序插入 |
| `inserter(container,pos)` | 使用 `insert(pos,val)` 在 `pos` 处插入（按相同顺序） |

表 6.1. 预定义插入迭代器

## 6.5.2 流迭代器

流迭代器从流中读取或向流中写入。9 因此，它们提供了一种抽象，使键盘的输入表现得像一个可以从中读取的集合。同样，你可以将算法的输出直接重定向到文件或屏幕。

9 流是表示 I/O 通道的对象（参见第 15 章）。

以下示例典型地展示了整个 STL 的强大功能。与普通的 C 或 C++ 相比，该示例仅使用几条语句就完成了大量复杂处理：

```cpp
// stl/oiiter1.cpp

#include <iterator>
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    vector<string> coll;

    // read all words from the standard input
    // - source: all strings until end-of-file (or error)
    // - destination: coll (inserting)
    copy (istream_iterator<string>(cin), // start of source
          istream_iterator<string>(), // end of source
          back_inserter(coll)); // destination

    // sort elements
    sort (coll.begin(), coll.end());

    // print all elements without duplicates
    // - source: coll
    // - destination: standard output (with newline between elements)
    unique_copy (coll.begin(), coll.end(), // source
                 ostream_iterator<string>(cout, "\n")); // destination
}
```

该程序只有三条语句，用于从标准输入读取所有单词并打印它们的排序列表。让我们逐步考虑这三条语句。在语句中

```cpp
copy (istream_iterator<string>(cin),
      istream_iterator<string>(),
      back_inserter(coll));
```

使用了两个输入流迭代器：

- 表达式 `istream_iterator<string>(cin)` 创建一个从标准输入流 cin 读取的流迭代器。模板参数 string 指定流迭代器读取此类型的元素（字符串类型在第 13 章中介绍）。这些元素使用通常的输入运算符 `>>` 读取。因此，每次算法想要处理下一个元素时，流迭代器都会将该意愿转换为对 `cin >> string` 的调用。

  字符串的输入运算符通常读取由空白字符分隔的一个单词（参见第 13.2.10 节，第 677 页），因此算法逐个单词地读取。

- 表达式 `istream_iterator<string>()` 调用 istream 迭代器的默认构造函数，创建一个所谓的流结束迭代器。它表示一个你无法再从中读取的流。

与往常一样，`copy()` 算法一直运行，直到（递增后的）第一个参数与第二个参数不同。流结束迭代器被用作范围的结束，因此算法从 cin 读取所有字符串，直到无法再读取任何内容（由于流结束或错误）。总之，算法的源是“从 cin 读取的所有单词”。这些单词通过后插入迭代器的帮助被插入到 coll 中。

`sort()` 算法对所有元素进行排序：

```cpp
sort (coll.begin(), coll.end());
```

最后，语句

```cpp
unique_copy (coll.begin(), coll.end(),
ostream_iterator<string>(cout,"\n"));
```

将集合中的所有元素复制到目标 cout。在此过程中，`unique_copy()` 算法消除相邻的重复值。表达式

```cpp
ostream_iterator<string>(cout,"\n")
```

创建一个输出流迭代器，通过为每个元素调用运算符 `<<` 将字符串写入 cout。cout 后面的第二个参数是可选的，并作为元素之间的分隔符。在此示例中，它是一个换行符，因此每个元素都写在单独一行上。

程序的所有组件都是模板，因此你可以轻松修改程序来排序其他值类型，例如整数或更复杂的对象。第 9.4.3 节，第 460 页，进一步解释并提供了更多关于 iostream 迭代器的示例。

在此示例中，使用了一个声明和三条语句来对从标准输入读取的所有单词进行排序。但是，你可以只使用一个声明和一条语句来完成同样的事情。有关示例，请参见第 1 节，第 394 页。

## 6.5.3 反向迭代器

反向迭代器允许算法向后操作，通过在内部将递增运算符的调用切换为递减运算符的调用，反之亦然。所有具有双向迭代器或随机访问迭代器的容器（除 forward_list 之外的所有序列容器和所有关联容器）都可以通过其成员函数 `rbegin()` 和 `rend()` 创建反向迭代器。自 C++11 起，还提供了返回只读迭代器的相应成员函数 `crbegin()` 和 `crend()`。

对于 forward_list 和无序容器，不提供反向迭代接口（`rbegin()`、`rend()` 等）。原因是实现只需要单链表来遍历元素。

