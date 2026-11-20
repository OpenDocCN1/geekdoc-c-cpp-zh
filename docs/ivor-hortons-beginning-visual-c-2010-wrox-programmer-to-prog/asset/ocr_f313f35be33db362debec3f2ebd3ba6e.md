```
```cpp
// Ex9_09.cpp
// Using a reference to call a virtual function
#include <iostream>
#include "GlassBox.h"    // For CBox and CGlassBox
using std::cout;
using std::endl;

void Output(const CBox& aBox);   // Prototype of function

int main()
{
   CBox myBox(2.0, 3.0, 4.0);    // Declare a base box
   CGlassBox myGlassBox(2.0, 3.0, 4.0); // Declare derived box of same size

   Output(myBox);                // Output volume of base class object
   Output(myGlassBox);           // Output volume of derived class object
   cout << endl;
   return 0;
}

void Output(const CBox& aBox)
{
   aBox.ShowVolume();
}
```
```

Box.h and GlassBox.h for this example have the same contents as for the previous example.

# How It Works

The function main() now basically consists of two calls of the function Output(), the first with an object of the base class as argument and the second with an object of the derived class. Because the parameter is a reference to the base class, Output() accepts objects of either class as an argument, and the appropriate version of the virtual function Volume() is called, depending on the object that is initializing the reference.

The program produces exactly the same output as the previous example, demonstrating that the virtual function mechanism does indeed work through a reference parameter.

# Incomplete Class Definitions

At the beginning of the previous example, you have the prototype declaration for the Output() function. To process this declaration, the compiler needs to have access to the definition of the CBox class because the parameter is of type CBox&. In this case, the definition of the CBox class is available at this point because you have a #include directive for GlassBox.h that has its own #include directive for Box.h.

However, there may be situations where you have such a declaration and the class definition cannot be included in this way, in which case, you would need some other way to at least identify that the name CBox refers to a class type. In this situation, you could provide an incomplete definition