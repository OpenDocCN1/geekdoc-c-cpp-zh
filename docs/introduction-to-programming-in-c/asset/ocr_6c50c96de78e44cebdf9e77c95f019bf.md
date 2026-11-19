constructor of the class STATIC would increment the count as shown in their full definitions below.

```
```cpp
STATIC () { appValue = 'A'; ++count; } // default constructor
STATIC (char x) { appValue = x; ++count;} // overload constructor
STATIC (STATIC& X) { appValue = X.appValue; ++count;} // copy constructor
```
```

For the purpose of maintaining the count of objects, the destructor of the class needs to be declared so that it will decrement the count of active objects at the termination of the scope which includes the instantiation of one or more of those objects.

```
```cpp
~STATIC () { --count; }
```
```

A larger definition of the destructor method shown below also contains a cout<< statement, which displays the current count of instantiated objects, as well as the data value retained in the current object. Typically, this display would be used for diagnostic purposes.

```
```cpp
STATIC::~STATIC () {
    cout << "Deleting object number " << getCount()
         << " for value " << getValue() << endl;
    --count;
}
```
```

In addition, the static data member requires a set of accessor methods, just like any other data member. For the STATIC class, I have defined the getCount and decrementCount methods as shown below. The getCount method retrieves the current count of instantiated objects at any time in the program execution when the count is needed.

However, the decrementCount method is called to reduce the count of instantiated