
ForwardIterator first2, ForwardIterator last2,
BinaryPredicate pred);

- 效果：在序列中查找一段相等值的子序列。
- 返回：在范围 [first1, last1 - (last2 - first2)) 中的最后一个迭代器 i，使得对于每个非负整数 n < (last2 - first2)，以下相应条件成立：*(i + n) == *(first2 + n)，pred(*(i + n), *(first2 + n)) != false。如果 [first2, last2) 为空或未找到这样的迭代器，则返回 last1。
- 复杂度：最多 (last2 - first2) * (last1 - first1 - (last2 - first2) + 1) 次相应谓词的调用。

## 28.5.7 查找第一个 [alg.find.first.of]

```
template<class InputIterator, class ForwardIterator>
InputIterator find_first_of(InputIterator first1, InputIterator last1,
                            ForwardIterator first2, ForwardIterator last2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator1 find_first_of(ExecutionPolicy&& exec,
                               ForwardIterator1 first1, ForwardIterator1 last1,
                               ForwardIterator2 first2, ForwardIterator2 last2);

template<class InputIterator, class ForwardIterator, class BinaryPredicate>
InputIterator find_first_of(InputIterator first1, InputIterator last1,
                            ForwardIterator first2, ForwardIterator last2,
                            BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
ForwardIterator1 find_first_of(ExecutionPolicy&& exec,
                               ForwardIterator1 first1, ForwardIterator1 last1,
                               ForwardIterator2 first2, ForwardIterator2 last2,
                               BinaryPredicate pred);
```

- 效果：查找与一组值中的某个值匹配的元素。
- 返回：在范围 [first1, last1) 中的第一个迭代器 i，使得存在范围 [first2, last2) 中的某个迭代器 j，满足以下条件：*i == *j，pred(*i, *j) != false。如果 [first2, last2) 为空或未找到这样的迭代器，则返回 last1。
- 复杂度：最多 (last1 - first1) * (last2 - first2) 次相应谓词的调用。

## 28.5.8 相邻查找 [alg.adjacent.find]

```
template<class ForwardIterator>
ForwardIterator adjacent_find(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator adjacent_find(ExecutionPolicy&& exec,
                              ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class BinaryPredicate>
ForwardIterator adjacent_find(ForwardIterator first, ForwardIterator last,
                              BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator, class BinaryPredicate>
ForwardIterator adjacent_find(ExecutionPolicy&& exec,
                              ForwardIterator first, ForwardIterator last,
                              BinaryPredicate pred);
```

- 返回：第一个迭代器 i，使得 i 和 i + 1 均在范围 [first, last) 中，且以下相应条件成立：*i == *(i + 1)，pred(*i, *(i + 1)) != false。如果未找到这样的迭代器，则返回 last。
- 复杂度：对于不带 ExecutionPolicy 的重载，恰好 min((i - first) + 1, (last - first) - 1) 次相应谓词的调用，其中 i 为 adjacent_find 的返回值。对于带 ExecutionPolicy 的重载，O(last - first) 次相应谓词的调用。

## 28.5.9 计数 [alg.count]

```
template<class InputIterator, class T>
typename iterator_traits<InputIterator>::difference_type
count(InputIterator first, InputIterator last, const T& value);

template<class ExecutionPolicy, class ForwardIterator, class T>
typename iterator_traits<ForwardIterator>::difference_type
count(ExecutionPolicy&& exec, ForwardIterator first,
      ForwardIterator last, const T& value);

template<class InputIterator, class Predicate>
typename iterator_traits<InputIterator>::difference_type
count_if(InputIterator first, InputIterator last, Predicate pred);

template<class ExecutionPolicy, class ForwardIterator, class Predicate>
typename iterator_traits<ForwardIterator>::difference_type
count_if(ExecutionPolicy&& exec, ForwardIterator first,
         ForwardIterator last, Predicate pred);
```

- 效果：返回范围 [first, last) 中满足以下相应条件的迭代器 i 的数量：*i == value，pred(*i) != false。
- 复杂度：恰好 last - first 次相应谓词的调用。

## 28.5.10 不匹配 [mismatch]

