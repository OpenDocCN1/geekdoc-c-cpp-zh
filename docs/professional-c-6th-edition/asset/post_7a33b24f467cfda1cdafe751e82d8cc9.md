
## Adding Overloads of virtual Base Class Member Functions to Derived Classes

It is possible to add new overloads of virtual base class member functions to derived classes. That is, you can add an overload of a virtual member function in the derived class with a new prototype but continue to inherit the base class version. This technique uses a using declaration to explicitly include the base class definition of the member function within the derived class. Here is an example:

```cpp
class Base
{
public:
    virtual void someFunction();
};

class Derived : public Base
{
public:
    using Base::someFunction; // Explicitly inherits the Base version.
    virtual void someFunction(int i); // Adds a new overload of someFunction().
    virtual void someOtherFunction();
};
```

> NOTE It is rare to find a member function in a derived class with the same name as a member function in the base class but using a different parameter list.

## Inherited Constructors

In the previous section, you saw the use of a using declaration to explicitly include the base class definition of a member function within a derived class. This works for normal class member functions, but also for constructors, allowing you to inherit constructors from base classes. Take a look at the following definitions for the Base and Derived classes:

```cpp
class Base
{
public:
    virtual ~Base() = default;
    Base() = default;
    explicit Base(int i) {}
};

class Derived : public Base
{
public:
    explicit Derived(int i) : Base(i) {}
};
```

The only thing the Derived constructor is doing is passing its parameter to a Base constructor.

You can construct a Base object only with the provided Base constructors, either the default constructor or the constructor accepting an int. On the other hand, constructing a Derived object can happen only with the provided derived constructor, which requires a single integer as argument. You cannot construct Derived objects using the default constructor from the Base class. Here is an example:

```cpp
Base base { 1 }; // OK, calls integer Base ctor.
Derived derived1 { 2 }; // OK, calls integer Derived ctor.
Derived derived2; // Error, Derived does not have a default ctor.
```

As the Derived constructor is just passing its parameter to a Base constructor and isn't doing anything else, you can simply inherit the Base constructors explicitly with a using declaration in the Derived class as follows:

```cpp
class Derived : public Base
{
public:
    using Base::Base;
};
```

The using declaration inherits all constructors from Base, so now you can construct Derived objects in the following ways:

```cpp
Derived derived1 { 2 }; // OK, calls inherited integer Base ctor.
Derived derived2; // OK, calls inherited default Base ctor.
```

The inherited constructors in a derived class have the same access specifier (public, protected, or private) as the constructors in the base class. Inherited constructors that are explicitly deleted with =delete in the base class are deleted in the derived class as well.

### Hiding of Inherited Constructors

The Derived class can define a constructor with the same parameter list as one of the inherited constructors in the Base class. In this case, the constructor of the Derived class takes precedence over the inherited constructor. In the following example, the Derived class inherits all constructors, from the Base class with the using declaration. However, because the Derived class defines its own constructor with a single parameter of type float, the inherited constructor from the Base class with a single parameter of type float is hidden.

```cpp
class Base
{
public:
    virtual ~Base() = default;
    Base() = default;
    explicit Base(std::string_view str) {}
    explicit Base(float f) {}
};

class Derived : public Base
{
public:
    using Base::Base;
    explicit Derived(float f) {} // Hides inherited float Base ctor.
};
```

With this definition, objects of Derived can be created as follows:

```cpp
Derived derived1 { "Hello" }; // OK, calls inherited string_view Base ctor.
Derived derived2 { 1.23f }; // OK, calls float Derived ctor.
Derived derived3; // OK, calls inherited default Base ctor.
```

A few restrictions apply to inheriting constructors from a base class with a using declaration.

- When you inherit a constructor from a base class, you inherit all of them. It is not possible to inherit only a subset of the constructors of a base class.

- When you inherit constructors, they are inherited with the same access specification as they have in the base class, irrespective of which access specification the using declaration is under.

### Inherited Constructors and Multiple Inheritance

