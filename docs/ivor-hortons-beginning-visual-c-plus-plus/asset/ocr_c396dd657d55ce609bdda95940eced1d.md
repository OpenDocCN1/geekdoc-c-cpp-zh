# # TRY IT OUT Overloaded Operators in a Reference Class

This example defines Length as a reference class with the same set of overloaded operators as the value class version:

```
```cpp
// Ex8_16.cpp : main project file.

// Defining and using overloaded operator
#include "stdafx.h"
using namespace System;

ref class Length
{
private:
    int feet;
    int inches;

public:
    static initonly int inchesPerFoot = 12;

    // Constructor
    Length(int ft, int ins) : feet(ft), inches(ins) ()

    // A Length as a string
    virtual String^ ToString() override
    {
        return feet.ToString() + (1 == feet ? L" feet " : L" feet ") +
               inches + (1 == inches ? L" inch" : L" inches");
    }

    // Overloaded addition operator
    Length^ operator+(Length^ len)
    {
        int inchTotal = inches+len->inches+inchesPerFoot*(feet+len->feet);
        return gcnew Length(inchTotal/inchesPerFoot, inchTotal%inchesPerFoot);
    }

    // Overloaded divide operator - right operand type double
    static Length^ operator/(Length^ len, double x)
    {
        int ins = safe_cast<int>((len->feet*inchesPerFoot + len->inches)/x);
        return gcnew Length(ins/inchesPerFoot, ins%inchesPerFoot);
    }

    // Overloaded divide operator - both operands type Length
    static int operator/(Length^ len1, Length^ len2)
    {
        return (len1->feet*inchesPerFoot + len1->inches)/
               (len2->feet*inchesPerFoot + len2->inches);
    }

    // Overloaded remainder operator
    static Length^ operator%(Length^ len1, Length^ len2)
    {
```
```