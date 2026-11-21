function front to read (but not remove) the first element in the queue for output. Line 22 removes the first element in the queue with function pop (available in all adapter classes).

```
// Fig. 15.20: fig15_20.cpp
// Standard Library queue adapter class template.
#include <iostream>
#include <queue> // queue adapter definition
using namespace std;

int main()
{
   queue< double > values; // queue with doubles

   // push elements onto queue values
   values.push( 3.2 );
   values.push( 9.8 );
   values.push( 5.4 );

   cout << "Popping from values: ";
   // pop elements from queue
   while ( !values.empty() )
   {
      cout << values.front() << ' '; // view front element
      values.pop(); // remove element
   } // end while

   cout << endl;
} // end main
```

Popping from values: 3.2 9.8 5.4

Fig. 15.20 | Standard Library queue adapter class templates.

# 15.7.3 priority_queue Adapter

Class priority_queue (from header <queue>) provides functionality that enables insertions in sorted order into the underlying data structure and deletions from the front of the underlying data structure. By default, a priority_queue's elements are stored in a vector. When elements are added to a priority_queue, they're inserted in priority_order, such that the highest-priority element (i.e., the largest value) will be the first element removed from the priority_queue. This is usually accomplished by arranging the elements in a data structure called a heap (not to be confused with the heap for dynamically allocated memory) that always maintains the largest value (i.e., highest-priority element) at the front of the data structure. We use the Standard Library's heap algorithms in Section 16.3.12. The comparison of elements is performed with comparator object less<T> by default, but you can supply a different comparator.

There are several common priority_queue operations. Function push inserts an element at the appropriate location based on priority order of the priority_queue (implemented by calling function push_back of the underlying container, which then reorders the elements in priority order. Function pop removes the highest-priority element of the