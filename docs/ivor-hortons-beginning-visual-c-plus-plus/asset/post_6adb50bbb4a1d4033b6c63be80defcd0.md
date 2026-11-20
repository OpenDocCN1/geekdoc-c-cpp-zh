
## TRY IT OUT Fixing the CGlassBox

To make this example work as originally hoped, you just need to add the keyword virtual to the definitions of the Volume() function in the two classes. You can try this in a new project, Ex9_07. Here's how the definition of CBox should be:

```cpp
// Box.h in Ex9_07
#pragma once
#include <iostream>
#include <string>
using std::endl;

class CBox // Base class
{
public:
  // Function to show the volume of an object
  void ShowVolume() const
  {
    cout << endl
         << "CBox usable volume is " << Volume();
  }

  // Function to calculate the volume of a CBox object
  virtual double Volume() const
  {
    return m_Length*m_Width*m_Height;
  }

  // Constructor
  CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0)
     :m_Length(lv), m_Width(wv), m_Height(hv) {}

protected:
  double m_Length;
  double m_Width;
  double m_Height;
};
```

The GlassBox.h header file contents should be:

```cpp
// GlassBox.h in Ex9_07
#pragma once
#include "Box.h"

class CGlassBox: public CBox // Derived class
{
public:
  // Function to calculate volume of a CGlassBox
  // allowing 15% for packing
  virtual double Volume() const
  {
    return 0.85*m_Length*m_Width*m_Height;
  }

  // Constructor
  CGlassBox(double lv, double wv, double hv): CBox(lv, wv, hv) {}
};
```

## How It Works

If you run this version of the program with just the little word virtual added to the definitions of Volume(), it produces this output:

```
CBox usable volume is 24
CBox usable volume is 20.4
```

This is now clearly doing what you wanted in the first place. The first call to the function ShowVolume() with the CBox object myBox calls the CBox class version of Volume(). The second call with the CGlassBox object myGlassBox calls the version defined in the derived class.

Note that although you have put the keyword virtual in the derived class definition of the function Volume(), it's not essential to do so. The definition of the base version of the function as virtual is sufficient. However, I recommend that you do specify the keyword for virtual functions in derived classes because it makes it clear to anyone reading the derived class definition that they are virtual functions and that they are selected dynamically.

For a function to behave as virtual, it must have the same name, parameter list, and return type in any derived class as the function has in the base class, and if the base class function is const, the derived class function must be, too. If you try to use different parameters or return types, or declare one as const and the other not, the virtual function mechanism won't work and the functions operate with static linkage that is established and fixed at compile time.

The operation of virtual functions is an extraordinarily powerful mechanism. You may have heard the term polymorphism in relation to object-oriented programming, and this refers to the virtual function capability. Something that is polymorphic can appear in different guises, like a werewolf, or Dr. Jekyll, or a politician before and after an election, for example. Calling a virtual function produces different effects depending on the kind of object for which it is being called.

Note that the Volume() function in the derived CGlassBox class actually hides the base class version from the view of derived class functions. If you wanted to call the base version of Volume() from a derived class function, you would need to use the scope resolution operator to refer to the function as CBox::Volume().

## Using Pointers to Class Objects

Using pointers with objects of a base class and of a derived class is an important technique. You can use a pointer to a base class type to store the address of a derived class object as well as that of a base class object. You can thus use a pointer of the type "pointer to base" to obtain different behavior with virtual functions, depending on what kind of object the pointer is pointing to. You'll see more clearly how this works by looking at an example.

## TRY IT OUT Pointers to Base and Derived Classes

You'll use the same classes as in the previous example, but make a small modification to the function main() so that it uses a pointer to a base class object. Create the Ex9_08 project with Box.h and GlassBox.h header files the same as in the previous example. You can copy the Box.h and GlassBox.h files from the Ex9_07 project to this project folder. Adding an existing file to a project is quite easy; you right-click Ex9_08 in the Solution Explorer tab, select Add ➤ Existing Item... from the pop-up menu; then select a file to add it to the project. You can select multiple files to add, if you want. When you have added the headers, modify Ex9_08.cpp to the following:

