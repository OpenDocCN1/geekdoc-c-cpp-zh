```
template <class forwardItR, class size, class Type,
class binaryPredicate>
forwardItR search_n(forwardItR first, forwardItR last,
size count, const Type& value,
binaryPredicate op);
```

Given a range of elements first...last-1, the function search_n searches count consecutive occurrences of value. The first form returns the position in the range first...last-1 where a subsequence of count consecutive elements has values equal to value. The second form returns the position in the range first...last-1 where a subsequence of count consecutive elements exists for which op(elemRange, value) is true. If no match is found, both forms return last.

The prototypes of the function sort are:

```
template <class randomAccessItR>
void sort(randomAccessItR first, randomAccessItR last);
```

```
template <class randomAccessItR, class compare>
void sort(randomAccessItR first, randomAccessItR last,
compare op);
```

The first form of the sort function reorders the elements in the range first...last-1 in ascending order. The second form reorders the elements according to the criteria specified by op.

The prototypes of the function binary_search are:

```
template <class forwardItR, class Type>
bool binary_search(forwardItR first, forwardItR last,
const Type& searchValue);
```

```
template <class forwardItR, class Type, class compare>
bool binary_search(forwardItR first, forwardItR last,
const Type& searchValue, compare op);
```

The first form returns true if searchValue is found in the range first...last-1, and false otherwise. The second form uses a function object, op, that specifies the search criteria.

Example 21-22 illustrates how to use these searching and sorting functions.

![](bbox=[0.196, 0.77, 0.903, 0.8])

```
// STL Functions search, search_n, sort, and binary_search
#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>
```