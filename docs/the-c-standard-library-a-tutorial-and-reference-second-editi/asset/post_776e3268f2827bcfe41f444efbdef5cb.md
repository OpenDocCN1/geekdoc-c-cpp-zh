
The program has the following output:
```
1 4 6 4 1 2 2 3 1 6 6 6 5 7 5 4 4
1 4 6 1 2 3 1 6 5 7 5 4
1 4 4 6 6 1 3 6 6 6 4 4
```

Note that the second call of unique_copy() does not remove the elements that differ by 1 from their predecessor by one. Instead, it removes all elements that differ by 1 from their previous element that is not removed. For example, after the three occurrences of 6, the following 5, 7, and 5 differ by 1 compared with 6, so they are removed. However, the two occurrences of 4 remain in the sequence because compared with 6, the difference is not 1.

Another example compresses sequences of spaces:

```
// algo/unique3.cpp
#include <iostream>
#include <algorithm>
#include <iterator>
using namespace std;
bool bothSpaces (char elem1, char elem2)
{
    return elem1 == ' ' && elem2 == ' ';
}
int main()
{
    // don't skip leading whitespaces by default
    cin.unsetf(ios::skipws);
    // copy standard input to standard output
    // - while compressing spaces
    unique_copy(istream_iterator<char>(cin), // beginning of source: cin
                istream_iterator<char>(), // end of source: end-of-file
                ostream_iterator<char>(cout), // destination: cout
                bothSpaces); // duplicate criterion
}
```

With the input of

```
Hello, here are   sometimes more and sometimes fewer   spaces.
```

this example produces the following output:

```
Hello, here are sometimes more and sometimes fewer spaces.
```

## 11.8 Mutating Algorithms

Mutating algorithms change the order of elements but not their values. Because elements of associative and unordered containers have an order defined by the container, you can't use these algorithms as a destination for mutating algorithms.

### 11.8.1 Reversing the Order of Elements

```
void reverse (BidirectionalIterator beg, BidirectionalIterator end)
```

```
OutputIterator reverse_copy (BidirectionalIterator sourceBeg, BidirectionalIterator sourceEnd, OutputIterator destBeg)
```

- `reverse()` reverses the order of the elements inside the range [beg,end).
- `reverse_copy()` reverses the order of the elements while copying them from the source range [sourceBeg,sourceEnd) to the destination range starting with destBeg.
- `reverse_copy()` returns the position after the last copied element in the destination range (the first element that is not overwritten).
- The caller must ensure that the destination range is big enough or that insert iterators are used.
- Lists provide an equivalent member function, `reverse()`, which offers better performance because it relinks pointers instead of assigning element values (see Section 8.8.1, page 423).
- Complexity: linear (numElems/2 swaps or numElems assignments, respectively).

The following program demonstrates how to use `reverse()` and `reverse_copy()`:

```
// algo/reverse1.cpp

#include "algostuff.h"
using namespace std;

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // reverse order of elements
    reverse (coll.begin(), coll.end());
    PRINT_ELEMENTS(coll,"coll: ");

    // reverse order from second to last element but one
    reverse (coll.begin()+1, coll.end()-1);
    PRINT_ELEMENTS(coll,"coll: ");

    // print all of them in reverse order
    reverse_copy (coll.cbegin(), coll.cend(), // source
    ostream_iterator<int>(cout, " ")); // destination
}
```

The program has the following output:

coll: 1 2 3 4 5 6 7 8 9
coll: 9 8 7 6 5 4 3 2 1
coll: 9 2 3 4 5 6 7 8 1
1 8 7 6 5 4 3 2 9

### 11.8.2 Rotating Elements

### Rotating Elements inside a Sequence

```
ForwardIterator rotate (ForwardIterator beg, ForwardIterator newBeg, ForwardIterator end)
```

- Rotates elements in the range [beg,end) so that *newBeg is the new first element after the call.
- Since C++11, returns an iterator to the new first element. Before C++11, the return type was void.
- The caller must ensure that newBeg is a valid position in the range [beg,end); otherwise, the call results in undefined behavior.
- Complexity: linear (at most, numElems swaps).

The following program demonstrates how to use rotate():

