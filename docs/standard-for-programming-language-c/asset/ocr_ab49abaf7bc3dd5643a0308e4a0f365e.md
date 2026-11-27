# ## 25.6.4 Transform [alg.transform]

```
```cpp
template<class InputIterator, class OutputIterator,
         class UnaryOperation>
OutputIterator transform(InputIterator first, InputIterator last,
                         OutputIterator result, UnaryOperation op);
```
```

```
```cpp
template<class ExecutionPolicy, class ForwardIterator, class OutputIterator,
         class UnaryOperation>
OutputIterator
transform(ExecutionPolicy&& exec,
          InputIterator first, InputIterator last,
          OutputIterator result, UnaryOperation op);
```
```

```
```cpp
template<class InputIterator1, class InputIterator2, class OutputIterator,
         class BinaryOperation>
OutputIterator transform(InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, OutputIterator result,
                         BinaryOperation binary_op);
```
```

```
```cpp
template<class ExecutionPolicy, class InputIterator1, class InputIterator2,
         class OutputIterator, class BinaryOperation>
OutputIterator transform(ExecutionPolicy&& exec,
                         InputIterator1 first1, InputIterator1 last1,
                         InputIterator2 first2, OutputIterator result,
                         BinaryOperation binary_op);
```
```

+   1. Requires: op and binary_op shall not invalidate iterators or subranges, or modify elements in the ranges
+      (1.1) [first1, last1],
+      (1.2) [first2, first2 + (last1 - first1)], and
+      (1.3) [result, result + (last1 - first1)].265
+   2. Effects: Assigns through every iterator i in the range [result, result + (last1 - first1)) a new corresponding value equal to op(*(first1 + (i - result))) or binary_op(*(first1 + (i - result)), *(first2 + (i - result))).
+   3. Returns: result + (last1 - first1).
+   4. Complexity: Exactly last1 - first1 applications of op or binary_op.
+   5. Remarks: result may be equal to first in case of unary transform, or to first1 or first2 in case of binary transform.

# ## 25.6.5 Replace [alg.replace]

```
```cpp
template<class ForwardIterator, class T>
void replace(ForwardIterator first, ForwardIterator last,
             const T& old_value, const T& new_value);
```
```

```
```cpp
template<class ExecutionPolicy, class ForwardIterator, class T>
void replace(ExecutionPolicy&& exec,
             ForwardIterator first, ForwardIterator last,
             const T& old_value, const T& new_value);
```
```

265) The use of fully closed ranges is intentional.