# Reference-Qualified Member Functions Example

```
#include <iostream>

class Widget {
public:
    void func() const &
    {std::cout << "const lvalue\n";}
    void func() &
    {std::cout << "non-const lvalue\n";}
    void func() const &&
    {std::cout << "const rvalue\n";}
    void func() &&
    {std::cout << "non-const rvalue\n";}
};

const Widget getConstWidget() {return Widget();}

int main() {
    Widget w;
    const Widget cw;
    w.func(); // non-const lvalue
    cw.func(); // const lvalue
    Widget().func(); // non-const rvalue
    getConstWidget().func(); // const rvalue
}
```