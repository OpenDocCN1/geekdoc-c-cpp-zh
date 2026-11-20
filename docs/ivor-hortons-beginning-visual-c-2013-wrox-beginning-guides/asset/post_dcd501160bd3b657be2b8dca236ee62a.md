
cluttered, so it’s better to use that when you only expect to be using your code in Visual C++. You will sometimes see the #ifndef/#endif combination written as:

```
#if !defined BOX_H
#define BOX_H
// Code that must not be included more than once
// such as the CBox class definition
#endif
```

The Box.cpp file that Class Wizard generated contains the following code:

```
#include "Box.h"

CBox::CBox()
{
}

CBox::~CBox()
{
}
```

The first line is an #include directive that inserts the contents of Box.h— the class definition — into this file, Box.cpp. This is necessary because the code in Box.cpp refers to the CBox class, and the class definition needs to be available to assign meaning to the name CBox.

## Adding Data Members

First, you can add the private data members m_Length, m_Width, and m_Height as type double. Right-click CBox in Class View and select Add ➝ Add Variable from the pop-up menu. You can then specify the name, type, and access for the first data member that you want to add to the class in the Add Member Variable Wizard dialog. The way you specify a new data member in this dialog is quite self-explanatory. The upper and lower limits for variables only applies when you are defining an MFC variable attached to a control. You can add a comment in the lower input field, if you wish. Clicking the Finish button adds the variable to the class definition along with any comment you supplied. You can repeat the process for the other two class data members, m_Width and m_Height. The class definition in Box.h will then look like this:

```
#pragma once

class CBox
{
public:
    CBox();
    ~CBox();

private:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

Of course, you could enter the declarations for these members manually. You always have the choice of whether or not you use the automation provided by the IDE. You can also delete anything manually that was generated automatically, but remember that both the .h and .cpp files will need to be changed sometimes. It’s a good idea to save all the files whenever you make manual changes.

If you look in Box.cpp you'll see that the Wizard has also added an initialization list to the constructor definition for the data members you have added, with each variable initialized to 0 using the old syntax for the initial values. You could change this to the new syntax if you prefer. You'll modify the constructor to do what you want next.

## Defining the Constructor

You need to change the declaration of the no-arg constructor in the class definition so that it has arguments with default values, so modify it to:

```
explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
```

Now, you're ready to implement it. Open the Box.cpp file, if it isn't open already, and modify the constructor definition to:

```
CBox::CBox(double lv, double wv, double hv) :
    m_Length {std::min(lv, wv)}, m_Width {std::max(lv, wv)}, m_Height {hv}
{
    if (lv < 0.0 || wv < 0.0 || hv < 0.0)
        throw "Negative dimension specified for CBox object.";
    // Ensure the length is < width is < length
    if (m_Height < m_Width)
    { // Height greater than length, so swap them
        std::swap(m_Height, m_Length);
    }
    else if (m_Height > m_Width)
    { // Height less than or equal to length but greater than width so swap
        std::swap(m_Height, m_Width);
    }
}
```

You'll need an #include directive for the algorithm header in Box.cpp. Remember that the default values for the parameters to a member function only appear in the member declaration in the class definition, not in the definition of the function. If you put them in the function definition, the code will not compile. You've seen this code already, so I won't discuss it again. It would be a good idea to save the file at this point by clicking the Save toolbar button. Get into the habit of saving the file if you're editing before you switch to something else. If you need to edit the constructor again, you can get to it easily by double-clicking its entry in the lower pane on the Class View tab.

Clicking a class name in Class View will cause the members of the class to be displayed in the lower pane. You can get to a member function's definition in a .cpp file or to its declaration in an .h file directly by right-clicking its name in the Class View pane and selecting the appropriate item from the context menu that appears.

## Adding Member Functions

You need to add the member functions you saw earlier to the CBox class. You defined several member functions within the class definition, so that these functions were automatically inline. First, add the #include directive for the utility header to Box.h and then add the following using declarations:

```
using std::rel_ops::operator==;
using std::rel_ops::operator!=;
using std::rel_ops::operator>;
using std::rel_ops::operator<=;
```

This makes the names of the templates for the comparison operators in the `std::rel_ops` namespace available. You should never add a "using namespace" to a header file so the only alternative to the declarations above would be to define the comparison operator functions yourself.

To add the `operator<()` function as inline, right-click `CBox` on the Class View tab and select Add C++ Add Function from the context menu. You can then enter the data defining the function in the dialog that is displayed, as Figure 8-8 shows.

![](img/a15a882028969bf2beb78a417e3d0eec_435_0.png)

### FIGURE 8-8

The drop-down lists for the Return Type and Parameter Type contain a limited range of types. If the type you want is not in the list, you just type it in. You must click the Add button to add the parameter. It will then appear in the parameter list to the right in the dialog. If you don't select the Inline option, the function definition will be in `Box.cpp`. Clicking Finish with Inline selected will create the skeleton for the function definition within the class definition. You must still edit the declaration in the `CBox` class definition to make the function `const` and to add the implementation to the function body. It should then look like this:

```
// Less-than operator for CBox objects
bool operator<(const CBox& aBox) const
{
    return volume() < aBox.volume();
}
```

You can add and implement the operator==() and volume() members that you saw earlier to the class definition in the same way:

```
// Operator function for == comparing CBox objects
bool operator==(const CBox& aBox) const
{
    return volume() == aBox.volume();
}

// Calculate the box volume
double volume() const
{
    return m_Length*m_Width*m_Height;
}
```

The templates in the utility header take care of the operator functions for !=, >, <, and >=. I'll return to those that compare CBox objects with numerical values in a moment.

You can now add the getHeight(), getWidth(), and getLength() functions that you saw earlier as inline class members. I'll leave it to you whether you use the Add ➤ Add Function menu option or enter them directly.

Enter the operator functions for add, multiply, and divide operations using the Add Member Function Wizard because the practice will be useful. Right-click CBox in the Class View tab and select the Add ➤ Add Function menu item from the context menu, as before. You can then enter the details of the operator+() function in the dialog that appears, as Figure 8-9 shows.

![](img/a15a882028969bf2beb78a417e3d0eec_436_0.png)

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
    double volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    double getLength() const { return m_Length; }
    double getWidth() const { return m_Width; }
    double getHeight() const { return m_Height; }
}
```
