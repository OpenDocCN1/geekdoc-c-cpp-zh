

## 25.6.4 变换 [alg.transform]

```cpp
template<class InputIterator, class OutputIterator,
         class UnaryOperation>
OutputIterator transform(InputIterator first, InputIterator last,
                         OutputIterator result, UnaryOperation op);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator, class OutputIterator,
         class UnaryOperation>
OutputIterator
transform(ExecutionPolicy&& exec,
          InputIterator first, InputIterator last,
          OutputIterator result, UnaryOperation op);
```

```cpp
template<class InputIterator1, class InputIterator2, class OutputIterator,
         class BinaryOperation>
OutputIterator transform(InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, OutputIterator result,
                         BinaryOperation binary_op);
```

```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
         class OutputIterator, class BinaryOperation>
OutputIterator transform(ExecutionPolicy&& exec,
                         InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, OutputIterator result,
                         BinaryOperation binary_op);
```

- 1. 要求：op 和 binary_op 不得使迭代器或子范围失效，也不得修改范围中的元素
  - (1.1) [first1, last1],
  - (1.2) [first2, first2 + (last1 - first1)], 并且
  - (1.3) [result, result + (last1 - first1)].265
- 2. 效果：为范围 [result, result + (last1 - first1)) 中的每个迭代器 i 赋予一个新的对应值，该值等于 op(*(first1 + (i - result))) 或 binary_op(*(first1 + (i - result)), *(first2 + (i - result))).
- 3. 返回：result + (last1 - first1).
- 4. 复杂度：正好 last1 - first1 次 op 或 binary_op 的应用。
- 5. 备注：在一元变换的情况下，result 可能等于 first；在二元变换的情况下，result 可能等于 first1 或 first2。

265) 使用完全闭区间是故意的。

## 25.6.5 替换 [alg.replace]

```cpp
template<class ForwardIterator, class T>
void replace(ForwardIterator first, ForwardIterator last,
             const T& old_value, const T& new_value);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator, class T>
void replace(ExecutionPolicy&& exec,
             ForwardIterator first, ForwardIterator last,
             const T& old_value, const T& new_value);
```

```cpp
template<class ForwardIterator, class Predicate, class T>
void replace_if(ForwardIterator first, ForwardIterator last,
       Predicate pred, const T& new_value);
template<class ExecutionPolicy, class ForwardIterator, class Predicate, class T>
void replace_if(ExecutionPolicy&& exec,
       ForwardIterator first, ForwardIterator last,
       Predicate pred, const T& new_value);
```

- 1 要求：表达式 *first = new_value 必须有效。
- 2 效果：当以下相应条件成立时，将范围 [first, last) 中迭代器 i 所指向的元素替换为 new_value：*i == old_value，pred(*i) != false。
- 3 复杂度：正好 last - first 次相应谓词的应用。

```cpp
template<class InputIterator, class OutputIterator, class T>
OutputIterator
replace_copy(InputIterator first, InputIterator last,
             OutputIterator result,
             const T& old_value, const T& new_value);
template<class ExecutionPolicy, class InputIterator, class OutputIterator, class T>
OutputIterator
replace_copy(ExecutionPolicy&& exec,
             InputIterator first, InputIterator last,
             OutputIterator result,
             const T& old_value, const T& new_value);
template<class InputIterator, class OutputIterator, class Predicate, class T>
OutputIterator
replace_copy_if(InputIterator first, InputIterator last,
                OutputIterator result,
                Predicate pred, const T& new_value);
template<class ExecutionPolicy, class InputIterator, class OutputIterator,
          class Predicate, class T>
OutputIterator
replace_copy_if(ExecutionPolicy&& exec,
                InputIterator first, InputIterator last,
                OutputIterator result,
                Predicate pred, const T& new_value);
```

- 4 要求：表达式 *first 和 new_value 必须可以写入（24.2.1）到结果输出迭代器。范围 [first, last) 和 [result, result + (last - first)) 不得重叠。
- 5 效果：根据以下相应条件是否成立，为范围 [result, result + (last - first)) 中的每个迭代器 i 赋予 new_value 或 *(first + (i - result))：
  - *(first + (i - result)) == old_value
  - pred(*(first + (i - result))) != false
- 6 返回：result + (last - first).
- 7 复杂度：正好 last - first 次相应谓词的应用。

## 25.6.6 填充

```cpp
template<class ForwardIterator, class T>
void fill(ForwardIterator first, ForwardIterator last, const T& value);
```

```cpp
template<class ExecutionPolicy, class ForwardIterator, class T>
void fill(ExecutionPolicy&& exec,
        ForwardIterator first, ForwardIterator last, const T& value);
```

```cpp
template<class OutputIterator, class Size, class T>
OutputIterator fill_n(OutputIterator first, Size n, const T& value);
template<class ExecutionPolicy, class OutputIterator, class Size, class T>
OutputIterator fill_n(ExecutionPolicy&& exec,
        OutputIterator first, Size n, const T& value);
```

