

## Table 91 — 无序关联容器要求（除容器外）（续）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
|---|---|---|---|
| a.insert(il) | void | 与 a.insert(il.begin(), il.end()) 相同。 | 与 a.insert(il.begin(), il.end()) 相同。 |
| a_uniq.insert(nh) | insert_return_type | 要求：nh 为空，或 a_uniq.get_allocator() == nh.get_allocator()。效果：如果 nh 为空，则无效。否则，仅当容器中不存在与 nh.key() 等价的键的元素时，才插入 nh 拥有的元素。后置条件：如果 nh 为空，inserted 为 false，position 为 end()，node 为空。否则，如果插入成功，inserted 为 true，position 指向插入的元素，node 为空；如果插入失败，inserted 为 false，node 保持 nh 的先前值，position 指向与 nh.key() 等价的键的元素。 | 平均情况 O(1)，最坏情况 O(a_uniq.size())。 |
| a_eq.insert(nh) | iterator | 要求：nh 为空，或 a_eq.get_allocator() == nh.get_allocator()。效果：如果 nh 为空，则无效并返回 a_eq.end()。否则，插入 nh 拥有的元素并返回指向新插入元素的迭代器。后置条件：nh 为空。 | 平均情况 O(1)，最坏情况 O(a_eq.size())。 |
| `a.insert(q, nh)` | `iterator` | 要求：nh 为空，或 a.get_allocator() == nh.get_allocator()。效果：如果 nh 为空，则无效并返回 a.end()。否则，仅当在具有唯一键的容器中不存在与 nh.key() 等价的键的元素时，才插入 nh 拥有的元素；在具有等价键的容器中始终插入 nh 拥有的元素。始终返回指向与 nh.key() 等价的键的元素的迭代器。迭代器 q 是提示，指示搜索应从何处开始。实现可以忽略该提示。后置条件：如果插入成功，nh 为空；如果插入失败，nh 保持不变。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a.extract(k)` | `node_type` | 移除容器中与 k 等价的键的元素。如果找到，则返回拥有该元素的 node_type，否则返回空的 node_type。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a.extract(q)` | `node_type` | 移除 q 指向的元素。返回拥有该元素的 node_type。 | 平均情况 O(1)，最坏情况 O(a.size())。 |
| `a.merge(a2)` | `void` | 要求：`a.get_allocator() == a2.get_allocator()`。尝试提取 `a2` 中的每个元素，并使用 `a` 的哈希函数和键相等性谓词将其插入到 `a` 中。在具有唯一键的容器中，如果 `a` 中存在与来自 `a2` 的元素的键等价的键的元素，则该元素不会从 `a2` 提取。后置条件：指向 `a2` 的转移元素的指针和引用指向相同的元素，但作为 `a` 的成员。指向转移元素的迭代器和所有指向 `a` 的迭代器将失效，但指向留在 `a2` 中的元素的迭代器仍然有效。抛出：除非哈希函数或键相等性谓词抛出异常，否则不抛出。 | 平均情况 `O(N)`，其中 `N` 是 `a2.size()`。最坏情况 `O(N*a.size() + N)`。 |
| `a.erase(k)` | `size_type` | 擦除所有与 `k` 等价的键的元素。返回被擦除的元素数量。 | 平均情况 `O(a.count(k))`。最坏情况 `O(a.size())`。 |
| `a.erase(q)` | `iterator` | 擦除 `q` 指向的元素。返回擦除前紧随 `q` 之后的迭代器。 | 平均情况 `O(1)`，最坏情况 `O(a.size())`。 |
| `a.erase(r)` | `iterator` | 擦除 `r` 指向的元素。返回擦除前紧随 `r` 之后的迭代器。 | 平均情况 `O(1)`，最坏情况 `O(a.size())`。 |
| `a.erase(q1, q2)` | `iterator` | 擦除范围 `[q1, q2)` 中的所有元素。返回擦除前紧随被擦除元素之后的迭代器。 | 平均情况与 `distance(q1, q2)` 成线性，最坏情况 `O(a.size())`。 |
| `a.clear()` | `void` | 擦除容器中的所有元素。后置条件：`a.empty()` 返回 true | 与 `a.size()` 成线性。 |
| b.find(k) | iterator; const_iterator for const b. | 返回指向与 k 等价的键的元素的迭代器，如果不存在这样的元素，则返回 b.end()。 | 平均情况 O(1)，最坏情况 O(b.size())。 |
| b.count(k) | size_type | 返回与 k 等价的键的元素数量。 | 平均情况 O(b.count(k))，最坏情况 O(b.size())。 |
| b.equal_range(k) | pair<iterator, iterator>; pair<const_iterator, const_iterator> for const b. | 返回包含所有与 k 等价的键的元素的范围。如果不存在这样的元素，则返回 make_pair(b.end(), b.end())。 | 平均情况 O(b.count(k))。最坏情况 O(b.size())。 |
| b.bucket_count() | size_type | 返回 b 包含的桶数量。 | 常数 |
| b.max_bucket_count() | size_type | 返回 b 可能包含的桶数量的上界。 | 常数 |
| b.bucket(k) | size_type | 要求：b.bucket_count() > 0。返回如果存在与 k 等价的键的元素，则会找到它们的桶的索引。后置条件：返回值应在范围 [0, b.bucket_count()) 内。 | 常数 |
| b.bucket_size(n) | size_type | 要求：n 应在范围 [0, b.bucket_count()) 内。返回第 n 个桶中的元素数量。 | O(b.bucket_size(n)) |
| b.begin(n) | local_iterator; const_local_iterator for const b. | 要求：n 应在范围 [0, b.bucket_count()) 内。b.begin(n) 返回指向桶中第一个元素的迭代器。如果桶为空，则 b.begin(n) == b.end(n)。 | 常数 |
| b.end(n) | local_iterator; const_local_iterator for const b. | 要求：n 应在范围 [0, b.bucket_count()) 内。b.end(n) 返回作为桶的尾后值的迭代器。 | 常数 |
| `b.cbegin(n)` | `const_local_iterator` | `要求：n 应在范围 [0, b.bucket_count()) 内。注意：[b.cbegin(n), b.cend(n)) 是包含第 n 个桶中所有元素的有效范围。` | 常数 |
| `b.cend(n)` | `const_local_iterator` | `要求：n 应在范围 [0, b.bucket_count()) 内。` | 常数 |
| `b.load_factor()` | `float` | `返回每个桶的平均元素数量。` | 常数 |
| `b.max_load_factor()` | `float` | `返回一个正数，容器试图使负载因子小于或等于该数。容器会自动增加桶的数量，以使负载因子低于该数。` | 常数 |
| `a.max_load_factor(z)` | `void` | `要求：z 应为正数。可使用 z 作为提示来更改容器的最大负载因子。` | 常数 |
| `a.rehash(n)` | `void` | `后置条件：a.bucket_count() >= a.size() / a.max_load_factor() 且 a.bucket_count() >= n` | 平均情况与 `a.size()` 成线性，最坏情况为平方级。 |
| `a.reserve(n)` | `void` | `与 a.rehash(ceil(n / a.max_load_factor())) 相同。` | 平均情况与 `a.size()` 成线性，最坏情况为平方级。 |