![](img/285328c3dc38864544b261ce1963585c_618_0.png)

```cpp
// Ex9_08.cpp
// Using a base class pointer to call a virtual function
#include <iostream>
#include "GlassBox.h"    // For CBox and CGlassBox
using std::cout;
using std::endl;

int main()
{
   CBox myBox(2.0, 3.0, 4.0);    // Declare a base box
   CGlassBox myGlassBox(2.0, 3.0, 4.0); // Declare derived box of same size
   CBox* pBox(nullptr);          // Declare a pointer to base class objects

   pBox = &myBox;                // Set pointer to address of base object
   pBox->ShowVolume();           // Display volume of base box
   pBox = &myGlassBox;           // Set pointer to derived class object
   pBox->ShowVolume();           // Display volume of derived box

   cout << endl;
   return 0;
}
```

## How It Works

The classes are the same as in example Ex9_07.cpp, but the function main() has been altered to use a pointer to call the function ShowVolume(). Because you are using a pointer, you use the indirect member selection operator, ->, to call the function. The function ShowVolume() is called twice, and both calls use the same pointer to base class objects, pBox. On the first occasion, the pointer contains the address of the base object, myBox, and on the occasion of the second call, it contains the address of the derived class object, myGlassBox.

The output produced is as follows:

```
CBox usable volume is 24
CBox usable volume is 20.4
```

This is exactly the same as that from the previous example, where you used explicit objects in the function call.

You can conclude from this example that the virtual function mechanism works just as well through a pointer to a base class, with the specific function being selected based on the type of object being pointed to. This is illustrated in Figure 9-4.

![](img/285328c3dc38864544b261ce1963585c_619_0.png)

FIGURE 9-4

This means that, even when you don't know the precise type of the object pointed to by a base class pointer in a program (when a pointer is passed to a function as an argument, for example), the virtual function mechanism ensures that the correct function is called. This is an extraordinarily powerful capability, so make sure you understand it. Polymorphism is a fundamental mechanism in C++ that you will find yourself using again and again.

## Using References with Virtual Functions

If you define a function with a reference to a base class as a parameter, you can pass an object of a derived class to it as an argument. When your function executes, the appropriate virtual function for the object passed is selected automatically. We could see this happening by modifying the function `main()` in the last example to call a function that has a reference as a parameter.

> TRY IT OUT Using References with Virtual Functions

Let's move the call to `ShowVolume()` into a separate function and call that separate function from `main()`:

```cpp
// Ex9_09.cpp
// Using a reference to call a virtual function
#include <iostream>
#include "GlassBox.h" // For CBox and CGlassBox
using std::cout;
using std::endl;

void Output(const CBox& aBox); // Prototype of function

int main()
{
   CBox myBox(2.0, 3.0, 4.0); // Declare a base box
   CGlassBox myGlassBox(2.0, 3.0, 4.0); // Declare derived box of same size

   Output(myBox); // Output volume of base class object
   Output(myGlassBox); // Output volume of derived class object
   cout << endl;
   return 0;
}

void Output(const CBox& aBox)
{
   aBox.ShowVolume();
}
```

Box.h and GlassBox.h for this example have the same contents as for the previous example.

## How It Works

The function main() now basically consists of two calls of the function Output(), the first with an object of the base class as argument and the second with an object of the derived class. Because the parameter is a reference to the base class, Output() accepts objects of either class as an argument, and the appropriate version of the virtual function Volume() is called, depending on the object that is initializing the reference.

The program produces exactly the same output as the previous example, demonstrating that the virtual function mechanism does indeed work through a reference parameter.

## Incomplete Class Definitions

At the beginning of the previous example, you have the prototype declaration for the Output() function. To process this declaration, the compiler needs to have access to the definition of the CBox class because the parameter is of type CBox&. In this case, the definition of the CBox class is available at this point because you have a #include directive for GlassBox.h that has its own #include directive for Box.h.

However, there may be situations where you have such a declaration and the class definition cannot be included in this way, in which case, you would need some other way to at least identify that the name CBox refers to a class type. In this situation, you could provide an incomplete definition
