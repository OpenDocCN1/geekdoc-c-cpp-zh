A *front inserter*, or *front insert iterator*, inserts a value at the beginning of a container by calling the `push_front()` member function (see Section 8.7.1, page 414, for details about `push_front()`). `push_front()` is available only for deques, lists, and forward lists, so these are the only containers in the C++ standard library for which front inserters are usable.

A front inserter must be initialized with its container at creation time. The `front_inserter()` function provides a convenient way of doing this. The following example demonstrates the use of front inserters:

```
// *iter/frontinserter1.cpp*

#include <list>
#include <algorithm>
#include <iterator>
#include "print.hpp"
using namespace std;

int main()
{
  list<int> coll;

  // create front inserter for coll
  // - inconvenient way
  front_insert_iterator<list<int> > iter(coll);

  // insert elements with the usual iterator interface
  *iter = 1;
  iter++;
  *iter = 2;
  iter++;
  *iter = 3;

  PRINT_ELEMENTS(coll);

  // create front inserter and insert elements
  // - convenient way
  front_inserter(coll) = 44;
  front_inserter(coll) = 55;

  PRINT_ELEMENTS(coll);
```