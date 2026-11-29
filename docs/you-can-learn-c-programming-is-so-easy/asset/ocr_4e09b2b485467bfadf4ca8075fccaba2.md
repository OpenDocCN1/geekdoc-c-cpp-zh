# The C++ Language Tutorial

# Class templates

We also have the possibility to write class templates, so that a class can have members that use template parameters as types. For example:

```
```cpp
template <class T>
class mypair {
  T values [2];
  public:
  mypair (T first, T second)
  {
    values[0]=first; values[1]=second;
  }
};
```
```

The class that we have just defined serves to store two elements of any valid type. For example, if we wanted to

declare an object of this class to store two integer values of type int with the values 115 and 36 we would write:

```
```cpp
mypair<int> myobject (115, 36);
```
```

this same class would also be used to create an object to store any other type:

```
```cpp
mypair<double> myfloats (3.0, 2.18);
```
```

The only member function in the previous class template has been defined inline within the class declaration itself.

In case that we define a function member outside the declaration of the class template, we must always precede that definition with the template <...> prefix:

template definition with the template <...> prefix:

```
```cpp
// class templates
```
```