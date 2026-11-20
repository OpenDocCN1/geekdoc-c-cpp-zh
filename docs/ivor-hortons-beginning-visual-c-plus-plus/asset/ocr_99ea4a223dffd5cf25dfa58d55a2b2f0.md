That gives you enough of a toehold in output to continue with more C++/CLI examples. Now, you'll take a quick look at some of this in action.

# TRY IT OUT Formatted Output

Here's an example that calculates the price of a carpet in order to demonstrate output in a CLR console program:

![](bbox=[0.04, 0.24, 0.08, 0.3])

```
// Ex2_12.cpp : main project file.
// Calculating the price of a carpet
#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
    double carpetPriceSqYd = 27.95;
    double roomWidthd = 13.5;        // In feet
    double roomLength = 24.75;       // In feet
    const int feetPerYard = 3;
    double roomWidthYds = roomWidthd/feetPerYard;
    double roomLengthYds = roomLength/feetPerYard;
    double carpetPrice = roomWidthYds*roomLengthYds*carpetPriceSqYd;

    Console::WriteLine(L"Room size is {0:F2} yards by {1:F2} yards",
                       roomWidthYds, roomWidthYds);
    Console::WriteLine(L"Room area is {0:F2} square yards",
                       roomLengthYds*roomWidthYds);
    Console::WriteLine(L"Carpet price is ${0:F2}", carpetPrice);

    return 0;
}
```

code snippet Ex2_12.cpp

The output should be:

```
Room size is 8.25 yards by 4.50 yards
Room area is 37.13 square yards
Carpet price is $1037.64
```

# How It Works

The dimensions of the room are specified in feet whereas the carpet is priced per square yard, so you have defined a constant, feetPerYard, to use in the conversion from feet to yards. In the expression to convert each dimension, you are dividing a value of type double by a value of type int. The compiler will insert code to convert the value of type int to type double before carrying out the multiplication. After converting the room dimensions to yards, you calculate the price of the carpet by multiplying the dimensions in yards to obtain the area in square yards and multiplying that by the price per square yard.

The output statements use the f2 format specification to limit the output values to two decimal places. Without this, there would be more decimal places in the output that would be inappropriate, especially for the price. You could try removing the format specification to see the difference.