

要求：RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。
效果：对范围 [first, last) 中的元素进行排序。
复杂度：最多进行 N log(N) 次比较，其中 N = last - first，但如果有足够的额外内存，则仅进行 N log N 次比较。
备注：稳定 (20.5.5.7)。

### 28.7.1.3 partial_sort

```
template<class RandomAccessIterator>
void partial_sort(RandomAccessIterator first,
                  RandomAccessIterator middle,
                  RandomAccessIterator last);

template<class ExecutionPolicy, class RandomAccessIterator>
void partial_sort(ExecutionPolicy&& exec,
                  RandomAccessIterator first,
                  RandomAccessIterator middle,
                  RandomAccessIterator last);

template<class RandomAccessIterator, class Compare>
void partial_sort(RandomAccessIterator first,
                  RandomAccessIterator middle,
                  RandomAccessIterator last,
                  Compare comp);

template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
void partial_sort(ExecutionPolicy&& exec,
                  RandomAccessIterator first,
                  RandomAccessIterator middle,
                  RandomAccessIterator last,
                  Compare comp);
```

要求：RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。
效果：将范围 [first, last) 中的前 middle - first 个已排序元素放置到范围 [first, middle) 中。范围 (middle, last) 中的其余元素按未指定的顺序放置。
复杂度：大约进行 (last - first) * log(middle - first) 次比较。

### 28.7.1.4 partial_sort_copy

```
template<class InputIterator, class RandomAccessIterator>
partial_sort_copy(InputIterator first, InputIterator last,
                  RandomAccessIterator result_first,
                  RandomAccessIterator result_last);

template<class ExecutionPolicy, class ForwardIterator, class RandomAccessIterator>
RandomAccessIterator
partial_sort_copy(ExecutionPolicy&& exec,
                  ForwardIterator first, ForwardIterator last,
                  RandomAccessIterator result_first,
                  RandomAccessIterator result_last);

template<class InputIterator, class RandomAccessIterator,
class Compare>
RandomAccessIterator partial_sort_copy(InputIterator first, InputIterator last,
RandomAccessIterator result_first,
RandomAccessIterator result_last,
Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class RandomAccessIterator,
class Compare>
RandomAccessIterator partial_sort_copy(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last,
RandomAccessIterator result_first,
RandomAccessIterator result_last,
Compare comp);
```

- 1. 要求：RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*result_first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。
- 2. 效果：将前 min(last - first, result_last - result_first) 个已排序元素放置到范围 [result_first, result_first + min(last - first, result_last - result_first)) 中。
- 3. 返回：result_last 或 result_first + (last - first) 中较小的一个。
- 4. 复杂度：大约进行 (last - first) * log(min(last - first, result_last - result_first)) 次比较。

### 28.7.1.5 is_sorted [is.sorted]

```
template<class ForwardIterator>
bool is_sorted(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
bool is_sorted(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
bool is_sorted(ForwardIterator first, ForwardIterator last,
Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
bool is_sorted(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last,
Compare comp);

template<class ForwardIterator>
ForwardIterator is_sorted_until(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator is_sorted_until(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
ForwardIterator is_sorted_until(ForwardIterator first, ForwardIterator last,
Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator is_sorted_until(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last,
Compare comp);
```

- 1. 返回：is_sorted_until(first, last) == last
- 2. 返回：is_sorted_until(std::forward<ExecutionPolicy>(exec), first, last) == last
- 3. 返回：is_sorted_until(first, last, comp) == last
- 4. 返回：is_sorted_until(std::forward<ExecutionPolicy>(exec), first, last, comp) == last

返回：如果 (last - first) < 2，则返回 last。否则，返回 [first, last] 中使得范围 [first, i) 已排序的最后一个迭代器 i。
复杂度：线性。

### 28.7.2 Nth element [alg.nth.element]

