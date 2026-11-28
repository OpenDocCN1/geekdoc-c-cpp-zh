# ### 7.4.3  Exception Handling

In principle, deques provide the same support for exception handling that vectors do (*see Section 7.3.4, page 278*). The additional operations `push_front()` and `pop_front()` behave according to `push_back()` and `pop_back()`, respectively. Thus, the C++ standard library provides the following behavior:

+   •  If an element gets inserted with `push_back()` or `push_front()` and an exception occurs, these functions have no effect.
+   
+   •  Neither `pop_back()` nor `pop_front()` throws any exceptions.

*See Section 6.12.2, page 248*, for a general discussion of exception handling in the STL.

# ### 7.4.4  Examples of Using Deques

The following program shows the abilities of deques:

```
```c++
//  cont/deque1.cpp
#include <iostream>
#include <deque>
#include <string>
#include <algorithm>
#include <iterator>
using namespace std;

int main()
{
    // create empty deque of strings
    deque<string> coll;

    // insert several elements
    coll.assign (3, string("string"));
    coll.push_back ("last string");
    coll.push_front ("first string");

    // print elements separated by newlines
    copy (coll.cbegin(), coll.cend(),
          ostream_iterator<string>(cout,"\n"));
    cout << endl;

    // remove first and last element
    coll.pop_front();
    coll.pop_back();
```

```