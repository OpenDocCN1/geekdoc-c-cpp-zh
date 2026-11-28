Consider the following example:

```
```cpp
// stl/reviter1.cpp

#include <iterator>
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    vector<int> coll;

    // insert elements from 1 to 9
    for (int i = 1; i <= 9; ++i) {
        coll.push_back(i);
    }

    // print all element in reverse order
    copy (coll.crbegin(), coll.crend(),        // source
          ostream_iterator<int>(cout, " "));  // destination
    cout << endl;
}
```
```

The following expression returns a read-only reverse iterator for coll:

```
```
coll.crbegin()
```
```

This iterator may be used as the beginning of a reverse iteration over the elements of the collection. The iterator's position is the last element of the collection. Thus, the following expression returns the value of the last element:

```
```
*coll.crbegin()
```
```

Accordingly, the following expression returns for coll a reverse iterator that may be used as the end of a reverse iteration.

```
```
coll.crend()
```
```

As usual for ranges, the iterator's position is past the end of the range but from the opposite direction; that is, it is the position before the first element in the collection.

Again, you should never use operator * (or operator ->) for a position that does not represent a valid element. Thus, the expression

```
```
*coll.crend()
```
```

is as undefined as *coll.end() or *coll.cend().

The advantage of using reverse iterators is that all algorithms are able to operate in the opposite direction without special code. A step to the next element with operator ++ is redefined into a step