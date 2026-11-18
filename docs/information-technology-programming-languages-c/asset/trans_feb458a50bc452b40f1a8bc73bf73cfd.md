

## 28.4.5 ExecutionPolicy 算法重载 [algorithms.parallel.overloads]

并行算法是算法重载。每个并行算法重载都有一个名为 `ExecutionPolicy` 的额外模板类型参数，它是第一个模板参数。此外，每个并行算法重载都有一个类型为 `ExecutionPolicy&&` 的额外函数参数，它是第一个函数参数。_[ Note: 并非所有算法都有并行算法重载。— end note ]_

除非另有说明，`ExecutionPolicy` 算法重载的语义与其不带该参数的重载相同。

除非另有说明，`ExecutionPolicy` 算法重载的复杂度要求相对于不带该参数的重载有所放宽，具体如下：当保证说明“至多 _expr_”或“恰好 _expr_”且未指定赋值或交换次数，并且 _expr_ 未已用 O(_𝑒𝑝𝑟_) 表示法表示时，算法的复杂度应为 O(_𝑒𝑝𝑟_)。

除非 `is_execution_policy_v<decay_t<ExecutionPolicy>>` 为真，否则并行算法不应参与重载决议。

## 28.5 不修改序列的操作 [alg.nonmodifying]

### 28.5.1 全部 [alg.all_of]

```cpp
template <class InputIterator, class Predicate>
bool all_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class ForwardIterator, class Predicate>
bool all_of(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
            Predicate pred);
```

- 1. _返回:_ 如果 [`first`, `last`) 为空，或者范围 [`first`, `last`) 中的每个迭代器 `i` 都使得 `pred(*i)` 为真，则返回 true；否则返回 false。

- 2. _复杂度:_ 最多对谓词进行 `last - first` 次调用。

### 28.5.2 任一 [alg.any_of]

```cpp
template <class InputIterator, class Predicate>
bool any_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class ForwardIterator, class Predicate>
bool any_of(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
            Predicate pred);
```

- 1. _返回:_ 如果 [`first`, `last`) 为空，或者在范围 [`first`, `last`) 中不存在使得 `pred(*i)` 为真的迭代器 `i`，则返回 false；否则返回 true。

- 2. _复杂度:_ 最多对谓词进行 `last - first` 次调用。

### 28.5.3 无任何 [alg.none_of]

```cpp
template <class InputIterator, class Predicate>
bool none_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class ForwardIterator, class Predicate>
bool none_of(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
             Predicate pred);
```

- 1. _返回:_ 如果 [`first`, `last`) 为空，或者范围 [`first`, `last`) 中的每个迭代器 `i` 都使得 `pred(*i)` 为假，则返回 true；否则返回 false。

- 2. _复杂度:_ 最多对谓词进行 `last - first` 次调用。

### 28.5.4 为每个元素 [alg.foreach]

```cpp
template<class InputIterator, class Function>
Function for_each(InputIterator first, InputIterator last, Function f);
```

- 1. 要求: Function 应满足 MoveConstructible 的要求（表 23）。[Note: Function 无需满足 CopyConstructible 的要求（表 24）。— end note]

- 2. 效果: 对范围 [first, last) 中每个迭代器解引用的结果应用 f，从 first 开始，依次进行到 last - 1。[Note: 如果 first 的类型满足可变迭代器的要求，f 可通过解引用的迭代器应用非常量函数。— end note]

- 3. 返回: f。

- 4. 复杂度: 正好对 f 进行 last - first 次调用。

- 5. 备注: 如果 f 返回一个结果，则忽略该结果。

```cpp
template<class ExecutionPolicy, class ForwardIterator, class Function>
void for_each(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last, Function f);
```

- 6. 要求: Function 应满足 CopyConstructible 的要求。

- 7. 效果: 对范围 [first, last) 中每个迭代器解引用的结果应用 f。[Note: 如果 first 的类型满足可变迭代器的要求，f 可通过解引用的迭代器应用非常量函数。— end note]

- 8. 复杂度: 正好对 f 进行 last - first 次调用。

- 9. 备注: 如果 f 返回一个结果，则忽略该结果。实现没有 28.4.3 所赋予的对输入序列中的元素进行任意副本的自由。

- 10. [ Note: 不会返回其 Function 参数的副本，因为并行化可能不允许有效的状态累积。— end note ]

```cpp
template<class InputIterator, class Size, class Function>
InputIterator for_each_n(InputIterator first, Size n, Function f);
```

- 11. 要求: Function 应满足 MoveConstructible 的要求 [Note: Function 无需满足 CopyConstructible 的要求。— end note]

- 12. 要求: n >= 0。

- 13. 效果: 按顺序对范围 [first, first + n) 中每个迭代器解引用的结果应用 f。[Note: 如果 first 的类型满足可变迭代器的要求，f 可通过解引用的迭代器应用非常量函数。— end note]

- 14. 返回: first + n。

- 15. 备注: 如果 f 返回一个结果，则忽略该结果。

```cpp
template<class ExecutionPolicy, class ForwardIterator, class Size, class Function>
ForwardIterator for_each_n(ExecutionPolicy&& exec, ForwardIterator first, Size n, Function f);
```

- 16. 要求: Function 应满足 CopyConstructible 的要求。

- 17. 要求: n >= 0。

- 18. 效果: 对范围 [first, first + n) 中每个迭代器解引用的结果应用 f。[Note: 如果 first 的类型满足可变迭代器的要求，f 可通过解引用的迭代器应用非常量函数。— end note]

- 19. 返回: first + n。

- 20. 备注: 如果 f 返回一个结果，则忽略该结果。实现没有 28.4.3 所赋予的对输入序列中的元素进行任意副本的自由。

### 28.5.5 查找

```cpp
template<class InputIterator, class T>
InputIterator find(InputIterator first, InputIterator last,
 const T& value);

template<class ExecutionPolicy, class ForwardIterator, class T>
ForwardIterator find(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
 const T& value);

template<class InputIterator, class Predicate>
InputIterator find_if(InputIterator first, InputIterator last,
 Predicate pred);

template<class ExecutionPolicy, class ForwardIterator, class Predicate>
ForwardIterator find_if(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
 Predicate pred);

template<class InputIterator, class Predicate>
InputIterator find_if_not(InputIterator first, InputIterator last,
 Predicate pred);

template<class ExecutionPolicy, class ForwardIterator, class Predicate>
ForwardIterator find_if_not(ExecutionPolicy&& exec, ForwardIterator first, ForwardIterator last,
 Predicate pred);
```

返回: 范围 [first, last) 中满足以下相应条件的第一个迭代器 i：*i == value, pred(*i) != false, pred(*i) == false。如果未找到此类迭代器，则返回 last。
复杂度: 最多对相应的谓词进行 last - first 次调用。

### 28.5.6 查找末尾

```cpp
template<class ForwardIterator1, class ForwardIterator2>
ForwardIterator1
find_end(ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator1
find_end(ExecutionPolicy&& exec,
 ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2);

template<class ForwardIterator1, class ForwardIterator2,
 class BinaryPredicate>
ForwardIterator1
find_end(ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2,
 BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
 class BinaryPredicate>
ForwardIterator1
find_end(ExecutionPolicy&& exec,
 ForwardIterator1 first1, ForwardIterator1 last1,
 ForwardIterator2 first2, ForwardIterator2 last2,
 BinaryPredicate pred);
```

