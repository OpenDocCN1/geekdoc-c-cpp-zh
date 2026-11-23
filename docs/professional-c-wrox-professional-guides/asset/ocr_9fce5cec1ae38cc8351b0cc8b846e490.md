You can also use static_cast to perform explicitly conversions that are allowed because of user-defined constructors or conversion routines. For example, if class A has a constructor that takes an object of class B, you can convert a B object to an A object with a static_cast. In most situations where you want this behavior, however, the compiler will perform the conversion automatically.

Another use for the static_cast is to perform downcasts in an inheritance hierarchy. For example:

```
class Base
{
public:
    Base() {}
    virtual ~Base() {}
};

class Derived : public Base
{
public:
    Derived() {}
    virtual ~Derived() {}
};

int main()
{
    Base* b;
    Derived* d = new Derived();
    b = d; // Don't need a cast to go up the inheritance hierarchy
    d = static_cast<Derived*>(b); // Need a cast to go down the hierarchy
    Base& br = *b;
    Derived& dr = derived;
    Derived& dr = static_cast<Derived&>(br);
    return 0;
}
```

Code snippet from Casts\StaticCast.cpp

These casts work with both pointers and references. They do not work with objects themselves.

Note that these casts with static_cast do not perform run-time type checking. They allow you to convert any Base pointer to a Derived pointer or Base reference to a Derived reference, even if the Base really isn't a Derived at run time. For example, the following code will compile and execute, but using the pointer d can result in potentially catastrophic failure, including memory overwrites outside the bounds of the object.

```
Base* b = new Base();
Derived* d = static_cast<Derived*>(b);
```

To perform the cast safely, with run-time type checking, use the dynamic_cast explained in a following section.

`static_cast`s are not all-powerful. You can't static_cast pointers of one type to pointers of another unrelated type. You can't static_cast directly objects of one type to objects of another type. You can't static_cast a const type to a non-const type. You can't static_cast pointers to ints. Basically, you can't do anything that doesn't make sense according to the type rules of C++.