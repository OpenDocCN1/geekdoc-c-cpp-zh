the function. Here the o object morphs into different types to invoke the appropriate function. Here it invokes the derived version. That is why the concept is called polymorphism.

If there were no dowork() function in the derived class, it would invoke the base class version:

```
#include <iostream>
class MyBaseClass
{
public:
virtual void dowork()
{
std::cout << "Hello from a base class." << '\n';
}
};
class MyDerivedClass : public MyBaseClass
{
public:
};
int main()
{
MyBaseClass* o = new MyDerivedClass;
o->dowork();
delete o;
}
```

Functions can be pure virtual by specifying the = 0; at the end of the function declaration. Pure virtual functions do not have definitions and are also called interfaces. Pure virtual functions must be re-defined in the derived class. Classes having at least

one pure virtual function are called abstract classes and cannot be instantiated. They can only be used as base classes. Example:

```
#include <iostream>
```