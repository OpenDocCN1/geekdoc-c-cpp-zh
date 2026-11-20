![](bbox=[0.153, 0.106, 0.796, 0.477])

FIGURE 14-13

I have already filled in the class name as CElement and selected CObject from the drop-down list as the base class. When you click the Finish button, the code for the class definition is generated:

```
#pragma once

// CElement command target

class CElement : public CObject
{
public:
    CElement();
    virtual ~CElement();
};
```

The only members that have been declared for you are a constructor and a virtual destructor, and skeleton definitions for these appear in the Element.cpp file. You can see that the Class Wizard has included a #pragma once directive to ensure that the contents of the header file cannot be included into another file more than once.

You can add the other element classes using essentially the same process. Because the other element classes have CElement rather than an MFC class as the base class, you should set the class category as C++ and the template as C++ class. Select the Virtual destructor option. For the CLine class, the Class Wizard dialog should look like Figure 14-14.