The random_shuffle function rearranges the elements of a container. In Program 16-14, it is called in the following manner:

```
random_shuffle(vect.begin(), vect.end());
```

The function takes two arguments, which together represent a range of elements within a container. The first argument is an iterator to the first element in the range. In this case, vect.begin() is used. The second argument is an iterator to just after the last element in the range. Here we have used vect.end(). These arguments tell random_shuffle to rearrange all the elements from the beginning to the end of the vect container.

The sort algorithm also takes iterators to a range of elements. Here is the function call that appears in Program 16-14:

```
sort(vect.begin(), vect.end());
```

All the elements within the range are sorted in ascending order.

The binary_search algorithm searches a range of elements for a value. If the value is found, the function returns true. Otherwise, it returns false. For example, the following function call searches all the elements in vect for the value 7.

```
binary_search(vect.begin(), vect.end(), 7)
```

Program 16-15 demonstrates the count algorithm.

# Program 16-15

```
// This program demonstrates the STL count algorithm.
#include <iostream>
#include <vector> // Needed to declare the vector
#include <algorithm> // Needed for the for_each algorithm
using namespace std;

int main()
{
   vector<int> values;
   vector<int>::iterator iter;

   // Store some values in the vector
   values.push_back(1);
   values.push_back(2);
   values.push_back(2);
   values.push_back(3);
   values.push_back(3);
   values.push_back(3);

   // Display the values in the vector
   cout << "The values in the vector are:\n";
   for (iter = values.begin(); iter != values.end(); iter++)
      cout << *iter << " ";
   cout << endl << endl;
}
```