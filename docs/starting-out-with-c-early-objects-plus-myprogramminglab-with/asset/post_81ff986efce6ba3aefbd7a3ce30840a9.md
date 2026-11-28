
```
79             return aptr[sub];
80         }
81         /***********************************************************************
82         // prints all the entries in the array.            *
83         ***********************************************************************/
84         template <class T>
85         void SimpleVector<T>::print( ) const
86         {
87             for (int k = 0; k < arraySize; k++ )
88                 cout << aptr[k] << " ";
89             cout << endl;
90         }
91         #endif
```

Program 16-11 demonstrates the SimpleVector template.

## Program 16-11

```
// This program demonstrates the SimpleVector template.
#include <iostream>
#include "SimpleVector.h"
using namespace std;

int main( )
{
   const int SIZE = 10;

   SimpleVector<int> intTable(SIZE);
   SimpleVector<double> doubleTable(SIZE);

   // Store values in the arrays
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x] = (x * 2);
      doubleTable[x] = (x * 2.14);
   }

   // Display the values in the arrays
   cout << "These values are in intTable:\n";
   intTable.print( );
   cout << "These values are in doubleTable:\n";
   doubleTable.print( );

   // Use the built-in + operator on array elements
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x] = intTable[x] + 5;
      doubleTable[x] = doubleTable[x] + 1.5;
   }

   // Display the values in the array
   cout << "These values are in intTable:\n";
   intTable.print( );
```

## Program 16-11 (continued)

```
cout << "These values are in doubleTable:\n";
doubleTable.print();
// Use the built-in ++ operator on array elements
for (int x = 0; x < SIZE; x++)
    intTable[x] =
        doubleTable[x]++;
// Display the values in the array
cout << "These values are in intTable:\n";
intTable.print();
cout << "These values are in the doubleTable:\n";
doubleTable.print();
cout << endl;
return 0;
}
```

## Program Output

```
These values are in intTable:
0 2 4 6 8 10 12 14 16 18
These values are in doubleTable:
0 2.14 4.28 6.42 8.56 10.7 12.84 14.98 17.12 19.26
These values are in intTable:
5 7 9 11 13 15 17 19 21 23
These values are in doubleTable:
1.5 3.64 5.78 7.92 10.06 12.2 14.34 16.48 18.62 20.76
These values are in intTable:
6 8 10 12 14 16 18 20 22 24
These values are in the doubleTable:
2.5 4.64 6.78 8.92 11.06 13.2 15.34 17.48 19.62 21.76
```

> NOTE: The file that contains the template code has been included in the file that contains the driver code to avoid the complexities of linking separately compiled files that use templates.

## 16.4 Class Templates and Inheritance

Inheritance can be applied to class templates. For example, in the following template, SearchableVector is derived from the SimpleVector class.

## Contents of SearchVect.h

```
#ifndef SEARCHABLEVECTOR_H
#define SEARCHABLEVECTOR_H

#include "SimpleVector.h"

template <class T>
class SearchableVector : public SimpleVector<T>
{
    public:
        // Constructor
        SearchableVector(int s) : SimpleVector<T>(s)
        {
        }

        // Copy constructor
        SearchableVector(SearchableVector &);
        // Additional constructor
        SearchableVector(SimpleVector<T> &obj) :
            SimpleVector<T>(obj)
        {
        }

        int findItem(T);
};

/////////////////////////////////////////////////////////////////
// Definition of the copy constructor. *
/////////////////////////////////////////////////////////////////
template <class T>
SearchableVector<T>::
SearchableVector(SearchableVector &obj) :
    SimpleVector<T>(obj)
{
}

/////////////////////////////////////////////////////////////////
// findItem takes a parameter of type T *
// and searches for it within the array. *
/////////////////////////////////////////////////////////////////
template <class T>
int SearchableVector<T>::findItem(T item)
{
    for (int count = 0; count < this->size(); count++)
    {
        if (this->operator[](count) == item)
            return count;
    }
    return -1;
}
#endif
```

Let us use this example to take a closer look at the derivation of a class from a template base class. First, we have to indicate to the compiler that we are defining a new class template based on another, already existing class template:

```
template <class T>
class SearchableVector : public SimpleVector<T>
{
    // Members of the class will go here
};
```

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

## Program 16-12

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

## Program 16-12 (continued)

```
   cout << endl;
   cout << "These values are in doubleTable:\n";
   for (int x = 0; x < SIZE; x++)
       cout << doubleTable[x] << " ";
   cout << endl;

   // Now search for values in the vectors
   // result;
   cout << "Searching for 6 in intTable.\n";
   result = intTable.findItem(6);
   if (result == -1)
       cout << "6 was not found in intTable.\n";
   else
   {
       cout << "6 was found at subscript "
            << result << endl;
   }

   cout << "Searching for 12.84 in doubleTable.\n";
   result = doubleTable.findItem(12.84);
   if (result == -1)
       cout << "12.84 was not found in doubleTable.\n";
   else
   {
       cout << "12.84 was found at subscript "
            << result << endl;
   }
   return 0;
}
```

## Program Output

```
These values are in intTable:
0 2 4 6 8 10 12 14 16 18
These values are in doubleTable:
0 2.14 4.28 6.42 8.56 10.7 12.84 14.98 17.12 19.26
Searching for 6 in intTable.
6 was found at subscript 3
Searching for 12.84 in doubleTable.
12.84 was found at subscript 6
```

The SearchableVector class demonstrates that a class template may be derived from another class template. In addition, class templates may be derived from ordinary classes, and ordinary classes may be derived from class templates.

## Checkpoint

- 16.10 Suppose your program uses a class template named List, which is defined as

```
template<class T>
class List
{
   // Members are declared here...
};
```
