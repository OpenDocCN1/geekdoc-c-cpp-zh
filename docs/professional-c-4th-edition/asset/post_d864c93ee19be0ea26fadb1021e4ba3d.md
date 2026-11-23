
```cpp
std::string getString() const;
private:
std::string doubleToString(double inValue) const;
double stringToDouble(std::string_view inString) const;
double mValue;
};
```

NOTE This code uses the C++17 std::string_view class. If your compiler is not yet C++17 compliant, you can replace std::string_view with const std::string&.

This version of the class stores the data only as a double. If the client sets the data as a string, it is converted to a double. If the text is not a valid number, the double value is set to 0.0. The class definition shows two new methods to set and retrieve the text representation of the cell, and two new private helper methods to convert a double to a string and vice versa. Here are the implementations of all the methods:

```cpp
#include "SpreadsheetCell.h"
using namespace std;

void SpreadsheetCell::setValue(double inValue)
{
    mValue = inValue;
}

double SpreadsheetCell::getValue() const
{
    return mValue;
}

void SpreadsheetCell::setString(string_view inString)
{
    mValue = stringToDouble(inString);
}

string SpreadsheetCell::getString() const
{
    return doubleToString(mValue);
}

string SpreadsheetCell::doubleToString(double inValue) const
{
    return to_string(inValue);
}

double SpreadsheetCell::stringToDouble(string_view inString) const
{
    return strtod(inString.data(), nullptr);
}
```

Note that with this implementation of the `doubleToString()` method, a value of, for example, 6.1 is converted to "6.100000". However, because it is a private helper method, you are free to modify the implementation without having to modify any client code.

## The this Pointer

Every normal method call passes a pointer to the object for which it is called as a "hidden" parameter with the name `this`. You can use this pointer to access data members or call methods, and you can pass it to other methods or functions. It is sometimes also useful for disambiguating names. For example, you could have defined the `SpreadsheetCell` class with a value data member instead of `mValue` and you could have defined the `setValue()` method to take a parameter named `value` instead of `inValue`. In that case, `setValue()` would look like this:

```cpp
void SpreadsheetCell::setValue(double value)
{
    value = value; // Ambiguous!
}
```

That line is confusing. Which value do you mean: the value that was passed as a parameter, or the value that is a member of the object?

> NOTE With some compilers or compiler settings, the preceding ambiguous line compiles without any warnings or errors, but it will not produce the results that you are expecting.

In order to disambiguate the names, you can use the `this` pointer:

```cpp
void SpreadsheetCell::setValue(double value)
{
    this->value = value;
}
```

However, if you use the naming conventions described in Chapter 3, you will never encounter this type of name collision.

You can also use the `this` pointer to call a function or method that takes a pointer to an object from within a method of that object. For example, suppose you write a `printCell()` stand-alone function (not method) like this:

```cpp
void printCell(const SpreadsheetCell& cell)
{
    cout << cell.getString() << endl;
}
```

If you want to call `printCell()` from the `setValue()` method, you must pass `*this` as the argument to give `printCell()` a reference to the `SpreadsheetCell` on which `setValue()` operates:

```cpp
void SpreadsheetCell::setValue(double value)
{
    this->value = value;
    printCell(*this);
}
```

> **NOTE** Instead of writing a `printCell()` function, it would be more convenient to overload the `<<` operator, as explained in Chapter 15. You can then use the following line to print a `SpreadsheetCell`:
> `cout << *this << endl;`

## Using Objects

The previous class definition says that a `SpreadsheetCell` consists of one data member, four public methods, and two private methods. However, the class definition does not actually create any `SpreadsheetCell`s; it just specifies their shape and behavior. In that sense, a class is similar to architectural blueprints. The blueprints specify what a house should look like, but drawing the blueprints doesn’t build any houses. Houses must be constructed later based on the blueprints.

Similarly, in C++ you can construct a `SpreadsheetCell` “object” from the `SpreadsheetCell` class definition by declaring a variable of type `SpreadsheetCell`. Just as a builder can build more than one house based on a given set of blueprints, a programmer can create more than one `SpreadsheetCell` object from a `SpreadsheetCell` class. There are two ways to create and use objects: on the stack and on the heap.

### Objects on the Stack

Here is some code that creates and uses `SpreadsheetCell` objects on the stack:

