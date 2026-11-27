

18 返回：指向新对象的迭代器。
iterator erase_after(const_iterator position);
19 要求：position 之后的迭代器可解引用。
20 效果：擦除 position 之后的迭代器所指向的元素。
21 返回：指向被擦除元素之后的元素的迭代器，如果不存在这样的元素，则返回 end()。
22 抛出：无。

iterator erase_after(const_iterator position, const_iterator last);
23 要求：范围 (position, last) 中的所有迭代器均可解引用。
24 效果：擦除范围 (position, last) 中的元素。
25 返回：last。
26 抛出：无。

void resize(size_type sz);
27 效果：如果 sz < distance(begin(), end())，则从列表中擦除最后 distance(begin(), end()) - sz 个元素。否则，在列表末尾插入 sz - distance(begin(), end()) 个默认插入的元素。
28 要求：T 必须可默认插入到 *this 中。

void resize(size_type sz, const value_type& c);
29 效果：如果 sz < distance(begin(), end())，则从列表中擦除最后 distance(begin(), end()) - sz 个元素。否则，在列表末尾插入 sz - distance(begin(), end()) 个 c 的副本。
30 要求：T 必须可复制插入到 *this 中。

void clear() noexcept;
31 效果：擦除范围 [begin(), end()) 中的所有元素。
32 备注：不会使尾后迭代器失效。

## 23.3.9.6 forward_list 操作

void splice_after(const_iterator position, forward_list& x);
void splice_after(const_iterator position, forward_list&& x);

- 1 要求：position 是 before_begin() 或是范围 [begin(), end()) 中的可解引用迭代器。
- get_allocator() == x.get_allocator()。
- 2 效果：将 x 的内容插入到 position 之后，x 变为空。指向 x 中移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。
- 3 抛出：无。
- 4 复杂度：O(distance(x.begin(), x.end()))

void splice_after(const_iterator position, forward_list& x, const_iterator i);
void splice_after(const_iterator position, forward_list&& x, const_iterator i);

- 5 要求：position 是 before_begin() 或是范围 [begin(), end()) 中的可解引用迭代器。i 之后的迭代器是 x 中的可解引用迭代器。get_allocator() == x.get_allocator()。效果：将 i 之后的元素插入到 *this 中，位于 i 之后。从 x 中移除该元素。如果 position == i 或 position == ++i，结果不变。指向 *++i 的指针和引用继续指向相同的元素，但作为 *this 的成员。指向 *++i 的迭代器继续指向相同的元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。
- 抛出：无。
- 复杂度：O(1)

```
void splice_after(const_iterator position, forward_list& x,
       const_iterator first, const_iterator last);
void splice_after(const_iterator position, forward_list&& x,
       const_iterator first, const_iterator last);
```

要求：position 是 before_begin() 或是范围 [begin(), end()) 中的可解引用迭代器。(first, last) 是 x 中的有效范围，且范围 (first, last) 中的所有迭代器均可解引用。position 不是范围 (first, last) 中的迭代器。get_allocator() == x.get_allocator()。效果：将范围 (first, last) 中的元素插入到 position 之后，并从 x 中移除这些元素。指向 x 中移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。
复杂度：O(distance(first, last))

```
void remove(const T& value);
template <class Predicate> void remove_if(Predicate pred);
```

效果：擦除列表中由列表迭代器 i 引用的所有满足以下条件的元素：*i == value（对于 remove()），pred(*i) 为 true（对于 remove_if()）。仅使被擦除元素的迭代器和引用失效。
抛出：除非相等比较或谓词抛出异常，否则不抛出。
备注：稳定（17.5.5.7）。
复杂度：正好 distance(begin(), end()) 次相应谓词的应用。

```
void unique();
template <class BinaryPredicate> void unique(BinaryPredicate pred);
```

效果：擦除范围 [first + 1, last) 中由迭代器 i 引用的每个连续相等元素组中除第一个元素外的所有元素，其中对于无参数版本，*i == *(i-1) 成立，或对于带谓词参数的版本，pred(*i, *(i - 1)) 成立。仅使被擦除元素的迭代器和引用失效。
抛出：除非相等比较或谓词抛出异常，否则不抛出。
复杂度：如果范围 [first, last) 不为空，则正好 (last - first) - 1 次相应谓词的应用，否则不应用谓词。

```
void merge(forward_list& x);
void merge(forward_list&& x);
template <class Compare> void merge(forward_list& x, Compare comp);
template <class Compare> void merge(forward_list&& x, Compare comp);
```

要求：comp 定义严格弱序（25.7），且 *this 和 x 均按此顺序排序。get_allocator() == x.get_allocator()。效果：合并两个已排序范围 [begin(), end()) 和 [x.begin(), x.end())。合并后 x 为空。如果除比较以外抛出异常，则无效果。指向 x 中移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。

- 备注：稳定（17.5.5.7）。如果 get_allocator() != x.get_allocator()，行为未定义。
- 复杂度：最多 distance(begin(), end()) + distance(x.begin(), x.end()) - 1 次比较。

```
void sort();
template <class Compare> void sort(Compare comp);
```

- 要求：operator<（对于无参数版本）或 comp（对于带比较参数的版本）定义严格弱序（25.7）。
- 效果：根据 operator< 或 comp 函数对象对列表进行排序。如果抛出异常，*this 中元素的顺序未指定。不影响迭代器和引用的有效性。
- 备注：稳定（17.5.5.7）。
- 复杂度：大约 N log N 次比较，其中 N 是 distance(begin(), end())。

```
void reverse() noexcept;
```

- 效果：反转列表中元素的顺序。不影响迭代器和引用的有效性。
- 复杂度：线性时间。

## 23.3.9.7 forward_list 专用算法 [forwardlist.spec]

```
template <class T, class Allocator>
void swap(forward_list<T, Allocator>& x, forward_list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
```

- 效果：仿佛通过 x.swap(y)。

## 23.3.10 类模板 list [list]

### 23.3.10.1 类模板 list 概述 [list.overview]

- list 是一种序列容器，支持双向迭代器，并允许在序列中的任何位置以常数时间进行插入和擦除操作，存储管理自动处理。与向量（23.3.11）和双端队列（23.3.8）不同，不支持对列表元素进行快速随机访问，但许多算法只需要顺序访问。

- list 满足容器、可逆容器（在 23.2 的两个表中给出）、序列容器（包括大部分可选序列容器要求（23.2.3））以及分配器感知容器（表 86）的所有要求。例外是 operator[] 和 at 成员函数，未提供。258) 此处仅提供对 list 的那些未在上述表格之一中描述的操作，或具有额外语义信息的操作的描述。

```
namespace std {
template <class T, class Allocator = allocator<T>>
class list {
public:
// types:
using value_type = T;
```

258) 这些成员函数仅由其迭代器为随机访问迭代器的容器提供。

