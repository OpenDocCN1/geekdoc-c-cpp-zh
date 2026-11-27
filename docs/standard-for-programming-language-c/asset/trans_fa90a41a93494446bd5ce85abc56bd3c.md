
## 表 91 — 无序关联容器要求（除容器外）（续）

| 表达式 | 返回类型 | 断言/注释（前置/后置条件） | 复杂度 |
| :--- | :--- | :--- | :--- |
| `X::const_local_iterator` | 迭代器类型，其类别、值类型、差类型以及指针和引用类型均与 `X::const_iterator` 相同。 | `const_local_iterator` 对象可用于遍历单个桶，但不可用于跨桶遍历。 | 编译时间 |
| `X::node_type` | `node_handle` 类模板的一个特化，使得公共嵌套类型与 `X` 中对应的类型相同。 | 参见 23.2.4 | 编译时间 |
| `X(n, hf, eq)<br>X a(n, hf, eq);` | `X` | 效果：构造一个至少具有 `n` 个桶的空容器，使用 `hf` 作为哈希函数，`eq` 作为键相等性谓词。 | O(n) |
| `X(n, hf)<br>X a(n, hf);` | `X` | 要求：`key_equal` 是 DefaultConstructible。效果：构造一个至少具有 `n` 个桶的空容器，使用 `hf` 作为哈希函数，`key_equal()` 作为键相等性谓词。 | O(n) |
| `X(n)<br>X a(n);` | `X` | 要求：`hasher` 和 `key_equal` 是 DefaultConstructible。效果：构造一个至少具有 `n` 个桶的空容器，使用 `hasher()` 作为哈希函数，`key_equal()` 作为键相等性谓词。 | O(n) |
| `X()<br>X a;` | `X` | 要求：`hasher` 和 `key_equal` 是 DefaultConstructible。效果：构造一个桶数量未指定的空容器，使用 `hasher()` 作为哈希函数，`key_equal()` 作为键相等性谓词。 | 常数时间 |
| `X(i, j, n, hf, eq)<br>X a(i, j, n, hf, eq);` | `X` | 要求：value_type 可从 *i 在 X 中原地构造。效果：构造一个至少具有 n 个桶的空容器，使用 hf 作为哈希函数，eq 作为键相等性谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| `X(i, j, n, hf)<br>X a(i, j, n, hf);` | `X` | 要求：key_equal 是 DefaultConstructible。value_type 可从 *i 在 X 中原地构造。效果：构造一个至少具有 n 个桶的空容器，使用 hf 作为哈希函数，key_equal() 作为键相等性谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| `X(i, j, n)<br>X a(i, j, n);` | `X` | 要求：hasher 和 key_equal 是 DefaultConstructible。value_type 可从 *i 在 X 中原地构造。效果：构造一个至少具有 n 个桶的空容器，使用 hasher() 作为哈希函数，key_equal() 作为键相等性谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| `X(i, j)<br>X a(i, j);` | `X` | 要求：hasher 和 key_equal 是 DefaultConstructible。value_type 可从 *i 在 X 中原地构造。效果：构造一个桶数量未指定的空容器，使用 hasher() 作为哈希函数，key_equal() 作为键相等性谓词，并将 [i, j) 中的元素插入其中。 | 平均情况 O(N)（N 为 distance(i, j)），最坏情况 O(N^2) |
| `X(il)` | `X` | 同 X(il.begin(), il.end())。 | 同 X(il.begin(), il.end())。 |
| `X(il, n)` | `X` | 同 X(il.begin(), il.end(), n)。 | 同 X(il.begin(), il.end(), n)。 |
| `X(il, n, hf)` | `X` | 同 X(il.begin(), il.end(), n, hf)。 | 同 X(il.begin(), il.end(), n, hf)。 |
| `X(il, n, hf, eq)` | `X` | 同 X(il.begin(), il.end(), n, hf, eq)。 | 同 X(il.begin(), il.end(), n, hf, eq)。 |
| `X(b)<br>X a(b);` | `X` | 拷贝构造函数。除表 83 的要求外，还会拷贝哈希函数、谓词和最大负载因子。 | 平均情况随 b.size() 呈线性，最坏情况呈二次性。 |
| `a = b` | `X&` | 拷贝赋值运算符。除表 83 的要求外，还会拷贝哈希函数、谓词和最大负载因子。 | 平均情况随 b.size() 呈线性，最坏情况呈二次性。 |
| `a = il` | `X&` | 要求：value_type 可拷贝插入到 X 且可拷贝赋值。效果：将范围 [il.begin(), il.end()) 赋值给 a。a 的所有现有元素要么被赋值，要么被销毁。 | 同 a = X(il)。 |
| `b.hash_function()` | `hasher` | 返回 b 的哈希函数。 | 常数时间 |
| `b.key_eq()` | `key_equal` | 返回 b 的键相等性谓词。 | 常数时间 |
| `a_uniq.emplace(args)` | `pair<iterator, bool>` | 要求：value_type 可从 args 在 X 中原地构造。效果：仅当容器中不存在与 t 的键等价的键的元素时，插入使用 std::forward<Args>(args) ... 构造的 value_type 对象 t。返回 pair 的 bool 分量当且仅当插入发生时为 true，pair 的迭代器分量指向与 t 的键等价的元素。 | 平均情况 O(1)，最坏情况 O(a_uniq.size())。 |
| `a_eq.emplace(args)` | `iterator` | 要求：value_type 可从 args 在 X 中原地构造。效果：插入使用 std::forward<Args>(args) ... 构造的 value_type 对象 t，并返回指向新插入元素的迭代器。 | 平均情况 O(1)，最坏情况 O(a_eq.size())。 |
| `a.emplace_hint(p, args)` | `iterator` | 要求：value_type 可从 args 在 X 中原地构造。效果：等效于 a.emplace(args)。std::forward<Args>(args) ... 返回值是指向与新插入元素的键等价的元素的迭代器。const_iterator p 是指示搜索应从何处开始的提示。实现可以忽略该提示。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a_uniq.insert(t)` | `pair<iterator, bool>` | 要求：如果 t 是非 const 右值表达式，value_type 可移动插入到 X；否则，value_type 可拷贝插入到 X。效果：仅当容器中不存在与 t 的键等价的键的元素时，插入 t。返回 pair 的 bool 分量指示插入是否发生，迭代器分量指向与 t 的键等价的元素。 | 平均情况 O(1)，最坏情况 O(a_uniq.size())。 |
| `a_eq.insert(t)` | `iterator` | 要求：如果 t 是非 const 右值表达式，value_type 可移动插入到 X；否则，value_type 可拷贝插入到 X。效果：插入 t 并返回指向新插入元素的迭代器。 | 平均情况 O(1)，最坏情况 O(a_eq.size())。 |
| `a.insert(p, t)` | `iterator` | 要求：如果 t 是非 const 右值表达式，value_type 可移动插入到 X；否则，value_type 可拷贝插入到 X。效果：等效于 a.insert(t)。返回值是指向与 t 的键等价的元素的迭代器。迭代器 p 是指示搜索应从何处开始的提示。实现可以忽略该提示。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a.insert(i, j)` | `void` | 要求：value_type 可从 *i 在 X 中原地构造。要求：i 和 j 不是 a 中的迭代器。效果：等效于对 [i,j) 中的每个元素调用 a.insert(t)。 | 平均情况 O(N)，其中 N 为 distance(i, j)。最坏情况 O(N * a.size() + 1)。 |
