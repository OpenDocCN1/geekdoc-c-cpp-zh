```
std::cout << "CCandyBox constructor2 called" << std::endl;
size_t length{ strlen(str) + 1 };
m_Contents = new char[length];
strcpy_s(m_Contents, length, str);
}

// Constructor to set contents - calls default CBox constructor automatically
explicit CCandyBox(const char* str = "Candy*")
{
    std::cout << "CCandyBox constructor1 called" << std::endl;
    size_t length{ strlen(str) + 1 };
    m_Contents = new char[length];
    strcpy_s(m_Contents, length, str);
}

CCandyBox(const CCandyBox& box) = delete;
CCandyBox& operator=(const CCandyBox& box) = delete;

~CCandyBox()                                  // Destructor
{
    std::cout << "CCandyBox destructor called" << std::endl;
    delete[] m_Contents;
}
};
```

The code for main() in Ex9_04.cpp is:

```
// Ex9_04.cpp
// Using the protected access specifier
#include <iostream>                               // For stream I/O
#include "CandyBox.h"                             // For CBox and CCandyBox

int main()
{
    CCandyBox myCandyBox;
    CCandyBox myToffeeBox{ 2, 3, 4, "Stickjaw Toffee" };
    std::cout << "myCandyBox volume is " << myCandyBox.volume() << std::endl
              << "myToffeeBox volume is " << myToffeeBox.volume() << std::endl;

    // std::cout << myToffeeBox.m_Length;   // Uncomment this for an error

    return 0;
}
```

# How It Works

In this example you calculate the volumes of the two CCandyBox objects by invoking the volume() function that is a member of the derived class. This function accesses the inherited members m_Length, m_Width, and m_Height to produce the result. The members are declared as protected in the base class and remain protected in the derived class. The program produces the output:

+   CBox constructor called
+   CCandyBox constructor1 called
+   CBox constructor called
+   CCandyBox constructor2 called
+   myCandyBox volume is 1