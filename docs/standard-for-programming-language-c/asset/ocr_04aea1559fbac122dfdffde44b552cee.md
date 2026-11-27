# 25 Algorithms library [algorithms]

# 25.1 General [algorithms.general]

1 This Clause describes components that C++ programs may use to perform algorithmic operations on containers (Clause 23) and other sequences.

2 The following subclauses describe components for non-modifying sequence operations, modifying sequence operations, sorting and related operations, and algorithms from the ISO C library, as summarized in Table 100.

| Subclause | Header(s) |
|---|---|
| 25.5 Non-modifying sequence operations | \multirow{4}{*}{<algorithm>} |
| 25.6 Mutating sequence operations | |
| 25.7 Sorting and related operations | |
| 25.8 C library algorithms | <cstdlib> |

# 25.2 Header <algorithm> synopsis [algorithm.syn]

```
#include <initializer_list>
namespace std {
// 25.5, non-modifying sequence operations
template <class InputIterator, class Predicate>
bool all_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool all_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template <class InputIterator, class Predicate>
bool any_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool any_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template <class InputIterator, class Predicate>
bool none_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool none_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template<class InputIterator, class Function>
Function for_each(InputIterator first, InputIterator last, Function f);
template<class ExecutionPolicy, class InputIterator, class Function>
void for_each(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Function f);
template<class InputIterator, class Size, class Function>
InputIterator for_each_n(InputIterator first, Size n, Function f);
template<class ExecutionPolicy, class InputIterator, class Size, class Function>
InputIterator for_each_n(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, Size n, Function f);
```