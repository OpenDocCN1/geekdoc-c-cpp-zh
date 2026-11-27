```
void setInches(int i)
{
    inches = i;
    simplify();
}
// Accessor functions
int getFeet() const
{
    return feet;
}
int getInches() const
{
    return inches;
}
// Overloaded operator functions
FeetInches operator + (const FeetInches &); // Overloaded +
FeetInches operator - (const FeetInches &); // Overloaded -
};
#endif
```

# Contents of FeetInches.cpp (Version 1)

```
// Implementation file for the FeetInches class
#include <cstdlib> // Needed for abs()
#include "FeetInches.h"

/******************************************************************
* Definition of member function simplify. This function *
* checks for values in the inches member greater than *
* twelve or less than zero. If such a value is found, *
* the numbers in feet and inches are adjusted to conform *
* to a standard feet & inches expression. For example, *
* 3 feet 14 inches would be adjusted to 4 feet 2 inches and *
* 5 feet -2 inches would be adjusted to 4 feet 10 inches. *
******************************************************************/

void FeetInches::simplify()
{
    if (inches >= 12)
    {
        feet += (inches / 12);
        inches = inches % 12;
    }
    else if (inches < 0)
    {
        feet -= ((abs(inches) / 12) + 1);
        inches = 12 - (abs(inches) % 12);
    }
}

/******************************************************************
// Overloaded binary + operator. *
******************************************************************/
```