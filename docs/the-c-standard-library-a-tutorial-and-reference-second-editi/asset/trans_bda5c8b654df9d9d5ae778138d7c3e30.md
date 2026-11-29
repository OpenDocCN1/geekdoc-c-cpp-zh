

| 操作 | 效果 |
| :--- | :--- |
| `c.push_front(elem)` | 在开头插入 `elem` 的副本 |
| `c.pop_front()` | 删除第一个元素（不返回它） |
| `c.insert_after(pos, elem)` | 在迭代器位置 `pos` 之后插入 `elem` 的副本，并返回新元素的位置 |
| `c.insert_after(pos, n, elem)` | 在迭代器位置 `pos` 之后插入 `n` 个 `elem` 的副本，并返回第一个新元素的位置（如果没有新元素，则返回 `pos`） |
| `c.insert_after(pos, beg, end)` | 在迭代器位置 `pos` 之后插入范围 `[beg,end)` 中所有元素的副本，并返回最后一个新元素的位置（如果没有新元素，则返回 `pos`） |
| `c.insert_after(pos, initlist)` | 在迭代器位置 `pos` 之后插入初始化列表 `initlist` 中所有元素的副本，并返回第一个新元素的位置（如果没有新元素，则返回 `pos`） |
| `c.emplace_after(pos, args...)` | 在迭代器位置 `pos` 之后插入一个用 `args` 初始化的元素的副本，并返回新元素的位置（自 C++11 起） |
| `c.emplace_front(args ...)` | 在开头插入一个用 `args` 初始化的元素的副本（不返回任何内容；自 C++11 起） |
| `c.erase_after(pos)` | 删除迭代器位置 `pos` 之后的元素（不返回任何内容） |
| `c.erase_after(beg, end)` | 删除范围 `[beg,end)` 中的所有元素（不返回任何内容） |
| `c.remove(val)` | 删除所有值为 `val` 的元素 |
| `c.remove_if(op)` | 删除所有使 `op(elem)` 为 true 的元素 |
| `c.resize(num)` | 将元素数量更改为 `num`（如果 `size()` 增长，新元素由其默认构造函数创建） |
| `c.resize(num, elem)` | 将元素数量更改为 `num`（如果 `size()` 增长，新元素是 `elem` 的副本） |
| `c.clear()` | 删除所有元素（清空容器） |

表 7.32. 前向列表的插入和删除操作

![](img/12dcf0d57e9ed461434b4913ccb9487f_319_0.png)

图 7.9. 在前向列表开头插入元素

## 查找并删除或插入

单向链表的缺点在于你只能向前遍历，当试图查找一个元素以便在其中插入或删除内容时，这一缺点会更加严重。问题在于，当你找到该元素时，你已经走得太远了，因为要在该位置插入或删除内容，你需要操作你要查找的元素之前的那个元素。因此，你必须通过判断下一个元素是否符合特定标准来查找元素。例如：

```cpp
// cont/forwardlistfind1.cpp
#include <forward_list>
#include "print.hpp"
using namespace std;

int main()
{
    forward_list<int> list = { 1, 2, 3, 4, 5, 97, 98, 99 };

    // find the position before the first even element
    auto posBefore = list.before_begin();
    for (auto pos=list.begin(); pos!=list.end(); ++pos, ++posBefore) {
        if (*pos % 2 == 0) {
            break; // element found
        }
    }

    // and insert a new element in front of the first even element
    list.insert_after(posBefore, 42);
    PRINT_ELEMENTS(list);
}
```

在这里，pos 遍历列表以查找特定元素，而 posBefore 始终位于 pos 之前，以便能够返回被查找元素之前的元素的位置（参见图 7.10）。因此，程序的输出如下：
1 42 2 3 4 5 97 98 99

或者，你可以使用迭代器的 next() 便捷函数，该函数自 C++11 起可用（参见第 9.3.2 节，第 443 页）：

```cpp
#include <iterator>
...
auto posBefore = list.before_begin();
for ( ; next(posBefore)!=list.end(); ++posBefore ) {
    if (*next(posBefore) % 2 == 0) {
        break; // element found
    }
}
```

![](img/12dcf0d57e9ed461434b4913ccb9487f_321_0.png)

图 7.10. 查找插入或删除的位置

如果你需要更频繁地执行此操作，你可以定义自己的算法来查找位于具有特定值或满足特定条件的元素之前的位置：

