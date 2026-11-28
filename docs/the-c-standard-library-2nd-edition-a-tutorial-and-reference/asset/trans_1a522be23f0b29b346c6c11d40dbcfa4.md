

## 6.2.1 序列容器

以下序列容器在 STL 中是预定义的：

- 数组（一个名为 array 的类）
- 向量
- 双端队列
- 链表（单向和双向链接）

我们从向量的讨论开始，因为数组是后来随着 TR1 加入 C++ 标准的，并且具有一些在 STL 容器中并不常见的特殊属性。

### 向量

向量在动态数组中管理其元素。它支持随机访问，这意味着你可以直接使用相应的索引访问每个元素。在数组末尾追加和删除元素非常快。然而，在数组中间或开头插入元素需要时间，因为所有后续元素都必须移动以腾出空间，同时保持顺序。

以下示例定义一个整数向量，插入六个元素，并打印向量的元素。

```
// stl/vector1.cpp

#include <vector>
#include <iostream>
using namespace std;

int main()
{
    vector<int> coll; // vector container for integer elements

    // append elements with values 1 to 6
    for (int i=1; i<=6; ++i) {
        coll.push_back(i);
    }

    // print all elements followed by a space
    for (int i=0; i<coll.size(); ++i) {
        cout << coll[i] << ' ';
    }
    cout << endl;
}
```

严格来说，追加元素是分摊非常快的。当向量需要重新分配新内存并将现有元素复制到新内存时，单次追加可能会很慢。然而，由于这种重新分配相当罕见，该操作从长远来看非常快。有关复杂性的讨论，请参见第 2.2 节，第 10 页。

向量的头文件通过以下方式包含：

```
#include <vector>
```

以下声明创建一个 int 类型元素的向量：

```
vector<int> coll;
```

向量未由任何值初始化，因此默认构造函数将其创建为空集合。push_back() 函数将一个元素追加到容器中：

```
coll.push_back(i);
```

此成员函数为所有序列容器提供，在这些容器中追加元素是可能的且速度相当快。

size() 成员函数返回容器的元素数量：

```
for (int i=0; i<coll.size(); ++i) {
...
}
```

size() 为除单向链表（类 forward_list）之外的任何容器类提供。

通过使用下标运算符 []，你可以访问向量的单个元素：

```
cout << coll[i] << ' ';
```

在这里，元素被写入标准输出，因此整个程序的输出如下：

```
1 2 3 4 5 6
```

### 双端队列

术语 deque（与 "check" 押韵）是 "double-ended queue" 的缩写。它是一个动态数组，实现方式允许其在两个方向增长。因此，在末尾和开头插入元素很快。然而，在中间插入元素需要时间，因为必须移动元素。

以下示例声明一个浮点值的双端队列，将 1.1 到 6.6 的元素插入容器前端，并打印双端队列的所有元素：

```
// stl/deque1.cpp

#include <deque>
#include <iostream>
using namespace std;

int main()
{
    deque<float> coll; // deque container for floating-point elements

    // insert elements from 1.1 to 6.6 each at the front
    for (int i=1; i<=6; ++i) {
        coll.push_front(i*1.1); // insert at the front
    }

    // print all elements followed by a space
    for (int i=0; i<coll.size(); ++i) {
        cout << coll[i] << ' ';
    }
    cout << endl;
}
```

"deque" 也听起来像 "hack" 这纯属巧合 :-).

在此示例中，双端队列的头文件通过以下方式包含：

```
#include <deque>
```

以下声明创建一个浮点值的空集合：

```
deque<float> coll;
```

在这里，使用 push_front() 成员函数插入元素：

```
coll.push_front(i*1.1);
```

push_front() 在集合前端插入一个元素。这种插入会导致元素顺序反转，因为每个元素都被插入到先前插入的元素之前。因此，程序的输出如下：

6.6 5.5 4.4 3.3 2.2 1.1

