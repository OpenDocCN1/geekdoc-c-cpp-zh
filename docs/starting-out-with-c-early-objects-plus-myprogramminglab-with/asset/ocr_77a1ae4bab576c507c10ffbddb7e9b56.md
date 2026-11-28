Here the new class template being defined is SearchableVector, while the existing base class template is SimpleVector<T>. The class has three constructors. The first constructor, shown here,

```
SearchableVector(int size) : SimpleVector<T>(size) { }
```

is designed to dynamically allocate an array of size elements of type T, which it does by invoking the base class constructor and passing it the parameter size. This constructor will create an array of the specified size with all elements initialized to default values of type T. The class has another constructor,

```
SearchableVector(SimpleVector<T>& obj) : SimpleVector<T>(obj) { }
```

which takes as parameter a base class object, a copy of which is to be searched. The constructor simply passes its parameter to the base class copy constructor. The remaining constructor is the copy constructor for the SearchableVector class,

```
SearchableVector(SearchableVector<T>& obj) : SimpleVector<T>(obj) { }
```

Because the initialization of a SearchableVector is the same as that of a SimpleVector, the SearchableVector copy constructor simply passes its argument to the copy constructor of its base class. The member function findItem takes an item of type T as its argument and returns the position of the item within the array. If the item is not found in the array, a value of -1 is returned.

Program 16-12 demonstrates the class by storing values in two SearchableVector objects and then searching for a specific value in each.

# Program 16-12

```
// This program demonstrates the SearchableVector template.
#include <iostream>
#include "searchvec.h"
using namespace std;

int main()
{
   const int SIZE = 10;
   SearchableVector<int> intTable(SIZE);
   SearchableVector<double> doubleTable(SIZE);

   // Store values in the vectors.
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x] = (x * 2);
      doubleTable[x] = (x * 2.14);
   }
   // Display the values in the vectors
   cout << "These values are in intTable:\n";
   for (int x = 0; x < SIZE; x++)
      cout << intTable[x] << " ";
```