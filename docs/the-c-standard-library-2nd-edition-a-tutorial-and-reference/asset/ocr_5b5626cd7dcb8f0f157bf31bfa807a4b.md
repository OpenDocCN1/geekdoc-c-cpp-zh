types. This leads directly to the concept of generic programming: Operations use the same interface but different types, so you can use templates to formulate generic operations that work with arbitrary types that satisfy the interface.

All container classes provide the same basic member functions that enable them to use iterators to navigate over their elements. The most important of these functions are as follows:

+   • **begin()** returns an iterator that represents the beginning of the elements in the container. The beginning is the position of the first element, if any.

+   • **end()** returns an iterator that represents the end of the elements in the container. The end is the position behind the last element. Such an iterator is also called a past-the-end iterator.

![](bbox=[0.203, 0.292, 0.797, 0.452])

# Figure 6.4. begin() and end() for Containers

Thus, begin() and end() define a half-open range that includes the first element but excludes the last (Figure 6.4). A half-open range has two advantages:

+   1. You have a simple end criterion for loops that iterate over the elements: They simply continue as long as end() is not reached.

+   2. It avoids special handling for empty ranges. For empty ranges, begin() is equal to end().

The following example demonstrating the use of iterators prints all elements of a list container (it is the iterator-based version of the first list example in Section 6.2.1, page 173):

```
```cpp
// stl/list1old.cpp

#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<char> coll; // list container for character elements

    // append elements from 'a' to 'z'
    for (char c='a'; c<='z'; ++c) {
        coll.push_back(c);
    }
}
```
```