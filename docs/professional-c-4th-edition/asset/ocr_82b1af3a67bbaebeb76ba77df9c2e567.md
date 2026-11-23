It is possible, however, to access this version of the method from a Derived object. All you need is a pointer or a reference to a Base object:

```
Derived myDerived;
Base& ref = myDerived;
ref.overload();
```

The hiding of unimplemented overloaded methods is only skin deep in C++. Objects that are explicitly declared as instances of the derived class do not make the methods available, but a simple cast to the base class brings them right back.

The using keyword can be employed to save you the trouble of overloading all the versions when you really only want to change one. In the following code, the Derived class definition uses one version of overload() from Base and explicitly overloads the other:

```
class Base
{
public:
    virtual void Base() = default;
    virtual void overload() { cout << "Base's overload()" << endl; }
    virtual void overload(int i) { cout << "Base's overload(int i)" << endl; }
};

class Derived : public Base
{
public:
    using Base::overload;
    virtual void overload() override {
        cout << "Derived's overload()" << endl; }
};
```

The using clause has certain risks. Suppose a third overload() method is added to Base, which should have been overridden in Derived. This will now not be detected as an error, because, due to the using clause, the designer of the Derived class has explicitly said, "I am willing to accept all other overloads of this method from the parent class."

> WARNING To avoid obscure bugs, you should override all versions of an overloaded method, either explicitly or with the using keyword, but keep the risks of the using clause in mind.

# The Base Class Method Is private or protected

There's absolutely nothing wrong with overriding a private or protected method. Remember that the access specifier for a method determines who is able to call the method. Just because a derived class can't call its parent's private methods doesn't mean it can't override them. In fact, overriding a private or protected method is a common pattern in C++. It allows derived classes to define their own "uniqueness" that is referenced in the base class. Note that, for example, Java and C# only allow overriding public and protected methods, not private methods.