```
int vals[] = { 33, 67, -4, 13, 5, 2 };
```

```
std::begin(vals) // yields vals
std::end(vals) // yields vals+NumOfElementsIn(vals)
```

These functions are also overloaded, so you can use STL containers or all classes that provide begin() and end() as member functions:

```
std::vector<int> v;
```

```
std::begin(v) // yields v.begin()
std::end(v) // yields v.end()
```

The output of the program is as follows:

33 67 -4 13 5 2

Before C++11, you had to pass the raw pointers to the algorithms because begin() and end() were not globally provided. For example:

```
// cont/cstylearrayold.cpp
#include <iostream>
#include <algorithm>
#include <functional>
#include <iterator>
using namespace std;

int main()
{
    int coll[] = { 5, 6, 2, 4, 1, 3 };

    // square all elements
    transform (coll, coll+6, // first source
               coll, // second source
               coll, // destination
               multiplies<int>()); // operation

    // sort beginning with the second element
    sort (coll+1, coll+6);

    // print all elements
    copy (coll, coll+6,
          ostream_iterator<int>(cout, " "));
    cout << endl;
}
```