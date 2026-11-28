3. General inserters, or simply inserters, insert elements directly in front of the position that is passed as the second argument of its initialization. A general inserter calls the insert() member function with the new value and the new position as arguments. Note that all predefined containers except array and forward_list have such an insert() member function. Thus, this is the only predefined inserter for associative and unordered containers.

But wait a moment. Passing a position to insert a new element doesn't sound useful for associative and unordered containers, does it? Within associative containers, the position depends on the value of the elements, and in unordered containers the position of an element is undefined. The solution is simple: For associative and unordered containers, the position is taken as a hint to start the search for the correct position. However, the containers are free to ignore it. Section 9.6, page 471, describes a user-defined iterator that is more useful for associative and unordered containers.

Table 6.1 lists the functionality of insert iterators. Additional details are described in Section 9.4.2, page 454.

| Expression | Kind of Inserter |
| :--- | :--- |
| `back_inserter(container)` | Appends in the same order by using `push_back(val)` |
| `front_inserter(container)` | Inserts at the front in reverse order by using `push_front(val)` |
| `inserter(container,pos)` | Inserts at `pos` (in the same order) by using `insert(pos,val)` |

Table 6.1. Predefined Insert Iterators

# 6.5.2 Stream Iterators

Stream iterators read from or write to a stream.9 Thus, they provide an abstraction that lets the input from the keyboard behave as a collection from which you can read. Similarly, you can redirect the output of an algorithm directly into a file or onto the screen.

The following example is typical for the power of the whole STL. Compared with ordinary C or C++, the example does a lot of complex processing by using only a few statements:

```
```cpp
// stl/oiiter1.cpp

#include <iterator>
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>
using namespace std;
```
```

9 A stream is an object that represents I/O channels (see Chapter 15).