+   - Both forms convert the heap [beg,end) into a sorted sequence.
+   - op is an optional binary predicate to be used as the sorting criterion: op(elem1,elem2)
+   - Note that after this call, the range is no longer a heap.
+   - The caller has to ensure that, on entry, the elements in the range [beg,end) are a heap (according to the same sorting criterion).
+   - Complexity: n·log·n (at most, numElems*log(numElems) comparisons).

# Example Using Heaps

The following program demonstrates how to use the different heap algorithms:

```
// algo/heap1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,3,7);
    INSERT_ELEMENTS(coll,5,9);
    INSERT_ELEMENTS(coll,1,4);

    PRINT_ELEMENTS (coll, "on entry:     ");

    // convert collection into a heap
    make_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after make_heap(): ");

    // pop next element out of the heap
    pop_heap (coll.begin(), coll.end());
    coll.pop_back();

    PRINT_ELEMENTS (coll, "after pop_heap(): ");

    // push new element into the heap
    coll.push_back (17);
    push_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after push_heap(): ");
}
```