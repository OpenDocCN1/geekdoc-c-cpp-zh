![](bbox=[0.1, 0.02, 0.4, 0.1])

+   - Returns the position after the last transformed element in the destination range (the first element that is not overwritten with a result).
+   - The caller must ensure that the second source range is big enough (has at least as many elements as the source range).
+   - The caller must ensure that the destination range is big enough or that insert iterators are used.
+   - source[Beg, source2Beg, and destBeg may be identical. Thus, you can process the results of elements that are combined with themselves, and you can overwrite the elements of a source element with the results.
+   - Complexity: linear (numElems calls of op()).

The following program demonstrates how to use this form of transform():

```
// algo/transform2.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll1;
    list<int> coll2;

    INSERT_ELEMENTS(coll1,1,9);
    PRINT_ELEMENTS(coll1,"coll1: ");

    // square each element
    transform (coll1.cbegin(), coll1.cend(), // first source range
               coll1.cbegin(), // second source range
               coll1.begin(), // destination range
               multiplies<int>()); // operation
    PRINT_ELEMENTS(coll1,"squared: ");

    // add each element traversed forward with each element traversed backward
    // and insert result into coll2
    transform (coll1.cbegin(), coll1.cend(), // first source range
               coll1.crbegin(), // second source range
               back_inserter(coll2), // destination range
               plus<int>()); // operation
    PRINT_ELEMENTS(coll2,"coll2: ");
}
```