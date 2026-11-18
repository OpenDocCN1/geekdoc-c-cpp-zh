

### 表 90 — 关联容器要求（除容器外）（续）

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `a_eq.insert(t)` | `iterator` | `Requires: 如果 t 是非 const 右值表达式，value_type 必须可移动插入到 X；否则，value_type 必须可复制插入到 X. Effects: 插入 t 并返回指向新插入元素的迭代器。如果 a_eq 中存在包含与 t 等价元素的范围，则 t 插入到该范围的末尾.` | `logarithmic` |
| `a.insert(p, t)` | `iterator` | `Requires: 如果 t 是非 const 右值表达式，value_type 必须可移动插入到 X；否则，value_type 必须可复制插入到 X. Effects: 在具有唯一键的容器中，仅当不存在与 t 的键等价的元素时才插入 t；在具有等价键的容器中，始终插入 t. 始终返回指向与 t 的键等价的元素的迭代器。t 插入到尽可能靠近 p 之前的位置.` | `logarithmic in general, but amortized constant if t is inserted right before p.` |
| `a.insert(i, j)` | `void` | `Requires: value_type 必须可从 *i 原位构造到 X. Requires: i、j 不得是 a 的迭代器. 在具有唯一键的容器中，仅当不存在与该元素键等价的元素时，才插入范围 [i, j) 中的每个元素；在具有等价键的容器中，始终插入该元素.` | `N log(a.size() + N), where N has the value distance(i, j)` |
| `a.insert(il)` | `void` | `等效于 a.insert(il.begin(), il.end())` | |
| `a_uniq.insert(nh)` | `insert_return_type` | Requires: nh 为空或 `a_uniq.get_allocator() == nh.get_allocator()`. Effects: 如果 nh 为空，则无效果。否则，仅当容器中不存在与 nh.key() 键等价的元素时，才插入 nh 拥有的元素. Postconditions: 如果 nh 为空，inserted 为 false，position 为 end()，node 为空。否则如果插入成功，inserted 为 true，position 指向插入的元素，node 为空；如果插入失败，inserted 为 false，node 具有 nh 的先前值，position 指向与 nh.key() 键等价的元素. | logarithmic |
| `a_eq.insert(nh)` | `iterator` | Requires: nh 为空或 `a_eq.get_allocator() == nh.get_allocator()`. Effects: 如果 nh 为空，则无效果并返回 `a_eq.end()`。否则，插入 nh 拥有的元素并返回指向新插入元素的迭代器。如果 a_eq 中存在包含与 nh.key() 键等价元素的范围，则该元素插入到该范围的末尾. Postconditions: nh 为空. | logarithmic |
| `a.insert(p, nh)` | `iterator` | Requires: nh 为空或 a.get_allocator() == nh.get_allocator(). Effects: 如果 nh 为空，则无效果并返回 a.end()。否则，在具有唯一键的容器中，仅当不存在与 nh.key() 键等价的元素时才插入 nh 拥有的元素；在具有等价键的容器中，始终插入 nh 拥有的元素. 始终返回指向与 nh.key() 键等价的元素的迭代器。该元素插入到尽可能靠近 p 之前的位置. Postconditions: 如果插入成功，nh 为空；如果插入失败，nh 保持不变. | logarithmic in general, but amortized constant if the element is inserted right before p. |
| `a.extract(k)` | `node_type` | 移除容器中第一个与 k 键等价的元素。如果找到，则返回拥有该元素的 node_type，否则返回空的 node_type. | log(a.size()) |
| `a.extract(q)` | `node_type` | 移除 q 指向的元素。返回拥有该元素的 node_type. | amortized constant |
| a.merge(a2) | void | Requires: a.get_allocator() == a2.get_allocator(). 尝试使用 a 的比较对象提取 a2 中的每个元素并将其插入到 a 中。在具有唯一键的容器中，如果 a 中存在与来自 a2 的元素的键等价的元素，则该元素不会从 a2 提取. Postconditions: 指向 a2 中转移元素的指针和引用指向相同的元素，但作为 a 的成员。指向转移元素的迭代器将继续指向其元素，但现在表现为 a 的迭代器，而不是 a2 的迭代器. Throws: 除非比较对象抛出异常，否则不抛出任何异常. | N log(a.size() + N), where N has the value a2.size(). |
| a.erase(k) | size_type | 移除容器中所有与 k 键等价的元素。返回被移除的元素数量. | log(a.size()) + a.count(k) |
| a.erase(q) | iterator | 移除 q 指向的元素。返回指向元素被移除前紧随 q 之后的元素的迭代器。如果不存在这样的元素，则返回 a.end(). | amortized constant |
| a.erase(r) | iterator | 移除 r 指向的元素。返回指向元素被移除前紧随 r 之后的元素的迭代器。如果不存在这样的元素，则返回 a.end(). | amortized constant |
| a.erase(q1, q2) | iterator | 移除范围 [q1, q2) 中的所有元素。返回指向任何元素被移除前 q2 指向的元素的迭代器。如果不存在这样的元素，则返回 a.end(). | log(a.size()) + N, where N has the value distance(q1, q2). |
| a.clear() | void | a.erase(a.begin(), a.end()) Postconditions: a.empty() 返回 true. | 关于 a.size() 的线性复杂度. |
| b.find(k) | iterator; const_iterator for constant b. | 返回指向与 k 键等价的元素的迭代器，如果未找到这样的元素，则返回 b.end() | logarithmic |
| a_tran.find(ke) | iterator; const_iterator for constant a_tran. | 返回指向具有键 r 的元素的迭代器，满足 !c(r, ke) && !c(ke, r)，如果未找到这样的元素，则返回 a_tran.end() | logarithmic |
| b.count(k) | size_type | 返回与 k 键等价的元素数量 | log(b.size()) + b.count(k) |
| a_tran.count(ke) | size_type | 返回具有键 r 的元素数量，满足 !c(r, ke) && !c(ke, r) | log(a_tran.size()) + a_tran.count(ke) |
| b.lower_bound(k) | iterator; const_iterator for constant b. | 返回指向第一个键不小于 k 的元素的迭代器，如果未找到这样的元素，则返回 b.end(). | logarithmic |
| a_tran.lower_bound(kl) | iterator; const_iterator for constant a_tran. | 返回指向第一个具有键 r 的元素的迭代器，满足 !c(r, kl)，如果未找到这样的元素，则返回 a_tran.end(). | logarithmic |
| b.upper_bound(k) | iterator; const_iterator for constant b. | 返回指向第一个键大于 k 的元素的迭代器，如果未找到这样的元素，则返回 b.end(). | logarithmic |
| a_tran.upper_bound(ku) | iterator; const_iterator for constant a_tran. | 返回指向第一个具有键 r 的元素的迭代器，满足 c(ku, r)，如果未找到这样的元素，则返回 a_tran.end(). | logarithmic |
| `b.equal_range(k)` | `pair<iterator, iterator>; pair<const_iterator, const_iterator> for constant b.` | `等效于 make_pair(b.lower_bound(k), b.upper_bound(k)).` | `logarithmic` |
| `a_tran.equal_range(ke)` | `pair<iterator, iterator>; pair<const_iterator, const_iterator> for constant a_tran.` | `等效于 make_pair(a_tran.lower_bound(ke), a_tran.upper_bound(ke)).` | `logarithmic` |

