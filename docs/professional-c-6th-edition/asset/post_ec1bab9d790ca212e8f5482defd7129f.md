
The output of this code is as follows:

```
Base's go with i=2
Derived's go with i=7
Derived's go with i=2
```

The reason for this behavior is that C++ uses the compile-time type of the expression to bind default arguments, not the run-time type. Default arguments are not "inherited" in C++. If the Derived class in this example failed to provide a default argument for go() as its parent did, it would not be possible to call go() on a Derived object without passing an argument to it.

> NOTE When overriding a member function that has a default argument, you should provide a default argument as well, and it should probably be the same value. It is recommended to use a named constant for default values so that the same named constant can be used in derived classes.

## The Base Class Member Function Has a Different Access Specification

There are two ways you may want to change the access specification of a member function: you could try to make it more restrictive or less restrictive. Neither case makes much sense in C++, but there are a few legitimate reasons for attempting to do so.

To enforce tighter restrictions on a member function (or on a data member for that matter), there are two approaches you can take. One way is to change the access specifier for the entire base class. This approach is described later in this chapter. The other approach is simply to redefine the access in the derived class, as illustrated in the Shy class that follows:

```
class Gregarious
{
public:
    virtual void talk() { println("Gregarious says hi!"); }
};
```

```
class Shy : public Gregarious
{
protected:
    void talk() override { println("Shy reluctantly says hello."); }
};
```

The protected version of talk() in Shy properly overrides the Gregarious::talk() member function. Any client code that attempts to call talk() on a Shy object gets a compilation error:

```
Shy myShy;
myShy.talk(); // Error! Attempt to access protected member function.
```

However, the member function is not fully protected. One only has to obtain a Gregarious reference or pointer to access the member function that you thought was protected:

```
Shy myShy;
Gregarious& ref { myShy };
ref.talk();
```

The output of this code is as follows:

```
Shy reluctantly says hello.
```

This proves that making the member function protected in the derived class did override the member function (because the derived class version is correctly called), but it also proves that the protected access can't be fully enforced if the base class makes it public.

> NOTE There is no reasonable way (or good reason) to restrict access to a public base class member function.

> NOTE The previous example redefined the member function in the derived class because it wants to display a different message. If you don't want to change the implementation but instead only want to change the access specification of a member function, the preferred way is to simply add a using declaration in the derived class definition with the desired access specification.

It is much easier (and makes more sense) to lessen access restrictions in derived classes. The simplest way is to provide a public member function in the derived class that calls a protected member function from the base class, as shown here:

```
class Secret
{
protected:
    virtual void dontTell() { println("I'll never tell."); }
};
```

```
class Blabber : public Secret
{
public:
    virtual void tell() { dontTell(); }
};
```

A client calling the public tell() member function of a Blabber object effectively accesses the protected member function dontTell() of the Secret class. Of course, this doesn't really change the access specification of dontTell(); it just provides a public way of accessing it.

You can also override dontTell() explicitly in Blabber and give it new behavior with public access. This makes a lot more sense than reducing the access specification because it is entirely clear what happens with a reference or pointer to the base class. For example, suppose that Blabber actually makes the dontTell() member function public:

```
class Blabber : public Secret
{
public:
    void dontTell() override { println("I'll tell all!"); }
};
```

Now you can call dontTell() on a Blabber object:

```
myBlabber.dontTell(); // Outputs "I'll tell all"
```

If you don't want to change the implementation of the overridden member function but only change the access specification, then you can use a using declaration. Here's an example:

```
class Blabber : public Secret
{
    public:
        using Secret::dontTell;
};
```

This also allows you to call dontTell() on a Blabber object, but this time the output will be "I'll never tell":

```
myBlabber.dontTell(); // Outputs "I'll never tell."
```

In both previous cases, however, the protected member function in the base class stays protected because any attempts to call Secret's dontTell() member function through a Secret pointer or reference will not compile:

```
Blabber myBlabber;
Secret& ref { myBlabber };
Secret* ptr { &myBlabber };
ref.dontTell(); // Error: Attempt to access protected member function.
ptr->dontTell(); // Error: Attempt to access protected member function.
```

> NOTE The only useful way to change a member function's access specification is by providing a less restrictive accessor to a protected member function.

## Copy Constructors and Assignment Operators in Derived Classes

Chapter 9 explains that providing a copy constructor and assignment operator is a must when you have dynamically allocated memory in a class. When defining a derived class, you need to be careful about copy constructors and operator=.

If your derived class does not have any special data (pointers, regardless) that require a nondefault copy constructor or operator=, you don't need to have one, regardless of whether the base class has one. If your derived class omits the copy constructor or operator=, a default copy constructor or operator= will be provided for the data members specified in the derived class, and the base class copy constructor or operator= will be used for the data members specified in the base class.

On the other hand, if you do specify a copy constructor in the derived class, you need to explicitly call the parent copy constructor, as shown in the following code. If you do not do this, the default constructor (not the copy constructor!) will be used for the parent portion of the object.

```
class Base
{
    public:
    virtual ~Base() = default;
    Base() = default;
    Base(const Base& src) { }
};
```

```
class Derived : public Base
{
public:
    Derived() = default;
    Derived(const Derived& src) : Base { src } { }
};
```

Similarly, if the derived class overrides operator=, it is almost always necessary to call the parent's version of operator= as well. The only case where you wouldn't do this would be if there was some bizarre reason why you only wanted part of the object assigned when an assignment took place. The following code shows how to call the parent's assignment operator from the derived class:

```
Derived& Derived::operator=(const Derived& rhs)
{
    if (&rhs == this) { return *this; }
    Base::operator=(rhs); // Calls parent's operator=.
    // Do necessary assignments for derived class.
    return *this;
}
```

> WARNING If your derived class does not specify its own copy constructor or operator=, the base class functionality continues to work. However, if the derived class does provide its own copy constructor or operator=, it needs to explicitly call the base class versions.

> NOTE When you need copy functionality in an inheritance hierarchy, a common idiom employed by professional C++ developers is to implement a polymorphic clone() member function, because relying on the standard copy constructor and copy assignment operators is not sufficient. The polymorphic clone() idiom is discussed in Chapter 12, “Writing Generic Code with Templates.”

## Run-Time Type Facilities

Relative to other object-oriented languages, C++ is very compile-time oriented. As you learned earlier, overriding member functions works because of a level of indirection between a member function and its implementation, not because the object has built-in knowledge of its own class.

There are, however, features in C++ that provide a run-time view of an object. These features are commonly grouped together under a feature set called run-time type information (RTTI). RTTI
