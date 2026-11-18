

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
 class ForwardIterator,
 class Compare>
set_symmetric_difference(ExecutionPolicy&& exec,
 ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2,
 ForwardIterator result, Compare comp);
```

- 1 要求: 生成的范围不得与原始范围中的任何一个重叠。
- 2 效果: 将范围 [first1, last1) 中不存在于范围 [first2, last2) 中的元素，以及范围 [first2, last2) 中不存在于范围 [first1, last1) 中的元素，复制到从 result 开始的范围。构造范围中的元素已排序。
- 3 返回值: 构造范围的末尾。
- 4 复杂度: 最多进行 2 * ((last1 - first1) + (last2 - first2)) - 1 次比较。
- 5 备注: 如果 [first1, last1) 包含 m 个互相等价的元素，且 [first2, last2) 包含 n 个与它们等价的元素，则 |m - n| 个这样的元素将被复制到输出范围：如果 m > n，则从 [first1, last1) 中复制最后 m - n 个元素；如果 m < n，则从 [first2, last2) 中复制最后 n - m 个元素。

## 28.7.7 堆操作

堆是两个随机访问迭代器 [a, b) 之间范围内元素的一种特定组织方式，使得：

- (1.1) — 当 N = b - a 时，对于所有 i，0 < i < N，comp(a[⌊(i-1)/2⌋], a[i]) 为 false。
- (1.2) — *a 可通过 pop_heap() 移除，或通过 push_heap() 添加新元素，时间复杂度为 O(log N)。

- 2 这些特性使堆作为优先队列非常有用。
- 3 make_heap() 将范围转换为堆，sort_heap() 将堆转换为有序序列。

### 28.7.7.1 push_heap

```cpp
template<class RandomAccessIterator>
void push_heap(RandomAccessIterator first, RandomAccessIterator last);

template<class RandomAccessIterator, class Compare>
void push_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1 要求: 范围 [first, last - 1) 必须是有效堆。*first 的类型必须满足 MoveConstructible 要求（表 23）和 MoveAssignable 要求（表 25）。
- 2 效果: 将位置 last - 1 中的值放入生成的堆 [first, last) 中。
- 3 复杂度: 最多进行 log(last - first) 次比较。

### 28.7.7.2 pop_heap

```cpp
template<class RandomAccessIterator>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last);

template<class RandomAccessIterator, class Compare>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last,
              Compare comp);
```

- 1 要求: 范围 [first, last) 必须是有效非空堆。RandomAccessIterator 必须满足 ValueSwappable 要求（20.5.3.2）。*first 的类型必须满足 MoveConstructible 要求（表 23）和 MoveAssignable 要求（表 25）。
- 2 效果: 交换位置 first 与位置 last - 1 中的值，并将 [first, last - 1) 转换为堆。
- 3 复杂度: 最多进行 2log(last - first) 次比较。

### 28.7.7.3 make_heap [make.heap]

```cpp
template<class RandomAccessIterator>
void make_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void make_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1 要求: *first 的类型必须满足 MoveConstructible 要求（表 23）和 MoveAssignable 要求（表 25）。
- 2 效果: 根据范围 [first, last) 构造堆。
- 3 复杂度: 最多进行 3(last - first) 次比较。

### 28.7.7.4 sort_heap [sort.heap]

```cpp
template<class RandomAccessIterator>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1 要求: 范围 [first, last) 必须是有效堆。RandomAccessIterator 必须满足 ValueSwappable 要求（20.5.3.2）。*first 的类型必须满足 MoveConstructible 要求（表 23）和 MoveAssignable 要求（表 25）。
- 2 效果: 对范围 [first, last) 中的元素进行排序。
- 3 复杂度: 最多进行 N log N 次比较，其中 N = last - first。

### 28.7.7.5 is_heap [is.heap]

```cpp
template<class RandomAccessIterator>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last);
```

