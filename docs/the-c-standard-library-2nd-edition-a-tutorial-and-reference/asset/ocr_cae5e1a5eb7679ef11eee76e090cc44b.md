```
if (pos != coll.end()) {
    // process and print difference from the beginning
    cout << "difference between beginning and 5: "
         << distance(coll.begin(), pos) << endl;
}
else {
    cout << "5 not found" << endl;
}
}
```

After find() assigns the position of the element with value 5 to pos, distance() uses this position to process the difference between this position and the beginning. The output of the program is as follows:

```
difference between beginning and 5: 8
```

To be able to change iterator and container types, you should use distance() instead of operator -. However, if you use distance(), you don't recognize that the performance is getting worse when you switch from random-access iterators to other iterators.

To process the difference between two iterators that are not random-access iterators, you must be careful. The first iterator must refer to an element that is not after the element of the second iterator. Otherwise, the behavior is undefined. If you don't know which iterator position comes first, you have to process the distance between both iterators to the beginning of the container and process the difference of these distances. However, you must then know to which container the iterators refer. Otherwise, you have no chance of processing the difference of the two iterators without running into undefined behavior. See the remarks about subranges in Section 6.4.1, page 205, for additional aspects of this problem.

# ## 9.3.4 iter_swap()

This simple auxiliary function is provided to swap the values to which two iterators refer:

```
#include <algorithm>
void iter_swap (ForwardIterator1 pos1, ForwardIterator2 pos2)
```

+   - Swaps the values to which iterators pos1 and pos2 refer.
+   - The iterators don't need to have the same type. However, the values must be assignable.

Here is a simple example (function PRINT_ELEMENTS() is introduced in Section 6.6, page 216):

```
// iter/iter_swap1.cpp
#include <iostream>
#include <list>
#include <algorithm>
#include <iterator>
```