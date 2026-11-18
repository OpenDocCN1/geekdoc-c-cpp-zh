

template <class InputIterator>
list(InputIterator first, InputIterator last,
const Allocator& = Allocator());
Effects: 构造一个等于范围 [first,last) 的列表。
Complexity: 与 distance(first, last) 成线性关系。
template <class InputIterator>
void assign(InputIterator first, InputIterator last);
Effects: 用范围 [first, last) 替换列表的内容。
void assign(size_type n, const T& t);
Effects: 用 n 个 t 的副本替换列表的内容。

## 23.3.5.3 列表容量

```
void resize(size_type sz);

Effects: If size() < sz, appends sz - size() value-initialized elements to the sequence. If sz <=
size(), equivalent to
list<T>::iterator it = begin();
advance(it, sz);
erase(it, end());

Requires: T shall be DefaultConstructible.

void resize(size_type sz, const T& c);

Effects:
if (sz > size())
insert(end(), sz-size(), c);
else if (sz < size()) {
iterator i = begin();
advance(i, sz);
erase(i, end());
}
else
; // do nothing

Requires: T shall be CopyInsertable into *this.
```

## 23.3.5.4 列表修改器

```
iterator insert(const_iterator position, const T& x);
iterator insert(const_iterator position, T&& x);
iterator insert(const_iterator position, size_type n, const T& x);
template <class InputIterator>
iterator insert(const_iterator position, InputIterator first,
InputIterator last);
iterator insert(const_iterator position,
initializer_list<T>);
template <class... Args> void emplace_front(Args&&... args);
template <class... Args> void emplace_back(Args&&... args);
```

§ 23.3.5.4

```
template <class... Args> iterator emplace(const_iterator position, Args&&... args);
void push_front(const T& x);
void push_front(T&& x);
void push_back(const T& x);
void push_back(T&& x);
```

- 1. 备注：不影响迭代器和引用的有效性。如果抛出异常，则没有任何效果。
- 2. 复杂度：向列表中插入单个元素需要常数时间，且恰好调用一次 T 的构造函数。向列表中插入多个元素的复杂度与插入的元素数量成线性关系，且对 T 的拷贝构造函数或移动构造函数的调用次数恰好等于插入的元素数量。

```
iterator erase(const_iterator position);
iterator erase(const_iterator first, const_iterator last);

void pop_front();
void pop_back();
void clear() noexcept;
```

- 3. 效果：仅使被擦除元素的迭代器和引用失效。
- 4. 抛出：无。
- 5. 复杂度：擦除单个元素是常数时间操作，且仅调用一次 T 的析构函数。擦除列表中的一个范围是与范围大小成线性时间的操作，且对类型 T 的析构函数的调用次数恰好等于范围的大小。

## 23.3.5.5 列表操作 [list.ops]

- 1. 由于列表允许从列表中间快速插入和擦除，因此为它们提供了某些专用操作。265)
- 2. list 提供三个 splice 操作，用于以破坏性方式将元素从一个列表移动到另一个列表。如果 get_allocator() != x.get_allocator()，则 splice 操作的行为未定义。

```
void splice(const_iterator position, list<T,Allocator>& x);
void splice(const_iterator position, list<T,Allocator>&& x);
```

- 3. 要求：&x != this。
- 4. 效果：将 x 的内容插入到 position 之前，x 变为空。指向 x 中已移动元素的指针和引用现在仍指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而非 x 的迭代器。
- 5. 抛出：无。
- 6. 复杂度：常数时间。

```
void splice(const_iterator position, list<T,Allocator>& x, const_iterator i);
void splice(const_iterator position, list<T,Allocator>&& x, const_iterator i);
```

- 7. 效果：将列表 x 中由 i 指向的元素插入到 position 之前，并从 x 中移除该元素。如果 position == i 或 position == ++i，结果不变。指向 *i 的指针和引用继续指向同一个元素，但作为 *this 的成员。指向 *i 的迭代器（包括 i 本身）继续指向同一个元素，但现在表现为 *this 的迭代器，而非 x 的迭代器。
- 8. 要求：i 是 x 的有效可解引用迭代器。
- 9. 抛出：无。
- 10. 复杂度：常数时间。

```
void splice(const_iterator position, list<T,Allocator>& x, const_iterator first,
 const_iterator last);
void splice(const_iterator position, list<T,Allocator>&& x, const_iterator first,
 const_iterator last);
```

