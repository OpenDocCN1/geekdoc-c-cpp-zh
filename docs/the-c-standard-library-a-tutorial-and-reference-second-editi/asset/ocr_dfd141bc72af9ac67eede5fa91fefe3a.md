```
#include <iterator>
```

```
void advance (InputIterator& pos, Dist n)
```

+   • Lets the input iterator pos step n elements forward (or backward).
+   • For bidirectional and random-access iterators, n may be negative to step backward.
+   • Dist is a template type. Normally, it must be an integral type because operations such as <, ++, --, and comparisons with 0 are called.
+   • Note that advance() does not check whether it crosses the end () of a sequence (it can't check because iterators in general do not know the containers on which they operate). Thus, calling this function might result in undefined behavior because calling operator ++ for the end of a sequence is not defined.

Due to the use of iterator traits (see Section 9.5, page 466), the function always uses the best implementation, depending on the iterator category. For random-access iterators, it simply calls pos+=n. Thus, for such iterators, advance() has constant complexity. For all other iterators, it calls ++pos n times (or --pos if n is negative). Thus, for all other iterator categories, advance() has linear complexity.

To be able to change container and iterator types, you should use advance() rather than operator +=. In doing so, however, be aware that you risk untimely worse performance. The reason is that you don't recognize that the performance is worsening when you use other containers that don't provide random-access iterators (bad runtime is the reason why operator += is provided only for random-access iterators). Note also that advance() does not return anything. Operator += returns the new position, so it might be part of a larger expression. Here is an example of the use of advance():

```
// iter/advance1.cpp
#include <iterator>
#include <iostream>
#include <list>
#include <algorithm>
using namespace std;

int main()
{
    list<int> coll;

    // insert elements from 1 to 9
    for (int i=1; i<=9; ++i) {
        coll.push_back(i);
    }

    list<int>::iterator pos = coll.begin();
```