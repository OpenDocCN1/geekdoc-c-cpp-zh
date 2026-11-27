# Program 16-14

```
// This program provides a simple iterator demonstration.
#include <iostream>
#include <vector> // Include the vector header
using namespace std;

int main()
{
   int count; // Loop counter

   // Define a vector object.
   vector<int> vect;

   // Define an iterator object.
   vector<int>::iterator iter;

   // Use push_back to push values into the vector.
   for (count = 0; count < 10; count++)
      vect.push_back(count);

   // Step the iterator through the vector,
   // and use it to display the vector's contents.
   cout << "Here are the values in vect: ";
   for (iter = vect.begin(); iter != vect.end(); iter++)
      cout << *iter << " ";
   }

   // Step the iterator through the vector backwards.
   cout << "\\nand here they are backwards: ";
   for (iter = vect.end() - 1; iter >= vect.begin(); iter--)
      cout << *iter << " ";
   }

   return 0;
}
}
```

# Program Output

```
Here are the values in vect: 0 1 2 3 4 5 6 7 8 9
and here they are backwards: 9 8 7 6 5 4 3 2 1 0
```

The definition of an iterator is closely related to the definition of the container it is to be used with. For example, Program 16-14 defines a vector of ints as:

```
vector<int> vect;
```

The iterator that will work with the vector is defined as:

```
vector<int>::iterator iter;
```

This definition creates an iterator specifically for a vector of ints. The compiler automatically chooses the right type (in this case, a random-access iterator).

The second for loop in lines 23 through 26 causes the iterator to step through each element in the vector: