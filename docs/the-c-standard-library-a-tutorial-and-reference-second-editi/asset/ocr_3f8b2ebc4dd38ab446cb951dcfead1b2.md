# 6.10.3 Binders

You can use special function adapters, or so-called binders, to combine predefined function objects with other values or use special cases. Here is a complete example:

```
```cpp
// stl/bind1.cpp
#include <set>
#include <deque>
#include <algorithm>
#include <iterator>
#include <functional>
#include <iostream>
#include "print.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    set<int,greater<int>> coll1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
    deque<int> coll12;

    // Note: due to the sorting criterion greater<>() elements have reverse order:
    PRINT_ELEMENTS(coll1,"initialized: ");

    // transform all elements into coll12 by multiplying them with 10
    transform (coll1.cbegin(), coll1.end(),        // source
               back_inserter(coll2),               // destination
               bind(multiplies<int>(), _1, 10));   // operation
    PRINT_ELEMENTS(coll2,"transformed: ");

    // replace value equal to 70 with 42
    replace_if (coll12.begin(), coll12.end(),      // range
                bind(equal_to<int>(), _1, 70),     // replace criterion
                42);                               // new value
    PRINT_ELEMENTS(coll12,"replaced: ");

    // remove all elements with values between 50 and 80
    coll12.erase(remove_if(coll12.begin(), coll12.end(),
                           bind(logical_and<bool>(),
                              bind(greater_equal<int>(), _1, 50),
                              bind(less_equal<int>(), _1, 80))),
                 coll12.end());
    PRINT_ELEMENTS(coll12,"removed: ");
}
```
```