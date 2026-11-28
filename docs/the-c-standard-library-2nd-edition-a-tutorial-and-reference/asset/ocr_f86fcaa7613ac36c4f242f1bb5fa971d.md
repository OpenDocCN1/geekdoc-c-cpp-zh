+   - op is an optional binary predicate to be used as the sorting criterion:
+     op(elem1,elem2)
+   - The caller has to ensure that both ranges are sorted according to the same sorting criterion on entry.
+   - Complexity: linear (at most, 2*(numElems+numSearchElems) - 1 comparisons).

The following program demonstrates the usage of includes ():

```
// algo/includes1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
    list<int> coll;
    vector<int> search;
    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");
    search.push_back(3);
    search.push_back(4);
    search.push_back(7);
    PRINT_ELEMENTS(search,"search: ");
    // check whether all elements in search are also in coll
    if (includes (coll.cbegin(), coll.cend(),
                    search.cbegin(), search.cend())) {
        cout << "all elements of search are also in coll"
             << endl;
    }
    else {
        cout << "not all elements of search are also in coll"
             << endl;
    }
}
```

The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9
search: 3 4 7
all elements of search are also in coll
```