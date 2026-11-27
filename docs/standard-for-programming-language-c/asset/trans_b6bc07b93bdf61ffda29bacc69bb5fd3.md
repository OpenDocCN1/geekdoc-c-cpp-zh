

```cpp
template<class ForwardIterator, class BinaryPredicate>
ForwardIterator adjacent_find(ForwardIterator first, ForwardIterator last,
                                BinaryPredicate pred);
template<class ExecutionPolicy, class ForwardIterator, class BinaryPredicate>
ForwardIterator adjacent_find(ExecutionPolicy&& exec,
                                ForwardIterator first, ForwardIterator last,
                                BinaryPredicate pred);
```

- 1. 返回：第一个迭代器 i，使得 i 和 i + 1 均在范围 [first, last) 内，且满足以下相应条件：*i == *(i + 1)，pred(*i, *(i + 1)) != false。如果未找到这样的迭代器，则返回 last。
- 2. 复杂度：对于非空范围，恰好应用 min((i - first) + 1, (last - first) - 1) 次相应的谓词，其中 i 是 adjacent_find 的返回值。

## 25.5.9 计数 [alg.count]

```cpp
template<class InputIterator, class T>
typename iterator_traits<InputIterator>::difference_type
count(InputIterator first, InputIterator last, const T& value);
template<class ExecutionPolicy, class InputIterator, class T>
typename iterator_traits<InputIterator>::difference_type
count(ExecutionPolicy&& exec, InputIterator first, InputIterator last,
      const T& value);
```

```cpp
template<class InputIterator, class Predicate>
typename iterator_traits<InputIterator>::difference_type
count_if(InputIterator first, InputIterator last, Predicate pred);
template<class ExecutionPolicy, class InputIterator, class Predicate>
typename iterator_traits<InputIterator>::difference_type
count_if(ExecutionPolicy&& exec, InputIterator first, InputIterator last,
         Predicate pred);
```

- 1. 效果：返回范围 [first, last) 中满足以下相应条件的迭代器 i 的数量：*i == value，pred(*i) != false。
- 2. 复杂度：恰好应用 last - first 次相应的谓词。

## 25.5.10 不匹配 [mismatch]

```cpp
template<class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(ExecutionPolicy&& exec,
         InputIterator1 first1, InputIterator1 last1,
         InputIterator2 first2);
```

```cpp
template<class InputIterator1, class InputIterator2,
         class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1, InputIterator2 first2,
         BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(ExecutionPolicy&& exec,
InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, BinaryPredicate pred);
```

```cpp
template<class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2>
pair<InputIterator1, InputIterator2>
mismatch(ExecutionPolicy&& exec,
InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2);
```

```cpp
template<class InputIterator1, class InputIterator2,
class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
class BinaryPredicate>
pair<InputIterator1, InputIterator2>
mismatch(ExecutionPolicy&& exec,
InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
BinaryPredicate pred);
```

- 1. 备注：如果参数列表中未给出 last2，则下文中它表示 first2 + (last1 - first1)。
- 2. 返回：一对迭代器 first1 + n 和 first2 + n，其中 n 是满足以下条件的最小整数，分别为：
  - (2.1) — !(*(first1 + n) == *(first2 + n)) 或
  - (2.2) — pred(*(first1 + n), *(first2 + n)) == false，
  如果不存在这样的整数，则为 min(last1 - first1, last2 - first2)。
- 3. 复杂度：最多应用 min(last1 - first1, last2 - first2) 次相应的谓词。

## 25.5.11 相等 [alg.equal]

```cpp
template<class InputIterator1, class InputIterator2>
bool equal(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2>
bool equal(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2);
```

```cpp
template<class InputIterator1, class InputIterator2,
class BinaryPredicate>
bool equal(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
class BinaryPredicate>
bool equal(ExecutionPolicy&& exec,
InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, BinaryPredicate pred);
```

```cpp
template<class InputIterator1, class InputIterator2>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2>
bool equal(const ExecutionPolicy& exec,
           InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2);
```

```cpp
template<class InputIterator1, class InputIterator2,
         class BinaryPredicate>
bool equal(InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2,
           BinaryPredicate pred);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
         class BinaryPredicate>
bool equal(const ExecutionPolicy& exec,
           InputIterator1 first1, InputIterator1 last1,
           InputIterator2 first2, InputIterator2 last2,
           BinaryPredicate pred);
```

- 1. 备注：如果参数列表中未给出 last2，则下文中它表示 first2 + (last1 - first1)。
- 2. 返回：如果 last1 - first1 != last2 - first2，则返回 false。否则，如果对于范围 [first1, last1) 中的每个迭代器 i 都满足以下相应条件，则返回 true：*i == *(first2 + (i - first1))，pred(*i, *(first2 + (i - first1))) != false。否则，返回 false。
- 3. 复杂度：如果 InputIterator1 和 InputIterator2 满足随机访问迭代器的要求且 last1 - first1 != last2 - first2，则不应用相应的谓词。否则，最多应用 min(last1 - first1, last2 - first2) 次相应的谓词。

## 25.5.12 是排列 [alg.is_permutation]

```cpp
template<class ForwardIterator1, class ForwardIterator2>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2);
template<class ForwardIterator1, class ForwardIterator2,
         class BinaryPredicate>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2, BinaryPredicate pred);
template<class ForwardIterator1, class ForwardIterator2>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                   ForwardIterator2 first2, ForwardIterator2 last2);
template<class ForwardIterator1, class ForwardIterator2,
         class BinaryPredicate>
bool is_permutation(ForwardIterator1 first1, ForwardIterator1 last1,
                    ForwardIterator2 first2, ForwardIterator2 last2,
                    BinaryPredicate pred);
```

- 1. 要求：ForwardIterator1 和 ForwardIterator2 应具有相同的值类型。比较函数应为等价关系。
- 2. 备注：如果参数列表中未给出 last2，则下文中它表示 first2 + (last1 - first1)。
- 3. 返回：如果 last1 - first1 != last2 - first2，则返回 false。否则，如果存在范围 [first2, first2 + (last1 - first1)) 中元素的一个排列，起始于

