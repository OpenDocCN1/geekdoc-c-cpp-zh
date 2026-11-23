Earlier in this chapter it was advised to use the override keyword on member functions that are meant to override base class member functions. It's also possible to use the override keyword on a destructor. This makes sure that the compiler will trigger an error if the destructor in the base class is not virtual. You can combine virtual, override, and default. Here's an example:

```
class Derived : public Base
{
public:
    virtual ~Derived() override = default;
};
```

# Preventing Overriding

Besides marking an entire class as final, C++ also allows you to mark individual member functions as final. Such member functions cannot be overridden in a further derived class. For example, overriding someFunction() from the following Derived class in DerivedDerived results in a compilation error:

```
class Base
{
public:
    virtual ~Base() = default;
    virtual void someFunction();
};
class Derived : public Base
{
public:
    void someFunction() override final;
};
class DerivedDerived : public Derived
{
public:
    void someFunction() override; // Compilation error.
};
```

# INHERITANCE FOR REUSE

Now that you are familiar with the basic syntax for inheritance, it's time to explore one of the main reasons that inheritance is an important feature of the C++ language. Inheritance is a vehicle that allows you to leverage existing code. This section presents an example of inheritance for the purpose of code reuse.

# The WeatherPrediction Class

Imagine that you are given the task of writing a program to issue simple weather predictions, working with both Fahrenheit and Celsius. Weather predictions may be a little bit out of your area of expertise as a programmer, so you obtain a third-party current distance that was written to make weather predictions based on the current temperature and the current distance between Jupiter and Mars (hey, it's plausible). This third-party package is distributed as a compiled library to protect the intellectual