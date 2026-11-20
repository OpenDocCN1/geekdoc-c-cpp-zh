

```cpp
// Create a height from inches value
Height(int ins)
{
    feet = ins / inchesPerFoot;
    inches = ins % inchesPerFoot;
}
```

```cpp
// Create a height from feet and inches
Height(int ft, int ins) : feet(ft), inches(ins) {}
```

```cpp
// The height in meters as a property
property double meters
{
    // Returns the property value
    double get()
    {
        return inchesToMeters * (feet * inchesPerFoot + inches);
    }

    // You would define the set() function for the property here...
}
```

```cpp
// Create a string representation of the object
virtual String^ ToString() override
{
    return feet + L" feet " + inches + L" inches";
}
```

The Height class now contains a property with the name meters. The definition of the get() function for the property appears between the braces following the property name. You would put the set() function for the property here, too, if there were one. Note that there is no semicolon following the braces that enclose the get() and set() function definitions for a property. The get() function for the meters property makes use of a new literal class member, inchesToMeters, to convert the height in inches to meters. Accessing the meters property for an object of type Height makes the height available in meters. Here's how you could do that:

```cpp
Height ht(6, 8);    // Height of 6 feet 8 inches
Console::WriteLine(L"The height is {0} meters.", ht.meters);
```

The second statement outputs the value of ht in meters using the expression ht.meters.

You are not obliged to define the get() and set() functions for a property inline; you can define them outside the class definition in a .cpp file. For example, you could specify the meters property in the Height class like this:

```cpp
value class Height
{
    // Code as before...

public:
    // Code as before...

    // The height in meters
    property double meters
    {
        double get();    // Returns the property value
        // You would define the set() function for the property here...
    }

    // Code as before...
};
```

```cpp
double Height::meters::get()
{
    return inchesToMeters * (feet * inchesPerFoot + inches);
}
```

The Height qualifier indicates that this function definition belongs to the Height class, and the meters qualifier indicates the function is for the meters property in the class.

Of course, you can define properties for a reference class. Here's an example:

```cpp
ref class Weight
{
private:
    int lbs;
    int oz;

public:
    property int pounds
    {
        int get() { return lbs; }
        void set(int value) { lbs = value; }
    }

    property int ounces
    {
        int get() { return oz; }
        void set(int value) { oz = value; }
    }
};
```

Here, the pounds and ounces properties are used to provide access to the values of the private fields, lbs and oz. You can set values for the properties of a Weight object and access them subsequently like this:

```cpp
Weight^ wt(gcnew Weight);
wt->pounds = 162;
wt->ounces = 12;
Console::WriteLine(L"Weight is {0} lbs {1} oz.", wt->pounds, wt->ounces);
```

A variable accessing a ref class object is generally a handle, so you must use the -> operator to access properties of an object of a reference class type.

## Trivial Scalar Properties

You can define a scalar property for a class without providing definitions for the get() and set() functions, in which case, it is called a trivial scalar property. To specify a trivial scalar property, you just omit the braces containing the get() and set() function definitions and end the property declaration with a semicolon. Here's an example of a value class with trivial scalar properties:

```cpp
value class Point
{
public:
    property int x; // Trivial property
    property int y; // Trivial property
    virtual String^ ToString() override
    {
        return L"(" + x + L", " + y + L")"; // Returns "(x,y)"
    }
};
```

Default get() and set() function definitions are supplied automatically for each trivial scalar property, and these return the property value and set the property value to the argument of the type specified for the property. Private space is allocated to accommodate the property value behind the scenes.

Let's see some scalar properties working.

## TRY IT OUT Using Scalar Properties

This example uses three classes, two value classes, and a ref class:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_460_0.png)

