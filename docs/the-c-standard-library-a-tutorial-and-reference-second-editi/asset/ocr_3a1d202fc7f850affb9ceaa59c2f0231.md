# Search Last Subrange

```
ForwardIterator1
find_end (ForwardIterator1 beg, ForwardIterator1 end,
ForwardIterator2 searchBeg, ForwardIterator2 searchEnd)
```

```
ForwardIterator1
find_end (ForwardIterator1 beg, ForwardIterator1 end,
ForwardIterator2 searchBeg, ForwardIterator2 searchEnd,
BinaryPredicate op)
```

+   - Both forms return the position of the first element of the last subrange matching the range
+     [searchBeg,searchEnd) in the range [beg,end).
+   - In the first form, the elements of the subrange have to be equal to the elements of the whole
+     range.
+   - In the second form, for every comparison between elements, the call of the binary predicate
+     op(elem,searchElem)
+     has to yield true.
+   - Both forms return end if no matching elements are found.
+   - Note that op should not change its state during a function call. See Section 10.1.4, page 483, for
+     details.
+   - op should not modify the passed arguments.
+   - See Section 6.4.1, page 203, for a discussion of how to find a subrange for which you know only
+     the first and the last elements.
+   - These algorithms were not part of the original STL. Unfortunately, they were called find_end()
+     instead of search_end(), which would be more consistent, because the algorithm used to search
+     the first subrange is called search().
+   - Complexity: linear (at most, numElems*numSearchElems comparisons or calls of op(), respec-
+     tively).

The following example demonstrates how to find a sequence as the last subrange of another sequence
(compare with the example of search() on page 534):

```
// algo/findend1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
  deque<int> coll;
  list<int> subcoll;

  INSERT_ELEMENTS(coll,1,7);
  INSERT_ELEMENTS(coll,1,7);
```