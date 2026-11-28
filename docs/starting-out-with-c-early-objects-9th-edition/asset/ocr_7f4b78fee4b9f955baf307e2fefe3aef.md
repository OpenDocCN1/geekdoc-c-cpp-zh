```
SearchableVector(const SearchableVector &obj) :
   SimpleVector<T>(obj)
{
}
********************************************************************
// findItem takes a parameter of type T *
// and searches for it within the array. *
********************************************************************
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
```

Let us use this example to take a closer look at the derivation of a class from a template base class. First, we have to indicate to the compiler that we are defining a new class template based on an another, already existing class template:

```
template <class T>
class SearchableVector : public SimpleVector<T>
{
   // Members of the class will go here
};
```

Here the new class template being defined is SearchableVector, while the existing base class template is SimpleVector<T>. The class has three constructors. The first constructor, shown here,

```
SearchableVector(int size) : SimpleVector<T>(size){ }
```

is designed to dynamically allocate an array of size elements of type T, which it does by invoking the base class constructor and passing it the parameter size. This constructor will create an array of the specified size with all elements initialized to default values of type T. The class has another constructor,

```
SearchableVector(const SimpleVector<T> &obj): SimpleVector<T>(obj){ }
```

which takes as parameter a base class object, a copy of which is to be searched. The constructor simply passes its parameter to the base class copy constructor. The remaining constructor is the copy constructor for the SearchableVector class,

```
SearchableVector(const SearchableVector<T> &obj): SimpleVector<T>(obj){ }
```

Because the initialization of a SearchableVector is the same as that of a SimpleVector, the SearchableVector copy constructor simply passes its argument to the copy constructor of its base class. The member function findItem takes an item of type T as its argument and returns the position of the item within the array. If the item is not found in the array, a value of –1 is returned.

Program 16-12 demonstrates the class by storing values in two SearchableVector objects and then searching for a specific value in each.