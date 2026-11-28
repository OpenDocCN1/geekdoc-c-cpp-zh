# Copying and Replacing Elements

```
OutputIterator
replace_copy (InputIterator sourceBeg, InputIterator sourceEnd,
              OutputIterator destBeg,
              const T& oldValue, const T& newValue)
```

```
OutputIterator
replace_copy_if (InputIterator sourceBeg, InputIterator sourceEnd,
                 OutputIterator destBeg,
                 UnaryPredicate op, const T& newValue)
```

+   • replace_copy() is a combination of copy() and replace(). It replaces each element in the source range [sourceBeg,sourceEnd) that is equal to oldValue with newValue while the elements are copied into the destination range starting with destBeg.

+   • replace_copy_if() is a combination of copy() and replace_if(). It replaces each element in the source range [sourceBeg,sourceEnd) for which the unary predicate op(elem) yields true with newValue while the elements are copied into the destination range starting with destBeg.

+   • Both algorithms return the position after the last copied element in the destination range (the first element that is not overwritten).

+   • Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.

+   • The caller must ensure that the destination range is big enough or that insert iterators are used.

+   • Complexity: linear (numElems comparisons or calls of op()) and assignments, respectively.

The following program demonstrates how to use replace_copy() and replace_copy_if():

```
// algo/replace2.cpp

#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,2,6);
    INSERT_ELEMENTS(coll,4,9);
    PRINT_ELEMENTS(coll,);

    // print all elements with value 5 replaced with 55
```