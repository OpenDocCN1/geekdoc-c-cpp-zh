
You define a reference class using the ref class keyword — both words together separated by one or more spaces represent a single keyword. Here's the CBox class from the Ex7_07 example redefined as a reference class.

```cpp
ref class Box
{
public:
    // No-arg constructor supplying default field values
    Box() : Length(1.0), Width(1.0), Height(1.0)
    {
        Console::WriteLine(L"No-arg constructor called.");
    }

    // Constructor definition using an initialization list
    // Box(double lv, double bv, double hv):
    Length(lv), Width(bv), Height(hv)
    {
        Console::WriteLine(L"Constructor called.");
    }

    // Function to calculate the volume of a box
    double Volume()
    {
        return Length*Width*Height;
    }

private:
    double Length;    // Length of a box in inches
    double Width;     // Width of a box in inches
    double Height;    // Height of a box in inches
};
```

Note first that I have removed the c prefix for the class name and the m_ prefix for member names because this notation is not recommended for C++/CLI classes. You cannot specify default values for function and constructor parameters in C++/CLI classes, so you have to add a no-arg constructor to the Box class to fulfill this function. The no-arg constructor just initializes the three private fields with 1.0.

## TRY IT OUT Using a Reference Class Type

Here's an example that uses the Box class that you saw in the previous section.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_454_0.png)

```cpp
// Ex7_15.cpp : main project file.
// Using the Box reference class type

#include "stdafx.h"

using namespace System;

ref class Box
{
public:
    // No-arg constructor supplying default field values
    Box(): Length(1.0), Width(1.0), Height(1.0)
    {
        Console::WriteLine(L"No-arg constructor called.");
    }
    // Constructor definition using an initialization list
    Box(double iv, double bv, double hv):
        Length(iv), Width(bv), Height(hv)
    {
        Console::WriteLine(L"Constructor called.");
    }
    // Function to calculate the volume of a box
    double Volume()
    {
        return Length*Width*Height;
    }

private:
    double Length;    // Length of a box in inches
    double Width;     // Width of a box in inches
    double Height;    // Height of a box in inches
};

int main(array<System::String ^> ^args)
{
    Box^ aBox;
    Box^ newBox = gcnew Box(10, 15, 20); // Handle of type Box^
    aBox = gcnew Box; // Initialize with default Box
    Console::WriteLine(L"Default box volume is {0}", aBox->Volume());
    Console::WriteLine(L"New box volume is {0}", newBox->Volume());
    return 0;
}
```

code snippet Ex7_15.cpp

The output from this example is:

Constructor called.
No-arg constructor called.
Default box volume is 1
New box volume is 3000

## How It Works

The first statement in main() creates a handle to a Box object.

```
Box^ aBox;    // Handle of type Box^
```

No object is created by this statement, just the tracking handle, aBox. The aBox variable is initialized by default with nullptr so it does not point to anything yet. In contrast, a variable of a value class type always contains an object.

The next statement creates a handle to a new Box object.

```
Box^ newBox = gcnew Box(10, 15, 20);
```

The constructor accepting three arguments is called to create the Box object on the heap, and the address is stored in the handle, newBox. As you know, objects of ref class types are always created on the CLR heap and are referenced generally using a handle.

You create a Box object by calling the no-arg constructor, and store its address in aBox.

```
aBox = gcnew Box; // Initialize with default Box
```

This object has the Length, Width, and Height fields set to 1.0.

Finally, you output the volumes of the two Box objects you have created.

```
Console::WriteLine(L"Default box volume is {0}", aBox->Volume());
Console::WriteLine(L"New box volume is {0}", newBox->Volume());
```

Because aBox and newBox are handles, you use the -> operator to call the Volume() function for the objects to which they refer.

## Defining a Copy Constructor for a Reference Class Type

You are unlikely to be doing it very often, but if you do pass objects of a reference class type to a function by value, you must implement a public copy constructor; this situation can arise with the Standard Template Library implementation for the CLR, which you will learn about in Chapter 10. The parameter to the copy constructor must be a const reference, so you would define the copy constructor for the Box class like this:

```
Box(const Box% box) : Length(box.Length), Width(box.Width), Height(box.Height)
{}
```

In general, the form of the copy constructor for a ref class T that allows a ref type object of type T to be passed by value to a function is:

```
T(const T% t)
{
// Code to make the copy...
}
```

Occasionally, you may also need to implement a copy constructor that takes an argument that is a handle. Here's how you could do that for the Box class:

```
Box(const Box^ box) : Length(box->Length), Width(box->Width), Height(box->Height)
{}
```

As you can see, there is little difference between this and the previous version.

## Class Properties

A property is a member of either a value class or a reference class that you access as though it were a field, but it really isn't a field. The primary difference between a property and a field is that the name of a field refers to a storage location, whereas the name of a property does not — it calls a function. A property has `get()` and `set()` accessor functions to retrieve and set its value, respectively, so when you use a property name to obtain its value, behind the scenes, you are calling the `get()` function for the property, and when you use the name of a property on the left of an assignment statement, you are calling its `set()` function. If a property only provides a definition for the `get()` function, it is called a **read-only property** because the `set()` function is not available to set the property value. A property may just have the `set()` function defined for it, in which case, it is described as a **write-only property**.

A class can contain two different kinds of properties: scalar properties and indexed properties. A scalar property is a single value accessed using the property name, whereas indexed properties are a set of values that you access using an index between square brackets following the property name. The `String` class has the scalar property, `Length`, that provides you with the number of characters in a string, and for a `String` object `str`, you access the `Length` property using the expression `str->Length` because `str` is a handle. Of course, to access a property with the name `MyProp` for a value class object stored in the variable `val`, you would use the expression `val.MyProp`, just like accessing a field. The `Length` property for a string is an example of a read-only property because no `set()` function is defined for it — you cannot set the length of a string because a `String` object is immutable. The `String` class also gives you access to individual characters in the string as indexed properties. For a string handle, `str`, you can access the third indexed property with the expression `str[2]`, which corresponds to the third character in the string.

Properties can be associated with, and specific to, a particular object, in which case, the properties are described as instance properties. The `Length` property for a `String` object is an example of an instance property. You can also specify a property as `static`, in which case, the property is associated with the class, and the property value will be the same for all objects of the class type. Let's explore properties in a little more depth.

### Defining Scalar Properties

A scalar property has a single value and you define a scalar property in a class using the `property` keyword. The `get()` function for a scalar property must have a return type that is the same as the property type, and the `set()` function must have a parameter of the same type as the property. Here's an example of a property in the `Height` value class that you saw earlier.

```cpp
value class Height
{
    private:
    // Records the height in feet and inches
    int feet;
    int inches;
    literal int inchesPerFoot = 12;
    literal double inchesToMeters = 2.54/100;

    public:
```
