
ForwardIterator2 begin，使得 equal(first1, last1, begin) 返回 true 或 equal(first1, last1, begin, pred) 返回 true；否则，返回 false。

- 4. 复杂度：如果 ForwardIterator1 和 ForwardIterator2 满足随机访问迭代器的要求且 last1 - first1 != last2 - first2，则不应用相应的谓词。否则，如果 equal(first1, last1, first2, last2) 在未向参数列表提供 pred 时会返回 true，或 equal(first1, last1, first2, last2, pred) 在提供了 pred 时会返回 true，则正好应用 last1 - first1 次相应的谓词；否则，最坏情况下为 O(N^2)，其中 N 的值为 last1 - first1。

## 25.5.13 搜索 [alg.search]

```cpp
template<class ForwardIterator1, class ForwardIterator2>
  ForwardIterator1
  search(ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
  ForwardIterator1
  search(ExecutionPolicy&& exec,
         ForwardIterator1 first, ForwardIterator1 last,
         ForwardIterator2 first2, ForwardIterator2 last2);
```

```cpp
template<class ForwardIterator1, class ForwardIterator2,
         class BinaryPredicate>
  ForwardIterator1
  search(ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2,
         BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class BinaryPredicate>
  ForwardIterator1
  search(ExecutionPolicy&& exec,
         ForwardIterator1 first, ForwardIterator1 last,
         ForwardIterator2 first2, ForwardIterator2 last2,
         BinaryPredicate pred);
```

- 1. 效果：在序列中查找相等值的子序列。

- 2. 返回：在范围 [first1, last1 - (last2-first2)) 中的第一个迭代器 i，使得对于每个小于 last2 - first2 的非负整数 n，以下条件成立：*(i + n) == *(first2 + n)，pred(*(i + n), *(first2 + n)) != false。如果 [first2, last2) 为空，则返回 first1；否则，如果未找到此类迭代器，则返回 last1。

- 3. 复杂度：最多应用 (last1 - first1) * (last2 - first2) 次相应的谓词。

```cpp
template<class ForwardIterator, class Size, class T>
  ForwardIterator
  search_n(ForwardIterator first, ForwardIterator last, Size count,
           const T& value);
```

```cpp
template<class ForwardIterator, class Size, class T,
         class BinaryPredicate>
  ForwardIterator
  search_n(ForwardIterator first, ForwardIterator last, Size count,
           const T& value, BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator, class Size, class T>
ForwardIterator
search_n(ExecutionPolicy&& exec,
         ForwardIterator first, ForwardIterator last,
         Size count, const T& value);

template<class ExecutionPolicy, class ForwardIterator, class Size, class T,
         class BinaryPredicate>
ForwardIterator
search_n(ExecutionPolicy&& exec,
         ForwardIterator first, ForwardIterator last,
         Size count, const T& value,
         BinaryPredicate pred);
```

- 4. 要求：类型 Size 应可转换为整型 (4.8, 12.3)。
- 5. 效果：在序列中查找相等值的子序列。
- 6. 返回：在范围 [first, last-count) 中的第一个迭代器 i，使得对于每个小于 count 的非负整数 n，以下相应条件成立：*(i + n) == value，pred(*(i + n), value) != false。如果未找到此类迭代器，则返回 last。
- 7. 复杂度：最多应用 last - first 次相应的谓词。

```cpp
template<class ForwardIterator, class Searcher>
ForwardIterator search(ForwardIterator first, ForwardIterator last,
                       const Searcher& searcher);
```

- 8. 效果：等价于：return searcher(first, last).first；
- 9. 备注：Searcher 无需满足 CopyConstructible 要求。

## 25.6 修改序列的操作 [alg.modifying.operations]

### 25.6.1 复制 [alg.copy]

```cpp
template<class InputIterator, class OutputIterator>
OutputIterator copy(InputIterator first, InputIterator last,
                    OutputIterator result);
```

- 1. 要求：result 不得位于范围 [first, last) 中。
- 2. 效果：将范围 [first, last) 中的元素从 first 开始向 last 方向复制到范围 [result, result + (last - first)) 中。对于每个非负整数 n < (last - first)，执行 *(result + n) = *(first + n)。
- 3. 返回：result + (last - first)。
- 4. 复杂度：正好 last - first 次赋值。

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator>
OutputIterator copy(ExecutionPolicy&& policy, InputIterator first, InputIterator last,
                    OutputIterator result);
