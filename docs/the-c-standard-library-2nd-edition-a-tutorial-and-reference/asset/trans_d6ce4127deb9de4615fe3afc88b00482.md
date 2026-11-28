

![](img/8a9501e41ef5a1a81950dd243b7e272b_479_0.png)

## 图 9.4. 迭代器 pos 与反向迭代器 rpos 之间的转换

```
#include <algorithm>
using namespace std;
void print (int elem)
{
	cout << elem << ' ';
}
int main()
{
	// create deque with elements from 1 to 9
	deque<int> coll = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
	// find position of element with value 2
	deque<int>::const_iterator pos1;
	pos1 = find (coll.cbegin(), coll.cend(), // range
			 2); // value
	// find position of element with value 7
	deque<int>::const_iterator pos2;
	pos2 = find (coll.cbegin(), coll.cend(), // range
			 7); // value
	// print all elements in range [pos1,pos2)
	for_each (pos1, pos2, // range
			 print); // operation
	cout << endl;

	// convert iterators to reverse iterators

	deque<int>::const_reverse_iterator rpos1(pos1);
	deque<int>::const_reverse_iterator rpos2(pos2);

	// print all elements in range [pos1,pos2) in reverse order
	for_each (rpos2, rpos1, // range
	          print);       // operation
	cout << endl;
}
```

迭代器 pos1 和 pos2 指定半开区间，包含值为 2 的元素但不包含值为 7 的元素。当描述该区间的迭代器转换为反向迭代器时，该区间仍然有效，并可以按逆序处理。因此，程序的输出如下：

```
2 3 4 5 6
6 5 4 3 2
```

因此，rbegin() 简单来说是：

```
container::reverse_iterator(end())
```

rend() 简单来说是：

```
container::reverse_iterator(begin())
```

当然，常量迭代器将被转换为 const_reverse_iterator 类型。

### 使用 base() 将反向迭代器转换回正向迭代器

您可以将反向迭代器转换回普通迭代器。为此，反向迭代器提供 base() 成员函数：

```
namespace std {
    template <typename Iterator>
    class reverse_iterator ... {
        ...
        Iterator base() const;
        ...
    };
}
```

以下是 base() 使用示例：

```
// iter/reviter4.cpp

#include <iterator>
#include <iostream>
#include <list>
#include <algorithm>
using namespace std;

int main()
{
    // create list with elements from 1 to 9
    list<int> coll = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    // find position of element with value 5
    list<int>::const_iterator pos;
    pos = find (coll.begin(), coll.end(), // range
                5); // value

    // print the element
    cout << "pos: " << *pos << endl;

    // convert iterator to reverse iterator
    list<int>::const_reverse_iterator rpos(pos);

    // print value of the element to which the reverse iterator refers
    cout << "rpos: " << *rpos << endl;

    // convert reverse iterator back to normal iterator
    list<int>::const_iterator pos2;
    pos2 = rpos.base();

    // print value of the element to which the normal iterator refers
    cout << "rpos: " << *pos2 << endl;
}
```

程序输出如下：

```
pos: 5
rpos: 4
rpos: 5
```

因此，使用 base() 进行的转换 *rpos.base()* 与反向迭代器中的转换等价。也就是说，物理位置（迭代器的元素）被保留，但逻辑位置（元素的值）被移动。有关 base() 的另一个使用示例，请参见第 11.5.3 节，第 539 页。

## 9.4.2 插入迭代器

插入迭代器，也称为插入器，是迭代器适配器，它们将对新值的赋值转换为对该新值的插入。通过使用插入迭代器，算法可以执行插入操作而不是覆盖操作。所有插入迭代器都属于输出迭代器类别。因此，它们仅提供赋予新值的能力（参见第 9.2.1 节，第 433 页）。

### 插入迭代器的功能

通常，算法会将值赋给目标迭代器。例如，考虑 copy() 算法（在第 11.6.1 节，第 557 页中描述）：

```
namespace std {
    template <typename InputIterator, typename OutputIterator>
    OutputIterator copy (InputIterator from_pos,     // beginning of source
                         InputIterator from_end,     // end of source
                         OutputIterator to_pos)      // beginning of dest.
    {
        while (from_pos != from_end) {
            *to_pos = *from_pos;    // copy values
            ++from_pos;             // increment iterators
            ++to_pos;
        }
        return to_pos;
    }
}
```

