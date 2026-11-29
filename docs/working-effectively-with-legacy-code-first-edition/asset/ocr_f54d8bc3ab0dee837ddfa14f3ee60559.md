```
pager.sendMessage("5551212",
"Hey, wanna go to a party? XXX000");
LONGS_EQUAL(OKAY, pager.getStatus());
}
```

When we override a virtual function in C++, we are replacing the behavior of that function in derived classes just like we'd expect, but with one exception. When a call is made to a virtual function in a constructor, the language doesn't allow the override. In the example, this means that when sendMessage is called, TestingPager::formConnection is used, and that's great. We didn't really want to send a flirty page to the information operator, but, unfortunately, we already have. When we constructed the TestingPager, Page::formConnection was called during initialization because C++ did not allow the override in the constructor. C++ has this rule because constructor calls to overridden virtual functions can be unsafe. Imagine this scenario:

```
class A
{
public:
A()
{
someMethod();
}
virtual void someMethod() {
}
};
```

```
class B : public A
{
public:
C *c;
B()
{
c = new C;
}
virtual void someMethod() {
c->doSomething();
}
};
```

Here we have B's someMethod overriding A's. But remember the order of constructor calls. When we create a B, A's constructor is called before B's. So A's constructor calls someMethod(), and someMethod is overridden, so the one in B is used. It attempts to call doSomething on a reference of type C, but, guess what? It was never initialized because B's constructor hasn't been run yet.