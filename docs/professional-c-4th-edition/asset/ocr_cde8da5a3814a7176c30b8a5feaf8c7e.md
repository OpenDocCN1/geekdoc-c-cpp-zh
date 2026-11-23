The Derived class now explicitly declares a constructor with a single parameter of type float, solving the ambiguity. If you want, this explicitly declared constructor in the Derived class accepting a float parameter can still forward the call to both the Base1 and Base2 constructors in its ctor-initializer as follows:

```
```cpp
Derived::Derived(float f) : Base1(f), Base2(f) {}
```
```

When using inherited constructors, make sure that all member variables are properly initialized. For example, take the following new definitions for Base and Derived. This example does not properly initialize the mInt data member in all cases, which is a serious error.

```
```cpp
class Base
{
public:
    virtual ~Base() = default;
    Base(std::string_view str) : mStr(str) {}
private:
    std::string mStr;
};
```
```

```
```cpp
class Derived : public Base
{
public:
    using Base::Base;
    Derived(int i) : Base("**"), mInt(i) {}
private:
    int mInt;
};
```
```

You can create a Derived object as follows:

```
```cpp
Derived sl(2);
```
```

This calls the Derived(int i) constructor, which initializes the mInt data member of the Derived class and calls the Base constructor with an empty string to initialize the mStr data member.

Because the Base constructor is inherited in the Derived class, you can also construct a Derived object as follows:

```
```cpp
Derived s2("Hello World");
```
```

This calls the inherited Base constructor in the Derived class. However, this inherited Base constructor only initializes mStr of the Base class, and does not initialize mInt of the Derived class, leaving it in an uninitialized state. This is not recommended!

The solution in this case is to use in-class member initializers, which are discussed in Chapter 8. The following code uses an in-class member initializer to initialize mInt to 0. The Derived(int i) constructor can still change this and initialize mInt to the constructor parameter i.

```
```cpp
class Derived : public Base
{
public:
    using Base::Base;
    Derived(int i) : Base("**"), mInt(i) {}
private:
    int mInt = 0;
};
```
```