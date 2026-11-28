The header file for vectors is included with

```
#include <vector>
```

The following declaration creates a vector for elements of type int:

```
vector<int> coll;
```

The vector is not initialized by any value, so the default constructor creates it as an empty collection. The push_back() function appends an element to the container:

```
coll.push_back(i);
```

This member function is provided for all sequence containers, where appending an element is possible and reasonably fast.

The size() member function returns the number of elements of a container:

```
for (int i=0; i<coll.size(); ++i) {
...
}
```

size() is provided for any container class except singly linked lists (class forward_list).

By using the subscript operator [], you can access a single element of a vector:

```
cout << coll[i] << ' ';
```

Here, the elements are written to the standard output, so the output of the whole program is as follows:

```
1 2 3 4 5 6
```

# Deques

The term deque (it rhymes with "check") is an abbreviation for "double-ended queue." It is a dynamic array that is implemented so that it can grow in both directions. Thus, inserting elements at the end and at the beginning is fast. However, inserting elements in the middle takes time because elements must be moved.

The following example declares a deque for floating-point values, inserts elements from 1.1 to 6.6 at the front of the container, and prints all elements of the deque:

```
// stl/deque1.cpp
```

```
#include <deque>
```

```
#include <iostream>
```

```
using namespace std;
```

```
int main()
```

```
{
```

```
deque<float> coll; // deque container for floating-point elements
```

4 It is only a mere accident that "deque" also sounds like "hack" :-).