```
template<class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
pair<ForwardIterator1, ForwardIterator2>
mismatch(ExecutionPolicy&& exec,
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2);

template<class InputIterator1, class InputIterator2, class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2, BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
pair<ForwardIterator1, ForwardIterator2>
mismatch(ExecutionPolicy&& exec,
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, BinaryPredicate pred);

template<class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2, InputIterator2 last2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
pair<ForwardIterator1, ForwardIterator2>
mismatch(ExecutionPolicy&& exec,
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2);

template<class InputIterator1, class InputIterator2, class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2, InputIterator2 last2,
         BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
pair<ForwardIterator1, ForwardIterator2>
mismatch(ExecutionPolicy&& exec,
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2,
         BinaryPredicate pred);
```

- 备注：如果参数列表中未给出 last2，则其下表示 first2 + (last1 - first1)。
- 返回：一对迭代器 first1 + n 和 first2 + n，其中 n 是满足以下条件的最小整数，分别为：
  - (2.1) — !(*(first1 + n) == *(first2 + n)) 或
  - (2.2) — pred(*(first1 + n), *(first2 + n)) == false，
  如果不存在这样的整数，则为 min(last1 - first1, last2 - first2)。
- 复杂度：最多 min(last1 - first1, last2 - first2) 次相应谓词的调用。

## 28.5.11 相等

```
template<class InputIterator1, class InputIterator2>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
bool equal(ExecutionPolicy&& exec,
           ForwardIterator1 first1, ForwardIterator1 last1,
           ForwardIterator2 first2);

template<class InputIterator1, class InputIterator2, class BinaryPredicate>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
bool equal(ExecutionPolicy&& exec,
           ForwardIterator1 first1, ForwardIterator1 last1,
           ForwardIterator2 first2, BinaryPredicate pred);

template<class InputIterator1, class InputIterator2>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
bool equal(ExecutionPolicy&& exec,
           ForwardIterator1 first1, ForwardIterator1 last1,
           ForwardIterator2 first2, ForwardIterator2 last2);

template<class InputIterator1, class InputIterator2, class BinaryPredicate>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2,
           BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
bool equal(ExecutionPolicy&& exec,
           ForwardIterator1 first1, ForwardIterator1 last1,
           ForwardIterator2 first2, ForwardIterator2 last2,
           BinaryPredicate pred);
```

- 备注：如果参数列表中未给出 last2，则其下表示 first2 + (last1 - first1)。
- 返回：如果 last1 - first1 != last2 - first2，则返回 false。否则，如果对于范围 [first1, last1) 中的每个迭代器 i 都满足以下相应条件，则返回 true：*i == *(first2 + (i - first1))，pred(*i, *(first2 + (i - first1))) != false。否则，返回 false。
- 复杂度：
  - (3.1) — 对于不带 ExecutionPolicy 的重载，
    - (3.1.1) — 如果 InputIterator1 和 InputIterator2 满足随机访问迭代器 (27.2.7) 的要求且 last1 - first1 != last2 - first2，则不调用相应的谓词，否则，
    - (3.1.2) — 最多 min(last1 - first1, last2 - first2) 次相应谓词的调用。
  - (3.2) — 对于带 ExecutionPolicy 的重载，
    - (3.2.1) — 如果 ForwardIterator1 和 ForwardIterator2 满足随机访问迭代器的要求且 last1 - first1 != last2 - first2，则不调用相应的谓词，否则，
    - (3.2.2) — O(min(last1 - first1, last2 - first2)) 次相应谓词的调用。

## 28.5.12 是排列 [alg.is_permutation]

```
template<class ForwardIterator1, class ForwardIterator2>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2);

template<class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2, BinaryPredicate pred);

template<class ForwardIterator1, class ForwardIterator2>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2, ForwardIterator2 last2);

template<class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2, ForwardIterator2 last2,
                    BinaryPredicate pred);
```

- 要求：ForwardIterator1 和 ForwardIterator2 应具有相同的值类型。比较函数应为等价关系。
- 备注：如果参数列表中未给出 last2，则其下表示 first2 + (last1 - first1)。
