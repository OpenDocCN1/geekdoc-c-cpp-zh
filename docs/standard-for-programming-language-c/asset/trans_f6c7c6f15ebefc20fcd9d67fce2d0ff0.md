

```
void pop_front();
void pop_back();

iterator erase(const_iterator position);
iterator erase(const_iterator first, const_iterator last);
void swap(deque&)
    noexcept(allocator_traits<Allocator>::is_always_equal::value);
void clear() noexcept;
};
```

```
template <class T, class Allocator>
bool operator==(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
```

```
// 23.3.8.5. specialized algorithms
template <class T, class Allocator>
void swap(deque<T, Allocator>& x, deque<T, Allocator>& y)
    noexcept(noexcept(x.swap(y)));
}
```

## 23.3.8.2 deque 构造函数、拷贝和赋值

explicit deque(const Allocator&);

- 1. 效果：使用指定的分配器构造一个空的 deque。
- 2. 复杂度：常数时间。

explicit deque(size_type n, const Allocator& = Allocator());

- 3. 效果：使用指定的分配器构造一个带有 n 个默认插入元素的 deque。
- 4. 要求：T 必须满足 DefaultInsertable 要求才能插入到 *this 中。
- 5. 复杂度：与 n 成线性关系。

deque(size_type n, const T& value, const Allocator& = Allocator());

- 6. 效果：使用指定的分配器构造一个包含 n 个 value 副本的 deque。
- 7. 要求：T 必须满足 CopyInsertable 要求才能插入到 *this 中。
- 8. 复杂度：与 n 成线性关系。

template <class InputIterator>
deque(InputIterator first, InputIterator last, const Allocator& = Allocator());

- 9. 效果：使用指定的分配器构造一个等于范围 [first, last) 的 deque。
- 10. 复杂度：与 distance(first, last) 成线性关系。

## 23.3.8.3 deque 容量 [deque.capacity]

```
void resize(size_type sz);
```

效果：如果 sz < size()，则从序列中擦除最后 size() - sz 个元素。否则，向序列追加 sz - size() 个默认插入元素。
要求：T 必须满足 MoveInsertable 和 DefaultInsertable 要求才能插入到 *this 中。

```
void resize(size_type sz, const T& c);
```

效果：如果 sz < size()，则从序列中擦除最后 size() - sz 个元素。否则，向序列追加 sz - size() 个 c 的副本。
要求：T 必须满足 CopyInsertable 要求才能插入到 *this 中。

```
void shrink_to_fit();
```

要求：T 必须满足 MoveInsertable 要求才能插入到 *this 中。
效果：shrink_to_fit 是一个非约束性请求，用于减少内存使用，但不会改变序列的大小。[Note: 该请求是非约束性的，以允许针对特定实现的优化留有余地。— end note] 如果抛出的异常不是由非 CopyInsertable T 的移动构造函数抛出的，则没有任何效果。
复杂度：与序列的大小成线性关系。
备注：shrink_to_fit 会使指向序列中元素的所有引用、指针和迭代器失效。

## 23.3.8.4 deque 修改器 [deque.modifiers]

```
iterator insert(const_iterator position, const T& x);
iterator insert(const_iterator position, T&& x);
iterator insert(const_iterator position, size_type n, const T& x);
template <class InputIterator>
iterator insert(const_iterator position,
InputIterator first, InputIterator last);
iterator insert(const_iterator position,
initializer_list<T>);
```

```
template <class... Args> reference emplace_front(Args&&... args);
template <class... Args> reference emplace_back(Args&&... args);
template <class... Args> iterator emplace(const_iterator position, Args&&... args);
void push_front(const T& x);
void push_back(const T& x);
void push_front(T&& x);
void push_back(T&& x);
```

效果：在 deque 中间进行插入会使 deque 中所有元素的迭代器和引用失效。在 deque 的任一端进行插入会使 deque 的所有迭代器失效，但不会影响对 deque 中元素的引用的有效性。
备注：如果抛出的异常不是由 T 的拷贝构造函数、移动构造函数、赋值运算符或移动赋值运算符抛出的，则没有任何效果。如果在向任一端插入单个元素时抛出异常，则没有任何效果。否则，如果异常由非 CopyInsertable T 的移动构造函数抛出，则效果未指定。
复杂度：复杂度与插入的元素数量加上到 deque 开头和结尾的较短距离成线性关系。在 deque 开头或结尾插入单个元素始终需要常数时间，并且会导致对 T 的构造函数的单次调用。

## 23.3.8.5 deque 专用算法 [deque.special]

```
template <class T, class Allocator>
void swap(deque<T, Allocator>& x, deque<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
```

效果：等同于 x.swap(y)；

## 23.3.9 类模板 forward_list [forwardlist]

## 23.3.9.1 类模板 forward_list 概览 [forwardlist.overview]

forward_list 是一个支持正向迭代器的容器，允许在序列中的任何位置进行常数时间插入和擦除操作，存储管理自动处理。不支持对列表元素进行快速随机访问。[Note: 其目的是使 forward_list 相对于手写的 C 风格单链表没有空间或时间开销。与该目标冲突的特性已被省略。— end note]

forward_list 满足容器（表 83）的所有要求，但不提供 size() 成员函数，且 operator== 具有线性复杂度。forward_list 还满足分配器感知容器（表 86）的所有要求。此外，forward_list 提供 assign 成员函数（表 87）和若干可选容器要求（表 88）。此处仅提供对 forward_list 的那些在表中未描述的操作，或具有额外语义信息的操作的描述。

[Note: 修改任何列表都需要访问感兴趣元素的前一个元素，但在 forward_list 中没有常数时间访问前一个元素的方法。因此，被修改的范围（例如提供给 erase 和 splice 的范围）在开头必须是开放的。— end note]

```
namespace std {
template <class T, class Allocator = allocator<T>>
class forward_list {
public:
// types:
using value_type = T;
using allocator_type = Allocator;
using pointer = typename allocator_traits<Allocator>::pointer;
using const_pointer = typename allocator_traits<Allocator>::const_pointer;
using reference = value_type&;
using const_reference = const value_type&;
```

