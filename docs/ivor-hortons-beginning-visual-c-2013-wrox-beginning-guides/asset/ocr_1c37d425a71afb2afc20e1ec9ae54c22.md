for a base class when you define a derived class — it's as if the first line of the derived class definition had been:

```
class CCandyBox : private CBox
```

There always has to be an access specification for a base class that determines the status of the inherited members in the derived class. If you omit the access specification for a base class, the compiler assumes that it's private. If you change the definition of the CCandyBox class in CandyBox.h to the following,

```
class CCandyBox : public CBox
{
public:
    char* m_Contents;

    explicit CCandyBox(const char* str = "Candy")    // Constructor
    {
        size_t length = strlen(str) + 1;
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    CCandyBox(const CCandyBox& box) = delete;
    CCandyBox& operator=(const CCandyBox& box) = delete;

    ~CCandyBox()    // Destructor
    { delete[] m_Contents; }
};
```

the m_Length member is inherited in the derived class as public, and is accessible in the function main(). With the access specifier public for the base class, all the inherited members originally specified as public in the base class have the same access level in the derived class.

# ACCESS CONTROL UNDER INHERITANCE

The access to inherited members in a derived class needs to be looked at more closely. Let's consider the status of the private members of a base class in a derived class.

There was a good reason to choose the version of the class CBox with public data members in the previous example, rather than the more secure version with private data members. Although private data members of a base class are also members of a derived class, they remain private to the base class in the derived class, so function members defined in the derived class cannot access them. They are only accessible in the derived class through function members of the base class that are not private. You can demonstrate this very easily by changing all the CBox class data members to private and putting a volume() function in the derived class, CCandyBox:

```
// Version of the classes that will not compile
#include <cstring>    // For strlen() and strcpy_s()

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
```