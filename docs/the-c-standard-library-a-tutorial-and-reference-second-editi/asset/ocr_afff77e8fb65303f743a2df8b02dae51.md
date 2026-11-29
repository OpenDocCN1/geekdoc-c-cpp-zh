```
INSERT_ELEMENTS(coll,1,9);
INSERT_ELEMENTS(coll,1,9);

PRINT_ELEMENTS(coll,"coll: ");

// find first element with value 4
list<int>::iterator pos1
pos1 = find (coll.begin(), coll.end()), // range
         4); // value

// find second 4 with value 4
// - note: continue the search behind the first 4 (if any)
list<int>::iterator pos2
if (pos1 != coll.end()) {
    pos2 = find (++pos1, coll.end(), // range
                 4); // value
}

// print all elements from first to second 4 (both included)
// - note: now we need the position of the first 4 again (if
if (pos1!=coll.end() && pos2!=coll.end()) {
    copy (--pos1, ++pos2,
          ostream_iterator<int>(cout, " "));
    cout << endl;
}
}
```

To find the second 4, you must increment the position of the first 4. However, incrementing end() of a collection results in undefined behavior. Thus, if you are not sure, you should check the return value of find() before you increment it. The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9
4 5 6 7 8 9 1 2 3 4
```

You can call find() twice for the same range but with two different values. However, you have to be careful to use the same beginning and the end of a subrange of elements; otherwise, the subrange might not be valid. See Section 6.4.1, page 203, for a discussion of possible problems and for an example.

The following example demonstrates how to use find_if() and find_if_not() to find elements according to very different search criteria:

```
// algo/find2.cpp

#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;
```