

## 28.7.3.4 二分查找

```cpp
template<class ForwardIterator, class T>
  bool binary_search(ForwardIterator first, ForwardIterator last, const T& value);
template<class ForwardIterator, class T, class Compare>
  bool binary_search(ForwardIterator first, ForwardIterator last, const T& value,
                     Compare comp);
```

- 1 要求：[first, last) 中的元素 e 关于表达式 e < value 和 !(value < e) 或 comp(e, value) 和 !comp(value, e) 已分区。此外，对于 [first, last) 中的所有元素 e，e < value 意味着 !(value < e) 或 comp(e, value) 意味着 !comp(value, e)。

- 2 返回：如果在范围 [first, last) 中存在满足相应条件的迭代器 i，则返回 true：!(*i < value) && !(value < *i) 或 comp(*i, value) == false && comp(value, *i) == false。

- 3 复杂度：最多进行 log2(last - first) + O(1) 次比较。

## 28.7.4 分区

```cpp
template <class InputIterator, class Predicate>
  bool is_partitioned(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class ForwardIterator, class Predicate>
  bool is_partitioned(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last, Predicate pred);
```

- 1 要求：对于没有 ExecutionPolicy 的重载，InputIterator 的值类型应可转换为 Predicate 的参数类型。对于带有 ExecutionPolicy 的重载，ForwardIterator 的值类型应可转换为 Predicate 的参数类型。

- 2 返回：如果 [first, last) 为空，或 [first, last) 由 pred 分区，则返回 true，即所有满足 pred 的元素都出现在不满足 pred 的元素之前。

- 3 复杂度：线性。最多调用 last - first 次 pred。

```cpp
template<class ForwardIterator, class Predicate>
  ForwardIterator partition(ForwardIterator first, ForwardIterator last, Predicate pred);
template<class ExecutionPolicy, class ForwardIterator, class Predicate>
  ForwardIterator partition(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last, Predicate pred);
```

- 4 要求：ForwardIterator 应满足 ValueSwappable (20.5.3.2) 的要求。

- 5 效果：将范围 [first, last) 中所有满足 pred 的元素放在所有不满足 pred 的元素之前。

- 6 返回：一个迭代器 i，使得对于范围 [first, i) 中的每个迭代器 j，pred(*j) != false，且对于范围 [i, last) 中的每个迭代器 k，pred(*k) == false。

- 7 复杂度：设 N = last - first：

- (7.1) 对于没有 ExecutionPolicy 的重载，恰好调用 N 次谓词。如果 ForwardIterator 满足 BidirectionalIterator 要求，则最多交换 N/2 次，否则最多交换 N 次。

- (7.2) 对于带有 ExecutionPolicy 的重载，O(N log N) 次交换和 O(N) 次谓词调用。

```cpp
template<class BidirectionalIterator, class Predicate>
BidirectionalIterator
stable_partition(BidirectionalIterator first, BidirectionalIterator last,
                 Predicate pred);
template<class ExecutionPolicy, class BidirectionalIterator, class Predicate>
BidirectionalIterator
stable_partition(ExecutionPolicy&& exec,
                 BidirectionalIterator first, BidirectionalIterator last,
                 Predicate pred);
```

要求：BidirectionalIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。

效果：将范围 [first, last) 中所有满足 pred 的元素放在所有不满足 pred 的元素之前。

返回：一个迭代器 i，使得对于范围 [first, i) 中的每个迭代器 j，pred(*j) != false，且对于范围 [i, last) 中的每个迭代器 k，pred(*k) == false。两组元素的相对顺序均保持不变。

复杂度：设 N = last - first：

- 对于没有 ExecutionPolicy 的重载，最多进行 N log N 次交换，但如果有足够的额外内存，则仅进行 O(N) 次交换。恰好调用 N 次谓词。

- 对于带有 ExecutionPolicy 的重载，O(N log N) 次交换和 O(N) 次谓词调用。

```cpp
template <class InputIterator, class OutputIterator1,
              class OutputIterator2>
pair<OutputIterator1, OutputIterator2>
partition_copy(InputIterator first, InputIterator last,
               OutputIterator1 out_true, OutputIterator2 out_false,
               Predicate pred);
```

```cpp
template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator1,
              class ForwardIterator2>
pair<ForwardIterator1, ForwardIterator2>
partition_copy(ExecutionPolicy&& exec,
               ForwardIterator1 first, ForwardIterator1 last,
               ForwardIterator2 out_true, ForwardIterator2 out_false,
               Predicate pred);
```

要求：

- 对于没有 ExecutionPolicy 的重载，InputIterator 的值类型应为 CopyAssignable (表 26)，且应可写入 (27.2.1) 到 out_true 和 out_false 输出迭代器，且应可转换为 Predicate 的参数类型。

- 对于带有 ExecutionPolicy 的重载，ForwardIterator 的值类型应为 CopyAssignable，且应可写入到 out_true 和 out_false 正向迭代器，且应可转换为 Predicate 的参数类型。[注意：如果 ForwardIterator 的值类型不是 CopyConstructible，可能会有性能开销。—— 结束注意]

- 对于两个重载，输入范围不得与任一输出范围重叠。

效果：对于 [first, last) 中的每个迭代器 i，如果 pred(*i) 为 true，则将 *i 复制到从 out_true 开始的输出范围，否则复制到从 out_false 开始的输出范围。

返回：一个对 p，使得 p.first 是从 out_true 开始的输出范围的末尾，p.second 是从 out_false 开始的输出范围的末尾。

复杂度：恰好调用 last - first 次 pred。

```cpp
template<class ForwardIterator, class Predicate>
ForwardIterator partition_point(ForwardIterator first,
ForwardIterator last,
Predicate pred);
```

要求：ForwardIterator 的值类型应可转换为 Predicate 的参数类型。[first, last) 应由 pred 分区，即所有满足 pred 的元素都应出现在不满足 pred 的元素之前。

返回：一个迭代器 mid，使得 all_of(first, mid, pred) 和 none_of(mid, last, pred) 均为 true。

复杂度：O(log(last - first)) 次 pred 调用。

## 28.7.5 归并

```cpp
template<class InputIterator1, class InputIterator2,
class OutputIterator>
OutputIterator
merge(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
OutputIterator result);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
class ForwardIterator>
ForwardIterator
merge(ExecutionPolicy&& exec,
ForwardIterator1 first1, ForwardIterator1 last1,
ForwardIterator2 first2, ForwardIterator2 last2,
ForwardIterator result);
```

```cpp
template<class InputIterator1, class InputIterator2,
class OutputIterator, class Compare>
OutputIterator
merge(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
OutputIterator result, Compare comp);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
class ForwardIterator, class Compare>
ForwardIterator
merge(ExecutionPolicy&& exec,
ForwardIterator1 first1, ForwardIterator1 last1,
ForwardIterator2 first2, ForwardIterator2 last2,
ForwardIterator result, Compare comp);
```

要求：范围 [first1, last1) 和 [first2, last2) 应关于 operator< 或 comp 已排序。生成的范围不得与任一原始范围重叠。

效果：将两个范围 [first1, last1) 和 [first2, last2) 的所有元素复制到范围 [result, result_last) 中，其中 result_last 是 result + (last1 - first1) + (last2 - first2)，使得生成的范围分别满足 is_sorted(result, result_last) 或 is_sorted(result, result_last, comp)。

返回：result + (last1 - first1) + (last2 - first2)。

复杂度：设 N = (last1 - first1) + (last2 - first2)：

