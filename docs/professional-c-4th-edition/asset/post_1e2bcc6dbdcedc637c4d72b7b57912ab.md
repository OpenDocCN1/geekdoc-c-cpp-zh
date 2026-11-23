
The protected version of talk() in the Shy class properly overrides the Gregarious::talk() method. Any client code that attempts to call talk() on a Shy object gets a compilation error:

```
Shy myShy;
myShy.talk(); // Error! Attempt to access protected method.
```

However, the method is not fully protected. One only has to obtain a Gregarious reference or pointer to access the method that you thought was protected:

```
Shy myShy;
Gregarious& ref = myShy;
ref.talk();
```

The output of this code is as follows:

```
Shy reluctantly says hello.
```

This proves that making the method protected in the derived class actually override the method (because the derived class version is correctly called), but it also proves that the protected access can't be fully enforced if the base class makes it public.

> NOTE There is no reasonable way (or good reason) to restrict access to a public base class method.

> NOTE The previous example redefined the method in the derived class because it wants to display a different message. If you don't want to change the implementation, but instead only want to change the access level of a method, the preferred way is to simply add a using statement in the derived class definition with the desired access level.

It is much easier (and makes more sense) to lessen access restrictions in derived classes. The simplest way is to provide a public method that calls a protected method from the base class, as shown here:

```
class Secret
{
 protected:
 virtual void dontTell() { cout << "I'll never tell." << endl; }
};
```

```
class Blabber : public Secret
{
 public:
 virtual void tell() { dontTell(); }
};
```

A client calling the public tell() method of a Blabber object effectively accesses the protected method of the Secret class. Of course, this doesn't really change the access level of dontTell(), it just provides a public way of accessing it.

You can also override dontTell() explicitly in Blabber and give it new behavior with public access. This makes a lot more sense than reducing the level of access because it is entirely clear what happens with a reference or pointer to the base class. For example, suppose that Blabber actually makes the dontTell() method public:

```
class Blabber : public Secret
{
    public:
        virtual void dontTell() override { cout << "I'll tell all" << endl; }
};
```

Now you can call dontTell() on a Blabber object:

```
myBlabber.dontTell(); // Outputs "I'll tell all"
```

If you don't want to change the implementation of the overridden method, but only change the access level, then you can use a using clause. For example:

```
class Blabber : public Secret
{
    public:
        using Secret::dontTell;
};
```

This also allows you to call dontTell() on a Blabber object, but this time the output will be "I'll never tell.":

```
myBlabber.dontTell(); // Outputs "I'll never tell."
```

In both cases, however, the protected method in the base class stays protected because any attempts to call Secret's dontTell() method through a Secret pointer or reference will not compile.

```
Blabber myBlabber;
Secret& ref = myBlabber;
Secret* ptr = myBlabber;
ref.dontTell(); // Error! Attempt to access protected method.
ptr->dontTell(); // Error! Attempt to access protected method.
```

> NOTE The only truly useful way to change a method's access level is by providing a less restrictive accessor to a protected method.

## Copy Constructors and Assignment Operators in Derived Classes

Chapter 9 says that providing a copy constructor and assignment operator is considered a good programming practice when you have dynamically allocated memory in a class. When defining a derived class, you need to be careful about copy constructors and operators.

If your derived class does not have any special data (pointers, usually) that require a nondefault copy constructor or operator=, you don't need to have one, regardless of whether or not the base class has one. If your derived class omits the copy constructor or operator=, a default copy constructor or operator= will be provided for the data members specified in the derived class, and the base class copy constructor or operator= will be used for the data members specified in the base class.

On the other hand, if you do specify a copy constructor in the derived class, you need to explicitly chain to the parent copy constructor, as shown in the following code. If you do not do this, the default constructor (not the copy constructor!) will be used for the parent portion of the object.

```
class Base
{
    public:
        virtual ~Base() = default;
        Base() = default;
        Base(const Base& src);
};

Base::Base(const Base& src)
{
}

class Derived : public Base
{
    public:
        Derived() = default;
        Derived(const Derived& src);
};

Derived::Derived(const Derived& src) : Base(src)
{
}
```

Similarly, if the derived class overrides operator=, it is almost always necessary to call the parent's version of operator= as well. The only case where you wouldn't do this would be if there was some bizarre reason why you only wanted part of the object assigned when an assignment took place. The following code shows how to call the parent's assignment operator from the derived class:

```
Derived& Derived::operator=(const Derived& rhs)
{
    if (&rhs == this) {
        return *this;
    }

    Base::operator=(rhs); // Calls parent's operator=.
    // Do necessary assignments for derived class.
    return *this;
}
```

> WARNING If your derived class does not specify its own copy constructor or operator=, the base class functionality continues to work. However, if the derived class does provide its own copy constructor or operator=, it needs to explicitly call the base class versions.

> NOTE When you need copy functionality in an inheritance hierarchy, the common idiom employed by professional C++ developers is to implement a polymorphic clone() method, because relying on the standard copy constructor and copy assignment operators is not sufficient. The polymorphic clone() idiom is discussed in Chapter 12.

## Run-Time Type Facilities

Relative to other object-oriented languages, C++ is very compile-time oriented. As you learned earlier, overriding methods works because of a level of indirection between a method and its implementation, not because the object has built-in knowledge of its own class.

There are, however, features in C++ that provide a run-time view of an object. These features are commonly grouped together under a feature set called run-time type information, or RTTI. RTTI provides a number of useful features for working with information about an object's class membership. One such feature is dynamic_cast(), which allows you to safely convert between types within an object-oriented hierarchy; this was discussed earlier in this chapter. Using dynamic_cast() on a class without a vtable, that is, without any virtual methods, causes a compilation error.

A second RTTI feature is the typeid operator, which lets you query an object at run time to find out its type. For the most part, you shouldn't ever need to use typeid because any code that is conditionally run based on the type of the object would be better handled with virtual methods.

The following code uses typeid to print a message based on the type of the object:

```
#include <typeinfo>

class Animal { public: virtual ~Animal() = default; };
class Dog : public Animal {};
class Bird : public Animal {};

void speak(const Animal& animal)
{
    if (typeid(animal) == typeid(Dog)) {
        cout << "Woof!" << endl;
    } else if (typeid(animal) == typeid(Bird)) {
        cout << "Chirp!" << endl;
    }
}
```

Whenever you see code like this, you should immediately consider reimplementing the functionality as a virtual method. In this case, a better implementation would be to declare a virtual method called speak() in the Animal class. Dog would override the method to print "Woof!" and Bird would override the method to print "Chirp!". This approach better fits object-oriented programming, where functionality related to objects is given to those objects.
