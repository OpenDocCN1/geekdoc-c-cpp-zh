The output of this code is as follows:

```
Base's go with i=2
Derived's go with i=7
Derived's go with i=2
```

The reason for this behavior is that C++ uses the compile-time type of the expression to bind default arguments, not the run-time type. Default arguments are not "inherited" in C++. If the Derived class in this example failed to provide a default argument for go() as its parent did, it would not be possible to call go() on a Derived object without passing an argument to it.

NOTE When overriding a member function that has a default argument, you should provide a default argument as well, and it should probably be the same value. It is recommended to use a named constant for default values so that the same named constant can be used in derived classes.

# The Base Class Member Function Has a Different Access Specification

There are two ways you may want to change the access specification of a member function: you could try to make it more restrictive or less restrictive. Neither case makes much sense in C++, but there are a few legitimate reasons for attempting to do so.

To enforce tighter restrictions on a member function (or on a data member for that matter), there are two approaches you can take. One way is to change the access specifier for the entire base class. This approach is described later in this chapter. The other approach is simply to redefine the access in the derived class, as illustrated in the Shy class that follows:

```
class Gregarious
{
public:
    virtual void talk() { printl("Gregarious says hi!"); }
};
```

```
class SHy : public Gregarious
{
protected:
    void talk() override { printl("Shy reluctantly says hello."); }
};
```

The protected version of talk() in SHy properly overrides the Gregarious::talk() member function. Any client code that attempts to call talk() on a Shy object gets a compilation error:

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