```
template<class RandomAccessIterator>
void nth_element(RandomAccessIterator first, RandomAccessIterator nth,
RandomAccessIterator last);
template<class ExecutionPolicy, class RandomAccessIterator>
void nth_element(ExecutionPolicy&& exec,
RandomAccessIterator first, RandomAccessIterator nth,
RandomAccessIterator last);
template<class RandomAccessIterator, class Compare>
void nth_element(RandomAccessIterator first, RandomAccessIterator nth,
RandomAccessIterator last, Compare comp);
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
void nth_element(ExecutionPolicy&& exec,
RandomAccessIterator first, RandomAccessIterator nth,
RandomAccessIterator last, Compare comp);
```

要求：RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。

效果：nth_element 之后，nth 所指向位置的元素将是如果整个范围已排序时应处于该位置的元素，除非 nth == last。此外，对于范围 [first, nth) 中的每个迭代器 i 和范围 [nth, last) 中的每个迭代器 j，都有：!(*j < *i) 或 comp(*j, *i) == false。

复杂度：对于没有 ExecutionPolicy 的重载，平均为线性。对于带有 ExecutionPolicy 的重载，O(N) 次谓词应用和 O(N log N) 次交换，其中 N = last - first。

### 28.7.3 Binary search [alg.binary.search]

本节中的所有算法都是二分查找的版本，并假设被排序的序列是根据将搜索键绑定到隐式或显式比较函数参数所形成的表达式进行分区的。它们在非随机访问迭代器上工作，并尽量减少比较次数，对于所有类型的迭代器，比较次数都将是对数级的。它们特别适用于随机访问迭代器，因为这些算法在数据结构中执行对数级的步骤。对于非随机访问迭代器，它们执行线性数量的步骤。

### 28.7.3.1 lower_bound [lower.bound]

```
template<class ForwardIterator, class T>
ForwardIterator
lower_bound(ForwardIterator first, ForwardIterator last, const T& value);

template<class ForwardIterator, class T, class Compare>
ForwardIterator
lower_bound(ForwardIterator first, ForwardIterator last, const T& value,
            Compare comp);
```

- 1. 要求：[first, last) 中的元素 e 应根据表达式 e < value 或 comp(e, value) 进行分区。
- 2. 返回：范围 [first, last) 中最远的迭代器 i，使得对于范围 [first, i) 中的每个迭代器 j，以下相应条件成立：*j < value 或 comp(*j, value) != false。
- 3. 复杂度：最多进行 log2(last - first) + O(1) 次比较。

### 28.7.3.2 upper_bound

```
template<class ForwardIterator, class T>
ForwardIterator
upper_bound(ForwardIterator first, ForwardIterator last, const T& value);

template<class ForwardIterator, class T, class Compare>
ForwardIterator
upper_bound(ForwardIterator first, ForwardIterator last, const T& value,
            Compare comp);
```

- 1. 要求：[first, last) 中的元素 e 应根据表达式 !(value < e) 或 !comp(e, value) 进行分区。
- 2. 返回：范围 [first, last) 中最远的迭代器 i，使得对于范围 [first, i) 中的每个迭代器 j，以下相应条件成立：!(value < *j) 或 comp(value, *j) == false。
- 3. 复杂度：最多进行 log2(last - first) + O(1) 次比较。

### 28.7.3.3 equal_range

```
template<class ForwardIterator, class T>
pair<ForwardIterator, ForwardIterator>
equal_range(ForwardIterator first, ForwardIterator last, const T& value);

template<class ForwardIterator, class T, class Compare>
pair<ForwardIterator, ForwardIterator>
equal_range(ForwardIterator first, ForwardIterator last, const T& value,
            Compare comp);
```

- 1. 要求：[first, last) 中的元素 e 应根据表达式 e < value 和 !(value < e) 或 comp(e, value) 和 !comp(value, e) 进行分区。此外，对于 [first, last) 中的所有元素 e，e < value 应暗示 !(value < e)，或 comp(e, value) 应暗示 !comp(value, e)。
- 2. 返回：
  make_pair(lower_bound(first, last, value),
            upper_bound(first, last, value))
  或
  make_pair(lower_bound(first, last, value, comp),
            upper_bound(first, last, value, comp))
- 3. 复杂度：最多进行 2 * log2(last - first) + O(1) 次比较。

