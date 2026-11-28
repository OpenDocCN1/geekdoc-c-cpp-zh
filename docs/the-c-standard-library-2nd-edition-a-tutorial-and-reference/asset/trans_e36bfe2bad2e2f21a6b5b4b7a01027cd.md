
考虑以下示例：

```cpp
// stl/reviter1.cpp

#include <iterator>
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    vector<int> coll;

    // insert elements from 1 to 9
    for (int i = 1; i <= 9; ++i) {
        coll.push_back(i);
    }

    // print all element in reverse order
    copy (coll.crbegin(), coll.crend(),        // source
          ostream_iterator<int>(cout, " "));  // destination
    cout << endl;
}
```

以下表达式返回 coll 的只读反向迭代器：

```
coll.crbegin()
```

此迭代器可用作对集合元素进行反向迭代的起始位置。该迭代器的位置是集合的最后一个元素。因此，以下表达式返回最后一个元素的值：

```
*coll.crbegin()
```

相应地，以下表达式返回可用作反向迭代结束位置的 coll 的反向迭代器。

```
coll.crend()
```

与常规范围一样，迭代器的位置位于范围末尾之后，但方向相反；也就是说，它是集合中第一个元素之前的位置。

同样，对于不表示有效元素的位置，绝不应使用 operator *（或 operator ->）。因此，表达式

```
*coll.crend()
```

与 *coll.end() 或 *coll.cend() 一样是未定义的。

使用反向迭代器的优势在于，所有算法都能在无需特殊代码的情况下向相反方向操作。使用 operator ++ 向下一个元素移动的操作被重新定义为使用 operator -- 向后移动。例如，在此示例中，copy() 从最后一个元素到第一个元素遍历 coll 的元素。因此，程序的输出如下：

9 8 7 6 5 4 3 2 1

你也可以将“普通”迭代器切换为反向迭代器，反之亦然。但是，这样做会改变迭代器所引用的值。关于反向迭代器的这些及其他细节在第 9.4.1 节（第 448 页）中介绍。

## 6.5.4 移动迭代器

自 C++11 起提供了移动迭代器。它们将对底层元素的任何访问转换为移动操作。因此，它们允许在构造函数中或应用算法时，将元素从一个容器移动到另一个容器。详情请参见第 9.4.4 节（第 466 页）。

## 6.6 用户定义的泛型函数

STL 是一个可扩展的框架。这意味着你可以编写自己的函数和算法来处理集合中的元素。当然，这些操作也可以是泛型的。但是，要在这些操作中声明有效的迭代器，必须使用容器的类型，而每种容器类型的类型都不同。为了便于编写泛型函数，每种容器类型都提供一些内部类型定义。考虑以下示例：

```cpp
// stl/print.hpp

#include <iostream>
#include <string>

// PRINT_ELEMENTS()
// - prints optional string optstr followed by
// - all elements of the collection coll
// - in one line, separated by spaces
template <typename T>
inline void PRINT_ELEMENTS (const T& coll,
const std::string& optstr="")
{
 std::cout << optstr;
 for (const auto& elem : coll) {
 std::cout << elem << ' ';
 }
 std::cout << std::endl;
}
```

此示例定义了一个泛型函数，用于打印可选字符串，后跟传递容器中的所有元素。

在 C++11 之前，遍历元素的循环必须如下所示：

```
typedef T::const_iterator pos;
for (pos=coll.begin(); pos!=coll.end(); ++pos) {
    std::cout << *pos << ' ';
}
```

在此，pos 被声明为传递容器类型的迭代器类型。请注意，此处需要 typename 来指定 const_iterator 是一种类型，而不是类型 T 的静态成员（有关 typename 的介绍请参见第 3.2 节，第 34 页）。

除了 iterator 和 const_iterator 之外，容器还提供其他类型以便于编写泛型函数。例如，它们提供元素的类型，以便处理元素的临时副本。详情请参见第 9.5.1 节（第 468 页）。

PRINT_ELEMENTS 的可选第二个参数是一个字符串，在写入所有元素之前用作前缀。因此，使用 PRINT_ELEMENTS()，你可以像这样对输出进行注释或介绍：

```
PRINT_ELEMENTS (coll, "all elements: ");
```

我在此处介绍这个函数，是因为我在本书的其余部分经常使用它，通过简单的调用来打印容器中的所有元素。

## 6.7 操作算法

迄今为止，我已介绍了 STL 作为框架的整体概念：容器代表管理数据集合的不同概念。算法用于对这些集合执行读取和写入操作。迭代器是容器和算法之间的粘合剂。由容器提供的迭代器允许你以不同顺序和特殊模式（例如追加模式）遍历所有元素。

但是，现在是 STL 框架的“但是”的时候了：在实践中，有一些你应该了解的限制和变通方法。其中许多与修改有关。

几种算法会修改目标范围。特别是，这些算法可能会删除元素。如果发生这种情况，则适用特殊方面，本节将对其进行说明。这些方面令人惊讶，并体现了 STL 概念（以极大的灵活性将容器和算法分离）所付出的代价。

### 6.7.1 “删除”元素

remove() 算法从范围中删除元素。但是，对容器的所有元素使用此算法的操作方式令人惊讶。考虑以下示例：

```cpp
// stl/remove1.cpp

#include <algorithm>
#include <iterator>
#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<int> coll;

    // insert elements from 6 to 1 and 1 to 6
    for (int i=1; i<=6; ++i) {
        coll.push_front(i);
        coll.push_back(i);
    }

    // print all elements of the collection
    cout << "pre:  ";
    copy (coll.begin(), coll.end(),
          // source
          ostream_iterator<int>(cout," "));  // destination
    cout << endl;

    // remove all elements with value 3
    remove (coll.begin(), coll.end(),
            // range
            3);                              // value

    // print all elements of the collection
    cout << "post: ";
    copy (coll.begin(), coll.end(),
          // source
          ostream_iterator<int>(cout," "));  // destination
    cout << endl;
}
```

缺乏深入了解的人阅读此程序时，会期望所有值为 3 的元素都从集合中删除。但是，程序的输出如下：

pre:  6 5 4 3 2 1 1 2 3 4 5 6
post: 6 5 4 2 1 1 2 4 5 6 5 6

因此，remove() 并未更改其被调用的集合中的元素数量。cend() 成员函数返回旧的末尾（end() 也是如此），而 size() 返回旧的元素数量。但是，有些东西已经改变：元素的顺序发生了变化，仿佛元素已被删除一样。每个值为 3 的元素都被后续元素覆盖（参见图 6.10）。在集合的末尾，未被算法覆盖的旧元素保持不变。从逻辑上讲，这些元素不再属于集合。

![](img/8a9501e41ef5a1a81950dd243b7e272b_247_0.png)

图 6.10. remove() 的工作方式

但是，该算法确实返回了新的逻辑末尾。通过使用该算法，你可以访问生成的范围，减小集合的大小，或处理被删除元素的数量。考虑以下示例的修改版本：

```cpp
// stl/remove2.cpp

#include <algorithm>
#include <iterator>
#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<int> coll;

    // insert elements from 6 to 1 and 1 to 6
    for (int i=1; i<=6; ++i) {
        coll.push_front(i);
        coll.push_back(i);
    }

    // print all elements of the collection
    copy (coll.begin(), coll.end(),
          ostream_iterator<int>(cout, " "));
    cout << endl;

    // remove all elements with value 3
    // - retain new end
```
