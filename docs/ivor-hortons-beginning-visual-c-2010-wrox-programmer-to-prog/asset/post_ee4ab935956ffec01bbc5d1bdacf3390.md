
You might think that you can define each inline function in the .cpp file, and add the keyword inline to the function definitions, but the problem here is that inline functions end up not being “real” functions. Because the code from the body of each function has to be inserted directly at the position it is called, the definitions of the functions need to be available when the file containing calls to the functions is compiled. If they’re not, you’ll get linker errors and your program will not run. If you want member functions to be inline, you must include the function definitions in the .h file for the class. They can be defined either within the class definition, or immediately following it in the .h file. You should put any global inline functions you need into a .h file, and #include that file into any .cpp file that uses them.

To add the GetHeight() function as inline, right-click CBox on the Class View tab and select Add/Add Function... from the context menu. You then can enter the data defining the function in the dialog that is displayed, as Figure 8-11 shows.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_539_0.png)

### FIGURE 8-11

You can specify the return type to be double by selecting from the drop-down list, but you could equally well type it in. For a type that does not appear in the list, you can just enter it from the keyboard. Selecting the inline checkbox ensures that GetHeight() will be created as an inline function. Note the other options to declare a function as static, virtual, or pure. As you know, a static member function exists independently of any objects of a class. You’ll get to virtual and pure virtual functions in Chapter 9. The GetHeight() function has no parameters, so nothing further needs to be added. Clicking the OK button will add the function definition to the class definition in Box.h. If you repeat this process for the GetWidth(), GetLength(), and Volume() member functions, the CBox class definition in Box.h will look like this:

```
#pragma once
class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    ~CBox(void);
private:
    // Length of a box in inches
    double m_Length;
    // Width of a box in inches
    double m_Width;
    // Height of a box in inches
    double m_Height;
public:
    double GetHeight(void)
    {
        return 0;
    }
    double GetWidth(void)
    {
        return 0;
    }
    double GetLength(void)
    {
        return 0;
    }
    // Calculate the volume of a box
    double Volume(void)
    {
        return 0;
    }
};
```

An additional public section has been added to the class definition that contains the inline function definitions. You need to modify each of the definitions to provide the correct return value and to declare the functions to be const. For example, the code for the GetHeight() function should be changed to:

```
double GetHeight(void) const
{
    return m_Height;
}
```

You can change the definitions of the GetWidth() and GetLength() functions in a similar way. The Volume() function definition should be changed to:

```
double Volume(void) const
{
    return m_Length*m_Width*m_Height;
}
```

You could enter the other non-inline member functions directly in the editor pane that shows the code, but, of course, you can also use the Add Member Function Wizard to do it, and the practice will be useful. Right-click CBox in the Class View tab and select the Add/Add Function... menu item from the context menu, as before. You can then enter the details of the first function you want to add in the dialog that appears, as Figure 8-12 shows.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_541_0.png)

### FIGURE 8-12

Here, I have defined the operator+() function as public with a return type of CBox. The parameter type and name have also been entered in the appropriate fields. You must click the Add button to register the parameter as being in the parameter list before clicking the Finish button. This will also update the function signature shown at the bottom of the Add Member Function Wizard dialog. You could then enter details of another parameter, if there were more than one, and click Add once again to add it. I have also entered a comment in the dialog, and the Wizard will insert this in both Box.h and Box.cpp. When you click Finish, the declaration for the function will be added to the class definition in the Box.h file, and a skeleton definition for the function will be added to the Box.cpp file. The function needs to be declared as const, so you must add this keyword to the declaration of the operator+() function within the class definition, and to the definition of the function on Box.cpp. You must also add the code in the body of the function, like this:

```
CBox CBox::operator+(const CBox& aBox) const
{
  // New object has larger length and width of the two,
  // and sum of the two heights
  return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
              m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
              m_Height + aBox.m_Height);
}
```

You need to repeat this process for the operator*() and operator/() functions that you saw earlier. When you have completed this, the class definition in Box.h will look something like this:

```
#pragma once

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    ~CBox(void);

    double GetHeight(void) const { return m_Height; }
    double GetWidth(void) const { return m_Width; }
    double GetLength(void) const { return m_Length; }
    double Volume(void) const { return m_Length*m_Width*m_Height; }

    // Overloaded addition operator
    CBox operator+(const CBox& aBox) const;

    // Multiply a box by an integer
    CBox operator*(int n) const;

    // Divide one box into another
    CBox operator/(const CBox& aBox) const;

private:
    // Length of a box in inches
    double m_Length;

    // Width of a box in inches
    double m_Width;

    // Height of a box in inches
    double m_Height;
};
```

You can edit or rearrange the code in any way that you want — as long as it's still correct, of course. I have modified the code and removed the repeated public keyword occurrences so that the code occupies a bit less space on this page.

The contents of the Box.cpp file ultimately look something like this:

```
#include ".\Box.h"

CBox::CBox(double lv, double wv, double hv)
{
    lv = lv < 0.0 ? 1.0 : lv; // Ensure positive
    wv = wv < 0.0 ? 1.0 : wv; // dimensions for
    hv = hv <= 0.0 ? 1.0 : hv; // the object

    m_Length = lv>wv ? lv : wv; // Ensure that
    m_Width = wv<lv ? wv : lv; // length >= width
    m_Height = hv;
}
```

```
CBox::~CBox(void)
{
}
```

```
// Overloaded addition operator
CBox CBox::operator+(const CBox& aBox) const
{
    // New object has larger length and width of the two,
    // and sum of the two heights
    return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
                m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
                m_Height + aBox.m_Height);
}
```

```
// Multiply a box by an integer
CBox CBox::operator*(int n) const
{
    if(n%2)
        return CBox(m_Length, m_Width, n*m_Height); // n odd
    else
        return CBox(m_Length, 2.0*m_Width, (n/2)*m_Height); // n even
}
```

```
// Divide one box into another
CBox CBox::operator/(const CBox& aBox) const
{
    // Temporary for number in horizontal plane this way
    int tc1 = 0;
    // Temporary for number in a plane that way
    int tc2 = 0;

    tc1 = static_cast<int>((m_Length/aBox.m_Length))*
                           static_cast<int>((m_Width/aBox.m_Width)); // to fit this way
    tc2 = static_cast<int>((m_Length/aBox.m_Width))*
                           static_cast<int>((m_Width/aBox.m_Length)); // and that way

    //Return best fit
    return static_cast<int>((m_Height/aBox.m_Height))*(tc1>tc2 ? tc1 : tc2);
}
```

The bolded lines are those that you should have modified or added manually.

The very short functions, particularly those that just return the value of a data member, have their definitions within the class definition so that they are inline. If you take a look at ClassView by clicking on the tab, and then click the ▲ beside the CBox class name, you'll see that all the members of the class are shown in the lower pane.
