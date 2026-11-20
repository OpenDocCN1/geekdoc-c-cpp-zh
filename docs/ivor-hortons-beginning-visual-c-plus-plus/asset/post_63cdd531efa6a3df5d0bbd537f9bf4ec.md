
## Implementing a Copy Constructor

The importance of references is really in the context of parameters and return values in functions, particularly class member functions. Let's return to the question of the copy constructor as a first toe in the water. For the moment, I'll sidestep the question of when you need to write your own copy constructor and concentrate on the problem of how you can write one. I'll use the CBox class just to make the discussion more concrete.

The copy constructor is a constructor that creates an object by initializing it with an existing object of the same class. It therefore needs to accept an object of the class as an argument. You might consider writing the prototype like this:

```
CBox(CBox initB);
```

Now, consider what happens when this constructor is called. If you write this declaration,

```
CBox myBox(cigar);
```

this generates a call of the copy constructor, as follows:

```
CBox::CBox(cigar);
```

This seems to be no problem, until you realize that the argument is passed by value. So, before the object cigar can be passed, the compiler needs to arrange to make a copy of it. Therefore, it calls the copy constructor to make a copy of the argument for the call of the copy constructor. Unfortunately, since it is passed by value, this call also needs a copy of its argument to be made, so the copy constructor is called, and so on and so on. You end up with an infinite number of calls to the copy constructor.

The solution, as I'm sure you have guessed, is to use a const reference parameter. You can write the prototype of the copy constructor like this:

```
CBox(const CBox& initB);
```

Now, the argument to the copy constructor doesn't need to be copied. It is used to initialize the reference parameter, so no copying takes place. As you remember from the discussion on references, if a parameter to a function is a reference, no copying of the argument occurs when the function is called. The function accesses the argument variable in the caller function directly. The const qualifier ensures that the argument can't be modified in the function.

> NOTE This is another important use of the const qualifier. You should always declare a reference parameter of a function as const unless the function will modify it.

You could implement the copy constructor as follows:

```
CBox::CBox(const CBox& initB)
{
  m_Length = initB.m_Length;
  m_Width = initB.m_Width;
  m_Height = initB.m_Height;
}
```

This definition of the copy constructor assumes that it appears outside of the class definition. The constructor name is therefore qualified with the class name using the scope resolution operator. Each data member of the object being created is initialized with the corresponding member of the object passed as an argument. Of course, you could equally well use the initialization list to set the values of the object.

This case is not an example of when you need to write a copy constructor. As you have seen, the default copy constructor works perfectly well with CBox objects. I will get to *why* and *when* you need to write your own copy constructor in the next chapter.

## C++/CLI PROGRAMMING

The C++/CLI programming language has its own `struct` and `class` types. In fact, C++/CLI allows the definition of two different `struct` and `class` types that have different characteristics: `value struct` types and `value class` types, and `ref struct` types and `ref class` types. Each of the two-word combinations, `value struct`, `ref struct`, `value class`, and `ref class`, is a keyword and distinct from the keywords `struct` and `class`; `value` and `ref` are not, by themselves, keywords. As in native C++, the only difference between a struct and a class in C++/CLI is that members of a struct are public by default, whereas members of a class are private by default. One essential difference between value classes (or value structs) and reference classes (or ref structs) is that variables of value class types contain their own data, whereas variables to access reference class types must be handles, and therefore contain an address.

Note that member functions of C++/CLI classes cannot be declared as `const`. Another difference from native C++ is that the this pointer in a non-static function member of a value class type `T` is an interior pointer of type `interior_ptr<T>`, whereas the `this` pointer in a ref class type `T` is a handle of type `T^`. You need to keep this in mind when returning the `this` pointer from a C++/CLI function or storing it in a local variable. There are three other restrictions that apply to both value classes and reference classes:

- A value class or ref class cannot contain fields that are native C++ arrays or native C++ class types.
- Friend functions are not allowed.
- A value class or ref class cannot have members that are bit-fields.

You have already heard back in Chapter 2 that the fundamental type names such as type `int` and type `double` are shorthand for value class types in a CLR program. When you declare a data item of a value class type, memory for it will be allocated on the stack, but you can create value class objects on the heap using the gcnew operator, in which case, the variable that you use to access the value class object must be a handle. For example:

```cpp
double pi(3.142);    // pi is stored on the stack
int* lucky(gcnew int(7)); // lucky is a handle and 7 is stored on the heap
double^ two(2.0);    // two is a handle, and 2.0 is stored on the heap
```

You can use any of these variables in an arithmetic expression but you must use the * operator to dereference the handle to access the value. For example:

```cpp
Console::WriteLine(L"2pi = {0}", *two*pi);
```

Note that you could write the product as pi**two and get the right result, but it is better to use parentheses in such instances and write pi*(*two), as this makes the code clearer.

### Defining Value Class Types

I won't discuss value struct types separately from value class types as the only difference is that the members of a value struct type are public by default, whereas value class members are private by default. A value class is intended to be a relatively simple class type that provides the possibility for you to define new primitive types that can be used in a similar way to the fundamental types; however, you won't be in a position to do this fully until you learn about a topic called operator overloading in the next chapter. A variable of a value class type is created on the stack and stores the value directly, but as you have already seen, you can also use a tracking handle to reference a value class type stored on the CLR heap.

Take example of a simple value class definition:

```cpp
// Class representing a height
value class Height
{
private:
    // Records the height in feet and inches
    int feet;
    int inches;

public:
    // Create a height from inches value
    Height(int ins)
    {
        feet = ins/12;
        inches = ins%12;
    }

    // Create a height from feet and inches
    Height(int ft, int ins) : feet(ft), inches(ins) {}
};
```

This defines a value class type with the name Height. It has two private fields that are both of type int that record a height in feet and inches. The class has two constructors — one to create a Height object from a number of inches supplied as the argument, and the other to create a Height object from both a feet-and-inches specification. The latter should really check that the number of inches supplied as an argument is less than 12, but I'll leave you to add that as a fine point. To create a variable of type Height, you could write:

```
Height tall = Height(7, 8); // Height is 7 feet 8 inches
```

This creates the variable, tall, containing a Height object representing 7 feet, 8 inches; this object is created by calling the constructor with two parameters.

```
Height baseHeight;
```

This statement creates a variable, baseHeight, that will be automatically initialized to a height of zero. The Height class does not have a no-arg constructor specified, and because it is a value class, you are not permitted to supply one in the class definition. There will be a no-arg constructor included automatically in a value class that will initialize all value type fields to the equivalent of zero and all fields that are handles to nullptr, and you cannot override the implicit constructor with your own version. It's this default constructor that will be used to create the value of baseHeight.

There are a couple of other restrictions on what a value class can contain:

- You must not include a copy constructor in a value class definition.
- You cannot overload the assignment operator in a value class. (I'll discuss how you overload operators in a class in Chapter 8.)

Value class objects are always copied by just copying fields, and the assignment of one value class object to another is done in the same way. Value classes are intended to be used to represent simple objects defined by a limited amount of data, so for objects that don't fit this specification or where the value class restrictions are problematic, you should use ref class types to represent them.

Let's take the Height class for a test drive.

### TRY IT OUT Defining and Using a Value Class Type

Here's the code to exercise the Height value class:

```
// Ex7_14.cpp : main project file.
// Defining and using a value class type
#include "stdafx.h"
using namespace System;
// Class representing a height
// value class Height
{
private:
// Records the height in feet and inches
int feet;
```
