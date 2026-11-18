

若 first == last，则返回 last。

Complexity: Exactly max(last - first - 1, 0) applications of the corresponding comparisons.

```
template<class ForwardIterator>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator max_element(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last);
```

```
template<class ForwardIterator, class Compare>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last,
Compare comp);
template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator max_element(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last,
Compare comp);
```

返回：范围 [first, last) 中的第一个迭代器 i，使得对于范围 [first, last) 中的每个迭代器 j，以下相应条件成立：!(*i < *j) 或 comp(*i, *j) == false。若 first == last，则返回 last。

Complexity: Exactly max(last - first - 1, 0) applications of the corresponding comparisons.

```
template<class ForwardIterator>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last);
```

```
template<class ForwardIterator, class Compare>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last, Compare comp);
template<class ExecutionPolicy, class ForwardIterator, class Compare>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator last, Compare comp);
```

返回：若 [first, last) 为空，则返回 make_pair(first, first)，否则返回 make_pair(m, M)，其中 m 是 [first, last) 中的第一个迭代器，使得范围中没有迭代器指向更小的元素，而 M 是 [first, last) 中的最后一个迭代器，使得范围中没有迭代器指向更大的元素。

Complexity: At most max(⌊3/2(N - 1)⌋, 0) applications of the corresponding predicate, where N is last - first.

## 28.7.9 有界值

```
template<class T> constexpr const T& clamp(const T& v, const T& lo, const T& hi);
template<class T, class Compare> constexpr const T& clamp(const T& v, const T& lo, const T& hi, Compare comp);
```

要求：lo 的值不得大于 hi。对于第一种形式，类型 T 应满足 LessThanComparable（表 21）。

266) 此行为故意与 max_element() 不同。

返回：若 v 小于 lo，则返回 lo；若 hi 小于 v，则返回 hi；否则返回 v。
[注意：若避免 NaN，T 可以是浮点类型。—— 结束注意]
Complexity: At most two comparisons.

## 28.7.10 字典序比较 [alg.lex.comparison]

```
template<class InputIterator1, class InputIterator2>
bool lexicographical_compare(InputIterator1 first1, InputIterator1 last1,
                             InputIterator2 first2, InputIterator2 last2);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
bool lexicographical_compare(ExecutionPolicy&& exec,
                             ForwardIterator1 first1, ForwardIterator1 last1,
                             ForwardIterator2 first2, ForwardIterator2 last2);
```

```
template<class InputIterator1, class InputIterator2, class Compare>
bool lexicographical_compare(InputIterator1 first1, InputIterator1 last1,
                             InputIterator2 first2, InputIterator2 last2,
                             Compare comp);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class Compare>
bool lexicographical_compare(ExecutionPolicy&& exec,
                             ForwardIterator1 first1, ForwardIterator1 last1,
                             ForwardIterator2 first2, ForwardIterator2 last2,
                             Compare comp);
```

返回：若由范围 [first1, last1) 定义的元素序列在字典序上小于由范围 [first2, last2) 定义的元素序列，则返回 true，否则返回 false。
Complexity: At most 2min(last1 - first1, last2 - first2) applications of the corresponding comparison.
备注：若两个序列具有相同数量的元素且它们的对应元素（若有）等价，则两个序列都不在字典序上小于另一个。若一个序列是另一个序列的前缀，则较短的序列在字典序上小于较长的序列。否则，序列的字典序比较结果与第一对不等价的对应元素的比较结果相同。

[示例：以下示例实现满足这些要求：
for (; first1 != last1 && first2 != last2 ; ++first1, (void) ++first2) {
    if (*first1 < *first2) return true;
    if (*first2 < *first1) return false;
}
return first1 == last1 && first2 != last2;
— 结束示例]

[注意：空序列在字典序上小于任何非空序列，但不小于任何空序列。—— 结束注意]

## 28.7.11 排列生成器 [alg.permutation.generators]

```
template<class BidirectionalIterator>
bool next_permutation(BidirectionalIterator first,
                      BidirectionalIterator last);
```

```
template<class BidirectionalIterator, class Compare>
bool next_permutation(BidirectionalIterator first,
BidirectionalIterator last, Compare comp);
```

