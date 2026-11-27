```
```cpp
// ...
int main()
{
    Gap output;
    return 0;
}
```
```

# 11.46 What will the following program display?

```
```cpp
#include <iostream>
using namespace std;

class Base
{
public:
    Base() { cout << "Instantiating the base class\n"; }
    ~Base() { cout << "Destroying the base class\n"; }
};

class Derived : public Base
{
public:
    Derived() { cout << "Instantiating the derived class\n"; }
    ~Derived() { cout << "Destroying the derived class\n"; }
};

int main()
{
    Derived program;
    return 0;
}
```
```

# 11.13 Overriding Base Class Functions

CONCEPT: A derived class can override a member function of its base class by defining a derived class member function with the same name and parameter list.

![](bbox=[0.1, 0.76, 0.2, 0.85])

# Overriding Base Class Functions

It is often useful for a derived class to define its