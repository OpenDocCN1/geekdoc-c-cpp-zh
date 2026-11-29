+   - Both forms are a combination of copy() and unique ().
+   - They copy all elements of the source range [sourceBegin,sourceEnd) that are no duplicates of their previous elements into the destination range starting with destBeg.
+   - Both forms return the position after the last copied element in the destination range (the first element that is not overwritten).
+   - The caller must ensure that the destination range is big enough or that insert iterators are used.
+   - Complexity: linear (numElems comparisons or calls of op() and assignments, respectively).

The following program demonstrates how to use unique_copy():

```
// algo/unique2.cpp

#include "algostuff.hpp"
using namespace std;

bool differenceOne (int elem1, int elem2)
{
    return elem1 + 1 == elem2 || elem1 - 1 == elem2;
}

int main()
{
    /* source data
    int source[] = { 1, 4, 4, 6, 1, 2, 2, 3, 1, 6, 6, 6, 5, 7,
                     5, 4, 4 };

    // initialize coll with elements from source
    list<int> coll;
    copy(begin(source), end(source), // source
         back_inserter(coll));       // destination
    PRINT_ELEMENTS(coll);

    // print elements with consecutive duplicates removed
    unique_copy(coll.cbegin(), coll.cend(), // source
                ostream_iterator<int>(cout, " ")); // destination
    cout << endl;

    // print elements without consecutive entries that differ by one
    unique_copy(coll.cbegin(), coll.cend(), // source
                ostream_iterator<int>(cout, " "), // destination
                differenceOne);                   // duplicates criterion
    cout << endl;
}
```