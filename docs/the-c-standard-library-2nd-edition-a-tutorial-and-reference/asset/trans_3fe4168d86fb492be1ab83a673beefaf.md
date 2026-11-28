

### 7.4.3 异常处理

原则上，双端队列提供与向量相同的异常处理支持（*参见第 7.3.4 节，第 278 页*）。额外的操作 `push_front()` 和 `pop_front()` 分别表现得像 `push_back()` 和 `pop_back()`。因此，C++ 标准库提供以下行为：

- 如果使用 `push_back()` 或 `push_front()` 插入元素时发生异常，这些函数无效。
- `pop_back()` 和 `pop_front()` 均不会抛出任何异常。

*参见第 6.12.2 节，第 248 页*，了解 STL 中异常处理的一般讨论。

### 7.4.4 使用双端队列的示例

以下程序展示了双端队列的功能：

```c++
// cont/deque1.cpp
#include <iostream>
#include <deque>
#include <string>
#include <algorithm>
#include <iterator>
using namespace std;

int main()
{
    // create empty deque of strings
    deque<string> coll;

    // insert several elements
    coll.assign (3, string("string"));
    coll.push_back ("last string");
    coll.push_front ("first string");

    // print elements separated by newlines
    copy (coll.cbegin(), coll.cend(),
          ostream_iterator<string>(cout,"\n"));
    cout << endl;

    // remove first and last element
    coll.pop_front();
    coll.pop_back();

    // insert `another` into every element but the first
    for (unsigned i=1; i<coll.size(); ++i) {
        coll[i] = "another " + coll[i];
    }

    // change size to four elements
    coll.resize (4, "resized string");

    // print elements separated by newlines
    copy (coll.cbegin(), coll.cend(),
          ostream_iterator<string>(cout, "\n"));
}
```

该程序的输出如下：

```
first string
string
string
string
last string

string
another string
another string
resized string
```

## 7.5 列表

列表（容器类 list<> 的一个实例）将其元素作为双向链表进行管理（图 7.5）。与往常一样，C++ 标准库未指定实现的类型，但这可以从列表的名称、约束和规范中推断出来。

![](img/8a9501e41ef5a1a81950dd243b7e272b_318_0.png)

图 7.5. 列表的结构

要使用列表，必须包含头文件 <list>：

```c++
#include <list>
```

在那里，类型被定义为命名空间 std 内的类模板：

```c++
namespace std {
    template <typename T,
              typename Allocator = allocator<T> >
    class list;
}
```

列表的元素可以是任何类型 T。可选的第二个模板参数定义内存模型（参见第 19 章）。默认内存模型是由 C++ 标准库提供的分配器模型。

### 7.5.1 列表的功能

列表的内部结构与数组、向量或双端队列完全不同。列表对象本身提供两个指针，即所谓的锚，分别指向第一个和最后一个元素。每个元素都有指向前一个和后一个元素的指针（或指回锚）。要插入新元素，只需操作相应的指针（参见图 7.6）。

![](img/8a9501e41ef5a1a81950dd243b7e272b_318_1.png)

图 7.6. 追加值时列表的内部结构

因此，列表与数组、向量和双端队列在几个主要方面有所不同：

- 列表不提供随机访问。例如，要访问第五个元素，必须沿着链接链导航前四个元素。因此，使用列表访问任意元素很慢。但是，可以从两端导航列表。所以访问第一个和最后一个元素都很快。
- 在每个位置（前提是你已经到达那里）插入和删除元素都很快，而不仅仅是在一端或两端。你始终可以在常数时间内插入和删除元素，因为不需要移动其他元素。在内部，只操作一些指针值。
- 插入和删除元素不会使指向其他元素的指针、引用和迭代器失效。
- 列表支持异常处理，使得几乎每个操作都成功或不执行任何操作。因此，你不会陷入仅完成一半操作的中间状态。

