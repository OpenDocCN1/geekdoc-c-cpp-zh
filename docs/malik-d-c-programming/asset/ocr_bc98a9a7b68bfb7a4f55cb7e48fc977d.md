will not work because no memory space is allocated for the elements of vList, and the copy function uses the assignment operator to copy the elements from the source to the destination. One solution to this problem is to use a for loop to step through the elements of list and use the function push_back of vList to copy the elements of list. However, there is a better solution, which is convenient and applicable whenever no memory space is allocated at the destination. The STL provides three iterators, called insert iterators, to insert the elements at the destination: back_inserter, front_inserter, and inserter.

+   - **back_inserter**: This inserter uses the push_back operation of the container in place of the assignment operator. The argument to this iterator is the container itself. For example, for the preceding problem, we can copy the elements of list into vList by using back_inserter as follows:
+     copy(list, list + 5, back_inserter(vList));
+   - **front_inserter**: This inserter uses the push_front operation of the container in place of the assignment operator. The argument to this iterator is the container itself. Because the vector class does not support the push_front operation, this iterator cannot be used for the vector container.
+   - **inserter**: This inserter uses the container's insert operation in place of the assignment operator. There are two arguments to this iterator: the first argument is the container itself; the second argument is an iterator to the container specifying the position at which the insertion should begin.

The program in Example 21-14 illustrates the effect of inserters on a container.

# EXAMPLE 21-14

```
```cpp
//Inserters
#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>
#include <list>
using namespace std;
int main()
{
    int temp[8] = {1, 2, 3, 4, 5, 6, 7, 8};    //Line 1
    vector<int> vecList1;                      //Line 2
    vector<int>::iterator vecList2;            //Line 3
    ostream_iterator<int> screenOut(cout, " ");    //Line 4
    copy(temp, temp + 8, back_inserter(vecList1));    //Line 5
}
```
```