- 1. 要求：表达式 value 必须可以写入（24.2.1）到输出迭代器。类型 Size 必须可转换为整型（4.8, 12.3）。
- 2. 效果：fill 算法将 value 赋给范围 [first, last) 中的所有迭代器。fill_n 算法在 n 为正时将 value 赋给范围 [first, first + n) 中的所有迭代器，否则不执行任何操作。
- 3. 返回：fill_n 对于非负的 n 返回 first + n，对于负的 n 返回 first。
- 4. 复杂度：分别正好 last - first、n、0 或 0 次赋值。

## 25.6.7 生成 [alg.generate]

```cpp
template<class ForwardIterator, class Generator>
void generate(ForwardIterator first, ForwardIterator last,
        Generator gen);
template<class ExecutionPolicy, class ForwardIterator, class Generator>
void generate(ExecutionPolicy&& exec,
        ForwardIterator first, ForwardIterator last,
        Generator gen);
template<class OutputIterator, class Size, class Generator>
OutputIterator generate_n(OutputIterator first, Size n, Generator gen);
template<class ExecutionPolicy, class OutputIterator, class Size, class Generator>
OutputIterator generate_n(ExecutionPolicy&& exec,
        OutputIterator first, Size n, Generator gen);
```

- 1. 要求：gen 不接受参数，Size 类型必须可转换为整型（4.8, 12.3）。
- 2. 效果：generate 算法调用函数对象 gen，并将 gen 的返回值赋给范围 [first, last) 中的所有迭代器。generate_n 算法调用函数对象 gen，并在 n 为正时将 gen 的返回值赋给范围 [first, first + n) 中的所有迭代器，否则不执行任何操作。
- 3. 返回：generate_n 对于非负的 n 返回 first + n，对于负的 n 返回 first。
- 4. 复杂度：分别正好 last - first、n、0 或 0 次 gen 的调用和赋值。

## 25.6.8 移除 [alg.remove]

```cpp
template<class ForwardIterator, class T>
ForwardIterator remove(ForwardIterator first, ForwardIterator last,
        const T& value);
template<class ExecutionPolicy, class ForwardIterator, class T>
ForwardIterator remove(ExecutionPolicy&& exec,
        ForwardIterator first, ForwardIterator last,
        const T& value);
template<class ForwardIterator, class Predicate>
ForwardIterator remove_if(ForwardIterator first, ForwardIterator last,
                          Predicate pred);
template<class ExecutionPolicy, class ForwardIterator, class Predicate>
ForwardIterator remove_if(ExecutionPolicy&& exec,
                          ForwardIterator first, ForwardIterator last,
                          Predicate pred);
```

- 1. 要求：*first 的类型必须满足 MoveAssignable 要求（表 25）。
- 2. 效果：消除范围 [first, last) 中迭代器 i 所引用的所有元素，只要满足以下相应条件：*i == value，pred(*i) != false。
- 3. 返回：结果范围的末尾。
- 4. 备注：稳定（17.5.5.7）。
- 5. 复杂度：正好 last - first 次相应谓词的应用。
- 6. [注：范围 [ret, last) 中的每个元素（其中 ret 是返回值）都具有有效但未指定的状态，因为算法可以通过从原本位于该范围内的元素移动来消除元素。—— 结束注]

```cpp
template<class InputIterator, class OutputIterator, class T>
OutputIterator remove_copy(InputIterator first, InputIterator last,
                           OutputIterator result, const T& value);
template<class ExecutionPolicy, class ForwardIterator, class OutputIterator, class T>
OutputIterator remove_copy(ExecutionPolicy&& exec,
                           InputIterator first, InputIterator last,
                           OutputIterator result, const T& value);
```

```cpp
template<class InputIterator, class OutputIterator, class Predicate>
OutputIterator remove_copy_if(InputIterator first, InputIterator last,
                              OutputIterator result, Predicate pred);
template<class ExecutionPolicy, class InputIterator, class OutputIterator, class Predicate>
OutputIterator remove_copy_if(ExecutionPolicy&& exec,
                              InputIterator first, InputIterator last,
                              OutputIterator result, Predicate pred);
```

- 7. 要求：范围 [first, last) 和 [result, result + (last - first)) 不得重叠。表达式 *result = *first 必须有效。
- 8. 效果：复制范围 [first, last) 中迭代器 i 所引用的所有元素，只要以下相应条件不成立：*i == value，pred(*i) != false。
- 9. 返回：结果范围的末尾。
- 10. 复杂度：正好 last - first 次相应谓词的应用。
- 11. 备注：稳定（17.5.5.7）。

## 25.6.9 唯一化 [alg.unique]

```cpp
template<class ForwardIterator>
ForwardIterator unique(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator unique(ExecutionPolicy&& exec,
                       ForwardIterator first, ForwardIterator last);
```