- 返回值: is_heap_until(first, last) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last);
```

- 返回值: is_heap_until(std::forward<ExecutionPolicy>(exec), first, last) == last

```cpp
template<class RandomAccessIterator, class Compare>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 返回值: is_heap_until(first, last, comp) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 4 返回值: is_heap_until(std::forward<ExecutionPolicy>(exec), first, last, comp) == last

```cpp
template<class RandomAccessIterator>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last);
template<class ExecutionPolicy, class RandomAccessIterator>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last);
template<class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
```

- 5 返回值: 如果 (last - first) < 2，则返回 last。否则，返回 [first, last] 中使得范围 [first, i) 为堆的最后一个迭代器 i。
- 6 复杂度: 线性。

## 28.7.8 最小值和最大值 [alg.min.max]

```cpp
template<class T> constexpr const T& min(const T& a, const T& b);
template<class T, class Compare>
constexpr const T& min(const T& a, const T& b, Compare comp);
```

- 1 要求: 对于第一种形式，类型 T 必须是 LessThanComparable（表 21）。
- 2 返回值: 较小的值。
- 3 备注: 当参数等价时，返回第一个参数。
- 4 复杂度: 正好进行一次比较。

```cpp
template<class T>
constexpr T min(initializer_list<T> t);
template<class T, class Compare>
constexpr T min(initializer_list<T> t, Compare comp);
```

- 5 要求: T 必须是 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 必须是 LessThanComparable。
- 6 返回值: initializer_list 中的最小值。
- 7 备注: 当多个参数与最小值等价时，返回最左侧参数的副本。
- 8 复杂度: 正好进行 t.size() - 1 次比较。

```cpp
template<class T> constexpr const T& max(const T& a, const T& b);
template<class T, class Compare>
constexpr const T& max(const T& a, const T& b, Compare comp);
```

- 9 要求: 对于第一种形式，类型 T 必须是 LessThanComparable（表 21）。
- 10 返回值: 较大的值。
- 备注: 当参数等价时，返回第一个参数。
- 复杂度: 正好进行一次比较。

```cpp
template<class T>
constexpr const T& max(initializer_list<T> t);
template<class T, class Compare>
constexpr const T& max(initializer_list<T> t, Compare comp);
```

- 要求: T 必须是 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 必须是 LessThanComparable。
- 返回值: initializer_list 中的最大值。
- 备注: 当多个参数与最大值等价时，返回最左侧参数的副本。
- 复杂度: 正好进行 t.size() - 1 次比较。

```cpp
template<class T>
constexpr pair<const T&, const T&> minmax(const T& a, const T& b);
template<class T, class Compare>
constexpr pair<const T&, const T&> minmax(const T& a, const T& b, Compare comp);
```

- 要求: 对于第一种形式，类型 T 必须是 LessThanComparable（表 21）。
- 返回值: 如果 b 小于 a，则返回 pair<const T&, const T&>(a, b)，否则返回 pair<const T&, const T&>(b, a)。
- 备注: 当参数等价时，返回 pair<const T&, const T&>(a, b)。
- 复杂度: 正好进行一次比较。

```cpp
template<class T>
constexpr pair<T, T> minmax(initializer_list<T> t);
template<class T, class Compare>
constexpr pair<T, T> minmax(initializer_list<T> t, Compare comp);
```

- 要求: T 必须是 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 必须是 LessThanComparable。
- 返回值: pair<T, T>(x, y)，其中 x 具有 initializer_list 中的最小值，y 具有最大值。
- 备注: 当多个参数与最小值等价时，x 是最左侧参数的副本。当多个参数与最大值等价时，y 是最右侧参数的副本。
- 复杂度: 最多对相应的谓词进行 (3/2)t.size() 次调用。

```cpp
template<class ForwardIterator>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator min_element(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last);
template<class ForwardIterator, class Compare>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last, Compare comp);
template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator min_element(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last, Compare comp);
```

- 返回值: 范围 [first, last) 中第一个迭代器 i，使得对于范围 [first, last) 中的每个迭代器 j，以下相应条件成立：!(*j < *i) 或 comp(*j, *i) == false。

