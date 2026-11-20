```
{ return m_Length*m_Width*m_Height; }

// Constructor
CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0)
  :m_Length(lv), m_Width(wv), m_Height(hv) {}

protected:
  double m_Length;
  double m_Width;
  double m_Height;
};
```

The unshaded lines are the same as in the previous version of the CBox class. The CBox class is essentially as we had it in the previous example, except this time, you have specified that it is derived from the CContainer class. The Volume() function is fully defined within this class (as it must be if this class is to be used to define objects). The only other option would be to specify it as a pure virtual function, since it is pure in the base class, but then we couldn't create CBox objects.

You could define the CCan class in the Can.h header file like this:

```
// Can.h for Ex9_10
#pragma once
#include "Container.h"        // For CContainer definition
extern const double PI;        // PI is defined elsewhere

class CCan: public CContainer
{
  public:
    // Function to calculate the volume of a can
    virtual double Volume() const
    { return 0.25*PI*m_Diameter*m_Diameter*m_Height; }

    // Constructor
    CCan(double hv = 4.0, double dv = 2.0): m_Height(hv), m_Diameter(dv) {}

  protected:
    double m_Height;
    double m_Diameter;
};
```

The CCan class also defines a Volume() function based on the formula πr²h where b is the height of a can and r is the radius of the cross-section of a can. The volume is calculated as the height multiplied by the area of the base. The expression in the function definition assumes a global constant PI is defined, so we have the extern statement indicating that PI is a global variable of type const double that is defined elsewhere — in this program, it is defined in the Ex9_10.cpp file. Also notice that we redefined the ShowVolume() function in the CBox class, but not in the CCan class. You can see what effect this has when we get some program output.

You can exercise these classes with the following source file containing the main() function:

```
// Ex9_10.cpp
// Using an abstract class
#include "Box.h"              // For CBox and CContainer
#include "Can.h"              // For CCan (and CContainer)
```