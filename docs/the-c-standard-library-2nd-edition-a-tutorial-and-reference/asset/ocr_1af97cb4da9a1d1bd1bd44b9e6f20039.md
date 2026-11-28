# Merging Consecutive Sorted Ranges

```
void inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1beg2,
 BidirectionalIterator end2)
```

```
void inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1beg2,
 BidirectionalIterator end2, BinaryPredicate op)
```

+   • Both forms merge the consecutive sorted source ranges [beg1,end1beg2) and [end1beg2,end2)
+   so that the range [beg1,end2) contains the elements as a sorted summary range.
+   • Complexity: linear (numElems-1 comparisons) if enough memory available,
+   or n-log-n otherwise (numElems*log(numElems) comparisons).

The following program demonstrates the use of inplace_merge():

```
// algo/inplacemerge1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    // insert two sorted sequences
    INSERT_ELEMENTS(coll,1,7);
    INSERT_ELEMENTS(coll,1,8);
    PRINT_ELEMENTS(coll);

    // find beginning of second part (element after 7)
    list<int>::iterator pos;
    pos = find (coll.begin(), coll.end(),
                7); // value
    ++pos;

    // merge into one sorted range
    inplace_merge (coll.begin(), pos, coll.end());
    PRINT_ELEMENTS(coll);
}
```

The program has the following output:

1 2 3 4 5 6 7 1 2 3 4 5 6 7 8
1 1 2 2 3 3 4 4 5 5 6 6 7 7 8