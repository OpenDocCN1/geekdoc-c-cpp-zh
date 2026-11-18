

## 表 99 — 分配器感知容器要求（续）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| a = t | X& | 要求：T 可复制插入到 X 且可复制赋值。后置：a == t | 线性 |
| a = rv | X& | 要求：如果 allocator_traits<allocator_type>::propagate_on_container_move_assignment::value 为 false，则 T 可移动插入到 X 且可移动赋值。a 的所有现有元素要么被移动赋值，要么被销毁。后置：a 应等于此赋值前 rv 的值。 | 线性 |
| a.swap(b) | void | 交换 a 和 b 的内容 | 常数 |

## 23.2.2 容器数据竞争

[container.requirements.dataraces]

- 1. 为避免数据竞争（17.6.5.9），实现应将以下函数视为 const：begin、end、rbegin、rend、front、back、data、find、lower_bound、upper_bound、equal_range、at，以及（在关联容器或无序关联容器中除外）operator[]。
- 2. 尽管有 (17.6.5.9) 的规定，当同一序列中不同元素的包含对象内容被并发修改时，实现必须避免数据竞争，但 vector<bool> 除外。
- 3. [注：对于大小大于一的 vector<int> x，x[1] = 5 和 *x.begin() = 10 可以并发执行而不会发生数据竞争，但 x[0] = 5 和 *x.begin() = 10 并发执行可能导致数据竞争。作为一般规则的例外，对于 vector<bool> y，y[0] = true 可能与 y[1] = true 发生竞争。— 结束注]

## 23.2.3 序列容器

[sequence.reqmts]

- 1. 序列容器将一组相同类型的有限对象组织成严格的线性排列。库提供四种基本的序列容器：vector、forward_list、list 和 deque。此外，array 作为一种序列容器提供，由于其元素数量固定，仅提供有限的序列操作。库还提供容器适配器，使得可以基于基本序列容器种类（或用户可能定义的其他序列容器种类）轻松构建抽象数据类型，例如栈或队列。
- 2. 序列容器为程序员提供不同的复杂度权衡，并应相应使用。vector 或 array 是应默认使用的序列容器类型。当需要频繁在序列中间进行插入和删除时，应使用 list 或 forward_list。当大多数插入和删除发生在序列开头或结尾时，deque 是首选数据结构。
- 3. 在表 100 和表 101 中，X 表示序列容器类，a 表示包含类型 T 元素的 X 的值，A 表示 X::allocator_type（如果存在）或 std::allocator<T>（如果不存在），i 和 j 表示满足输入迭代器要求且引用可隐式转换为 value_type 元素的迭代器，[i, j) 表示一个有效范围，il 表示类型 initializer_list<value_type> 的对象，n 表示 X::size_type 的值，p 表示指向 a 的有效 const 迭代器，q 表示指向 a 的有效可解引用 const 迭代器，[q1, q2) 表示 a 中有效的 const 迭代器范围，t 表示 X::value_type 的左值或 const 右值，rv 表示 X::value_type 的非 const 右值。Args 表示模板参数包；args 表示形为 Args&& 的函数参数包。
- 4. 表达式的复杂度取决于序列。

## 表 100 — 序列容器要求（除容器外）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 |
| :--- | :--- | :--- |
| X(n, t)<br>X a(n, t) | | 要求：T 可复制插入到 X。<br>后置：distance(begin(), end()) == n<br>构造带有 n 个 t 副本的序列容器 |
| X(i, j)<br>X a(i, j) | | 要求：T 可从 *i 就地构造到 X。对于 vector，如果迭代器不满足前向迭代器要求（24.2.5），则 T 还应可移动插入到 X。范围 [i, j) 中的每个迭代器应被解引用恰好一次。<br>后置：distance(begin(), end()) == distance(i, j)<br>构造等于范围 [i, j) 的序列容器 |
| X(il); | | 等效于 X(il.begin(), il.end()) |
| a = il; | X& | 要求：T 可复制插入到 X 且可复制赋值。将范围 [il.begin(), il.end()) 赋值给 a。a 的所有现有元素要么被赋值，要么被销毁。<br>返回：*this。 |
| a.emplace(p, args); | iterator | 要求：T 可从 args 就地构造到 X。对于 vector 和 deque，T 还应可移动插入到 X 且可移动赋值。<br>效果：在 p 之前插入一个使用 std::forward<Args>(args)... 构造的类型 T 的对象。 |
| a.insert(p,t) | iterator | 要求：T 可复制插入到 X。对于 vector 和 deque，T 还应可复制赋值。<br>效果：在 p 之前插入 t 的副本。 |
| a.insert(p,rv) | iterator | 要求：T 可移动插入到 X。对于 vector 和 deque，T 还应可移动赋值。<br>效果：在 p 之前插入 rv 的副本。 |

