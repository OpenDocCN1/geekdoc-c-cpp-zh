Let us use this example to take a closer look at the derivation of a class from a template class. First we will consider adding to the compiler that we are defining a new class template based on an another, already existing class template:

```
```cpp
template class T;
class SimpleVector<T> : public SimpleVector<T>
{ // Members of the class will go here
};
```
```

Now the new class template being defined is SearchableVector, while the existing base class template is SimpleVector<T>. The class that has three constructors. The first constructor, shown here,

```
```cpp
SearchableVector(int size) : SimpleVector<T>(size) { }
```
```

is designed to dynamically allocate an array of size elements of type T, which it does by invoking the base class constructor. The second constructor, shown here, tells the compiler it will create an array of the specified size with all elements initialised to the initialiser value of type T. The class has another constructor:

```
```cpp
SearchableVector(const SimpleVector<T>& obj) : SimpleVector<T>(obj) { }
```
```

which takes as parameter a base class object, a copy of which is to be searched. The copy constructor simply passes the parameter to the base class copy constructor. The remaining constructor is the copy constructor for the SearchableVector class,

```
```cpp
SearchableVector(const SearchableVector<T>& obj) : SimpleVector<T>(obj) { }
```
```

Because the initialisation of a SearchableVector is the same as that of a SimpleVector, the SearchableVector copy constructor simply passes the parameter to the copy constructor of its base class. The member function findFirst takes an item of type T as its argument and returns the position of the item within the array. If the item is not found in the array, a value of -1 is returned.