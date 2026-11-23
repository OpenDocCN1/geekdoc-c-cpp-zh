> NOTE If you don't need to do any work in your destructor, but you only want to make it virtual, you can explicitly default it. For example:
> 
> class Base
> {
> public:
>     virtual ~Base() = default;
> };

Note that since C++11, the generation of a copy constructor and copy assignment operator is deprecated if the class has a user-declared destructor, as mentioned in Chapter 8. If you still need a compiler-generated copy constructor or copy assignment operator in such cases, you can explicitly default them. This is not done in the examples in this chapter in the interest of keeping them concise and to the point.

> WARNING Unless you have a specific reason not to, or the class is marked as final, I recommend making all methods, including destructors but not constructors, virtual. Constructors cannot and need not be virtual because you always specify the exact class being constructed when creating an object.

# Preventing Overriding

C++ allows you to mark a method as final, which means that the method cannot be overridden in a derived class. Trying to override a final method results in a compilation error. Take the following Base class:

```
class Base
{
public:
    virtual ~Base() = default;
    virtual void someMethod() final;
};
```

Trying to override someMethod(), as in the following Derived class, results in a compilation error because someMethod() is marked as final in the Base class:

```
class Derived : public Base
{
public:
    virtual void someMethod() override; // Error
};
```