循环运行直到源迭代器的实际位置到达末尾。在循环内部，源迭代器 from_pos 被赋给目标迭代器 to_pos，并且两个迭代器都会递增。

有趣的部分是新值的赋值：

```
*to_pos = value
```

插入迭代器将此类赋值转换为插入。但是，涉及两个操作。首先，operator * 返回迭代器的当前元素；其次，operator = 赋予新值。插入迭代器的实现通常使用以下两步技巧：

- 1. Operator * 实现为空操作，仅返回 *this。因此，对于插入迭代器，*pos 等价于 pos。
- 2. 赋值运算符的实现方式是将其转换为插入。实际上，插入迭代器会调用容器的 push_back()、push_front() 或 insert() 成员函数。

因此，对于插入迭代器，您可以编写 pos=value 而不是 *pos=value 来插入新值。但是，我在这里讨论的是输入迭代器的实现细节。赋予新值的正确表达式是 *pos=value。

同样，递增运算符实现为空操作，仅返回 *this。因此，您无法修改插入迭代器的位置。表 9.7 列出了插入迭代器的所有操作。

| 表达式 | 效果 |
| :--- | :--- |
| *iter | 空操作（返回 iter） |
| iter = value | 插入值 |
| ++iter | 空操作（返回 iter） |
| iter++ | 空操作（返回 iter） |

表 9.7. 插入迭代器的操作

C++ 标准库提供三种插入迭代器：后插入器、前插入器和通用插入器。它们在插入值的位置处理方式上有所不同。实际上，每种都使用不同的成员函数，该函数针对其所属的容器进行调用。因此，插入迭代器必须始终与其容器一起初始化。

每种插入迭代器都有一个用于创建和初始化的便捷函数。表 9.8 列出了插入迭代器的种类及其功能。

| 名称 | 类 | 调用的函数 | 创建 |
| :--- | :--- | :--- | :--- |
| 后插入器 | back_insert_iterator | push_back(value) | back_inserter(cont) |
| 前插入器 | front_insert_iterator | push_front(value) | front_inserter(cont) |
| 通用插入器 | insert_iterator | insert(pos, value) | inserter(cont, pos) |

表 9.8. 插入迭代器的种类

当然，容器必须提供插入迭代器调用的成员函数；否则，该种类的插入迭代器无法使用。出于此原因，后插入器仅适用于向量、双端队列、列表和字符串；前插入器仅适用于双端队列和列表。

### 后插入器

后插入器，或后插入迭代器，通过调用 push_back() 成员函数在容器末尾追加值（有关 push_back() 的详细信息，请参见第 8.7.1 节，第 415 页）。push_back() 仅适用于向量、双端队列、列表和字符串，因此这些是 C++ 标准库中可使用后插入器的唯一容器。

后插入器必须在创建时与其容器一起初始化。back_inserter() 函数提供了一种方便的方法来执行此操作。以下示例演示了后插入器的用法：

```
// iter/backinserter1.cpp

#include <vector>
#include <algorithm>
#include <iterator>
#include "print.hpp"
using namespace std;

int main()
{
    vector<int> coll;

    // create back inserter for coll
    // - inconvenient way
    back_insert_iterator<vector<int> > iter(coll);

    // insert elements with the usual iterator interface
    *iter = 1;
    iter++;
    *iter = 2;
    iter++;
    *iter = 3;

    PRINT_ELEMENTS(coll);

    // create back inserter and insert elements
    // - convenient way
    back_inserter(coll) = 44;
    back_inserter(coll) = 55;
    PRINT_ELEMENTS(coll);

    // use back inserter to append all elements again
    // - reserve enough memory to avoid reallocation
    coll.reserve(2*coll.size());
    copy (coll.begin(), coll.end(), // source
          back_inserter(coll));     // destination
    PRINT_ELEMENTS(coll);
}
```

程序输出如下：

1 2 3
1 2 3 44 55
1 2 3 44 55 1 2 3 44 55

请注意，在调用 copy() 之前，请勿忘记预留足够空间。原因是后插入器会插入元素，这可能会使指向同一向量的所有其他迭代器失效。因此，如果未预留足够空间，算法在运行时会使传递的源迭代器失效。

字符串也提供 STL 容器接口，包括 push_back()。因此，您可以使用后插入器向字符串追加字符。有关示例，请参见第 13.2.14 节，第 688 页。

