```
// stl/algo1.cpp
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    // create vector with elements from 1 to 6 in arbitrary order
    vector<int> coll = { 2, 5, 4, 1, 6, 3 };

    // find and print minimum and maximum elements
    auto minpos = min_element(coll.cbegin(), coll.cend());
    cout << "min: " << *minpos << endl;
    auto maxpos = max_element(coll.cbegin(), coll.cend());
    cout << "max: " << *maxpos << endl;

    // sort all elements
    sort (coll.begin(), coll.end());

    // find the first element with value 3
    // - no cbegin()/cend() because later we modify the elements pos3 refers to
    auto pos3 = find (coll.begin(), coll.end(),  // range
                       3);                        // value

    // reverse the order of the found element with value 3 and all following elements
    reverse (pos3, coll.end());

    // print all elements
    for (auto elem : coll) {
        cout << elem << ' ';
    }
    cout << endl;
}
```

```

To be able to call the algorithms, you must include the header file <algorithm> (some algorithms need special header files, see **Section 11.1, page 505**):

```
```cpp
#include <algorithm>
```

```

The first two algorithms, min_element() and max_element(), are called with two parameters that define the range of the processed elements. To process all elements of a container, you simply use cbegin() and cend() or begin() and end(), respectively. Both algorithms return an iterator for the position of the element found. Thus, in the statement

```
```cpp
auto minpos = min_element(coll.cbegin(),coll.cend());
```

```