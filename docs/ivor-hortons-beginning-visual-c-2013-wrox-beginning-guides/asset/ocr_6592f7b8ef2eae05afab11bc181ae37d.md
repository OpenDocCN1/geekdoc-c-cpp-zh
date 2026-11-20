```
m_Length {lv}, m_Width {wv}, m_Height {hv} {}
```

```
private:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

```
class CCandyBox : public CBox
{
public:
    char* m_Contents;

    // Function to calculate the volume of a CCandyBox object
    double volume() const    // Error - members not accessible
    { return m_Length*m_Width*m_Height; }

    // Rest of the code as before...
};
```

A program using these classes does not compile. The volume() function in CCandyBox attempts to access the private members of the base class, which is not legal, so the compiler will flag each instance with error C2248.

# TRY IT OUT Accessing Private Members of the Base Class

However, it is legal to call a public function in the base class. If you move the definition of volume() from CCandyBox to the public section of the base class, CBox, not only will the program compile, but you can call the function to obtain the volume of a CCandyBox object. Create a new Win32 project, Ex9_02, with the Box.h contents as the following:

```
// Box.h in Ex9_02
#pragma once

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length {lv}, m_Width {wv}, m_Height{hv} {}

    // Function to calculate the volume of a CBox object
    double volume() const
    { return m_Length*m_Width*m_Height; }

private:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

The CandyBox.h header in the project contains:

```
// Header file CandyBox.h in project Ex9_02
#pragma once
#include "Box.h"
```