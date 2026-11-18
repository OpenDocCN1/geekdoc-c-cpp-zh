

当 X 支持等价键时，i、j 是指向 value_type 的输入迭代器，[i, j) 是有效范围，p 和 q2 是指向 a 的有效 const 迭代器，q 和 q1 是指向 a 的有效可解引用 const 迭代器，[q1, q2) 是 a 中的有效范围，il 指定类型为 initializer_list<value_type> 的对象，t 是 X::value_type 类型的值，k 是 key_type 类型的值，hf 是可能为 const 的 hasher 类型的值，eq 是可能为 const 的 key_equal 类型的值，n 是 size_type 类型的值，z 是 float 类型的值。

## 表 103 — 无序关联容器要求（容器要求之外）

| 表达式 | 返回类型 | 断言/注释（前置/后置条件） | 复杂度 |
| :--- | :--- | :--- | :--- |
| `X::key_type` | `Key` | `Requires:` `Key` 应为 `Destructible`。 | 编译期 |
| `X::mapped_type` (`unordered_map` 和 `unordered_multimap` 仅限) | `T` | `Requires:` `T` 应为 `Destructible`。 | 编译期 |
| `X::hasher` | `Hash` | `Hash` 应为一元函数对象类型，使得表达式 `hf(k)` 的类型为 `std::size_t`。 | 编译期 |
| `X::key_equal` | `Pred` | `Pred` 应为接受两个 `Key` 类型参数的二元谓词。`Pred` 是等价关系。 | 编译期 |
| `X::local_iterator` | 一个迭代器类型，其类别、值类型、差类型以及指针和引用类型与 `X::iterator` 相同。 | `local_iterator` 对象可用于遍历单个桶，但不可用于跨桶遍历。 | 编译期 |
| `X::const_local_iterator` | 一个迭代器类型，其类别、值类型、差类型以及指针和引用类型与 `X::const_iterator` 相同。 | `const_local_iterator` 对象可用于遍历单个桶，但不可用于跨桶遍历。 | 编译期 |
| `X(n, hf, eq)`<br>`X a(n, hf, eq)` | `X` | `Requires:` `hasher` 和 `key_equal` 应为 `CopyConstructible`。<br>`Effects:` 构造一个至少包含 `n` 个桶的空容器，使用 `hf` 作为哈希函数，使用 `eq` 作为键相等谓词。 | $\mathcal{O}(n)$ |
| X(n, hf)<br>X a(n, hf) | X | 要求：hasher 应为 CopyConstructible 且 key_equal 应为 DefaultConstructible。<br>效果：构造一个至少包含 n 个桶的空容器，使用 hf 作为哈希函数，使用 key_equal() 作为键相等谓词。 | O(n) |
| X(n)<br>X a(n) | X | 要求：hasher 和 key_equal 应为 DefaultConstructible。<br>效果：构造一个至少包含 n 个桶的空容器，使用 hasher() 作为哈希函数，使用 key_equal() 作为键相等谓词。 | O(n) |
| X()<br>X a | X | 要求：hasher 和 key_equal 应为 DefaultConstructible。<br>效果：构造一个桶数量未指定的空容器，使用 hasher() 作为哈希函数，使用 key_equal() 作为键相等谓词。 | 常数时间 |
| X(i, j, n, hf, eq)<br>X a(i, j, n, hf, eq) | X | 要求：hasher 和 key_equal 应为 CopyConstructible。<br>value_type 可从 *i 向 X 原地构造。<br>效果：构造一个至少包含 n 个桶的空容器，使用 hf 作为哈希函数，使用 eq 作为键相等谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| X(i, j, n, hf) X a(i, j, n, hf) | X | 要求：hasher 应为 CopyConstructible 且 key_equal 应为 DefaultConstructible。value_type 可从 *i 向 X 原地构造。效果：构造一个至少包含 n 个桶的空容器，使用 hf 作为哈希函数，使用 key_equal() 作为键相等谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| X(i, j, n) X a(i, j, n) | X | 要求：hasher 和 key_equal 应为 DefaultConstructible。value_type 可从 *i 向 X 原地构造。效果：构造一个至少包含 n 个桶的空容器，使用 hasher() 作为哈希函数，使用 key_equal() 作为键相等谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| X(i, j) X a(i, j) | X | 要求：hasher 和 key_equal 应为 DefaultConstructible。value_type 可从 *i 向 X 原地构造。效果：构造一个桶数量未指定的空容器，使用 hasher() 作为哈希函数，使用 key_equal() 作为键相等谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| X(il) | X | 与 X(il.begin(), il.end()) 相同。 | 与 X(il.begin(), il.end()) 相同。 |
| `X(b)`<br>`X a(b)` | `X` | 拷贝构造函数。除表 96 的要求外，还会拷贝哈希函数、谓词和最大负载因子。 | 平均情况下随 `b.size()` 呈线性，最坏情况下呈二次性。 |
| `a = b` | `X&` | 拷贝赋值运算符。除表 96 的要求外，还会拷贝哈希函数、谓词和最大负载因子。 | 平均情况下随 `b.size()` 呈线性，最坏情况下呈二次性。 |
| `a = il` | `X&` | 要求：`T` 应可向 `X` 原地插入且可拷贝赋值。<br>效果：将范围 `[il.begin(), il.end())` 赋值给 `a`。`a` 的所有现有元素要么被赋值，要么被销毁。 | 与 `X(il)` 相同。 |
| `b.hash_function()` | `hasher` | 返回 b 的哈希函数。 | 常数时间 |
| `b.key_eq()` | `key_equal` | 返回 b 的键相等谓词。 | 常数时间 |
| `a_uniq.emplace(args)` | `pair<iterator, bool>` | 要求：`T` 应可从 args 向 X 原地构造。<br>效果：仅当容器中不存在与 t 的键等价的元素时，插入用 `std::forward<Args>(args)...` 构造的 T 对象 t。<br>返回的 pair 中的 bool 分量当且仅当插入发生时为 true，且 pair 中的迭代器分量指向与 t 的键等价的元素。 | 平均情况 O(1)，最坏情况 O(a_uniq.size())。 |
| `a_eq.emplace(args)` | `iterator` | 要求：`T` 应可从 args 向 X 原地构造。<br>效果：插入用 `std::forward<Args>(args)...` 构造的 T 对象 t，并返回指向新插入元素的迭代器。 | 平均情况 O(1)，最坏情况 O(a_eq.size())。 |
| `a.emplace_hint(p, args)` | `iterator` | `Requires: T` 应可从 args 向 X 原地构造。效果：等效于 `a.emplace(std::forward<Args>(args)...)`。返回值是指向具有与新插入元素等价键的元素的迭代器。const_iterator p 是提示，指向搜索应开始的位置。实现可以忽略该提示。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a_uniq.insert(t)` | `pair<iterator, bool>` | `Requires:` 如果 t 是非 const 右值表达式，T 应可向 X 移动插入；否则，T 应可向 X 拷贝插入。效果：仅当容器中不存在与 t 的键等价的元素时，插入 t。返回的 pair 中的 bool 分量指示插入是否发生，且迭代器分量指向与 t 的键等价的元素。 | 平均情况 O(1)，最坏情况 O(a_uniq.size())。 |
| `a_eq.insert(t)` | `iterator` | `Requires:` 如果 t 是非 const 右值表达式，T 应可向 X 移动插入；否则，T 应可向 X 拷贝插入。效果：插入 t，并返回指向新插入元素的迭代器。 | 平均情况 O(1)，最坏情况 O(a_eq.size())。 |