```cpp
SpreadsheetCell myCell, anotherCell;
myCell.setValue(6);
anotherCell.setString("3.2*");
cout << "cell 1: " << myCell.getValue() << endl;
cout << "cell 2: " << anotherCell.getValue() << endl;
```

You create objects just as you declare simple variables, except that the variable type is the class name. The . in lines like `myCell.setValue(6);` is called the “dot” operator; it allows you to call methods on the object. If there were any public data members in the object, you could access them with the dot operator as well. Remember that public data members are not recommended.

The output of the program is as follows:

```
cell 1: 6
cell 2: 3.2
```

### Objects on the Heap

You can also dynamically allocate objects by using `new`:

```cpp
SpreadsheetCell* myCellp = new SpreadsheetCell();
myCellp->setValue(3.7);
cout << "cell 1: " << myCellp->getValue() << "\n" << myCellp->getString() << endl;
delete myCellp;
myCellp = nullptr;
```

When you create an object on the heap, you access its members through the “arrow” operator: ->. The arrow combines dereferencing (*) and member access (.). You could use those two operators instead, but doing so would be stylistically awkward:

```cpp
SpreadsheetCell* myCell = new SpreadsheetCell();
(*myCell).setValue(3.7);
cout << "Cell 1: " << (*myCell).getValue() << endl;
delete myCell; //myCell->getString() << endl;
myCell = nullptr;
```

Just as you must free other memory that you allocate on the heap, you must free the memory for objects that you allocate on the heap by calling delete on the objects. To guarantee safety and to avoid memory problems, you should use smart pointers, as in the following example:

```cpp
auto myCell = make_unique<SpreadsheetCell>();
// Equivalent to:
// unique_ptr<SpreadsheetCell> myCell(new SpreadsheetCell());
myCell->setValue(3.7);
cout << "Cell 1: " << myCell->getValue() << endl;
// * << myCell->getString() << endl;
```

With smart pointers you don’t need to manually free the memory; it happens automatically.

> WARNING If you allocate an object with new, free it with delete when you are finished with it, or use smart pointers to manage the memory automatically!

> NOTE If you don’t use smart pointers, it is always a good idea to reset a pointer to the null pointer after deleting the object to which it pointed. You are not required to do this, but it will make debugging easier in case the pointer is accidentally used after deleting the object.

## OBJECT LIFE CYCLES

The object life cycle involves three activities: creation, destruction, and assignment. It is important to understand how and when objects are created, destroyed, and assigned, and how you can customize these behaviors.

### Object Creation

Objects are created at the point you declare them (if they’re on the stack) or when you explicitly allocate space for them with new, new[], or a smart pointer. When an object is created, all its embedded objects are also created. Here is an example:

```cpp
#include <string>
```

```cpp
class MyClass
{
    private:
    std::string mName;
};

int main()
{
    MyClass obj;
    return 0;
}
```

The embedded string object is created at the point where the MyClass object is created in the main() function and is destroyed when its containing object is destroyed.

It is often helpful to give variables initial values as you declare them, as in this example:

```cpp
int x = 0;
```

Similarly, you should give initial values to objects. You can provide this functionality by declaring and writing a special method called a constructor, in which you can perform initialization work for the object. Whenever an object is created, one of its constructors is executed.

> NOTE C++ programmers sometimes call a constructor a ctor.

### Writing Constructors

Syntactically, a constructor is specified by a method name that is the same as the class name. A constructor never has a return type and may or may not have parameters. A constructor that can be called without any arguments is called a default constructor. This can be a constructor that does not have any parameters, or a constructor for which all parameters have default values. There are certain contexts in which you may have to provide a default constructor and you will get compilation errors if you have not provided one. Default constructors are discussed later in this chapter.

Here is a first attempt at adding a constructor to the SpreadsheetCell class:

```cpp
class SpreadsheetCell
{
    public:
    SpreadsheetCell(double initialValue);
    // Remainder of the class definition omitted for brevity
};
```

Just as you must provide implementations for normal methods, you must provide an implementation for the constructor:

```cpp
SpreadsheetCell::SpreadsheetCell(double initialValue)
{
    setValue(initialValue);
}
```

The SpreadsheetCell constructor is a member of the SpreadsheetCell class, so C++ requires the normal SpreadsheetCell:: scope resolution before the constructor name. The constructor name
