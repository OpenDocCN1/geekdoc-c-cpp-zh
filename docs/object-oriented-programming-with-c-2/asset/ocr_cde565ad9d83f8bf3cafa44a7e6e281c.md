# Overloaded Constructors In Single Level Inheritance

In the previous program, both base class and the derived class had only default constructor. We may have overloaded constructors in both the classes. If the base class contains only default constructor and derived class contains overloaded constructors, during the creation of all objects of the derived class with or without arguments (initial values), the default constructor in the base class gets executed and then the corresponding constructor in the derived class gets executed. What if the constructors in the base class are overloaded? How can we select the required constructor of the base class for execution?. Program 16.13 enlightens on this.

```
Program 16.13 To Illustrate Overloaded Constructors In Single Level Inheritance

#include <iostream.h>
#include <conio.h>

class alpha
{
    protected:
    int i;
    public:
    alpha()
    {
        i = 10;
    }
    alpha(int l)
    {
        i = l;
    }
};

class beta : public alpha
{
    private:
    int j;
    public:
    beta()
    {
        j = 20;
    }
    beta(int m)
    {
        j = m;
    }
    beta(int m, int n) : alpha(m)
```