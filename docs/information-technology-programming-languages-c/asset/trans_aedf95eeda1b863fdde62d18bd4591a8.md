

- 对于没有 ExecutionPolicy 的重载，最多进行 N - 1 次比较。
- 对于带有 ExecutionPolicy 的重载，O(N) 次比较。

备注：稳定 (20.5.5.7)。

```
template<class BidirectionalIterator>
void inplace_merge(BidirectionalIterator first,
                   BidirectionalIterator middle,
                   BidirectionalIterator last);
template<class ExecutionPolicy, class BidirectionalIterator>
void inplace_merge(ExecutionPolicy&& exec,
                   BidirectionalIterator first,
                   BidirectionalIterator middle,
                   BidirectionalIterator last);
template<class BidirectionalIterator, class Compare>
void inplace_merge(BidirectionalIterator first,
                   BidirectionalIterator middle,
                   BidirectionalIterator last, Compare comp);
template<class ExecutionPolicy, class BidirectionalIterator, class Compare>
void inplace_merge(ExecutionPolicy&& exec,
                   BidirectionalIterator first,
                   BidirectionalIterator middle,
                   BidirectionalIterator last, Compare comp);
```

要求：范围 [first, middle) 和 [middle, last) 必须根据 operator< 或 comp 排序。BidirectionalIterator 必须满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型必须满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。

效果：将两个已排序的连续范围 [first, middle) 和 [middle, last) 合并，将合并结果放入范围 [first, last)。结果范围将为非递减顺序；也就是说，对于 [first, last) 中除了 first 之外的每个迭代器 i，条件 *i < *(i - 1) 或相应地 comp(*i, *(i - 1)) 将为假。

复杂度：设 N = last - first：

- 对于没有 ExecutionPolicy 的重载，如果有足够的额外内存可用，正好 N - 1 次比较。
- 对于没有 ExecutionPolicy 且没有额外内存可用的重载，O(N log N) 次比较。
- 对于带有 ExecutionPolicy 的重载，O(N log N) 次比较。

备注：稳定 (20.5.5.7)。

## 28.7.6 有序结构上的集合操作 [alg.set.operations]

本节定义了有序结构上的所有基本集合操作。它们也适用于包含多个等价元素副本的多重集 (26.4.7)。集合操作的语义以标准方式推广到多重集，即定义 set_union() 包含每个元素的最大出现次数，set_intersection() 包含最小次数，依此类推。

### 28.7.6.1 includes [includes]

```
template<class InputIterator1, class InputIterator2>
bool includes(InputIterator1 first1, InputIterator1 last1,
              InputIterator2 first2, InputIterator2 last2);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
bool includes(ExecutionPolicy&& exec,
    ForwardIterator1 first1, ForwardIterator1 last1,
    ForwardIterator2 first2, ForwardIterator2 last2);
```

```
template<class InputIterator1, class InputIterator2, class Compare>
bool includes(InputIterator1 first1, InputIterator1 last1,
    InputIterator2 first2, InputIterator2 last2,
    Compare comp);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class Compare>
bool includes(ExecutionPolicy&& exec,
    ForwardIterator1 first1, ForwardIterator1 last1,
    ForwardIterator2 first2, ForwardIterator2 last2,
    Compare comp);
```

- 返回：如果 [first2, last2) 为空，或者范围 [first2, last2) 中的每个元素都包含在范围 [first1, last1) 中，则返回 true；否则返回 false。

- 复杂度：最多 2 * ((last1 - first1) + (last2 - first2)) - 1 次比较。

### 28.7.6.2 set_union

```
template<class InputIterator1, class InputIterator2,
         class OutputIterator>
OutputIterator set_union(InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, InputIterator2 last2,
                         OutputIterator result);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class ForwardIterator>
ForwardIterator set_union(ExecutionPolicy&& exec,
                          ForwardIterator1 first1, ForwardIterator1 last1,
                          ForwardIterator2 first2, ForwardIterator2 last2,
                          ForwardIterator result);
```

```
template<class InputIterator1, class InputIterator2,
         class OutputIterator, class Compare>
OutputIterator set_union(InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, InputIterator2 last2,
                         OutputIterator result, Compare comp);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class ForwardIterator, class Compare>
ForwardIterator set_union(ExecutionPolicy&& exec,
                          ForwardIterator1 first1, ForwardIterator1 last1,
                          ForwardIterator2 first2, ForwardIterator2 last2,
                          ForwardIterator result, Compare comp);
```