```cpp
// Ex_16.cpp : main project file.
// Using scalar properties
#include "stdafx.h"
using namespace System;
// Class defining a person's height
value class Height
{
private:
    // Records the height in feet and inches
    int feet;
    int inches;

    literal int inchesPerFoot = 12;
    literal double inchesToMeters = 2.54/100;

public:
    // Create a height from inches value
    Height(int ins)
    {
        feet = ins / inchesPerFoot;
        inches = ins % inchesPerFoot;
    }

    // Create a height from feet and inches
    Height(int ft, int ins) : feet(ft), inches(ins) {}

    // The height in meters                                               // Scalar property
    property double meters
    {
        // Returns the property value
        double get()
        {
            return inchesToMeters * (feet * inchesPerFoot + inches);
        }
    }
    // You would define the set() function for the property here...

    // Create a string representation of the object
    virtual String^ ToString() override
    {
        return feet + L" feet " + inches + L" inches";
    }
};

// Class defining a person's weight
value class Weight
{
private:
    int lbs;
    int oz;

    literal int ouncesPerPound = 16;
    literal double lbsToKg = 1.0/2.2;

public:
    Weight(int pounds, int ounces)
    {
        lbs = pounds;
        oz = ounces;
    }

    property int pounds                                               // Scalar property
    {
        int get() { return lbs; }
        void set(int value) { lbs = value; }
    }
    property int ounces
    {
        int get() { return oz; }
        void set(int value) { oz = value; }
    }
    property double kilograms    // Scalar property
    {
        double get() { return lbsToKg * (lbs + oz / ouncesPerPound); }
    }
    virtual String^ ToString() override
    {
        return lbs + L" pounds " + oz + L" ounces";
    }
};

// Class defining a person
ref class Person
{
private:
    Height ht;
    Weight wt;

public:
    property String^ Name;    // Trivial scalar property
    Person(String^ name, Height h, Weight w) : ht(h), wt(w)
    {
        Name = name;
    }
    property Height height
    {
        Height get() { return ht; }
    }
    property Weight weight
    {
        Weight get() { return wt; }
    }
};

int main(array<System::String ^> ^args)
{
    Weight hisWeight(185, 7);
    Height hisHeight(6, 3);
    Person^ him(gcnew Person(L"Fred", hisHeight, hisWeight));

    Weight herWeight(105, 3);
    Height herHeight(5, 2);
    Person^ her(gcnew Person(L"Freda", herHeight, herWeight));

    Console::WriteLine(L"She is {0}", her->Name);
    Console::WriteLine(L"Her weight is {0:F2} kilograms.",
                       her->weight.kilograms);
    Console::WriteLine(L"Her height is {0} which is {1:F2} meters.",
                       her->height, her->height.meters);

    Console::WriteLine(L"He is {0}", him->Name);
    Console::WriteLine(L"His weight is {0}.", him->weight);
    Console::WriteLine(L"His height is {0} which is {1:F2} meters.",
                       him->height, him->height.meters);

    return 0;
}
```

This example produces the following output:

```
She is Freda
Her weight is 47.73 kilograms.
Her height is 5 feet 2 inches which is 1.57 meters.
He is Fred
His weight is 185 pounds 7 ounces.
His height is 6 feet 3 inches which is 1.91 meters.
```

## How it Works

The two value classes, Height and Weight, define the height and weight of a person. The Person class has fields of type Height and Weight to store the height and weight of a person, and the name of a person is stored in the Name property, which is a trivial property because no explicit get() and set() functions have been defined for it; it therefore has the default get() and set() functions. The values of the ht and wt fields are accessible through the read-only properties height and weight, respectively.

The first two statements in main() define Height and Weight objects, and these are then used to define him:

```cpp
Weight hisWeight(185, 7);
Height hisHeight(6, 3);
Person^ him(gcnew Person(L"Fred", hisHeight, hisWeight));
```

Height and Weight are value classes so the variables of these types store the values directly. Person is a reference class so him is a handle. The first argument to the Person class constructor is a string literal so the compiler arranges for a String object to be created from this, and the handle to this object is passed as the argument. The second and third arguments are the value class objects that you create in the first two statements. Of course, copies of these are passed as arguments because of the pass-by-value mechanism for function arguments. Within the Person class constructor, the assignment statement sets the value of the Name parameter, and the values of the two fields, ht and wt, are set in the initialization list. The only way to set a property is through an implicit call of its set() function; a property cannot be initialized in the initializer list of a constructor.

There is a similar sequence of three statements to those for him that define her. With two Person objects created on the heap, you first output information about her with these statements:

