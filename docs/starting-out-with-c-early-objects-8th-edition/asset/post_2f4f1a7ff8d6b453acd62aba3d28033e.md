
Program 11-14 demonstrates the IntArray class's bounds-checking capability.

## Program 11-14

```
// This program demonstrates the bounds-checking
// capabilities of the IntArray class.
#include <iostream>
#include "intarray.h"
using namespace std;

int main()
{
    IntArray table(10);

   // Store values in the array
   for (int x = 0; x < table.size(); x++)
       table[x] = x;

   // Display the values in the array
   for (int x = 0; x < table.size(); x++)
       cout << table[x] << " ";
   cout << endl;

   cout << "Attempting to store outside the array bounds:\n";
   table[table.size()] = 0;

   return 0;
}
```

## Program Output

```
0 1 2 3 4 5 6 7 8 9
Attempting to store outside the array bounds:
ERROR: Subscript out of range.
```

## Checkpoint

- 11.14 Assume there is a class named Pet. Write the prototype for a member function of Pet that overloads the = operator.
- 11.15 Assume that dog and cat are instances of the Pet class, which has overloaded the = operator. Rewrite the following statement so it appears in function call notation instead of operator notation:
    dog = cat;
- 11.16 What is the disadvantage of an overloaded = operator returning void?
- 11.17 Describe the purpose of the this pointer.
- 11.18 The this pointer is automatically passed to what type of functions?
- 11.19 Assume there is a class named Animal, which overloads the = and + operators. In the following statement, assume cat, tiger, and wildcat are all instances of the Animal class:
    wildcat = cat + tiger;

Of the three objects, `wildcat`, `cat`, and `tiger`, which is calling the `operator+` function? Which object is passed as an argument into the function?

- 11.20 What does the use of a dummy parameter in a unary operator function indicate to the compiler?
- 11.21 Describe the values that should be returned from functions that overload relational operators.
- 11.22 What is the advantage of overloading the `<<` and `>>` operators?
- 11.23 What type of object should an overloaded `<<` operator function return?
- 11.24 What type of object should an overloaded `>>` operator function return?
- 11.25 If an overloaded `<<` or `>>` operator accesses a private member of a class, what must be done in that class's declaration?
- 11.26 Assume the class `NumList` has overloaded the `[]` operator. In the expression below, `list1` is an instance of the `NumList` class:

```
list1[25]
```

Rewrite this expression to explicitly call the function that overloads the `[]` operator.
- 11.27 When overloading a binary operator such as + or - as an instance member function of a class, what object is passed into the operator function's parameter?
- 11.28 Explain why overloaded prefix and postfix ++ and -- operator functions should return a value.
- 11.29 How does C++ tell the difference between an overloaded prefix and postfix ++ or -- operator function?
- 11.30 Overload the function call operator `()` (int i, int j) for the `IntArray` class of Program 11-13 to return the sum of all array entries in positions i through j.

## 11.7 Type Conversion Operators

**CONCEPT:** Special operator functions may be written to convert a class object to any other type.

As you've already seen, operator functions allow classes to work more like built-in data types. Another capability that operator functions can give classes is automatic type conversion.

Data type conversion happens “behind the scenes” with the built-in data types. For instance, suppose a program uses the following variables:

```
int i;
double d;
```

The following statement automatically converts the value in i to a double and stores it in d:

```
d = i;
```

Likewise, the following statement converts the value in d to an integer (truncating the fractional part) and stores it in i:

```
i = d;
```

The same functionality can also be given to class objects. For example, assuming `distance` is a `Length` object and `d` is a `double`, the following statement would conveniently store distance into a floating-point number stored in `d`, if `Length` is properly written:

```
d = distance;
```

To be able to use a statement such as this, an operator function must be written to perform the conversion. Here is an operator function for converting a `Length` object to a `double`:

```
Length::operator double() const
{
    return len_inches /12 + (len_inches %12) / 12.0;
}
```

This function computes the real decimal equivalent of a length measurement in feet. For example, a measurement of 4 feet 6 inches would be converted to the real number 4.5.

> NOTE: No return type is specified in the function header because the return type is inferred from the name of the operator function. Also, because the function is a member function, it operates on the calling object and requires no other parameters.

Program 11-15 demonstrates a modified version of the `Length` class with both a `double` and an `int` conversion operator. The `int` operator simply returns the number of inches of the `Length` object.

## Contents of Length2.h

```
#ifndef _LENGTH1_H
#define _LENGTH1_H
#include <iostream>
using namespace std;

class Length
{
private:
int len_inches;
public:
Length(int feet, int inches)
{
setLength(feet, inches);
}
Length(int inches){ len_inches = inches; }
int getFeet() const { return len_inches / 12; }
int getInches() const { return len_inches % 12; }
void setLength(int feet, int inches)
{
len_inches = 12 *feet + inches;
}
// Type conversion operators
operator double() const;
operator int() const { return len_inches; }

// Overloaded stream output operator
friend ostream &operator<<(ostream &out, Length a);
};
#endif
```

## Contents of Length2.cpp

```
#include "Length2.h"

//**********************************************************************
// Operator double converts Length to a double *
//**********************************************************************
Length::operator double() const
{
   return len_inches /12 + (len_inches %12) / 12.0;
}

//**********************************************************************
// Overloaded stream insertion operator << *
//**********************************************************************
ostream &operator<<(ostream& out, Length a)
{
   out << a.getFeet() << " feet, " << a.getInches() << " inches";
   return out;
}
```

## Program 11-15

```
// This program demonstrates the type conversion operators for
// the Length class.
#include "Length2.h"

#include <iostream>
#include <string>
using namespace std;

int main()
{
   Length distance(0);
   double feet;
   int inches;
   distance.setLength(4, 6);
   cout << "The Length object is " << distance << "." << endl;

   // Convert and print
   feet = distance;
   inches = distance;
   cout << "The Length object measures " << feet << " feet." << endl;
   cout << "The Length object measures " << inches << " inches."
      << endl;
   return 0;
}
```

## Program Output

The Length object is 4 feet, 6 inches.
The Length object measures 4.5 feet.
The Length object measures 54 inches.

## 11.8 Convert Constructors

**CONCEPT:** In addition to providing a means for the creation of objects, convert constructors provide a way for the compiler to convert a value of a given type to an object of the class.

A constructor that takes a single parameter of a type other than its class type can be regarded as converting its parameter into an object of its class. Such a constructor is called a *convert constructor*.

In addition to the function of creating objects of its class, a convert constructor provides the compiler with a way of performing implicit type conversions. Such type conversions will be performed by the compiler whenever a value of the constructor’s parameter type is given where a value of the class type is expected.

As a simple example, consider the class

```
class IntClass
{
private:
    int value;
public:
    // Convert constructor from int
    IntClass(int intValue)
    {
        value = intValue;
    }
    int getValue() const { return value; }
};
```

Since the constructor IntClass(int) takes a single parameter of a type other than IntClass, it is a convert constructor.

Convert constructors are automatically invoked by the compiler whenever the context demands a class object but a value of constructor’s parameter type is provided. This occurs in four different contexts:

- 1. An object of the class is initialized with a value of the convert constructor’s parameter type: for example

   IntClass intObject = 23;

- 2. An object of the class is assigned a value of the convert constructor’s parameter type: for example

   intObject = 24;

- 3. A function expecting a value parameter of the class type is instead passed a value of the constructor’s parameter type. For example, we may define a function

   void printValue(IntClass x)
   {
       cout << x.getValue();
   }
