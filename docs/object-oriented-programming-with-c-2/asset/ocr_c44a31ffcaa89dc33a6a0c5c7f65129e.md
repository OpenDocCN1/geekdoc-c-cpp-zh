```
class B : virtual public A
{
};

class C : public virtual A
{
};
```

Note that the keywords virtual and public can be interchanged.

```
class D : public B, public C
{
};
```

# EXAMPLE

Consider the following situation. The class publisher is the base class for the classes distributor and author. In turn the classes distributor and author are the base classes for the class book.

![](bbox=[0.35, 0.38, 0.6, 0.56])

This is a perfect example, which calls for virtual base classes concept since there are two paths for the book class to inherit the members of publisher class, i.e., through distributor and author classes thereby giving rise to ambiguity error. Making the class publisher as the virtual base class for the book class eliminates the ambiguity problem.

# Program 16.7 To Illustrate Virtual Base Class

```
#include <iostream.h>

class publisher
{
protected:
    char pname[20];
public:
    void get();
    void display();
};
```