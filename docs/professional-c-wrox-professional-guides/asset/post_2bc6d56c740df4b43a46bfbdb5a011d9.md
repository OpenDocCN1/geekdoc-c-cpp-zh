
continue to inherit the superclass version. This technique uses the using keyword to explicitly include the superclass definition of the method within the subclass as follows:

```
class Super
{
    public:
    Super();
    virtual void someMethod();
};

class Sub : public Super
{
    public:
    Sub();
    using Super::someMethod; // Explicitly "inherits" the Super version
    virtual void someMethod(int i); // Adds a new version of someMethod
    virtual void someOtherMethod();
};
```

> It is rare to find a method in a subclass with the same name as a method in the superclass but using a different parameter list.

## The override Keyword

Sometimes, it is possible to accidentally create a new virtual method instead of overriding a method from the superclass. Take the following Super and Sub classes where Sub is properly overriding someMethod():

```
class Super
{
    public:
    Super();
    virtual void someMethod(double d);
};

class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(double d);
};
```

You can call someMethod() through a reference as follows:

```
Sub mySub;
Super& ref = mySub;
ref.someMethod(1); // Calls Sub's version of someMethod()
```

This will correctly call the overridden `someMethod()` from the `Sub` class. Now, suppose you used an integer parameter instead of a `double` while overriding `someMethod()` as follows:

```
class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(int i);
};
```

As seen in the previous section, this code will not override `someMethod()`, but will instead create a new `virtual` method. If you try to call `someMethod()` through a reference as in the following code, `someMethod()` of `Super` will be called instead of the one from `Sub`.

```
Sub mySub;
Super& ref = mySub;
ref.someMethod(1); // Calls Super's version of someMethod()
```

This type of problem can happen when you start to modify the `Super` class but forgot to update all subclasses. For example, maybe your first version of the `Super` class had a method called `someMethod()` accepting an integer. You then wrote the `Sub` subclass overriding this `someMethod()` accepting an integer. Later you decide that `someMethod()` in the `Super` class needs a `double` instead of an integer, so you update `someMethod()` in the `Super` class. It might happen that at that time, you forget to update the `someMethod()` methods in subclasses to also accept a `double` instead of an integer. By forgetting this, you are now actually creating a new `virtual` method instead of properly overriding the method.

You can prevent this situation by using the `override` keyword as follows:

```
class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(int i) override;
};
```

This definition of `Sub` will generate a compiler error, because with the `override` keyword you are saying that `someMethod()` is supposed to be overriding a method from the `Super` class, but in the `Super` class there is no `someMethod()` accepting an integer, only one accepting a `double`.

## C++ Inherited Constructors

In an earlier section you saw the use of the `using` keyword to explicitly include the superclass definition of a method within a subclass. This works perfectly for normal class methods, however, prior to C++11, it did not work for constructors. C++11 solves this and allows you to inherit base class constructors in your subclasses. Take a look at the following definition for the Super and Sub classes:

```cpp
class Super
{
    public:
        Super(const std::string& str);
};

class Sub : public Super
{
    public:
        Sub(int i);
};
```

You can construct a Super object only with the provided Super constructor, which requires a string as parameter. On the other hand, constructing a Sub object can happen only with the provided Sub constructor, which requires a single integer as parameter. You cannot construct Sub objects by using the constructor accepting a string defined in the Super class. For example:

```cpp
Super super("Hello"); // OK, calls string based Super ctor
Sub sub1(1); // OK, calls integer based Sub ctor
Sub sub2("Hello"); // Error, Sub does not inherit string Super ctor
```

If you would like the ability to construct Sub objects using the string based Super constructor, you can explicitly inherit the Super constructors in the Sub class as follows:

```cpp
class Sub : public Super
{
    public:
        using Super::Super;
        Sub(int i);
};
```

Now you can construct Sub objects in the following two ways:

```cpp
Sub sub1(1); // OK, calls integer based Sub ctor
Sub sub2("Hello"); // OK, calls inherited string based Super ctor
```

The Sub class can define a constructor with the same parameter list as one of the inherited constructors in the Super class. In this case, as with any override, the constructor of the Sub class takes precedence over the inherited constructor. In the following example, the Sub class inherits all constructors from the Super class with the using keyword. However, since the Sub class defines its own constructor with a single argument of type float, the inherited constructor from the Super class with a single argument of type float is overridden.

```cpp
class Super
{
    public:
        Super(const std::string& str);
        Super(float f);
};

class Sub : public Super
{
  public:
    using Super::Super;
    Sub(float f); // Overrides inherited float based Super ctor
};
```

With this definition, objects of Sub can be created as follows:

```cpp
Sub sub1("Hello"); // OK, calls inherited string based Super ctor
Sub sub2(1.23); // OK, calls float based Sub ctor
```

A few restrictions apply to inheriting constructors from a base class with the using clause. When you inherit a constructor from a base class, you inherit all of them. It is not possible to inherit only a subset of the constructors of a base class. A second restriction is related to multiple inheritance. It's not possible to inherit constructors from one of the base classes if another base class has a constructor with the same parameter list, because this will lead to ambiguity. To resolve this, the Sub class needs to explicitly define the conflicting constructors. For example, the following Sub class tries to inherit all constructors from both the Super1 and Super2 class, which results in a compiler error due to ambiguity of the float based constructors.

```cpp
class Super1
{
  public:
    Super1(float f);
};

class Super2
{
  public:
    Super2(const std::string& str);
    Super2(float f);
};

class Sub : public Super1, public Super2
{
  public:
    using Super1::Super1;
    using Super2::Super2;
    Sub(char c);
};
```

The first using clause in Sub inherits the constructors from Super1. This means that Sub will get the following constructor:

```cpp
Sub(float f); // Inherited from Super1
```

With the second using clause in Sub you are trying to inherit all constructors from Super2. However, this will generate a compiler error because this would mean that Sub gets a second Sub(float f) constructor. The problem is solved by explicitly declaring conflicting constructors in the Sub class as follows:

```cpp
class Sub : public Super1, public Super2
{
  public:
    using Super1::Super1;
    using Super2::Super2;
    Sub(char c);
    Sub(float f);
};
```

The Sub class now explicitly declares a constructor with a single argument of type float, solving the ambiguity. If you want, this explicitly declared constructor in the Sub class accepting a float parameter can still forward the call to the Super1 and Super2 constructors in its ctor-initializer as follows:

```cpp
Sub::Sub(float f) : Super1(f), Super2(f) {}
```

When using inherited constructors, make sure that all member variables are properly initialized. For example, take the following new definitions for the Super and Sub classes. This example does not properly initialize the mInt data member in all cases which is a serious error. These cases and a solution will be given after the example.

```cpp
class Super
{
public:
    Super(const std::string& str) : mStr(str) {}
protected:
    std::string mStr;
};
class Sub : public Super
{
public:
    using Super::Super;
    Sub(int i) : Super(""), mInt(i) {}
protected:
    int mInt;
};
```

You can create a Sub object as follows:

```cpp
Sub s1(2);
```

This will call the Sub(int i) constructor, which will initialize the mInt data member of the Sub class and call the Super constructor with an empty string to initialize the mStr data member.

Because the Super constructor is inherited in the Sub class, you can also construct a Sub object as follows:

```cpp
Sub s2("Hello World");
```

This will call the inherited Super constructor in the Sub class. However, this inherited Super constructor only initializes the mStr member variable of the Super class and does not initialize the mInt member variable of the Sub class, leaving it in an uninitialized state. This is usually not recommended.
