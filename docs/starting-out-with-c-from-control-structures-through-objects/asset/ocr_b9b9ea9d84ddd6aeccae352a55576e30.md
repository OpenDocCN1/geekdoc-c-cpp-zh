# Program 16-15 (continued)

```
Program Output
The vector has 10 elements. Here they are:
0 1 2 3 4 5 6 7 8 9
The elements have been shuffled:
4 3 0 2 6 7 8 9 5 1
The elements have been sorted:
0 1 2 3 4 5 6 7 8 9
The value 7 was found in the vector.
```

> NOTE: The STL algorithms require the algorithm header file.

The random_shuffle function rearranges the elements of a container. In line 26 of Program 16-15, it is called in the following manner:

```
random_shuffle( vect.begin(), vect.end() );
```

The function takes two arguments, which together represent a range of elements within a container. The first argument is an iterator to the first element in the range. In this case, vect.begin() is used. The second argument is an iterator to the last element in the range. Here we have used vect.end(). These arguments tell random_shuffle to rearrange all the elements from the beginning to the end of the vect container.

The sort algorithm also takes iterators to a range of elements. Here is the function call that appears in line 35:

```
sort( vect.begin(), vect.end() );
```

All the elements within the range are sorted in ascending order.

The binary_search algorithm searches a range of elements for a value. If the value is found, the function returns true. Otherwise, it returns false. For example, the following function call, which appears in line 44, searches all the elements in vect for the value 7.

```
binary_search( vect.begin(), vect.end(), 7 )
```

Program 16-16 demonstrates the count algorithm.

# Program 16-16

```
// This program demonstrates the STL count algorithm.
#include <iostream>
#include <vector> // Needed to define the vector
#include <algorithm> // Needed for the count algorithm
using namespace std;
int main()
{
// Define a vector object.
vector<int> values;
```