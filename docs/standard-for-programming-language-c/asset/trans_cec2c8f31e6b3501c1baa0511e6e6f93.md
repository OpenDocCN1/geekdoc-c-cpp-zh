

```cpp
OutputIterator result,
BinaryOperation binary_op);
```

```cpp
template<class InputIterator, class OutputIterator, class T>
OutputIterator exclusive_scan(InputIterator first, InputIterator last,
OutputIterator result,
T init);
```

```cpp
template<class InputIterator, class OutputIterator, class T, class BinaryOperation>
OutputIterator exclusive_scan(InputIterator first, InputIterator last,
OutputIterator result,
T init, BinaryOperation binary_op);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator, class T>
OutputIterator exclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last,
OutputIterator result,
T init);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator, class T,
class BinaryOperation>
OutputIterator exclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last,
OutputIterator result,
T init, BinaryOperation binary_op);
```

```cpp
template<class InputIterator, class OutputIterator>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
OutputIterator result);
```

```cpp
template<class InputIterator, class OutputIterator,
class BinaryOperation>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op);
```

```cpp
template<class InputIterator, class OutputIterator, class T,
class BinaryOperation>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op,
T init);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator>
OutputIterator inclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last,
OutputIterator result);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator,
class BinaryOperation>
OutputIterator inclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator,
class BinaryOperation, class T>
OutputIterator inclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op,
T init);
```

```cpp
template<class InputIterator, class OutputIterator,
class UnaryOperation,
class T, class BinaryOperation>
OutputIterator transform_exclusive_scan(InputIterator first, InputIterator last,
OutputIterator result,
UnaryOperation unary_op,
T init, BinaryOperation binary_op);
```

```cpp
template<class ExecutionPolicy,
         class UnaryOperation,
         class T, class BinaryOperation>
OutputIterator transform_exclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
                                        InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        UnaryOperation unary_op,
                                        T init, BinaryOperation binary_op);
```

```cpp
template<class InputIterator, class OutputIterator,
         class UnaryOperation,
         class BinaryOperation>
OutputIterator transform_inclusive_scan(InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        UnaryOperation unary_op,
                                        BinaryOperation binary_op);
```

```cpp
template<class InputIterator, class OutputIterator,
         class BinaryOperation, class T>
OutputIterator transform_inclusive_scan(InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        UnaryOperation unary_op,
                                        BinaryOperation binary_op, T init);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator,
         class UnaryOperation,
         class BinaryOperation>
OutputIterator transform_inclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
                                        InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        UnaryOperation unary_op,
                                        BinaryOperation binary_op);
```

```cpp
template<class ExecutionPolicy, class InputIterator, class OutputIterator,
         class UnaryOperation, class T,
         class BinaryOperation>
OutputIterator transform_inclusive_scan(ExecutionPolicy&& exec, // see 25.4.5
                                        InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        UnaryOperation unary_op,
                                        BinaryOperation binary_op, T init);
```

```cpp
template <class InputIterator>
OutputIterator adjacent_difference(InputIterator first,
                                   InputIterator last,
                                   OutputIterator result);
```

```cpp
template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator adjacent_difference(InputIterator first,
                                   InputIterator last,
                                   OutputIterator result,
                                   BinaryOperation binary_op);
```

```cpp
template <class ExecutionPolicy, class InputIterator, class OutputIterator>
OutputIterator adjacent_difference(ExecutionPolicy&& exec, // see 25.4.5
                                   InputIterator first,
                                   InputIterator last,
                                   OutputIterator result);
```

```cpp
template <class ExecutionPolicy, class InputIterator, class OutputIterator,
          class BinaryOperation>
OutputIterator adjacent_difference(ExecutionPolicy&& exec, // see 25.4.5
                                   InputIterator first,
                                   InputIterator last,
                                   OutputIterator result,
                                   BinaryOperation binary_op);
```

```cpp
template <class ForwardIterator, class T>
void iota(ForwardIterator first, ForwardIterator last, T value);
```

```cpp
// 26.8.13, greatest common divisor
template <class M, class N>
constexpr common_type_t<M,N> gcd(M m, N n);

// 26.8.14, least common multiple
template <class M, class N>
constexpr common_type_t<M,N> lcm(M m, N n);
}
```

- 1 第 25 章介绍中描述的算法参数类型要求也适用于以下算法。

## 26.8.2 累加 [accumulate]

```cpp
template <class InputIterator, class T>
T accumulate(InputIterator first, InputIterator last, T init);
template <class InputIterator, class T, class BinaryOperation>
T accumulate(InputIterator first, InputIterator last, T init,
             BinaryOperation binary_op);
```

- 1 要求：T 满足可拷贝构造（表 24）和可拷贝赋值（表 26）类型的要求。在范围 [first, last] 中，binary_op 不得修改元素，也不得使迭代器或子范围失效。281

- 2 效果：通过用初始值 init 初始化累加器 acc，然后对范围 [first, last] 中按顺序的每个迭代器 i，使用 acc = acc + *i 或 acc = binary_op(acc, *i) 修改它来计算其结果。282

## 26.8.3 归约 [reduce]

```cpp
template <class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(InputIterator first, InputIterator last);
```

- 1 效果：等效于：return reduce(first, last, typename iterator_traits<InputIterator>::value_type());

```cpp
template <class ExecutionPolicy, class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(ExecutionPolicy&& exec,
       InputIterator first, InputIterator last);
```

- 2 效果：等效于：

281) 使用完全闭区间是有意为之。

282) accumulate 与 APL 归约运算符和 Common Lisp reduce 函数类似，但它通过始终要求初始值来避免定义空序列上归约结果的困难。

