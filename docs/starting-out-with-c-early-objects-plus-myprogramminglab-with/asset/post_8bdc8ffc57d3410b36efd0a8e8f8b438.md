
## Checkpoint

- 16.6 When does the compiler actually generate code for a function template?
- 16.7 The function `int minPosition(int arr[], int size)` takes an array of integers of the given size and returns the index of the smallest element of the array. Define a template that works like this function, but permits as parameter arrays of any type that can be compared using the less-than operator <.
- 16.8 What must you be sure of when passing a class object to a function template that uses an operator, such as * or ?
- 16.9 What is a good method for writing a function template?

## 16.3 Class Templates

**CONCEPT:** Templates may also be used to create generic classes and abstract data types.

Function templates are used whenever we need several different functions with the same problem-solving logic, but which differ only in the types of the parameters they work with. Class templates can be used whenever we need several classes that only differ in the types of some of their data members, or in the types of the parameters of their member functions.

Declaring a class template is similar to declaring a function template: you write the class using identifiers such as T, T1, T2 (or whatever other identifier you choose) as generic types, and then prefix the class declaration with an appropriately written template header. For example, suppose that we wish to define a class similar to the NumberArray class studied in Chapter 11, that represents an array of a generic type, and adds an overloaded operator [] that performs bounds checking. Calling our class SimpleVector, and putting in the appropriate data members and constructors, we arrive at the template:

```
template <class T>
class SimpleVector
{
private:
   T *aptr;
   int arraySize;
   void subError() const; // Handles subscripts out of range
public:
   SimpleVector()
      { aptr = 0; arraySize = 0; } // Default Constructor
   SimpleVector(int); // Constructor
   SimpleVector(const SimpleVector &); // Copy constructor
   ~SimpleVector(); // Destructor
   int size() const
      { return arraySize; }
   T &operator[](int); // Overloaded [] operator
   void print() const; // Output array
};
```

This class template will store elements of type T in a dynamically generated array. This explains why the pointer aptr, which will point to the base of this array, is declared to be of type T*, a pointer to T. Likewise, the overloaded array subscript operator returns a value of type T. Notice, however, that the size member function and the member arraySize represents the number of elements stored in the array are both of type int. This makes sense because the number of elements in an array is always an integer, regardless of the type of element the array stores.

You can think of the SimpleVector template as a generic pattern that can be specialized to create classes of SimpleVector that hold double, long, string, or any other type that you can define. The rule is that you form the name of such an actual class by appending a list of the actual types, enclosed in angled brackets, to the name of the class template:

- SimpleVector<double> is the name of a class that stores arrays of double.
- SimpleVector<string> is the name of a class that stores arrays of string.
- SimpleVector<char> is the name of a class that stores arrays of char.

Let us look at some examples of defining objects:

```
SimpleVector<int> iTable1;
SimpleVector<double> dTable1;
SimpleVector<double> dTable2(10);
```

The first two statements use default constructors to create iTable1 and dTable1, which are respectively arrays of int and double of size 0. The last statement uses the convert constructor to create an array of 10 elements of type double.

Defining a member function of a template class inside the class is straightforward: an example is furnished by the definition of the default constructor in the SimpleVector class. To define a member function outside the class, you must prefix the definition of the member function with a template header that specifies the list of type parameters, and then within the definition, use the name of the class template followed by a list of the type parameters in angled brackets whenever you need the name of the class.

Let us use the operator [ ] function to illustrate the definition of a member function outside the class.

```
template <class T>
T &SimpleVector<T>::operator[](int sub)
{
   if (sub < 0 || sub >= arraySize)
      subError();
   return aptr[sub];
}
```

In this definition, the name of the class is needed just before the scope resolution operator, so we have SimpleVector<T>:: at that place. As another example, consider the definition of the convert constructor:

```
template <class T>
SimpleVector<T>::SimpleVector(int s)
{
   arraySize = s;
   aptr = new T [s];
   for (int count = 0; count < arraySize; count++)
      aptr[count] = T();
}
```

Here, we need to have `SimpleVector<T>` before the scope resolution operator, but only `SimpleVector`, without the `<T>`, after. This is because what is needed after the scope resolution operator is not the name of the class, but the name of a member function, which in this case happens to be a constructor.

There is an exception to the rule of attaching the list of type parameters to the name of template class. The list, and the angled brackets that enclose it, can be omitted whenever the name of the class is within the scope of the template class. Thus the list can be omitted when the name of a class is being used anywhere within the class itself, or within the local scope of a member function that is being defined outside of the class. For example, the copy constructor

```
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector &obj)
{
    arraySize = obj.arraySize;
    aptr = new T [arraySize];
    for(int count = 0; count < arraySize; count++)
        aptr[count] = obj[count];
}
```

does not need to append the `<T>` to the `SimpleVector` that denotes the type of its argument.

The convert constructor for `SimpleVector` assumes that the type parameter `T` has a default constructor `T()` when it executes the assignment `aptr[count] = T();`. If `T` is a primitive type, the `C++` compiler will use the default value of 0 in place of `T()`. For example, if `T` were `int`, the assignment is equivalent to `aptr[count] = int();` and a value of 0 would be stored in `aptr[count]`.

The code for the `SimpleVector` template is listed in the `SimpleVector.h` file.

## Contents of SimpleVector.h

```
1 #ifndef SIMPLEVECTOR_H
2 #define SIMPLEVECTOR_H
3
4 #include <iostream>
5 #include <cstddef>
6 using namespace std;
7
8 template <class T>
9 class SimpleVector
10 {
11    private:
12      T *aptr;
13      int arraySize;
14      void subError() const; // Handles subscripts out of range
15   public:
16      SimpleVector(int); // Constructor
17      SimpleVector(const SimpleVector &); // Copy constructor
18      ~SimpleVector(); // Destructor
19      int size() const
20      { return arraySize; }
21      T &operator[](int); // Overloaded [] operator
22      void print() const; // Output array
23 };
24
```

```
//**********************************************************************
// Constructor for SimpleVector class. Sets the size *
// of the array and allocates memory for it. *
//**********************************************************************
template <class T>
SimpleVector<T>::SimpleVector(int s)
{
   arraySize = s;
   aptr = new T [s];
   for (int count = 0; count < arraySize; count++)
      aptr[count] = T();
}
//**********************************************************************
// Copy Constructor for SimpleVector class. *
//**********************************************************************
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector &obj)
{
   arraySize = obj.arraySize;
   aptr = new T [arraySize];
   for (int count = 0; count < arraySize; count++)
      aptr[count] = obj[count];
}
//**********************************************************************
// Destructor for SimpleVector class. *
//**********************************************************************
template <class T>
SimpleVector<T>::~SimpleVector()
{
   if (arraySize > 0)
      delete [] aptr;
}
//**********************************************************************
// subError function. Displays an error message and *
// terminates the program when a subscript is out of *
// range. *
//**********************************************************************
template <class T>
void SimpleVector<T>::subError() const
{
   cout << "ERROR: Subscript out of range.\n";
   exit(0);
}
//**********************************************************************
// Overloaded [] operator. The argument is a subscript. *
// This function returns a reference to the element *
// in the array indexed by the subscript. *
//**********************************************************************
template <class T>
T &SimpleVector<T>::operator[](int sub)
{
   if (sub < 0 || sub >= arraySize)
      subError();
```