9 insert 和 emplace 成员不得影响容器的迭代器和引用的有效性，而 erase 成员仅使指向被移除元素的迭代器和引用失效。

10 extract 成员仅使指向被移除元素的迭代器失效；指向被移除元素的指针和引用保持有效。但是，在元素由 node_type 拥有期间，通过此类指针和引用访问该元素是未定义行为。在元素由 node_type 拥有期间获得的对元素的引用和指针，如果该元素成功插入，则会失效。

11 关联容器迭代器的基本属性是它们按照键的非递减顺序遍历容器，其中非递减是由用于构造它们的比较定义的。对于任何两个可解引用的迭代器 i 和 j，只要从 i 到 j 的距离为正，则以下条件成立：
value_comp(*j, *i) == false

12 对于具有唯一键的关联容器，更强的条件成立：
value_comp(*i, *j) != false

13 当通过传递比较对象来构造关联容器时，容器不得存储对传递对象的指针或引用，即使该对象是通过引用传递的。当关联容器被复制时，无论是通过复制构造函数还是赋值运算符，目标容器都应使用被复制容器的比较对象，就好像该比较对象已在其构造函数中传递给目标容器一样。

14 成员函数模板 find、count、lower_bound、upper_bound 和 equal_range 不得参与重载决议，除非限定 ID Compare::is_transparent 有效并表示一种类型（17.8.2）。

15 如果以下任何情况为真，则关联容器的推导指南不得参与重载决议：

(15.1) — 它具有一个 InputIterator 模板参数，且一种不符合输入迭代器资格的类型是

