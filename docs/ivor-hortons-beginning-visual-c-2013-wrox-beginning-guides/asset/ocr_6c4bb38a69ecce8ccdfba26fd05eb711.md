Figure 8-9 shows the dialog after the Add button has been clicked to add the parameter to the list. Inline is not selected in this instance. When you click Finish, the declaration for the function will be added to the class definition in the Box.h file and a skeleton definition for the function will be added to the Box.cpp file. The function needs to be declared as const, so you must add this keyword to the declaration of the operator+() function in the class definition, and to the function definition in Box.cpp. You must also add the code in the body of the function, like this:

```
CBox CBox::operator+(const CBox& aBox) const
{
    // New object has larger length and width and sum of the heights
    return CBox
    (std::max(m_Length, aBox.m_Length),
    std::max(m_Width, aBox.m_Width),
    m_Height + aBox.m_Height);
}
```

When you have repeated this process for the operator*() and operator/() functions that you saw earlier, the class definition in Box.h will look something like this:

```
#pragma once
#include <utility>
using namespace std::rel_ops;

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    ~CBox() {};

private:
    double m_Length;
    double m_Width;
    double m_Height;

public:
    // Less-than operator for CBox objects
    bool operator<(const CBox& aBox) const
    {
        return volume() < aBox.volume();
    }

    // Operator function for == comparing CBox objects
    bool operator==(const CBox& aBox) const
    {
        return volume() == aBox.volume();
    }

    // Calculate the box volume
    double volume()@@@remove MG OK I@@@ const
    {
        return m_Length*m_Width*m_Height;
    }

    double getLength() const { return m_Length; }
    double getWidth() const { return m_Width; }
    double getHeight() const { return m_Height; }
}
```