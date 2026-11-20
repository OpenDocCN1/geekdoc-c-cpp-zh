# Virtual Destructors

A problem that arises when dealing with objects of derived classes using a pointer to a base class is that the correct destructor may not be called. You can see this happening by modifying the last example.

# TRY IT OUT Calling the Wrong Destructor

You need to add a public destructor that outputs a message to each of the classes in the example so that you can track which destructor is called when the objects are destroyed. The destructor for the CContainer class in the Container.h file for this example is:

```
~CContainer()
{
    std::cout << "CContainer destructor called" << std::endl;
}
```

The destructor for the CCan class in Can.h in the example is:

```
~CCan()
{
    std::cout << "CCan destructor called" << std::endl;
}
```

The CBox class destructor in Box.h should be:

```
~CBox()
{
    std::cout << "CBox destructor called" << std::endl;
}
```

The CGlassBox destructor in the GlassBox.h header file should be:

```
~CGlassBox()
{
    std::cout << "CGlassBox destructor called" << std::endl;
}
```

Finally, the source file Ex9_12.cpp for the program should be:

```
// Ex9_12.cpp
// Destructor calls with derived classes using objects via a base class pointer
#include "Box.h" // For CBox and CContainer
#include "Can.h" // For CCan (and CContainer)
#include "GlassBox.h" // For CGlassBox (and CBox, CContainer)
#include <iostream> // For stream I/O
using namespace std;

int main()
{
    // Pointer to abstract base class initialized with CBox object address
    CContainer* pC1 [new CBox{2.0, 3.0, 4.0}};
    CCan myCan{6.5, 3.0};
    CGlassBox myGlassBox{2.0, 3.0, 4.0};
    pC1->showVolume(); // Output the volume of CBox
    std::cout << "Delete CBox" << std::endl; // Now clean up the free store
    delete pC1; // Create CGlassBox dynamically
    pC1 = new CGlassBox{4.0, 5.0, 6.0}; // ...output its volume...
    pC1->showVolume();
    std::cout << "Delete CGlassBox" << std::endl;
    delete pC1; // ...and delete it
    pC1 = myCan; // Get myCan address in pointer
    pC1->showVolume(); // Output the volume of CCan
}
```