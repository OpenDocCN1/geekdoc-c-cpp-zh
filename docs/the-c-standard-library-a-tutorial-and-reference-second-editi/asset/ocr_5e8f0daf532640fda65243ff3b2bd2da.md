# 9.2.5 Random-Access Iterators

Random-access iterators provide all the abilities of bidirectional iterators plus random access. Thus, they provide operators for iterator arithmetic (in accordance with the pointer arithmetic of ordinary pointers). That is, they can add and subtract offsets, process differences, and compare iterators with relational operators, such as < and >. Table 9.6 lists the additional operations of random-access iterators.

| Expression | Effect |
| :--- | :--- |
| `iter[n]` | Provides access to the element that has index `n` |
| `iter+=n` | Steps `n` elements forward (or backward, if `n` is negative) |
| `iter-=n` | Steps `n` elements backward (or forward, if `n` is negative) |
| `iter+n` | Returns the iterator of the `nth` next element |
| `n+iter` | Returns the iterator of the `nth` next element |
| `iter-n` | Returns the iterator of the `nth` previous element |
| `iter1-iter2` | Returns the distance between `iter1` and `iter2` |
| `iter1<iter2` | Returns whether `iter1` is before `iter2` |
| `iter1>iter2` | Returns whether `iter1` is after `iter2` |
| `iter1<=iter2` | Returns whether `iter1` is not after `iter2` |
| `iter1>=iter2` | Returns whether `iter1` is not before `iter2` |

Table 9.6 Additional Operations of Random-Access Iterators

Random-access iterators are provided by the following objects and types:

+   - Containers with random access (array, vector, deque)
+   - Strings (string, wstring)
+   - Ordinary C-style arrays (pointers)

The following program shows the special abilities of random-access iterators:

```
// iter/itercategory1.cpp
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    vector<int> coll;

    // insert elements from -3 to 9
    for (int i=-3; i<=9; ++i) {
        coll.push_back(i);
    }
}
```