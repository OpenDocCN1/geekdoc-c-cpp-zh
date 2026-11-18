

```
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator
rotate(ExecutionPolicy&& exec,
ForwardIterator first, ForwardIterator middle, ForwardIterator last);
```

- 1 Requires: [first, middle) 和 [middle, last) 应为有效范围。ForwardIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。
- 2 Effects: 对于每个非负整数 i < (last - first)，将位置 first + i 的元素放置到位置 first + (i + (last - middle)) % (last - first)。
- 3 Returns: first + (last - middle)。
- 4 Remarks: 这是左旋转。
- 5 Complexity: 最多 last - first 次交换。

```
template<class ForwardIterator, class OutputIterator>
OutputIterator
rotate_copy(ForwardIterator first, ForwardIterator middle, ForwardIterator last,
OutputIterator result);
```

```
template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator2
rotate_copy(ExecutionPolicy&& exec,
ForwardIterator1 first, ForwardIterator1 middle, ForwardIterator1 last,
ForwardIterator2 result);
```

- 6 Requires: 范围 [first, last) 和 [result, result + (last - first)) 不得重叠。
- 7 Effects: 将范围 [first, last) 复制到范围 [result, result + (last - first))，使得对于每个非负整数 i < (last - first)，执行以下赋值：*(result + i) = *(first + (i + (middle - first)) % (last - first))。
- 8 Returns: result + (last - first)。
- 9 Complexity: 正好 last - first 次赋值。

# 28.6.12 采样

```
template<class PopulationIterator, class SampleIterator,
class Distance, class UniformRandomBitGenerator>
SampleIterator sample(PopulationIterator first, PopulationIterator last,
SampleIterator out, Distance n,
UniformRandomBitGenerator&& g);
```

- 1 Requires:
- (1.1) — PopulationIterator 应满足输入迭代器 (27.2.3) 的要求。
- (1.2) — SampleIterator 应满足输出迭代器 (27.2.4) 的要求。
- (1.3) — 除非 PopulationIterator 满足前向迭代器 (27.2.5) 的附加要求，否则 SampleIterator 应满足随机访问迭代器 (27.2.7) 的附加要求。
- (1.4) — PopulationIterator 的值类型应可写入 (27.2.1) out。
- (1.5) — Distance 应为整数类型。
- (1.6) — remove_reference_t<UniformRandomBitGenerator> 应满足均匀随机位生成器类型 (29.6.1.3) 的要求，其返回类型可转换为 Distance。
- (1.7) — out 不得位于范围 [first, last) 内。

Effects: 将 [first, last) (总体) 中的 min(last - first, n) 个元素 (样本) 复制到 out，使得每个可能的样本出现的概率相等。[注：实现此类效果的算法包括选择采样和水塘采样。—— 结束注]

Returns: 生成的样本范围的末尾。

Complexity: O(last - first)。

Remarks:
— 当且仅当 PopulationIterator 满足前向迭代器的要求时，稳定。
— 在此函数的实现使用随机数的范围内，对象 g 应作为实现的随机性来源。

# 28.6.13 随机洗牌 [alg.random.shuffle]

```
template<class RandomAccessIterator, class UniformRandomBitGenerator>
void shuffle(RandomAccessIterator first,
 RandomAccessIterator last,
 UniformRandomBitGenerator&& g);
```

- 1 Requires: RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。类型 remove_reference_t<UniformRandomBitGenerator&> 应满足均匀随机位生成器 (29.6.1.3) 类型的要求，其返回类型可转换为 iterator_traits<RandomAccessIterator>::difference_type。
- 2 Effects: 对范围 [first, last) 中的元素进行排列，使得这些元素的每个可能排列出现的概率相等。
- 3 Complexity: 正好 (last - first) - 1 次交换。
- 4 Remarks: 在此函数的实现使用随机数的范围内，对象 g 应作为实现的随机性来源。

