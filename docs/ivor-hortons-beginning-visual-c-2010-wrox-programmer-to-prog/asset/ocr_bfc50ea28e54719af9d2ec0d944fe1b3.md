parameter list are different functions. In other words, a `const` version of a function is an overload of a non-`const` version.

The class also contains the function `ShowVolume()`, which displays the volume of objects of derived classes. Because this is declared as `virtual`, it can be replaced in a derived class, but if it isn't, the base class version that you see here is called.

# Abstract Classes

A class containing a pure virtual function is called an abstract class. It's called abstract because you can't define objects of a class containing a pure virtual function. It exists only for the purpose of defining classes that are derived from it. If a class derived from an abstract class still defines a pure virtual function of the base as pure, it, too, is an abstract class.

You should not conclude, from the previous example of the `CContainer` class, that an abstract class can't have data members. An abstract class can have both data members and function members. The presence of a pure virtual function is the only condition that determines that a given class is abstract. In the same vein, an abstract class can have more than one pure virtual function. In this case, a derived class must have definitions for every pure virtual function in its base; otherwise, it, too, will be an abstract class. If you forget to make the derived class version of the `Volume()` function `const`, the derived class will still be abstract because it contains the pure virtual `Volume()` member function that is `const`, as well as the non-`const` `Volume()` function that you have defined.

# TRY IT OUT An Abstract Class

You could implement a `CCan` class, representing beer or cola cans, perhaps, together with the original `CBox` class, and derive both from the `CContainer` class that you defined in the previous section. The definition of the `CBox` class as a subclass of `CContainer` is as follows:

```
// Box.h for Ex9_10
#pragma once
#include "Container.h"    // For CContainer definition
#include <iostream>
using std::cout;
using std::endl;

class CBox: public CContainer    // Derived class
{
   public:
   // Function to show the volume of an object
   virtual void showVolume() const
   {
      cout << endl
           << "CBox usable volume is " << Volume();
   }

   // Function to calculate the volume of a CBox object
   virtual double Volume() const
```