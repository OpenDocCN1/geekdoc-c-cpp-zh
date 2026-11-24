without disclosing how it does it. However, as you can see in the preceding class declaration, one implementation detail is visible to the user: The concrete data representation of our ADT is listed in the private part. Nonetheless, the data representation is still considered hidden information in the sense that the compiler prohibits client code from accessing the data directly.

Here is a client program that manipulates two objects of class TimeOfDay. This program is written without knowing how the class is implemented.

```
//*************************************************
// A program to create two time objects
// and manipulate them.
//*************************************************
#include <iostream>
#include "TimeOfDay.h"       // For TimeOfDay class
using namespace std;
```