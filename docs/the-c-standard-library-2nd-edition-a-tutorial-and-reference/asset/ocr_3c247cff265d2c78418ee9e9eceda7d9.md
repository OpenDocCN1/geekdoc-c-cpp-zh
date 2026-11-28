# Special Search Operations

Because they are optimized for fast searching of elements, sets and multisets provide special search functions (**Table 7.36**). These functions are special versions of general algorithms that have the same name. You should always prefer the optimized versions for sets and multisets to achieve logarithmic complexity instead of the linear complexity of the general algorithms. For example, a search of a collection of 1,000 elements requires on average only 10 comparisons instead of 500 (see **Section 2.2, page 10**).

| Operation | Effect |
| :--- | :--- |
| `c.count(val)` | Returns the number of elements with value `val` |
| `c.find(val)` | Returns the position of the first element with value `val` (or `end()` if none found) |
| `c.lower_bound(val)` | Returns the first position, where `val` would get inserted (the first element `>= val`) |
| `c.upper_bound(val)` | Returns the last position, where `val` would get inserted (the first element `> val`) |
| `c.equal_range(val)` | Returns a range with all elements with a value equal to `val` (i.e., the first and last position, where `val` would get inserted) |

Table 7.36. Special Search Operations of Sets and Multisets

The `find()` member function searches the first element that has the value that was passed as the argument and returns its iterator position. If no such element is found, `find()` returns `end()` of the container.

`lower_bound()` and `upper_bound()` return the first and last position, respectively, at which an element with the passed value would be inserted. In other words, `lower_bound()` returns the position of the first element that has the same or a greater value than the argument, whereas `upper_bound()` returns the position of the first element with a greater value. `equal_range()` returns both return values of `lower_bound()` and `upper_bound()` as a `pair` (type `pair` is introduced in **Section 5.1.1, page 60**). Thus, `equal_range()` returns the range of elements that have the same value as the argument. If `lower_bound()` or the first value of `equal_range()` is equal to `upper_bound()` or the second value of `equal_range()`, no elements with the same value exist in the set or multiset. Naturally, the range of elements having the same values could contain at most one element in a set.

The following example shows how to use `lower_bound()`, `upper_bound()`, and `equal_range()`:

```
```cpp
// cont/setrange1.cpp
#include <iostream>
#include <set>
using namespace std;
```
```