```cpp
// cont/findbefore.hpp

template <typename InputIterator, typename Tp>
inline InputIterator
find_before (InputIterator first, InputIterator last, const Tp& val)
{
  if (first==last) {
    return first;
  }

  InputIterator next(first);
  ++next;
  while (next!=last && !(*next==val)) {
    ++next;
    ++first;
  }

  return first;
}
```

```cpp
template <typename InputIterator, typename Pred>
inline InputIterator
find_before_if (InputIterator first, InputIterator last, Pred pred)
{
  if (first==last) {
    return first;
  }

  InputIterator next(first);
  ++next;
  while (next!=last && !pred(*next)) {
    ++next;
    ++first;
  }

  return first;
}
```

有了这些算法，你可以使用 lambda 表达式来查找相应的位置（完整示例请参见 cont/findfirst2.cpp）：

```cpp
// find the position before the first even element
auto posBefore = find_before_if (list.begin(), list.end(),
                                 [] (int i) {
                                     return i%2==0;
                                 });

// and insert a new element in front of it
list.insert_after(posBefore, 42);
```

你必须使用 before_begin() 返回的位置调用 find_before_if()。否则，你会跳过第一个元素。为了避免传入 begin() 时出现未定义行为，这些算法首先检查范围的开头是否等于结尾。更好的方法应该是让前向列表提供相应的成员函数，但不幸的是，情况并非如此。

## 拼接函数和更改元素顺序的函数

与列表一样，前向列表的优势在于你可以在常数时间内在任何位置删除和插入元素。如果你将元素从一个容器移动到另一个容器，这一优势会加倍，因为你只需重定向一些内部指针。因此，前向列表提供了几乎相同的成员函数来拼接列表或更改元素顺序。你可以调用这些操作在单个列表内部或两个列表之间移动元素，前提是列表具有相同的类型。与列表的唯一区别是提供了 splice_after() 而不是 splice()，因为传递的是拼接应用位置之前的元素的位置。

表 7.33 列出了这些函数。它们在第 8.8 节（第 420 页）中详细介绍。以下程序演示了如何为前向列表使用拼接函数。这里将前向列表 ll 中第一个值为 3 的元素移动到 l2 中第一个值为 99 的元素之前：

```cpp
// cont/forwardlistsplice1.cpp
#include <forward_list>
#include "print.hpp"
using namespace std;
int main()
{
    forward_list<int> ll = { 1, 2, 3, 4, 5 };
    forward_list<int> l2 = { 97, 98, 99 };
    // find 3 in ll
    auto pos1=ll.before_begin();
    for (auto pb1=ll.begin(); pb1 != ll.end(); ++pb1, ++pos1) {
        if (*pb1 == 3) {
            break; // found
        }
    }

    // find 99 in l2
    auto pos2=l2.before_begin();
    for (auto pb2=l2.begin(); pb2 != l2.end(); ++pb2, ++pos2) {
        if (*pb2 == 99) {
            break; //found
        }
    }

    // splice 3 from ll to l2 before 99
    ll.splice_after(pos2, l2, // destination
                    pos1); // source

    PRINT_ELEMENTS(ll, "ll: ");
    PRINT_ELEMENTS(l2, "l2: ");
}
```

| 操作 | 效果 |
| :--- | :--- |
| c.unique() | 删除值相同的连续元素的重复项 |
| c.unique(op) | 删除连续元素的重复项，其中 op() 返回 true |
| c.splice_after(pos, c2) | 将 c2 的所有元素移动到 c 中迭代器位置 pos 之后 |
| c.splice_after(pos, c2, c2pos) | 将 c2 中 c2pos 之后的元素移动到前向列表 c 中 pos 之后（c 和 c2 可以相同） |
| c.splice_after(pos, c2, c2beg, c2end) | 将 c2 中 c2beg 和 c2end 之间的所有元素（两者均不包含）移动到前向列表 c 中 pos 之后（c 和 c2 可以相同） |
| c.sort() | 使用 operator < 对所有元素进行排序 |
| c.sort(op) | 使用 op() 对所有元素进行排序 |
| c.merge(c2) | 假设两个容器中的元素均已排序，将 c2 的所有元素移动到 c 中，使所有元素合并并保持有序 |
| c.merge(c2, op) | 假设两个容器中的元素均已按排序条件 op() 排序，将 c2 的所有元素移动到 c 中，使所有元素合并并按 op() 保持有序 |
| c.reverse() | 反转所有元素的顺序 |

表 7.33. 前向列表的特殊修改操作