Another restriction with inheriting constructors is related to multiple inheritance. It's not possible to inherit constructors from one of the base classes if another base class has a constructor with the same parameter list, because this leads to ambiguity. To resolve this, the Derived class needs to explicitly define the conflicting constructors. For example, the following Derived class tries to inherit all constructors from both Base1 and Base2, which results in an ambiguity for the float-based constructors.

```cpp
class Base1
{
public:
    virtual ~Base1() = default;
    Base1() = default;
    explicit Base1(float f) {}
};
```

```cpp
class Base2
{
public:
    virtual ~Base2() = default;
    Base2() = default;
    explicit Base2(std::string_view str) {}
    explicit Base2(float f) {}
};
```

```cpp
class Derived : public Base1, public Base2
{
public:
    using Base1::Base1;
    using Base2::Base2;
    explicit Derived(char c) {}
};
```

```cpp
int main()
{
    Derived d { 1.2f }; // Error, ambiguity.
}
```

The first using declaration in Derived inherits all constructors from Base1. This means that Derived gets the following constructor:

```cpp
Derived(float f); // Inherited from Base1.
```

The second using declaration in Derived tries to inherit all constructors from Base2. However, this means that Derived gets a second Derived(float) constructor. The problem is solved by explicitly declaring conflicting constructors in the Derived class as follows:

```cpp
class Derived : public Base1, public Base2
{
public:
    using Base1::Base1;
    using Base2::Base2;
    explicit Derived(char c) {}
    explicit Derived(float f) {}
};
```

The Derived class now explicitly declares a constructor with a single parameter of type float, solving the ambiguity. If you want, this explicitly declared constructor in the Derived class accepting a float argument can still forward the call to both the Base1 and Base2 constructors in its ctor-initializer follows:

```cpp
Derived::Derived(float f) : Base1 { f }, Base2 { f } {}
```

### Initialization of Data Members

When using inherited constructors, make sure that all data members are properly initialized. For example, take the following new definitions for Base and Derived. These definitions do not properly initialize the m_int data member in all cases, and, as you know, uninitialized data members are not recommended.

```cpp
class Base
{
public:
    virtual ~Base() = default;
    explicit Base(std::string_view str) : m_str { str } {}
private:
    std::string m_str;
};
```

```cpp
class Derived : public Base
{
public:
    using Base::Base;
    explicit Derived(int i) : Base { "" }, m_int { i } {}
private:
    int m_int;
};
```

You can create a Derived object as follows:

```cpp
Derived s1 { 2 };
```

This calls the Derived(int) constructor, which initializes the m_int data member of the Derived class and calls the Base constructor with an empty string to initialize the m_str data member.

Because the Base constructor is inherited in the Derived class, you can also construct a Derived object as follows:

```cpp
Derived s2 { "Hello World" };
```

This calls the inherited Base constructor in the Derived class. However, this inherited Base constructor only initializes m_str of the Base class and does not initialize m_int of the Derived class, leaving it in an uninitialized state. This is not recommended!

The solution in this case is to use in-class member initializers, which are discussed in Chapter 8. The following code uses an in-class member initializer to initialize m_int to 0. Of course, the Derived(int) constructor can still change this and initialize m_int to the constructor parameter i.

```cpp
class Derived : public Base
{
public:
    using Base::Base;
    explicit Derived(int i) : Base { "" }, m_int { i } {}
private:
    int m_int { 0 };
};
```

## Special Cases in Overriding Member Functions

Several special cases require attention when overriding a member function. This section outlines the cases that you are likely to encounter.

### The Base Class Member Function Is static

In C++, you cannot override a static member function. For the most part, that's all you need to know. There are, however, a few corollaries that you need to understand.

First of all, a member function cannot be both static and virtual. This is the first clue that attempting to override a static member function will not do what you intend it to do. If you have a static member function in your derived class with the same name as a static member function in your base class, you actually have two separate member functions.

The following code shows two classes that both happen to have static member functions called beStatic(). These two member functions are in no way related.

```cpp
class BaseStatic
{
public:
    static void beStatic() { println("BaseStatic being static."); }
};

class DerivedStatic : public BaseStatic
{
public:
    static void beStatic() { println("DerivedStatic keepin' it static."); }
};
```
