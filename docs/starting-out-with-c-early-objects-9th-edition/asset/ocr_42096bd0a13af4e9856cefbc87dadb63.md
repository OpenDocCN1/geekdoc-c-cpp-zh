> NOTE: It is good programming practice to tag the destructors of base and derived classes with the key word virtual1. We will study the concept of virtual member functions in Chapter 15.

# # Passing Arguments to Base Class Constructors

As already mentioned, the compiler will automatically call a base class constructor before executing the derived class constructor. The compiler's default action is to call the default constructor in the base class. Some classes, however, may not have a default constructor. Also, the programmer may want to specify which of several base class constructors should be called during the creation of a derived class object.

In these cases, the programmer must explicitly specify which base class constructor should be called by the compiler. This is done by specifying the arguments to the selected base class constructor in the definition of the derived class constructor.

The syntax for passing arguments to base class constructors is simple: The header for the derived class constructor is followed by a colon, an indication of which base class constructor to call, and the arguments to be passed. To illustrate, we will modify the constructor for the Faculty class so that it invokes a constructor in the Person class.

The constructor in its previous form was

```
```cpp
Faculty(const string& fname, Discipline d)
{
    name = fname;
    department = d;
}
```
```

It now becomes

```
```cpp
Faculty(const string& fname, Discipline d) : Person(fname)
{
    department = d;
}
```
```

Notice that one of the arguments passed to the derived class constructor is passed to the base class constructor. In general, the argument passed to the base class constructor may be any expression and may involve any variables that are in scope at the point of the call to the derived class constructor. For example, a string literal, or even a global string variable, could have been passed as the argument to the Person constructor. If, for example, it was desired that the name of a faculty member default to that of the ubiquitous “Dr. Staff,” the following constructor would be just what we want:

```
```cpp
Faculty(Discipline d) : Person("Staff")
{
    department = d;
}
```
```

In general, the base class constructor may take any number of parameters.

Contents of inheritance2.h

```
```cpp
1 #include <string>
2 #include <memory>
3 using namespace std;
```
```