It is good practice to always define destructors virtual. Suppose class Child is derived from class Parent and destructors are not virtual. Consider the following code:
`Parent* p = new Child;`
`...`
`delete p;`
When `delete` is invoked with `p`, `Parent`'s destructor is called, since `p` is declared a pointer for `Parent`, actually points to an object of `Child`, but `Child`'s destructor is never called. To fix the problem, define the destructor virtual in class `Parent`. Now, when `delete` is invoked with `p`, `Child`'s destructor is called and then `Parent`'s destructor is called, since constructors are virtual.

# 15.22 What is upcasting? What is downcasting?

# 15.23 When do you need to downcast an object from a base class type to a derived class type?

# 15.24 What will be the value in p1 after the following statements?

```
GeometricObject* p = new Rectangle(2, 3);
Circle* p1 = new Circle(2);
p1 = dynamic_cast<Circle*>(p);
```

# 15.25 Analyze the following code:

```
#include <iostream>
using namespace std;

class Parent
{
};

class Child: public Parent
{
public:
    void m()
    {
        cout << "invoke m" << endl;
    }
};

int main()
{
    Parent* p = new Child();

    // To be replaced in the questions below

    return 0;
}
```

a. What compile errors will you get if the highlighted line is replaced by the following code?
`(*p).m();`