你也可以使用 push_back() 成员函数在双端队列中插入元素。然而，push_front() 函数不为向量提供，因为它对向量的运行时间较差（如果你在向量前端插入一个元素，所有元素都必须移动）。通常，STL 容器仅提供那些通常具有 "良好" 性能的特殊成员函数，其中 "良好" 通常意味着常数或对数复杂度。这防止程序员调用可能导致性能不佳的函数。

尽管如此，仍然可以使用我们稍后将介绍的通用 insert 函数在向量开头插入一个元素——就像可以在向量和双端队列中间插入一个元素一样。

### 数组

数组（类 array 的一个对象）在固定大小的数组中管理其元素（有时称为 "静态数组" 或 "C 数组"）。因此，你不能更改元素数量，只能更改它们的值。因此，你必须在创建时指定其大小。数组也支持随机访问，这意味着你可以直接使用相应的索引访问每个元素。

以下示例定义一个字符串值的数组：

类 array<> 是随着 TR1 引入的。

```
// stl/array1.cpp

#include <array>
#include <string>
#include <iostream>
using namespace std;

int main()
{
  // array container of 5 string elements:
  array<string,5> coll = { "hello", "world" };

  // print each element with its index on a line
  for (int i=0; i<coll.size(); ++i) {
    cout << i << ": " << coll[i] << endl;
  }
}
```

数组的头文件通过以下方式包含：

```
#include <array>
```

以下声明创建一个包含五个 string 类型元素的数组：

```
array<string,5> coll
```

默认情况下，这些元素使用元素类型的默认构造函数进行初始化。这意味着对于基本数据类型，初始值是未定义的。

然而，在此程序中，使用了一个初始化列表（参见第 1.1.3 节，第 15 页），它允许在创建时通过值列表初始化类对象。自 C++11 起，每个容器都提供这种初始化方式，因此我们也可以将其用于向量和双端队列。在这种情况下，对于基本数据类型使用零初始化，这意味着基本数据类型保证被初始化为 0（参见第 3.2.1 节，第 37 页）。

在这里，通过使用 size() 和下标运算符 []，所有元素按行带索引写入标准输出。整个程序的输出如下：

```
0: hello
1: world
2:
3:
4:
```

如你所见，程序输出五行，因为我们定义了一个包含五个字符串的数组。根据初始化列表，前两个元素分别初始化为 "hello" 和 "world"，其余元素具有默认值，即空字符串。

请注意，元素数量是数组类型的一部分。因此，array<int,5> 和 array<int,10> 是两种不同的类型，你不能将它们作为整体进行赋值或比较。

### 链表

历史上，C++11 中只有一个链表类。然而，自 C++11 起，STL 提供了两种不同的链表容器：类 list<> 和类 forward_list<>。因此，术语 list 可能指特定类，也可能是两个链表类的统称。但在一定程度上，前向链表只是一个受限的链表，在实践中，这种差异并不重要。因此，当我使用术语 list 时，通常指类 list<>，但这通常也意味着这些能力适用于类 forward_list<>。对于类 forward_list<> 的具体内容，我使用术语 forward list。因此，本小节讨论 "普通" 链表，这些链表自 STL 初期起就是其一部分。

类 list<> 实现为元素的双向链表。这意味着列表中的每个元素都有自己的内存段，并引用其前驱和后继。

链表不提供随机访问。例如，要访问第十个元素，你必须通过遵循它们的链接链来导航前九个元素。然而，移动到下一个或前一个元素可以在常数时间内完成。因此，访问任意元素的一般操作需要线性时间，因为平均距离与元素数量成正比。这比向量或双端队列提供的分摊常数时间要差得多。

链表的优势在于在任何位置插入或删除元素都很快。只需更改链接。这意味着与在向量或双端队列中移动元素相比，在链表中间移动元素非常快。

以下示例创建一个空字符链表，插入从 'a' 到 'z' 的所有字符，并打印所有元素：

```
// stl/list1.cpp

#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<char> coll;    // list container for character elements

    // append elements from 'a' to 'z'
    for (char c='a'; c<='z'; ++c) {
        coll.push_back(c);
    }

    // print all elements:
    // - use range-based for loop
    for (auto elem : coll) {
        cout << elem << ' ';
    }
    cout << endl;
}