## 表 100 — 序列容器要求（除容器外）（续）

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 |
| :--- | :--- | :--- |
| a.insert(p,n,t) | iterator | 要求：T 可复制插入到 X 且可复制赋值。在 p 之前插入 n 个 t 的副本。 |
| a.insert(p,i,j) | iterator | 要求：T 可从 *i 就地构造到 X。对于 vector，如果迭代器不满足前向迭代器要求（24.2.5），则 T 还应可移动插入到 X 且可移动赋值。范围 [i,j) 中的每个迭代器应被解引用恰好一次。前置：i 和 j 不是指向 a 的迭代器。在 p 之前插入 [i, j) 中元素的副本 |
| a.insert(p, il); | iterator | a.insert(p, il.begin(), il.end())。 |
| a.erase(q) | iterator | 要求：对于 vector 和 deque，T 可移动赋值。效果：擦除 q 指向的元素 |
| a.erase(q1,q2) | iterator | 要求：对于 vector 和 deque，T 可移动赋值。效果：擦除范围 [q1, q2) 中的元素。 |
| a.clear() | void | 销毁 a 中的所有元素。使所有引用 a 元素的引用、指针和迭代器失效，并可能使尾后迭代器失效。后置：a.empty() 返回 true |
| a.assign(i,j) | void | 要求：T 可从 *i 就地构造到 X 且可从 *i 赋值。对于 vector，如果迭代器不满足前向迭代器要求（24.2.5），则 T 还应可移动插入到 X。范围 [i,j) 中的每个迭代器应被解引用恰好一次。前置：i、j 不是指向 a 的迭代器。用 [i, j) 的副本替换 a 中的元素。 |
| a.assign(il) | void | a.assign(il.begin(), il.end())。 |
| a.assign(n,t) | void | 要求：T 可复制插入到 X 且可复制赋值。前置：t 不是指向 a 的引用。用 n 个 t 的副本替换 a 中的元素。 |

- 5. 序列容器的 iterator 和 const_iterator 类型至少应属于前向迭代器类别。
- 6. 从 a.insert(p, t) 返回的迭代器指向插入到 a 中的 t 的副本。
- 7. 从 a.insert(p, rv) 返回的迭代器指向插入到 a 中的 rv 的副本。

## § 23.2.3

- 8. 从 a.insert(p, n, t) 返回的迭代器指向插入到 a 中的第一个元素的副本，或者如果 n == 0 则指向 p。
- 9. 从 a.insert(p, i, j) 返回的迭代器指向插入到 a 中的第一个元素的副本，或者如果 i == j 则指向 p。
- 10. 从 a.insert(p, il) 返回的迭代器指向插入到 a 中的第一个元素的副本，或者如果 il 为空则指向 p。
- 11. 从 a.emplace(p, args) 返回的迭代器指向从 args 构造到 a 中的新元素。
- 12. 从 a.erase(q) 返回的迭代器指向在元素被擦除之前紧随 q 之后的元素。如果不存在这样的元素，则返回 a.end()。
- 13. 由 a.erase(q1,q2) 返回的迭代器指向在任何元素被擦除之前 q2 指向的元素。如果不存在这样的元素，则返回 a.end()。
- 14. 对于本章和第 21 章中定义的每个序列容器：
    - 如果使用不符合输入迭代器资格的类型 InputIterator 调用以下构造函数，则该构造函数不应参与重载决议。
    ```cpp
    template <class InputIterator>
    X(InputIterator first, InputIterator last,
    const_allocator_type& alloc = allocator_type())
    ```
    - 如果使用不符合输入迭代器资格的类型 InputIterator 调用以下形式的成员函数，则这些函数不应参与重载决议。
    ```cpp
    template <class InputIterator> // such as insert()
    rt fx1(const_iterator p, InputIterator first, InputIterator last);

    template <class InputIterator> // such as append(), assign()
    rt fx2(InputIterator first, InputIterator last);

    template <class InputIterator> // such as replace()
    rt fx3(const_iterator i1, const_iterator i2, InputIterator first, InputIterator last);
    ```
- 15. 实现确定某类型不能作为输入迭代器的程度未指定，但最小整型不应符合输入迭代器资格。
- 16. 表 101 列出了为某些序列容器类型提供但不为其他类型提供的操作。实现应为“容器”列中显示的所有容器类型提供这些操作，并应实现它们以摊销常数时间。

## 表 101 — 可选序列容器操作

| 表达式 | 返回类型 | 操作语义 | 容器 |
|---|---|---|---|
| a.front() | reference; 常量 a 的 const_reference | *a.begin() | basic_string、array、deque、forward_list、list、vector |

