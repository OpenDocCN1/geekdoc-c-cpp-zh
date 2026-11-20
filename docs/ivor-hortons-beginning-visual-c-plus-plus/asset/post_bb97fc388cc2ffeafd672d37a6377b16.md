
## More on Classes

- What a class destructor is and when and why it is necessary
- How to implement a class destructor
- How to allocate data members of a native C++ class in the free store and how to delete them when they are no longer required
- When you must write a copy constructor for a class
- What a union is and how it can be used
- How to make objects of your class work with C++ operators such as + or *
- How to use rvalue reference parameters to avoid unnecessary copying of class objects
- What class templates are and how to define and use them
- How to use the standard `string` class for string operations in native C++ programs
- How to overload operators in C++/CLI classes

In this chapter, you will extend your knowledge of classes by understanding how you can make your class objects work more like the basic types in C++.

Although this section heading refers to destructors, it's also about dynamic memory allocation. When you allocate memory in the free store for class members, you are invariably obliged to make use of a destructor, in addition to a constructor, of course, and, as you'll see later in this chapter, using dynamically allocated class members will also require you to write your own copy constructor.

## What Is a Destructor?

A destructor is a function that destroys an object when it is no longer required or when it goes out of scope. The class destructor is called automatically when an object goes out of scope. Destroying an object involves freeing the memory occupied by the data members of the object (except for static members, which continue to exist even when there are no class objects in existence). The destructor for a class is a member function with the same name as the class, preceded by a tilde (~). The class destructor doesn't return a value and doesn't have parameters defined. For the CBox class, the prototype of the class destructor is:

```cpp
~CBox(); // Class destructor prototype
```

Because a destructor has no parameters, there can only ever be one destructor in a class.

> NOTE It's an error to specify a return value or parameters for a destructor.

## The Default Destructor

All the objects that you have been using up to now have been destroyed automatically by the default destructor for the class. The default destructor is always generated automatically by the compiler if you do not define your own class destructor. The default destructor doesn't delete objects or object members that have been allocated in the free store by the operator new. If space for class members has been allocated dynamically in a constructor, then you must define your own destructor that will explicitly use the delete operator to release the memory that has been allocated by the constructor using the operator new, just as you would with ordinary variables. You need some practice in writing destructors, so let's try it out.

## TRY IT OUT A Simple Destructor

To get an appreciation of when the destructor for a class is called, you can include a destructor in the class CBox. Here's the definition of the example including the CBox class with a destructor:

```cpp
// Ex8_01.cpp
// Class with an explicit destructor
#include <iostream>
using std::cout;
using std::endl;

class CBox // Class definition at global scope
{
public:
// Destructor definition
~CBox()
{
    cout << "Destructor called." << endl;
}
// Constructor definition
explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
    m_Length(lv), m_Width(wv), m_Height(hv)
{
    cout << endl << "Constructor called.";
}
// Function to calculate the volume of a box
double Volume() const
{
    return m_Length*m_Width*m_Height;
}
// Function to compare two boxes which returns true
// if the first is greater that the second, and false otherwise
bool compare(CBox* pBox) const
{
    return this->Volume() > pBox->Volume();
}
private:
    double m_Length;          // Length of a box in inches
    double m_Width;           // Width of a box in inches
    double m_Height;          // Height of a box in inches
};
// Function to demonstrate the CBox class destructor in action
int main()
{
    CBox boxes[5];          // Array of CBox objects declared
    CBox cigar(8.0, 5.0, 1.0); // Declare cigar box
    CBox match(2.2, 1.1, 0.5); // Declare match box
    CBox* pB1(&cigar);      // Initialize pointer to cigar object address
    CBox* pB2(0);             // Pointer to CBox initialized to null

    cout << endl
        << "Volume of cigar is "
        << pB1->Volume();       // Volume of obj. pointed to
    pB2 = boxes;          // Set to address of array
    boxes[2] = match;     // Set 3rd element to match
    cout << endl
        << "Volume of boxes[2] is "
        << (pB2 + 2)->Volume(); // Now access thru pointer
    cout << endl;
    return 0;
}
```

## How It Works

The only thing that the CBox class destructor does is to display a message showing that it was called. The output is:

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Volume of cigar is 40
Volume of boxes[2] is 1.21
Destructor called.
Destructor called.
Destructor called.
Destructor called.
Destructor called.
Destructor called.
Destructor called.
Destructor called.
```

You get one call of the destructor at the end of the program for each of the objects that exist at that time. For each constructor call that occurred, there's a matching destructor call. You don't need to call the destructor explicitly here. When an object of a class goes out of scope, the compiler will arrange for the destructor for the class to be called automatically. In our example, the destructor calls will occur after main() has finished executing, so it's quite possible for an error in a destructor to cause a program to crash after main() has safely terminated.

## Destructors and Dynamic Memory Allocation

You will find that you often want to allocate memory for class data members dynamically. You can use the operator new in a constructor to allocate memory for an object member. In such a case, you must assume responsibility for releasing the memory when the object is no longer required by providing a suitable destructor. Let's first define a simple class where we can do this.

Suppose you want to define a class where each object is a message — for example, a text string. The class should be as memory-efficient as possible, so, rather than defining a data member as a char array big enough to hold the maximum length string that you might require, you'll allocate memory in the free store for the message when an object is created. Here's the class definition:

```cpp
// Listing 08:01
class CMessage
{
private:
   char* pmessage;      // Pointer to object text string
public:
   // Function to display a message
   void ShowIt() const
   {
       cout << endl << pmessage;
   }

   // Constructor declaration
   CMessage(const char* text = "Default message")
   {
       pmessage = new char[strlen(text) + 1];    // Allocate space for text
       strcpy_s(pmessage, strlen(text) + 1, text); // Copy text to new memory
   }

   ~CMessage();        // Destructor prototype
};
```

code snippet Ex8_02.cpp

This class has only one data member defined, `pmessage`, which is a pointer to a text string. This is defined in the private section of the class, so that it can't be accessed from outside the class.

In the public section, you have the `ShowIt()` function that will output a `CMessage` object to the screen. You also have the definition of a constructor and you have the prototype for the class destructor, `~CMessage()`, which I'll come to in a moment.

The constructor for the class requires a string as an argument, but if none is passed, it uses the default string that is specified for the parameter. The constructor obtains the length of the string supplied as the argument, excluding the terminating `NULL`, by using the library function `strlen()`. For the constructor to use this library function, there must be a `#include` statement for the `cstring` header file. The constructor determines the number of bytes of memory necessary to store the string in the free store by adding 1 to the value that the function `strlen()` returns.

> NOTE Of course, if the memory allocation fails, an exception will be thrown that will terminate the program. If you wanted to manage such a failure to provide a more graceful end to the program, you would catch the exception within the constructor code. (See Chapter 6 for information on handling out-of-memory conditions.)

Having obtained the memory for the string using the operator `new`, you use the `strcpy_s()` library function that is also declared in the `cstring` header file to copy the string supplied as the argument to the constructor into the memory allocated for it. The `strcpy_s()` function copies the string specified by the third argument to the address contained in the first argument. The second argument specifies the length of the destination location.

You now need to write a class destructor that will free up the memory allocated for a message. If you don't provide a destructor for the class, there's no way to delete the memory allocated for an object. If you use this class as it stands in a program where a large number of `CMessage` objects are created, the free store will be gradually eaten away until the program fails. It's easy for this to occur
