You could write a subclass that overrides `func()` and specifies that it doesn't throw any exceptions:

![](bbox=[0.105, 0.145, 0.155, 0.215])

```
class Derived : public Base
{
    public:
        virtual void func() noexcept { cout << "Derived!\n"; }
};
```

Code snippet from ThrowListsVirtualMethods/CorrectOne.cpp

You could also override `func()` such that it throws a runtime_error as well as an exception, because runtime_error is a subclass of exception.

![](bbox=[0.105, 0.335, 0.155, 0.405])

```
class Derived : public Base
{
    public:
        virtual void func() throw(exception, runtime_error)
        { cout << "Derived!\n"; }
};
```

Code snippet from ThrowListsVirtualMethods/CorrectTwo.cpp

However, you cannot remove the throw list entirely, because that means `func()` could throw any exception.

As a second example, suppose `Base` looked like this:

![](bbox=[0.105, 0.555, 0.155, 0.625])

```
class Base
{
    public:
        virtual void func() throw(runtime_error) { cout << "Base!\n"; }
};
```

Code snippet from ThrowListsVirtualMethods/Broken.cpp

Then you cannot override `func()` in `Derived` with a throw list like this:

![](bbox=[0.105, 0.715, 0.155, 0.785])

```
class Derived : public Base
{
    public:
        virtual void func() throw(exception) // ERROR!
        { cout << "Derived!\n"; }
};
```

Code snippet from ThrowListsVirtualMethods/Broken.cpp

exception is a superclass of runtime_error, so you cannot substitute an exception for a runtime_error.