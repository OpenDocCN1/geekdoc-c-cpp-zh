Additional storage for a deque can be allocated at either end of the deque in blocks of memory that are typically maintained as a built-in array of pointers to those blocks.² Due to the noncontiguous memory layout of a deque, a deque iterator must be more “intelligent” than the pointers that are used to iterate through vectors, arrays or built-in arrays.

**Performance Tip 15.8**
In general, deque has higher overhead than vector.

**Performance Tip 15.9**
Insertions and deletions in the middle of a deque are optimized to minimize the number of elements copied, so it’s more efficient than a vector but less efficient than a list for this kind of modification.

Class deque provides the same basic operations as class vector, but like list adds member functions push_front and pop_front to allow insertion and deletion at the beginning of the deque, respectively.

Figure 15.14 demonstrates features of class deque. Remember that many of the functions presented in Fig. 15.10, Figs. 15.11 and Fig. 15.13 also can be used with class deque. Header <deque> must be included to use class deque.

```
// Fig. 15.14: fig15_14.cpp
// Standard Library deque class template.
#include <iostream>
#include <deque> // deque class-template definition
#include <algorithm> // copy algorithm
#include <iterator> // ostream_iterator
using namespace std;

int main()
{
   deque< double > values; // create deque of doubles
   ostream_iterator< double > output( cout, " " );

   // insert elements in values
   values.push_front( 2.2 );
   values.push_front( 3.5 );
   values.push_back( 1.1 );

   cout << "values contains: ";

   // use subscript operator to obtain elements of values
   for ( size_t i = 0; i < values.size(); ++i )
      cout << values[ i ] << " ";

   cout << "\nvalues.pop_front() // remove first element\n";
   cout << "\nAfter pop_front, values contains: ";
   copy( values.cbegin(), values.cend(), output );
}
```

# Fig. 15.14 | Standard Library deque class template. (Part 1 of 2).

2. This is an implementation-specific detail, not a requirement of the C++ standard.