# 28.7 排序及相关操作 [alg.sorting]

- 1 28.7 中的所有操作都有两个版本：一个接受类型为 Compare 的函数对象，另一个使用 operator<。
- 2 Compare 是函数对象类型 (20.14)。对类型为 Compare 的对象应用函数调用运算符的返回值，在上下文转换为 bool (第 7 章) 时，如果第一个参数小于第二个参数则产生 true，否则产生 false。Compare comp 贯穿用于假设排序关系的算法。假设 comp 不会通过解引用迭代器应用任何非常量函数。
- 3 对于所有接受 Compare 的算法，都有一个使用 operator< 代替的版本。即，comp(*i, *j) != false 默认为 *i < *j != false。对于 28.7.3 中描述以外的算法，comp 应在值上诱导严格弱序。
- 4 术语 strict 指反自反关系的要求（对所有 x 都有 !comp(x, x)），而术语 weak 指要求不如全序强，但比偏序强的要求。如果定义 equiv(a, b) 为 !comp(a, b) && !comp(b, a)，则要求 comp 和 equiv 都是传递关系：
- (4.1) — comp(a, b) && comp(b, c) 蕴含 comp(a, c)
- (4.2) — equiv(a, b) && equiv(b, c) 蕴含 equiv(a, c)

> [注：在此条件下，可以证明
- (4.3) — equiv 是等价关系
- (4.4) — comp 在由 equiv 确定的等价类上诱导出一个明确定义的关系
- (4.5) — 诱导的关系是严格全序。
— 结束注]

- 5 如果对于指向序列的每个迭代器 i 和每个非负整数 n（使得 i + n 是指向序列元素的有效迭代器），都有 comp(*(i + n), *i) == false，则称序列相对于比较器 comp 已排序。
- 6 如果存在整数 n，使得对于所有 0 < i < (finish - start)，f(*(start + i)) 为 true 当且仅当 i < n，则称序列 [start, finish) 相对于表达式 f(e) 已分区。
- 7 在处理排序关系的函数描述中，我们经常使用等价概念来描述稳定性等概念。我们所指的等价不一定是 operator==，而是由严格弱序诱导的等价关系。即，两个元素 a 和 b 被视为等价，当且仅当 !(a < b) && !(b < a)。

## 28.7.1 排序

### 28.7.1.1 sort

```
template<class RandomAccessIterator>
  void sort(RandomAccessIterator first, RandomAccessIterator last);
  template<class ExecutionPolicy, class RandomAccessIterator>
    void sort(ExecutionPolicy&& exec, RandomAccessIterator first,
              RandomAccessIterator last);

template<class RandomAccessIterator, class Compare>
  void sort(RandomAccessIterator first, RandomAccessIterator last,
            Compare comp);
  template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
    void sort(ExecutionPolicy&& exec, RandomAccessIterator first,
              RandomAccessIterator last, Compare comp);
```

- 1 Requires: RandomAccessIterator 应满足 ValueSwappable (20.5.3.2) 的要求。*first 的类型应满足 MoveConstructible (表 23) 和 MoveAssignable (表 25) 的要求。
- 2 Effects: 对范围 [first, last) 中的元素进行排序。
- 3 Complexity: O(N log N) 次比较，其中 N = last - first。

### 28.7.1.2 stable_sort

```
template<class RandomAccessIterator>
  void stable_sort(RandomAccessIterator first, RandomAccessIterator last);
  template<class ExecutionPolicy, class RandomAccessIterator>
    void stable_sort(ExecutionPolicy&& exec, RandomAccessIterator first,
                     RandomAccessIterator last);

template<class RandomAccessIterator, class Compare>
  void stable_sort(RandomAccessIterator first, RandomAccessIterator last,
                   Compare comp);
  template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
    void stable_sort(ExecutionPolicy&& exec, RandomAccessIterator first,
                     RandomAccessIterator last, Compare comp);
```

