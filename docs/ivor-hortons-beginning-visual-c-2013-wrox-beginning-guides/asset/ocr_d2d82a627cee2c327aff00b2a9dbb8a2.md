```
double m_Length;
double m_Width;
double m_Height;
});
```

The CandyBox.h header file should contain:

```
// CandyBox.h in Ex9_03
#pragma once
#include <cstring>      // For strlen() and strcpy()
#include <iostream>
#include "Box.h"

class CCandyBox : public CBox
{
public:
    char* m_Contents;

    // Constructor to set dimensions and contents
    // with explicit call of CBox constructor
    CCandyBox(double lv, double wv, double hv, const char* str = "Candy") : CBox(lv, wv, hv)
    {
        std::cout << "CCandyBox constructor2 called" << std::endl;
        size_t length = (strlen(str) + 1);
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    // Constructor to set contents
    // calls default CBox constructor automatically
    explicit CCandyBox(const char* str = "Candy")
    {
        std::cout << "CCandyBox constructor1 called" << std::endl;
        size_t length = (strlen(str) + 1);
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    CCandyBox(const CCandyBox& box) = delete;
    CCandyBox& operator=(const CCandyBox& box) = delete;    // Destructor
    ~CCandyBox()
    {
        delete[] m_Contents;
    }
};
```

The #include directive for the iostream header is not strictly necessary here because Box.h contains the same code, but it does no harm to put them in. On the contrary, putting these statements in here also means that if you were to remove this code from Box.h because it was no longer required there, CandyBox.h would still compile.

The contents of Ex9_03.cpp are:

```
// Ex9_03.cpp
// Calling a base constructor from a derived class constructor
#include <iostream>   // For stream I/O
```