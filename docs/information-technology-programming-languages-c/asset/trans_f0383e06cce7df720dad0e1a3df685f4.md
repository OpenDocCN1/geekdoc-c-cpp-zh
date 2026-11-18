

OutputIterator result);
template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator partial_sum(InputIterator first,
                           InputIterator last,
                           OutputIterator result,
                           BinaryOperation binary_op);

// 29.8.7, exclusive scan

template <class InputIterator, class OutputIterator, class T>
OutputIterator exclusive_scan(InputIterator first, InputIterator last,
                              OutputIterator result,
                              T init);

template <class InputIterator, class OutputIterator, class T, class BinaryOperation>
OutputIterator exclusive_scan(InputIterator first, InputIterator last,
                              OutputIterator result,
                              T init, BinaryOperation binary_op);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class T>
ForwardIterator2 exclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                ForwardIterator1 first, ForwardIterator1 last,
                                ForwardIterator2 result,
                                T init);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class T,
         class BinaryOperation>
ForwardIterator2 exclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                ForwardIterator1 first, ForwardIterator1 last,
                                ForwardIterator2 result,
                                T init, BinaryOperation binary_op);

// 29.8.8, inclusive scan

template <class InputIterator, class OutputIterator>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
                              OutputIterator result);

template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
                              OutputIterator result,
                              BinaryOperation binary_op);

template <class InputIterator, class OutputIterator, class BinaryOperation, class T>
OutputIterator inclusive_scan(InputIterator first, InputIterator last,
                              OutputIterator result,
                              BinaryOperation binary_op, T init);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator2 inclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                ForwardIterator1 first, ForwardIterator1 last,
                                ForwardIterator2 result);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class BinaryOperation>
ForwardIterator2 inclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                ForwardIterator1 first, ForwardIterator1 last,
                                ForwardIterator2 result,
                                BinaryOperation binary_op);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class BinaryOperation, class T>
ForwardIterator2 inclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                ForwardIterator1 first, ForwardIterator1 last,
                                ForwardIterator2 result, BinaryOperation binary_op, T init);

// 29.8.9, transform exclusive scan
template <class InputIterator, class OutputIterator, class T,
         class BinaryOperation, class UnaryOperation>
OutputIterator transform_exclusive_scan(InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        T init,
                                        BinaryOperation binary_op,
                                        UnaryOperation unary_op);

template <class ExecutionPolicy,
         class ForwardIterator1, class ForwardIterator2, class T,
         class BinaryOperation, class UnaryOperation>
ForwardIterator2 transform_exclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                          ForwardIterator1 first, ForwardIterator1 last,
                                          ForwardIterator2 result,
                                          T init,
                                          BinaryOperation binary_op,
                                          UnaryOperation unary_op);

// 29.8.10, transform inclusive scan
template <class InputIterator, class OutputIterator,
         class BinaryOperation, class UnaryOperation>
OutputIterator transform_inclusive_scan(InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        BinaryOperation binary_op,
                                        UnaryOperation unary_op);

template <class InputIterator, class OutputIterator,
         class BinaryOperation, class UnaryOperation, class T>
OutputIterator transform_inclusive_scan(InputIterator first, InputIterator last,
                                        OutputIterator result,
                                        BinaryOperation binary_op,
                                        UnaryOperation unary_op,
                                        T init);

template <class ExecutionPolicy,
         class ForwardIterator1, class ForwardIterator2,
         class BinaryOperation, class UnaryOperation>
ForwardIterator2 transform_inclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                          ForwardIterator1 first, ForwardIterator1 last,
                                          ForwardIterator2 result,
                                          BinaryOperation binary_op,
                                          UnaryOperation unary_op);

template <class ExecutionPolicy,
         class ForwardIterator1, class ForwardIterator2,
         class BinaryOperation, class UnaryOperation, class T>
ForwardIterator2 transform_inclusive_scan(ExecutionPolicy&& exec, // see 28.4.5
                                          ForwardIterator1 first, ForwardIterator1 last,
                                          ForwardIterator2 result,
                                          BinaryOperation binary_op,
                                          UnaryOperation unary_op,
                                          T init);

// 29.8.11, adjacent difference
template <class InputIterator, class OutputIterator>
OutputIterator adjacent_difference(InputIterator first,
                                   InputIterator last,
                                   OutputIterator result);

template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator adjacent_difference(InputIterator first,
                                     InputIterator last,
                                     OutputIterator result,
                                     BinaryOperation binary_op);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator2 adjacent_difference(ExecutionPolicy&& exec, // see 28.4.5
                                     ForwardIterator1 first,
                                     ForwardIterator1 last,
                                     ForwardIterator2 result);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
          class BinaryOperation>
ForwardIterator2 adjacent_difference(ExecutionPolicy&& exec, // see 28.4.5
                                     ForwardIterator1 first,
                                     ForwardIterator1 last,
                                     ForwardIterator2 result,
                                     BinaryOperation binary_op);

// 29.8.12, iota
template <class ForwardIterator, class T>
void iota(ForwardIterator first, ForwardIterator last, T value);

// 29.8.13, greatest common divisor
template <class M, class N>
constexpr common_type_t<M, N> gcd(M m, N n);

// 29.8.14, least common multiple
template <class M, class N>
constexpr common_type_t<M, N> lcm(M m, N n);
}

- 1. 算法参数类型的要求在第 28 章的介绍中有所描述，也适用于以下算法。
- 2. 在本小节中，每当算法期望一个函数对象（23.14）时，都会使用参数 UnaryOperation、BinaryOperation、BinaryOperation1 和 BinaryOperation2。
- 3. [注释：在本小节中，使用闭区间和半开区间来指定要求是故意的。 — 结束注释]

## 29.8.2 Accumulate [accumulate]

template <class InputIterator, class T>
T accumulate(InputIterator first, InputIterator last, T init);

template <class InputIterator, class T, class BinaryOperation>
T accumulate(InputIterator first, InputIterator last, T init,
             BinaryOperation binary_op);

- 1. 要求：T 应满足 CopyConstructible（表 24）和 CopyAssignable（表 26）类型的要求。在范围 [first, last] 中，binary_op 不得修改元素，也不得使迭代器或子范围失效。281)
- 2. 影响：通过用初始值 init 初始化累加器 acc，然后对范围 [first, last) 中按顺序的每个迭代器 i，使用 acc = acc + *i 或 acc = binary_op(acc, *i) 修改它来计算其结果。282)

281) 使用完全闭区间是故意的。
282) accumulate 类似于 APL 的 reduce 算子和 Common Lisp 的 reduce 函数，但它通过始终要求一个初始值来避免在空序列上定义归约结果的困难。

