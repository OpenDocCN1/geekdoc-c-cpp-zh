# Output:

The vector is: 30 20 5 32 24 72
Vector after erasing element: 30 5
32 24 72 42 45
Vector before removing duplicate
occurrences: 5 24 30 32 42 45 72
Vector after deleting duplicates: 5
24 30 32 42 45 72

+   • next permutation(first iterator, last iterator): This function changed the vector's permutation to the next one.

+   • prev permutation(first iterator, last iterator): This changed the vector's permutation to the previous one.

+   • distance(first_iterator, desired_position): Returns the distance between the first iterator and the desired position. This method is quite handy when looking for an index.

# Example:

```
#include <algorithm>
#include <iostream>
#include <vector>
using namespaces std;

int main()
{
    // Initializing array values
    int arr[] = {30, 20, 5, 32, 24,
    72, 42, 45};
```