- 11. 效果：将范围 [first,last) 中的元素插入到 position 之前，并从 x 中移除这些元素。
- 12. 要求：[first, last) 是 x 中的有效范围。如果 position 是范围 [first,last) 中的迭代器，则结果未定义。指向 x 中已移动元素的指针和引用现在仍指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而非 x 的迭代器。
- 13. 抛出：无。
- 14. 复杂度：如果 &x == this，则为常数时间；否则为线性时间。

```
void remove(const T& value);
template <class Predicate> void remove_if(Predicate pred);
```

- 15. 效果：擦除列表中由列表迭代器 i 引用的所有满足以下条件的元素：*i == value，pred(*i) != false。仅使被擦除元素的迭代器和引用失效。
- 16. 抛出：除非 *i == value 或 pred(*i) != false 抛出异常，否则不抛出。
- 17. 备注：稳定。
- 18. 复杂度：恰好 size() 次对应谓词的应用。

```
void unique();
template <class BinaryPredicate> void unique(BinaryPredicate binary_pred);
```

- 19. 效果：擦除由范围 [first + 1,last) 中的迭代器 i 引用的每个连续相等元素组中除第一个元素外的所有元素，条件为 *i == *(i-1)（适用于无参数版本的 unique）或 pred(*i, *(i - 1))（适用于带谓词参数版本的 unique）成立。仅使被擦除元素的迭代器和引用失效。
- 20. 抛出：除非 *i == *(i-1) 或 pred(*i, *(i - 1)) 抛出异常，否则不抛出。
- 21. 复杂度：如果范围 [first, last) 不为空，则恰好应用 (last - first) - 1 次对应的谓词，否则不应用谓词。

```
void merge(list<T,Allocator>& x);
void merge(list<T,Allocator>&& x);
template <class Compare> void merge(list<T,Allocator>& x, Compare comp);
template <class Compare> void merge(list<T,Allocator>&& x, Compare comp);
```

- 22. 要求：comp 应定义严格弱序（25.4），且列表和参数列表均应根据此顺序排序。

§ 23.3.5.5

效果：如果 (&x == this) 则不执行任何操作；否则，合并两个已排序范围 [begin(), end()) 和 [x.begin(), x.end())。结果是一个范围，其中元素将按照 comp 定义的顺序以非递减顺序排序；也就是说，对于范围中除第一个元素外的每个迭代器 i，条件 comp(*i, *(i - 1)) 将为 false。指向 x 中已移动元素的指针和引用现在仍指向相同的元素，但作为 *this 的成员。指向已移动元素的迭代器将继续指向其元素，但现在表现为 *this 的迭代器，而非 x 的迭代器。

备注：稳定。如果 (&x != this)，合并后范围 [x.begin(), x.end()) 为空。此操作不复制任何元素。如果 this->get_allocator() != x.get_allocator()，则行为未定义。

复杂度：如果 (&x == this)，则最多应用 size() + x.size() - 1 次 comp；否则，不执行 comp 的应用。如果比较以外的操作抛出异常，则没有任何效果。

```
void reverse() noexcept;
```

效果：反转列表中元素的顺序。不影响迭代器和引用的有效性。

复杂度：线性时间。

```
template <class Compare> void sort(Compare comp);
```

要求：operator<（适用于第一个版本）或 comp（适用于第二个版本）应定义严格弱序（25.4）。

效果：根据 operator< 或 Compare 函数对象对列表进行排序。不影响迭代器和引用的有效性。

备注：稳定。

复杂度：大约 N log(N) 次比较，其中 N == size()。

## 23.3.5.6 列表专用算法

```
template <class T, class Allocator> void swap(list<T,Allocator>& x, list<T,Allocator>& y);
```

效果：x.swap(y)；

## 23.3.6 类模板 vector

### 23.3.6.1 类模板 vector 概述

vector 是一种序列容器，支持随机访问迭代器。此外，它在末端支持（摊销）常数时间插入和擦除操作；中间的插入和擦除需要线性时间。存储管理自动处理，尽管可以提供提示以提高效率。vector 的元素连续存储，这意味着如果 v 是 vector<T, Allocator>，其中 T 是 bool 以外的某个类型，则对于所有 0 <= n < v.size()，它遵循恒等式 &v[n] == &v[0] + n。

vector 满足容器和可逆容器（在 23.2 中的两个表格给出）的所有要求，以及序列容器的要求，包括大部分可选序列容器要求（23.2.3），以及

§ 23.3.6.1