- 要求：结果范围不得与原始范围中的任何一个重叠。

- 效果：构造两个范围中元素的有序并集；即，存在于一个或两个范围中的元素集合。

- 返回：构造范围的末尾。

- 复杂度：最多 2 * ((last1 - first1) + (last2 - first2)) - 1 次比较。

备注：如果 [first1, last1) 包含 m 个互相等价的元素，且 [first2, last2) 包含 n 个与它们等价的元素，则第一个范围的所有 m 个元素将按顺序复制到输出范围，然后第二个范围的 max(n - m, 0) 个元素将按顺序复制到输出范围。

### 28.7.6.3 set_intersection

```
template<class InputIterator1, class InputIterator2,
 class OutputIterator>
OutputIterator
set_intersection(InputIterator1 first1, InputIterator1 last1,
 InputIterator2 first2, InputIterator2 last2,
 OutputIterator result);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
 class ForwardIterator>
ForwardIterator
set_intersection(ExecutionPolicy&& exec,
 ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2,
 ForwardIterator result);
```

```
template<class InputIterator1, class InputIterator2,
 class OutputIterator, class Compare>
OutputIterator
set_intersection(InputIterator1 first1, InputIterator1 last1,
 InputIterator2 first2, InputIterator2 last2,
 OutputIterator result, Compare comp);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
 class ForwardIterator, class Compare>
ForwardIterator
set_intersection(ExecutionPolicy&& exec,
 ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2,
 ForwardIterator result, Compare comp);
```

- 要求：结果范围不得与原始范围中的任何一个重叠。

- 效果：构造两个范围中元素的有序交集；即，同时存在于两个范围中的元素集合。

- 返回：构造范围的末尾。

- 复杂度：最多 2 * ((last1 - first1) + (last2 - first2)) - 1 次比较。

- 备注：如果 [first1, last1) 包含 m 个互相等价的元素，且 [first2, last2) 包含 n 个与它们等价的元素，则从第一个范围复制前 min(m, n) 个元素到输出范围，按顺序。

### 28.7.6.4 set_difference

```
template<class InputIterator1, class InputIterator2,
 class OutputIterator>
OutputIterator
set_difference(InputIterator1 first1, InputIterator1 last1,
 InputIterator2 first2, InputIterator2 last2,
 OutputIterator result);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
class ForwardIterator>
ForwardIterator
set_difference(ExecutionPolicy&& exec,
ForwardIterator1 first1, ForwardIterator1 last1,
ForwardIterator2 first2, ForwardIterator2 last2,
ForwardIterator result);
```

```
template<class InputIterator1, class InputIterator2,
class OutputIterator, class Compare>
OutputIterator
set_difference(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
OutputIterator result, Compare comp);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
class ForwardIterator, class Compare>
ForwardIterator
set_difference(ExecutionPolicy&& exec,
ForwardIterator1 first1, ForwardIterator1 last1,
ForwardIterator2 first2, ForwardIterator2 last2,
ForwardIterator result, Compare comp);
```

- 要求：结果范围不得与原始范围中的任何一个重叠。

- 效果：将范围 [first1, last1) 中不存在于范围 [first2, last2) 的元素复制到从 result 开始的范围。构造范围中的元素是排序的。

- 返回：构造范围的末尾。

- 复杂度：最多 2 * ((last1 - first1) + (last2 - first2)) - 1 次比较。

- 备注：如果 [first1, last1) 包含 m 个互相等价的元素，且 [first2, last2) 包含 n 个与它们等价的元素，则从 [first1, last1) 复制最后 max(m - n, 0) 个元素到输出范围。

### 28.7.6.5 set_symmetric_difference [set.symmetric.difference]

```
template<class InputIterator1, class InputIterator2,
class OutputIterator>
OutputIterator
set_symmetric_difference(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
OutputIterator result);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
class ForwardIterator>
ForwardIterator
set_symmetric_difference(ExecutionPolicy&& exec,
ForwardIterator1 first1, ForwardIterator1 last1,
ForwardIterator2 first2, ForwardIterator2 last2,
ForwardIterator result);
```

```
template<class InputIterator1, class InputIterator2,
class OutputIterator, class Compare>
OutputIterator
set_symmetric_difference(InputIterator1 first1, InputIterator1 last1,
InputIterator2 first2, InputIterator2 last2,
OutputIterator result, Compare comp);
```

