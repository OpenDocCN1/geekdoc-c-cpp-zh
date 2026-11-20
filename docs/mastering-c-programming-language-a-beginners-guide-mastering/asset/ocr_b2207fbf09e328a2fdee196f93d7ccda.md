To provide the base class for a derived class, we utilize a class derivation list. A class derivation list takes the form and names one or more base classes.

```
class derivedclass: access-specifier baseclass
```

Where base-class is the name of a previously created class and access-specifier is one of public, protected, or private. It is private by default if the access-specifier is not used.

# Example:

```
#include <iostream>

using namespace std;

// Class-Base
class shape {
public:
void setWidth(int w) {
wd = w;
}
void setHeight(int h) {
hg = h;
}
}

protected:
int wd;
int hg;
};

// Derived-class
class rect: public shape {
public:
```