列表提供的成员函数反映了与数组、向量和双端队列的这些差异，如下所示：

- 列表提供 front()、push_front() 和 pop_front()，以及 back()、push_back() 和 pop_back()。
- 列表既不提供下标运算符，也不提供 at()，因为不提供随机访问。
- 列表不提供容量或重新分配操作，因为两者都不需要。每个元素都有自己的内存，直到元素被删除才失效。
- 列表提供许多用于移动和删除元素的特殊成员函数。这些成员函数是同名通用算法的更快版本。它们之所以更快，是因为它们只重定向指针，而不是复制和移动值。

### 7.5.2 列表操作

### 创建、复制和销毁

创建、复制和销毁列表的能力与每个序列容器相同。有关执行此操作的列表操作，请参见表 7.19。另请参见第 7.1.2 节，第 254 页，了解有关可能初始化来源的一些说明。

### 非修改操作

列表提供常用的大小和比较操作。有关列表的详细信息，请参见表 7.20 和第 7.1.2 节，第 254 页。

### 赋值

列表还提供序列容器的常用赋值操作（表 7.21）。与往常一样，插入操作与构造函数匹配，以提供不同的初始化来源（有关详细信息，请参见第 7.1.2 节，第 254 页）。

| Operation | Effect |
| :--- | :--- |
| `list<Elem> c` | 默认构造函数；创建一个不带任何元素的空列表 |
| `list<Elem> c(c2)` | 拷贝构造函数；创建 `c2` 的副本作为新列表（所有元素都被复制） |
| `list<Elem> c = c2` | 拷贝构造函数；创建 `c2` 的副本作为新列表（所有元素都被复制） |
| `list<Elem> c(rv)` | 移动构造函数；创建一个新列表，获取值 `rv` 的内容（自 C++11 起） |
| `list<Elem> c = rv` | 移动赋值；创建一个新列表，获取值 `rv` 的内容（自 C++11 起） |
| `list<Elem> c(n)` | 创建一个带有 `n` 个元素的列表，这些元素由默认构造函数创建 |
| `list<Elem> c(n, elem)` | 创建一个用 `n` 个元素 `elem` 的副本初始化的列表 |
| `list<Elem> c(beg, end)` | 创建一个用范围 `[beg,end)` 中的元素初始化的列表 |
| `list<Elem> c(initlist)` | 创建一个用初始化列表 `initlist` 中的元素初始化的列表（自 C++11 起） |
| `list<Elem> c = initlist` | 创建一个用初始化列表 `initlist` 中的元素初始化的列表（自 C++11 起） |
| `c.~list()` | 销毁所有元素并释放内存 |

表 7.19. 列表的构造函数和析构函数

| Operation | Effect |
| :--- | :--- |
| `c.empty()` | 返回容器是否为空（等效于 `size()==0`，但可能更快） |
| `c.size()` | 返回当前元素的数量 |
| `c.max_size()` | 返回可能的最大元素数量 |
| `c1 == c2` | 返回 `c1` 是否等于 `c2`（对元素调用 `==`） |
| `c1 != c2` | 返回 `c1` 是否不等于 `c2`（等效于 `! (c1==c2)`） |
| `c1 < c2` | 返回 `c1` 是否小于 `c2` |
| `c1 > c2` | 返回 `c1` 是否大于 `c2`（等效于 `c2<c1`） |
| `c1 <= c2` | 返回 `c1` 是否小于或等于 `c2`（等效于 `!(c2<c1)`） |
| `c1 >= c2` | 返回 `c1` 是否大于或等于 `c2`（等效于 `!(c1<c2)`） |

表 7.20. 列表的非修改操作

### 元素访问

要访问列表的所有元素，必须使用基于范围的 for 循环（参见第 3.1.4 节，第 17 页）、特定操作或迭代器。因为它没有随机访问，列表仅提供 `front()` 和 `back()` 来直接访问元素（表 7.22）。

