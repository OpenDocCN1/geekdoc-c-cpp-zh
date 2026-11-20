You can now use this to store the address of a CBox object in an assignment in the usual way, using the address operator:

```
pBox = &cigar;        // Store address of CBox object cigar in pBox
```

As you saw when you used the this pointer in the definition of the Compare() member function, you can call a function using a pointer to an object. You can call the function Volume() for the pointer pBox in a statement like this:

```
cout << pBox->Volume();        // Display volume of object pointed to by pBox
```

Again, this uses the indirect member selection operator. This is the typical notation used by most programmers for this kind of operation, so from now on, I'll use it universally.

# TRY IT OUT Pointers to Classes

Let's try exercising the indirect member access operator a little more. We will use the example Ex7_10.cpp as a base, but change it a little.

```
// Ex7_13.cpp
// Exercising the indirect member access operator
#include <iostream>
using std::cout;
using std::endl;

class CBox
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
    {
        cout << endl << "Constructor called.";
        m_Length = lv;          // Set values of
        m_Width = bv;           // data members
        m_Height = hv;
    }

    // Function to calculate the volume of a box
    double Volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    // Function to compare two boxes which returns true
    // if the first is greater than the second, and false otherwise
    bool Compare(CBox* pBox) const
    {
        if(!pBox)
            return 0;
        return this->Volume() > pBox->Volume();
    }
};
```