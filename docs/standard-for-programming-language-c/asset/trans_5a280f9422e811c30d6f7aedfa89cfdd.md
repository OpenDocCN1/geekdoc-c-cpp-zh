

- 1. 要求：范围 [first, last - 1) 应为有效堆。*first 的类型应满足 MoveConstructible 要求（表 23）和 MoveAssignable 要求（表 25）。
- 2. 效果：将位置 last - 1 中的值放入生成的堆 [first, last) 中。
- 3. 复杂度：比较次数最多为 log(last - first) 次。

## 25.7.7.2 pop_heap

```cpp
template<class RandomAccessIterator>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last,
              Compare comp);
```

- 1. 要求：范围 [first, last) 应为有效非空堆。RandomAccessIterator 应满足 ValueSwappable（17.5.3.2）的要求。*first 的类型应满足 MoveConstructible（表 23）和 MoveAssignable（表 25）的要求。
- 2. 效果：交换位置 first 处的值与位置 last - 1 处的值，并将 [first, last - 1) 转换为堆。
- 3. 复杂度：比较次数最多为 2 log(last - first) 次。

## 25.7.7.3 make_heap

```cpp
template<class RandomAccessIterator>
void make_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void make_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1. 要求：*first 的类型应满足 MoveConstructible（表 23）和 MoveAssignable（表 25）的要求。
- 2. 效果：根据范围 [first, last) 构造一个堆。
- 3. 复杂度：比较次数最多为 3(last - first) 次。

## 25.7.7.4 sort_heap

```cpp
template<class RandomAccessIterator>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1. 要求：范围 [first, last) 应为有效堆。RandomAccessIterator 应满足 ValueSwappable（17.5.3.2）的要求。*first 的类型应满足 MoveConstructible（表 23）和 MoveAssignable（表 25）的要求。
- 2. 效果：对堆 [first, last) 中的元素进行排序。
- 3. 复杂度：比较次数最多为 N log(N) 次，其中 N = last - first。

## 25.7.7.5 is_heap

```cpp
template<class RandomAccessIterator>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last);
```

- 1 返回：is_heap_until(first, last) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last);
```

- 2 返回：is_heap_until(std::forward<ExecutionPolicy>(exec), first, last) == last

```cpp
template<class RandomAccessIterator, class Compare>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 3 返回：is_heap_until(first, last, comp) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 4 返回：
  is_heap_until(std::forward<ExecutionPolicy>(exec), first, last, comp) == last

```cpp
template<class RandomAccessIterator>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class ExecutionPolicy, class RandomAccessIterator>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
```

```cpp
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
```

- 5 返回：如果 (last - first) < 2，则返回 last。否则，返回 [first, last) 中使得范围 [first, i) 为堆的最后一个迭代器 i。

- 6 复杂度：线性。

## 25.7.8 最小值和最大值 [alg.min.max]

```cpp
template<class T> constexpr const T& min(const T& a, const T& b);
template<class T, class Compare>
  constexpr const T& min(const T& a, const T& b, Compare comp);
```

- 1 要求：对于第一种形式，类型 T 应满足 LessThanComparable（表 21）。
- 2 返回：较小的值。
- 3 备注：当参数等价时，返回第一个参数。
- 4 复杂度：恰好进行一次比较。

```cpp
template<class T>
  constexpr T min(initializer_list<T> t);
template<class T, class Compare>
  constexpr T min(initializer_list<T> t, Compare comp);
```

- 5 要求：T 应满足 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 应满足 LessThanComparable。
- 6 返回：initializer_list 中的最小值。
- 7 备注：当多个参数与最小值等价时，返回最左侧参数的副本。
- 8 复杂度：恰好进行 t.size() - 1 次比较。

```cpp
template<class T> constexpr const T& max(const T& a, const T& b);
template<class T, class Compare>
constexpr const T& max(const T& a, const T& b, Compare comp);
```

- 1 要求：对于第一种形式，类型 T 应满足 LessThanComparable（表 21）。
- 2 返回：较大的值。
- 3 备注：当参数等价时，返回第一个参数。
- 4 复杂度：恰好进行一次比较。

```cpp
template<class T>
constexpr T max(initializer_list<T> t);
template<class T, class Compare>
constexpr T max(initializer_list<T> t, Compare comp);
```

- 5 要求：T 应满足 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 应满足 LessThanComparable。
- 6 返回：initializer_list 中的最大值。
- 7 备注：当多个参数与最大值等价时，返回最左侧参数的副本。
- 8 复杂度：恰好进行 t.size() - 1 次比较。

```cpp
template<class T> constexpr pair<const T&, const T&> minmax(const T& a, const T& b);
template<class T, class Compare>
constexpr pair<const T&, const T&> minmax(const T& a, const T& b, Compare comp);
```

- 1 要求：对于第一种形式，类型 T 应满足 LessThanComparable（表 21）。
- 2 返回：如果 b 小于 a，则返回 pair<const T&, const T&>(b, a)，否则返回 pair<const T&, const T&>(a, b)。
- 3 备注：当参数等价时，返回 pair<const T&, const T&>(a, b)。
- 4 复杂度：恰好进行一次比较。

```cpp
template<class T>
constexpr T minmax(initializer_list<T> t);
template<class T, class Compare>
constexpr pair<T, T> minmax(initializer_list<T> t, Compare comp);
```

- 5 要求：T 应满足 CopyConstructible 且 t.size() > 0。对于第一种形式，类型 T 应满足 LessThanComparable。
- 6 返回：返回 pair<T, T>(x, y)，其中 x 为初始化列表中最小的值，y 为最大的值。
- 7 备注：当多个参数与最小值等价时，x 为最左侧参数的副本；当多个参数与最大值等价时，y 为最右侧参数的副本。
- 8 复杂度：最多对相应的谓词进行 (3/2)t.size() 次调用。

```cpp
template<class ForwardIterator>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator min_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last,
                                      Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator min_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last,
                            Compare comp);
```

- 25 返回：在范围 [first, last) 中第一个迭代器 i，使得对于范围 [first, last) 中的每个迭代器 j，以下相应条件成立：!(*j < *i) 或 comp(*j, *i) == false。如果 first == last，则返回 last。

- 26 复杂度：恰好对相应的比较进行 max(last - first - 1, 0) 次调用。

```cpp
template<class ForwardIterator>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator max_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last,
                                      Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator max_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last,
                            Compare comp);
```

- 27 返回：在范围 [first, last) 中第一个迭代器 i，使得对于范围 [first, last) 中的每个迭代器 j，以下相应条件成立：!(*i < *j) 或 comp(*i, *j) == false。如果 first == last，则返回 last。

- 28 复杂度：恰好对相应的比较进行 max(last - first - 1, 0) 次调用。

```cpp
template<class ForwardIterator>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
               ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last, Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
               ForwardIterator first, ForwardIterator last, Compare comp);
```

- 29 返回：如果 [first, last) 为空，则返回 make_pair(first, first)，否则返回 make_pair(m, M)，其中 m 是 [first, last) 中第一个迭代器，使得范围内没有迭代器指向更小的元素；M 是 [first, last) 中最后一个迭代器，使得范围内没有迭代器指向更大的元素。

266) 此行为与 max_element() 的行为有意不同。

