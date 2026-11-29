![](bbox=[0.302, 0.092, 0.686, 0.195])

Figure 4.14: Parent and Child Classes in Action

As you can see, calling the parent function P_F from an object of the parent class P works as expected. We also see that calling the same function from the child class C also works, because C inherits the function from P . We then make a call to C_F , a function exclusive to C .

Suppose instead of C having its own function, we wish for C to have its own version of a function it inherited from P . This is called **function overriding** (not to be confused with function overloading) and is done by making the parent version of the function **virtual** . When a function is overridden, it is good practice to mark the function as an override as in the following example.

```
#include <iostream>
#include <string>

class P
{
public:
    P() { std::cout << "P()\n"; }
    P(std::string constructor_message) { std::cout << constructor_message << std::endl; }
    virtual void F(std::string message);
};

class C : public P
{
public:
    C() { std::cout << "C()\n"; }
    C(std::string constructor_message): P(constructor_message) {} 
    virtual void F(std::string message) override;
};
```