```

- 5. 要求：范围 [first, last) 和 [result, result + (last - first)) 不得重叠。
- 6. 效果：将范围 [first, last) 中的元素复制到范围 [result, result + (last - first)) 中。对于每个非负整数 n < (last - first)，执行 *(result + n) = *(first + n)。
- 7. 返回：result + (last - first)。
- 8. 复杂度：正好 last - first 次赋值。

```cpp
template<class InputIterator, class Size, class OutputIterator>
OutputIterator copy_n(InputIterator first, Size n,
OutputIterator result);
template<class ExecutionPolicy, class InputIterator, class Size, class OutputIterator>
OutputIterator copy_n(ExecutionPolicy&& exec,
InputIterator first, Size n,
OutputIterator result);
```

- 9. 效果：对于每个非负整数 i < n，执行 *(result + i) = *(first + i)。
- 10. 返回：result + n。
- 11. 复杂度：正好 n 次赋值。

```cpp
template<class InputIterator, class OutputIterator, class Predicate>
OutputIterator copy_if(InputIterator first, InputIterator last,
OutputIterator result, Predicate pred);
template<class ExecutionPolicy, class InputIterator, class OutputIterator, class Predicate>
OutputIterator copy_if(ExecutionPolicy&& exec,
InputIterator first, InputIterator last,
OutputIterator result, Predicate pred);
```

- 12. 要求：范围 [first, last) 和 [result, result + (last - first)) 不得重叠。
- 13. 效果：复制范围 [first, last) 中所有由迭代器 i 引用且 pred(i) 为 true 的元素。
- 14. 返回：结果范围的末尾。
- 15. 复杂度：正好 last - first 次相应谓词的应用。
- 16. 备注：稳定 (17.5.5.7)。

```cpp
template<class BidirectionalIterator1, class BidirectionalIterator2>
BidirectionalIterator2
copy_backward(BidirectionalIterator1 first,
BidirectionalIterator1 last,
BidirectionalIterator2 result);
```

- 17. 要求：result 不得位于范围 [first, last] 中。
- 18. 效果：将范围 [first, last) 中的元素从 last - 1 开始向 first 方向复制到范围 [result - (last - first), result) 中。263 对于每个正整数 n <= (last - first)，执行 *(result - n) = *(last - n)。
- 19. 返回：result - (last - first)。
- 20. 复杂度：正好 last - first 次赋值。

263) 当 last 位于范围 [result - (last - first), result) 中时，应使用 copy_backward 而非 copy。

### 25.6.2 移动 [alg.move]

```cpp
template<class InputIterator, class OutputIterator>
OutputIterator move(InputIterator first, InputIterator last, OutputIterator result);
```

- 1. 要求：result 不得位于范围 [first, last) 中。
- 2. 效果：将范围 [first, last) 中的元素从 first 开始向 last 方向移动到范围 [result, result + (last - first)) 中。对于每个非负整数 n < (last - first)，执行 *(result + n) = std::move(*(first + n))。
- 3. 返回：result + (last - first)。
- 4. 复杂度：正好 last - first 次移动赋值。

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator>
OutputIterator move(ExecutionPolicy&& exec,
       InputIterator first, InputIterator last, OutputIterator result);
```

- 要求：范围 [first, last) 和 [result, result + (last - first)) 不得重叠。
- 效果：将范围 [first, last) 中的元素移动到范围 [result, result + (last - first)) 中。对于每个非负整数 n < (last - first)，执行 *(result + n) = std::move(*(first + n))。
- 返回：result + (last - first)。
- 复杂度：正好 last - first 次赋值。

```cpp
template<class BidirectionalIterator1, class BidirectionalIterator2>
BidirectionalIterator2 move_backward(BidirectionalIterator1 first,
       BidirectionalIterator1 last,
       BidirectionalIterator2 result);
```

- 要求：result 不得位于范围 [first, last) 中。
- 效果：将范围 [first, last) 中的元素从 last - 1 开始向 first 方向移动到范围 [result - (last-first), result) 中。264 对于每个正整数 n <= (last - first)，执行 *(result - n) = std::move(*(last - n))。
- 返回：result - (last - first)。
- 复杂度：正好 last - first 次赋值。

### 25.6.3 交换 [alg.swap]

```cpp
template<class ForwardIterator1, class ForwardIterator2>
ForwardIterator2
swap_ranges(ForwardIterator1 first1, ForwardIterator1 last1,
       ForwardIterator2 first2);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator2
swap_ranges(ExecutionPolicy&& exec,
       ForwardIterator1 first1, ForwardIterator1 last1,
       ForwardIterator2 first2);
```

- 要求：两个范围 [first1, last1) 和 [first2, first2 + (last1 - first1)) 不得重叠。*(first1 + n) 应与 (17.5.3.2) 中的 *(first2 + n) 可交换。
- 效果：对于每个非负整数 n < (last1 - first1)，执行：swap(*(first1 + n), *(first2 + n))。
- 返回：first2 + (last1 - first1)。
- 复杂度：正好 last1 - first1 次交换。

```cpp
template<class ForwardIterator1, class ForwardIterator2>
void iter_swap(ForwardIterator1 a, ForwardIterator2 b);
```

- 要求：a 和 b 应可解引用。*a 应与 (17.5.3.2) 中的 *b 可交换。
- 效果：仿佛执行了 swap(*a, *b)。

264) 当 last 位于范围 [result - (last - first), result) 中时，应使用 move_backward 而非 move。
