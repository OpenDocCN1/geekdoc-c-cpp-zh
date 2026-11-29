# InputIterator find_first_of (InputIterator beg, InputIterator end, ForwardIterator searchBeg, ForwardIterator searchEnd, BinaryPredicate op)

+   - The first form returns the position of the first element in the range [beg,end) that is also in the range [searchBeg,searchEnd).
+   - The second form returns the position of the first element in the range [beg,end) for which any call op(elem,searchElem) with all elements of [searchBeg,searchEnd) yields true.
+   - Both forms return end if no matching elements are found.
+   - Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
+   - op should not modify the passed arguments.
+   - By using reverse iterators, you can find the last of several possible values.
+   - These algorithms were not part of the original STL.
+   - Before C++11, these algorithms required forward iterators instead of input iterators for the range [beg,end).
+   - Complexity: linear (at most, numElems*numSearchElems comparisons or calls of op(), respectively).

The following example demonstrates the use of find_first_of():

```
// algo/findof1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
    vector<int> coll;
    list<int> searchcoll;
    INSERT_ELEMENTS(coll,1,11);
    INSERT_ELEMENTS(searchcoll,3,5);
    PRINT_ELEMENTS(coll, "coll: ");
    PRINT_ELEMENTS(searchcoll,"searchcoll: ");
// search first occurrence of an element of searchcoll in coll
vector<int>::iterator pos;
pos = find_first_of ( coll.begin(), coll.end(), // range
searchcoll.begin(), // beginning of search set
searchcoll.end() ); // end of search set
```