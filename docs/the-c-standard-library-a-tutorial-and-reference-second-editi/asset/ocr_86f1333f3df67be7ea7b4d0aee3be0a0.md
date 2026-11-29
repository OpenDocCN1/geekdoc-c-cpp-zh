# Testing for “Less Than”

```
bool
lexicographical_compare (InputIterator1 beg1, InputIterator1 end1,
InputIterator2 beg2, InputIterator2 end2)
```

```
bool
lexicographical_compare (InputIterator1 beg1, InputIterator1 end1,
InputIterator2 beg2, InputIterator2 end2,
CompFunc op)
```

+   Both forms return whether the elements in the range [beg1,end1) are “lexicographically less than” the elements in the range [beg2,end2)).

+   The first form compares the elements by using operator <.

+   The second form compares the elements by using the binary predicate op(elem1,elem2) which should return true when elem1 is less than elem2.

+   Lexicographical comparison means that sequences are compared element-by-element until any of the following occurs:

+   – When two elements are not equal, the result of their comparison is the result of the whole comparison.

+   – When one sequence has no more elements, the sequence that has no more elements is less than the other. Thus, the comparison yields true if the first sequence is the one that has no more elements.

+   – When both sequences have no more elements, both sequences are equal, and the result of the comparison is false.

+   Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.

+   op should not modify the passed arguments.

+   Complexity: linear (at most, min(numElems1,numElems2) comparisons or calls of op()), respectively.

The following example demonstrates the use of a lexicographical sorting of collections:

```
// algo/lexicomp1.cpp
#include "algostuff.hpp"
using namespace std;
void printCollection (const list<int>& l)
{
PRINT_ELEMENTS(l);
}
```