- 1. 要求：BidirectionalIterator 应满足 ValueSwappable（20.5.3.2）的要求。
- 2. 效果：获取由范围 [first, last) 定义的序列，并将其转换为下一个排列。下一个排列是通过假设所有排列的集合相对于 operator< 或 comp 按字典序排序来找到的。
- 3. 返回：若存在这样的排列，则返回 true。否则，它将序列转换为最小排列，即升序排序的排列，并返回 false。
- 4. 复杂度：最多进行 (last - first) / 2 次交换。

```
template<class BidirectionalIterator>
bool prev_permutation(BidirectionalIterator first,
BidirectionalIterator last);
```

```
template<class BidirectionalIterator, class Compare>
bool prev_permutation(BidirectionalIterator first,
BidirectionalIterator last, Compare comp);
```

- 5. 要求：BidirectionalIterator 应满足 ValueSwappable（20.5.3.2）的要求。
- 6. 效果：获取由范围 [first, last) 定义的序列，并将其转换为前一个排列。前一个排列是通过假设所有排列的集合相对于 operator< 或 comp 按字典序排序来找到的。
- 7. 返回：若存在这样的排列，则返回 true。否则，它将序列转换为最大排列，即降序排序的排列，并返回 false。
- 8. 复杂度：最多进行 (last - first) / 2 次交换。

## 28.8 C 库算法

- 1. [注意：头文件 <cstdlib>（21.2.2）声明了本小节中描述的函数。—— 结束注意]

```
void* bsearch(const void* key, const void* base, size_t nmemb, size_t size,
c-compare-pred* comp);
void* bsearch(const void* key, const void* base, size_t nmemb, size_t size,
compare-pred* comp);
void qsort(void* base, size_t nmemb, size_t size, c-compare-pred* comp);
void qsort(void* base, size_t nmemb, size_t size, compare-pred* comp);
```

- 2. 效果：这些函数具有 C 标准库中指定的语义。
- 3. 备注：除非 base 指向的数组中的对象是平凡类型，否则行为未定义。
- 4. 抛出：comp() 抛出的任何异常（20.5.5.12）。

另请参见：ISO 7 22.25。

## 29 数值库 [numerics]

### 29.1 一般 [numerics.general]

1 本章描述了 C++ 程序可用于执行半数值运算的组件。

2 以下小节描述了用于复数类型、随机数生成、数值（一次 n 个）数组、广义数值算法以及浮点类型数学函数的组件，如表 101 所总结。

表 101 — 数值库摘要

| 小节 | 头文件 |
|---|---|
| 29.2 定义 | |
| 29.3 要求 | |
| 29.4 浮点环境 | <cfenv> |
| 29.5 复数 | <complex> |
| 29.6 随机数生成 | <random> |
| 29.7 数值数组 | <valarray> |
| 29.8 广义数值运算 | <numeric> |
| 29.9 浮点类型数学函数 | <cmath> <cstdlib> |

### 29.2 定义 [numerics.defns]

1 定义 GENERALIZED_NONCOMMUTATIVE_SUM(op, a1, ..., aN) 如下：

- (1.1) — 当 N 为 1 时为 a1，否则
- (1.2) — 对于任何满足 1 < K + 1 = M <= N 的 K，op(GENERALIZED_NONCOMMUTATIVE_SUM(op, a1, ..., aK), GENERALIZED_NONCOMMUTATIVE_SUM(op, aK+1, ..., aN))

2 定义 GENERALIZED_SUM(op, a1, ..., aN) 为 GENERALIZED_NONCOMMUTATIVE_SUM(op, b1, ..., bN)，其中 b1, ..., bN 可以是 a1, ..., aN 的任何排列。

### 29.3 数值类型要求 [numeric.requirements]

1 complex 和 valarray 组件由它们包含和操作的信息类型参数化。C++ 程序只能使用满足以下要求的类型 T 来实例化这些组件：267)

- (1.1) — T 不是抽象类（它没有纯虚成员函数）；
- (1.2) — T 不是引用类型；
- (1.3) — T 不是 cv 限定类型；
- (1.4) — 若 T 是类，它具有公共默认构造函数；
- (1.5) — 若 T 是类，它具有签名为 T::T(const T&) 的公共拷贝构造函数；
- (1.6) — 若 T 是类，它具有公共析构函数；

267) 换句话说，值类型。这些包括算术类型、指针、库类 complex 以及用于值类型的 valarray 实例化。