```
// algo/rotate1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
 vector<int> coll;

 INSERT_ELEMENTS(coll,1,9);
 PRINT_ELEMENTS(coll,"coll: ");

 // rotate one element to the left
 rotate (coll.begin(), // beginning of range
         coll.begin() + 1, // new first element
         coll.end()); // end of range
 PRINT_ELEMENTS(coll,"one left: ");

 // rotate two elements to the right
 rotate (coll.begin(), // beginning of range
         coll.end() - 2, // new first element
         coll.end()); // end of range
 PRINT_ELEMENTS(coll,"two right: ");

 // rotate so that element with value 4 is the beginning
 rotate (coll.begin(), // beginning of range
         find(coll.begin(),coll.end(),4), // new first element
         coll.end()); // end of range
 PRINT_ELEMENTS(coll,"4 first: ");
}
```

As the example shows, you can rotate to the left with a positive offset for the beginning and rotate to the right with a negative offset to the end. However, adding the offset to the iterator is possible only when you have random-access iterators, as you have for vectors. Without such iterators, you must use advance() (see the example of rotate_copy() on page 586).

The program has the following output:

coll: 1 2 3 4 5 6 7 8 9
one left: 2 3 4 5 6 7 8 9 1
two right: 9 1 2 3 4 5 6 7 8
4 first: 4 5 6 7 8 9 1 2 3

### Rotating Elements While Copying

```
OutputIterator rotate_copy (ForwardIterator sourceBeg, ForwardIterator newBeg,
             ForwardIterator sourceEnd,
             OutputIterator destBeg)
```

- Is a combination of copy() and rotate().
- Copies the elements of the source range [sourceBeg,sourceEnd) into the destination range starting with destBeg in rotated order so that *newBeg is the new first element.
- Returns destBeg+(sourceEnd-sourceBeg), which is the position after the last copied element in the destination range.
- The caller must ensure that newBeg is an element in the range [beg,end); otherwise, the call results in undefined behavior.
- The caller must ensure that the destination range is big enough or that insert iterators are used.
- The source and destination ranges should not overlap.
- Complexity: linear (numElems assignments).

The following program demonstrates how to use rotate_copy():

```
// algo/rotate2.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
  set<int> coll;

  INSERT_ELEMENTS(coll,1,9);
  PRINT_ELEMENTS(coll);

  // print elements rotated one element to the left
  set<int>::const_iterator pos = next(coll.cbegin());
  rotate_copy(coll.cbegin(), // beginning of source
              pos, // new first element
              coll.cend(), // end of source
              ostream_iterator<int>(cout, " ")); // destination
  cout << endl;

  // print elements rotated two elements to the right
  pos = coll.cend();
  advance(pos,-2);
  rotate_copy(coll.cbegin(), // beginning of source
              pos, // new first element
              coll.cend(), // end of source
              ostream_iterator<int>(cout, " ")); // destination
  cout << endl;

  // print elements rotated so that element with value 4 is the beginning
  rotate_copy(coll.cbegin(), // beginning of source
              coll.find(4), // new first element
              coll.cend(), // end of source
              ostream_iterator<int>(cout, " ")); // destination
  cout << endl;
}
```

Unlike the previous example of rotate() (see Section 11.8.2, page 584), here a set is used instead of a vector. This has two consequences:

1. You must use advance() (see Section 9.3.1, page 441) or next() (see Section 9.3.2, page 443) to change the value of the iterator, because bidirectional iterators do not provide operator +.
2. You should use the find() member function instead of the find() algorithm, because the former has better performance.

The program has the following output:

```
1 2 3 4 5 6 7 8 9
2 3 4 5 6 7 8 9 1
8 9 1 2 3 4 5 6 7
4 5 6 7 8 9 1 2 3
```

### 11.8.3 Permuting Elements

```
bool
next_permutation (BidirectionalIterator beg, BidirectionalIterator end)
bool
next_permutation (BidirectionalIterator beg, BidirectionalIterator end,
                  BinaryPredicate op)
bool
prev_permutation (BidirectionalIterator beg, BidirectionalIterator end)
bool
prev_permutation (BidirectionalIterator beg, BidirectionalIterator end,
                  BinaryPredicate op)
```

- `next_permutation()` changes the order of the elements in [beg,end) according to the next permutation.
- `prev_permutation()` changes the order of the elements in [beg,end) according to the previous permutation.
- The first forms compare the elements by using operator <.
- The second forms compare the elements by using the binary predicate op(elem1,elem2) which should return true if elem1 is "less than" elem2.
- Both algorithms return false if the elements got the "normal" (lexicographical) order: that is, ascending order for next_permutation() and descending order for prev_permutation(). So, to run through all permutations, you have to sort all elements (ascending or descending) and start a loop that calls next_permutation() or prev_permutation() as long as these algorithms return true.3 See Section 11.5.4, page 548, for an explanation of lexicographical sorting.
- Complexity: linear (at most, numElems/2 swaps).
