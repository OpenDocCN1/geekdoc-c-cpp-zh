Next we need an implementation file that contains the class member function definitions. The implementation file for the Rectangle class is Rectangle.cpp.

# Contents of Rectangle.cpp

```
// File Rectangle.cpp -- Rectangle class function implementation file
#include "Rectangle.h"
//
// ****************************************************************
// Rectangle::setLength
//
// If the argument passed to the setLength function is zero or
// greater, it is copied into the member variable length, and true
// is returned. If the argument is negative, the value of length
// remains unchanged and false is returned.
// ****************************************************************
bool Rectangle::setLength(double len)
{
    bool validData = true;
    if (len >= 0) // If the len is valid
    length = len; // copy it to length
    else
    validData = false; // else leave length unchanged
    return validData;
}
//
// ****************************************************************
// Rectangle::setWidth
//
// If the argument passed to the setWidth function is zero or
// greater, it is copied into the member variable width, and true
// is returned. If the argument is negative, the value of width
// remains unchanged and false is returned.
// ****************************************************************
bool Rectangle::setWidth(double w)
```