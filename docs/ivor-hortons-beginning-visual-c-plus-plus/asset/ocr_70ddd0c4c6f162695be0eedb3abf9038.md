There always has to be an access specification for a base class that determines the status of the inherited members in the derived class. If you omit the access specification for a base class, the compiler assumes that it's private. If you change the definition of the CCandyBox class in CandyBox.h to the following,

```
class CCandyBox: public CBox
{
    public:
        char* m_Contents;

        CCandyBox(char* str = "Candy")    // Constructor
        {
            m_Contents = new char[ strlen(str) + 1 ];
            strcpy_s(m_Contents, strlen(str) + 1, str);
        }

        ~CCandyBox()                      // Destructor
        { delete[] m_Contents; }
};

```

the m_Length member is inherited in the derived class as public, and is accessible in the function main(). With the access specifier public for the base class, all the inherited members originally specified as public in the base class have the same access level in the derived class.

# ACCESS CONTROL UNDER INHERITANCE

The access to inherited members in a derived class needs to be looked at more closely. Consider the status of the private members of a base class in a derived class.

There was a good reason to choose the version of the class CBox with public data members in the previous example, rather than the later, more secure version with private data members. The reason was that although private data members of a base class are also members of a derived class, they remain private to the base class in the derived class, so member functions added to the derived class cannot access them. They are only accessible in the derived class through function members of the base class that are not in the private section of the base class. You can demonstrate this very easily by changing all the CBox class data members to private and putting a Volume() function in the derived class CCandyBox, so that the class definition is as follows:

```
// Version of the classes that will not compile
class CBox
{
    public:
        CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
            m_Length(lv), m_Width(wv), m_Height(hv) ()

    private:
        double m_Length;
        double m_Width;

```