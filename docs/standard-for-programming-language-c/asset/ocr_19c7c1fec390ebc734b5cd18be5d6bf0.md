OutputIterator result,
UnaryOperation unary_op,
BinaryOperation binary_op, T init);

1 Requires: Neither unary_op nor binary_op shall invalidate iterators or subranges, or modify elements in the ranges [first, last) or [result, result + (last - first)).
2 Effects: For each integer K in [0, last - first) assigns through result + K the value of
(2.1) — GENERALIZED_NONCOMMUTATIVE_SUM(
    binary_op, init,
    unary_op(*(first + 0)), unary_op(*(first + 1)), ..., unary_op(*(first + K)))
    if init is provided, or
(2.2) — GENERALIZED_NONCOMMUTATIVE_SUM(
    binary_op,
    unary_op(*(first + 0)), unary_op(*(first + 1)), ..., unary_op(*(first + K)))
    otherwise.
3 Returns: The end of the resulting range beginning at result.
4 Complexity: O(last - first) applications each of unary_op and binary_op.
5 Remarks: result may be equal to first.
6 [Note: The difference between transform_exclusive_scan and transform_inclusive_scan is that transform_inclusive_scan includes the i^th input element in the i^th sum. If binary_op is not mathematically associative, the behavior of transform_inclusive_scan may be nondeterministic. transform_inclusive_scan does not apply unary_op to init. — end note]

# 26.8.11 Adjacent difference

[adjacent.difference]

```
template <class InputIterator, class OutputIterator>
OutputIterator adjacent_difference(InputIterator first, InputIterator last,
OutputIterator result);
```

```
template <class ExecutionPolicy, class InputIterator, class OutputIterator>
OutputIterator adjacent_difference(ExecutionPolicy&& exec,
InputIterator first, InputIterator last,
OutputIterator result);
```

```
template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator adjacent_difference(InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op);
```

```
template <class ExecutionPolicy, class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator adjacent_difference(ExecutionPolicy&& exec,
InputIterator first, InputIterator last,
OutputIterator result,
BinaryOperation binary_op);
```

1 Requires: InputIterator's value type shall be MoveAssignable (Table 25) and shall be constructible from the type of *first. acc shall be writable (24.2.1) to the result output iterator. The result of the expression val - acc or binary_op(val, acc) shall be writable to the result output iterator. In the ranges [first, last) and [result, result + (last - first)], binary_op shall neither modify