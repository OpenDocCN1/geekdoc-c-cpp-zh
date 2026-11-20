This completes the CBox class, but you still need to define the global functions that implement operators to compare the volume of a CBox object with a numerical value.

# ADDING GLOBAL FUNCTIONS

You need to create a .cpp file that will contain the definitions for the global functions supporting operations on CBox objects. The file also needs to be part of the project. Click the Solution Explorer tab to display (you currently will have the Class View tab displayed) and right-click the Source Files folder. Select Add ➤ New Item... from the context menu to display the dialog. Choose the category as Code and the template as C++ File (.cpp) in the right pane of the dialog, and enter the file name as BoxOperators.

You can now enter the following code in the editor pane:

```
// BoxOperators.cpp
// CBox object operations that don't need to access private members
#include "Box.h"

// Function for testing if a constant is > a CBox object
bool operator>(const double& value, const CBox& aBox)
{
    return value > aBox.Volume();
}

// Function for testing if a constant is < CBox object
bool operator<(const double& value, const CBox& aBox)
{
    return value < aBox.Volume();
}

// Function for testing if CBox object is > a constant
bool operator>(const CBox& aBox, const double& value)
{
    return value < aBox;
}

// Function for testing if CBox object is < a constant
bool operator<(const CBox& aBox, const double& value)
{
    return value > aBox;
}

// Function for testing if a constant is >= a CBox object
bool operator>=(const double& value, const CBox& aBox)
{
    return value >= aBox.Volume();
}

// Function for testing if a constant is <= CBox object
bool operator<=(const double& value, const CBox& aBox)
{
    return value <= aBox.Volume();
}

// Function for testing if CBox object is >= a constant
bool operator>=(const CBox& aBox, const double& value)
{
    return value <= aBox;
}

// Function for testing if CBox object is <= a constant
bool operator<=(const CBox& aBox, const double& value)
{
    return value >= aBox;
}

// Function for testing if a constant is == CBox object
bool operator==(const double& value, const CBox& aBox)
{
    return value == aBox.Volume();
```