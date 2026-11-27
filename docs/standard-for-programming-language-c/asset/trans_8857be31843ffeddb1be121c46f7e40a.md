

效果：仅使指向已删除元素的迭代器和引用失效。
抛出：无。
复杂度：删除单个元素是常数时间操作，仅调用一次 T 的析构函数。在列表中删除一个范围是关于范围大小的线性时间，且类型 T 的析构函数调用次数正好等于范围的大小。

## 23.3.10.5 list 操作 [list.ops]

由于列表允许从列表中间快速插入和删除，因此专门为它们提供了某些操作。259)

list 提供三个 splice 操作，用于以破坏性方式将元素从一个列表移动到另一个列表。如果 get_allocator() != x.get_allocator()，则 splice 操作的行为未定义。

```
void splice(const_iterator position, list& x);
void splice(const_iterator position, list&& x);
```

要求：&x != this。

效果：将 x 的内容插入到 position 之前，x 变为空。指向 x 中已移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续引用其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。

抛出：无。

复杂度：常数时间。

```
void splice(const_iterator position, list& x, const_iterator i);
```

要求：i 是 x 的有效可解引用迭代器。

效果：将列表 x 中由 i 指向的元素插入到 position 之前，并从 x 中删除该元素。如果 position == i 或 position == ++i，结果不变。指向 *i 的指针和引用继续引用同一个元素，但作为 *this 的成员。指向 *i 的迭代器（包括 i 本身）继续引用同一个元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。

抛出：无。

复杂度：常数时间。

```
void splice(const_iterator position, list& x, const_iterator first,
const_iterator last);
```

要求：[first, last) 是 x 中的有效范围。如果 position 是范围 [first, last) 中的迭代器，则程序行为未定义。

效果：将范围 [first, last) 中的元素插入到 position 之前，并从 x 中删除这些元素。指向 x 中已移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续引用其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。

抛出：无。

复杂度：如果 &x == this，则为常数时间；否则为线性时间。

```
void remove(const T& value);
```

259) 如 17.5.3.5 中规定，本节的要求仅适用于分配器相等的列表。

```
template <class Predicate> void remove_if(Predicate pred);
```

效果：删除列表中由列表迭代器 i 引用的所有元素，对于这些元素满足以下条件：*i == value，pred(*i) != false。仅使指向已删除元素的迭代器和引用失效。

抛出：除非 *i == value 或 pred(*i) != false 抛出异常，否则不抛出。

备注：稳定（17.5.5.7）。

复杂度：正好 size() 次相应谓词的应用。

```
void unique();
template <class BinaryPredicate> void unique(BinaryPredicate binary_pred);
```

效果：删除范围 [first + 1, last) 中由迭代器 i 引用的每个连续相等元素组中除第一个元素外的所有元素，对于无参数版本的 unique，条件为 *i == *(i-1)；对于带谓词参数版本的 unique，条件为 pred(*i, *(i - 1))。仅使指向已删除元素的迭代器和引用失效。

抛出：除非 *i == *(i-1) 或 pred(*i, *(i - 1)) 抛出异常，否则不抛出。

复杂度：如果范围 [first, last) 不为空，则正好 (last - first) - 1 次相应谓词的应用，否则不应用谓词。

```
void merge(list& x);
void merge(list&& x);
template <class Compare> void merge(list& x, Compare comp);
template <class Compare> void merge(list&& x, Compare comp);
```

要求：comp 应定义严格弱序（25.7），且列表和参数列表均应根据此顺序排序。

效果：如果 (&x == this) 则不执行任何操作；否则，合并两个已排序范围 [begin(), end()) 和 [x.begin(), x.end())。结果是一个范围，其中元素将按照 comp 定义的顺序以非递减顺序排序；也就是说，对于范围中除第一个以外的每个迭代器 i，条件 comp(*i, *(i - 1)) 将为 false。指向 x 中已移动元素的指针和引用现在指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续引用其元素，但现在表现为 *this 的迭代器，而不是 x 的迭代器。

备注：稳定（17.5.5.7）。如果 (&x == this)，操作后范围 [x.begin(), x.end()) 为空。此操作不复制任何元素。如果 get_allocator() != x.get_allocator()，行为未定义。

复杂度：如果 (&x != this)，最多 size() + x.size() - 1 次 comp 的应用；否则，不执行 comp 的应用。如果除比较外抛出异常，则无效果。

```
void reverse() noexcept;
```

效果：反转列表中元素的顺序。不影响迭代器和引用的有效性。

复杂度：线性时间。

```
void sort();
template <class Compare> void sort(Compare comp);
```

要求：operator<（针对第一个版本）或 comp（针对第二个版本）应定义严格弱序（25.7）。

效果：根据 operator< 或 Compare 函数对象对列表进行排序。不影响迭代器和引用的有效性。

备注：稳定（17.5.5.7）。

复杂度：大约 N log(N) 次比较，其中 N == size()。

## 23.3.10.6 list 专用算法

```
template <class T, class Allocator>
void swap(list<T, Allocator>& x, list<T, Allocator>& y)
noexcept(see below);
```

效果：等同于 x.swap(y)。

## 23.3.11 类模板 vector

### 23.3.11.1 类模板 vector 概述

vector 是一种序列容器，支持在末尾进行（摊销）常数时间插入和删除操作；在中间插入和删除需要线性时间。存储管理自动处理，尽管可以提供提示以提高效率。

vector 满足容器和可逆容器（在 23.2 的两个表中给出）的所有要求，满足序列容器的要求，包括大部分可选序列容器要求（23.2.3），满足分配器感知容器（表 86）的要求，并且对于非 bool 的元素类型，满足连续容器（23.2.1）的要求。例外是未提供 push_front、pop_front 和 emplace_front 成员函数。此处仅提供对 vector 的那些未在上述表格之一中描述的操作，或具有额外语义信息的操作的描述。

```
namespace std {
template <class T, class Allocator = allocator<T>>
class vector {
public:
// types:
using value_type = T;
using allocator_type = Allocator;
using pointer = typename allocator_traits<Allocator>::pointer;
using const_pointer = typename allocator_traits<Allocator>::const_pointer;
using reference = value_type&;
using const_reference = const value_type&;
using size_type = implementation-defined; // see 23.2
using difference_type = implementation-defined; // see 23.2
using iterator = implementation-defined; // see 23.2
using const_iterator = implementation-defined; // see 23.2
using reverse_iterator = std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
// 23.3.11.2, construct/copy/destroy
vector() noexcept(noexcept(Allocator())) : vector(Allocator()) { }
explicit vector(const Allocator&) noexcept;
explicit vector(size_type n, const Allocator& = Allocator());
vector(size_type n, const T& value, const Allocator& = Allocator());
template <class InputIterator>
vector(InputIterator first, InputIterator last, const Allocator& = Allocator());
vector(const vector& x);
vector(vector&& x) noexcept;
vector(const vector&, const Allocator&);
vector(vector&&, const Allocator&);
```

