```
```cpp
class Derived : public Base
{
    public:
    virtual void someMethod(double d);
};
```
```

You can call someMethod() through a reference as follows:

```
```cpp
Derived myDerived;
Base& ref = myDerived;
ref.someMethod(1.1); // Calls Derived's version of someMethod()
```
```

This correctly calls the overridden someMethod() from the Derived class. Now, suppose you accidentally use an integer parameter instead of a double while overriding someMethod(), as follows:

```
```cpp
class Derived : public Base
{
    public:
    virtual void someMethod(int i);
};
```
```

This code does not override someMethod() from Base, but instead creates a new virtual method. If you try to call someMethod() through a reference as in the following code, someMethod() of Base is called instead of the one from Derived!

```
```cpp
Derived myDerived;
Base& ref = myDerived;
ref.someMethod(1.1); // Calls Base's version of someMethod()
```
```

This type of problem can happen when you start to modify the Base class but forget to update all derived classes. For example, maybe your first version of the Base class has a method called someMethod() accepting an integer. You then write the Derived class overriding this someMethod() accepting an integer. Later you decide that someMethod() in Base needs a double instead of an integer, so you update someMethod() in the Base class. It might happen that at that time, you forget to update the someMethod() methods in derived classes to also accept a double instead of an integer. By forgetting this, you are now actually creating a new virtual method instead of properly overriding the method.

You can prevent this situation by using the override keyword as follows:

```
```cpp
class Derived : public Base
{
    public:
    virtual void someMethod(int i) override;
};
```
```

This definition of Derived generates a compilation error, because with the override keyword you are saying that someMethod() is supposed to be overriding a method from a base class, but in the Base class there is no someMethod() accepting an integer, only one accepting a double.

The problem of accidentally creating a new method instead of properly overriding one can also happen when you rename a method in the base class, and forget to rename the overriding methods in derived classes.