12 两个无序容器 `a` 和 `b` 当且仅当 `a.size() == b.size()` 且对于从 `a.equal_range(Ea1)` 获得的每个等价键组 `[Ea1, Ea2)`，都存在从 `b.equal_range(Ea1)` 获得的等价键组 `[Eb1, Eb2)`，使得 `is_permutation(Ea1, Ea2, Eb1, Eb2)` 返回 true 时，才相等。对于 `unordered_set` 和 `unordered_map`，`operator==`（即对 `value_type` 的 `==` 运算符、`key_eq()` 返回的谓词以及 `hash_function()` 返回的哈希函数的调用次数）的复杂度在平均情况下与 `N` 成正比，在最坏情况下与 `N^2` 成正比，其中 `N` 是 `a.size()`。对于 `unordered_multiset` 和 `unordered_multimap`，`operator==` 的复杂度在平均情况下与 $\sum E_i^2$ 成正比，在最坏情况下与 `N^2` 成正比，其中 `N` 是 `a.size()`，`E_i` 是 `a` 中第 $i^{th}$ 个等价键组的大小。但是，如果每对对应的等价键组 `Ea_i` 和 `Eb_i` 的相应元素按相同顺序排列（如常见情况，例如 `a` 和 `b` 是同一容器的未修改副本），则 `unordered_multiset` 和 `unordered_multimap` 的平均情况复杂度变为与 `N` 成正比（但最坏情况复杂度仍为 $\mathcal{O}(N^2)$，例如针对病态哈希函数）。除非 Hash 和 Pred 函数对象对两个容器具有相同的行为，否则对无序容器使用 `operator==` 或 `operator!=` 的程序行为是未定义的，且相等性

