+   - The second form removes all elements that follow an element _e_ and for which the binary predicate _op_(_e_, _elem_) yields true. In other words, the predicate is not used to compare an element with its predecessor; the element is compared with the previous element that was not removed (see the following examples).
+   - Both forms return the logical new end of the modified sequence (the position after the last element not removed).
+   - The algorithms overwrite “removed” elements by the following elements that were not removed.
+   - The order of elements that were not removed remains stable.
+   - It is up to the caller, after calling this algorithm, to use the returned new logical end instead of the original end (see Section 6.7.1, page 218, for more details).
+   - Note that _op_ should not change its state during a function call. See Section 10.1.4, page 483, for details.
+   - Due to modifications, you can’t use these algorithms for an associative or unordered container (see Section 6.7.2, page 221).
+   - Lists provide an equivalent member function, unique(), which offers better performance because it relinks pointers instead of assigning element values (see Section 8.8.1, page 421).
+   - Complexity: linear (_numElements_ comparisons or calls of _op_(), respectively).

The following program demonstrates how to use unique():

```
// algo/unique1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    // source data
    int source[] = { 1, 4, 4, 6, 1, 2, 2, 3, 1, 6, 6, 6, 5, 7,
                     5, 4, 4 };
    list<int> coll;

    // initialize coll with elements from source
    copy (begin(source), end(source),
          back_inserter(coll));        // destination
    PRINT_ELEMENTS(coll);

    // remove consecutive duplicates
    auto pos = unique (coll.begin(), coll.end());
```