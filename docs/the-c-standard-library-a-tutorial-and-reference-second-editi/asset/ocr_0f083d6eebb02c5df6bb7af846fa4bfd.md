# Complexity:

+   - For sort(): n-log-n on average (approximately numElems*log(numElems) comparisons for average).
+   - For stable_sort(): n-log-n if there is enough extra memory (numElems*log(numElems) comparisons), otherwise n-log-n*log-n (numElems*(log(numElems))^2 comparisons).

The following example demonstrates the use of sort():

```
```cpp
// algo/sort1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    deque<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    INSERT_ELEMENTS(coll,1,9);

    PRINT_ELEMENTS(coll,"on entry: ");

    // sort elements
    sort (coll.begin(), coll.end());

    PRINT_ELEMENTS(coll,"sorted: ");

    // sorted reverse
    sort (coll.begin(), coll.end(), // range
          greater<int>()); // sorting criterion

    PRINT_ELEMENTS(coll,"sorted >: ");
}
```
```

The program has the following output:

on entry: 1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9
sorted: 1 1 2 2 3 3 4 4 5 5 6 6 7 7 8 8 9 9
sorted >: 9 9 8 8 7 7 6 6 5 5 4 4 3 3 2 2 1 1

See Section 6.8.2, page 228, for an example that demonstrates how to sort according to a member of a class.

The following program demonstrates how sort() and stable_sort() differ. The program uses both algorithms to sort strings only according to their number of characters by using the sorting criterion lessLength():