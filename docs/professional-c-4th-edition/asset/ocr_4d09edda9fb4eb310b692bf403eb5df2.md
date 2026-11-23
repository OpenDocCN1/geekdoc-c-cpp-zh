NOTE Always use the override keyword on methods that are meant to overriding methods from a base class.

# The Truth about virtual

If a method is not virtual, you can still attempt to override it, but it will be wrong in subtle ways.

# Hiding Instead of Overriding

The following code shows a base class and a derived class, each with a single method. The derived class is attempting to override the method in the base class, but it is not declared to be virtual in the base class:

```
class Base
{
public:
    void go() { cout << "go() called on Base" << endl; }
};

class Derived : public Base
{
public:
    void go() { cout << "go() called on Derived" << endl; }
};
```

Attempting to call go() on a Derived object initially appears to work:

```
Derived myDerived;
myDerived.go();
```

The output of this call is, as expected, "go() called on Derived". However, because the method is not virtual, it is not actually overridden. Rather, the Derived class creates a new method, also called go(), that is completely unrelated to the Base class's method called go(). To prove this, simply call the method in the context of a Base pointer or reference:

```
Derived myDerived;
Base& ref = myDerived;
ref.go();
```

You would expect the output to be "go() called on Derived", but in fact, the output is "go() called on Base". This is because the ref variable is a Base reference and because the virtual keyword was omitted. When the go() method is called, it simply executes Base's go() method. Because it is not virtual, there is no need to consider whether a derived class has overridden it.

WARNING Attempting to override a non-virtual method hides the base class definition, and it will only be used in the context of the derived class.