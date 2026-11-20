# Inheritance and Member Access Example

```
class Base {
public:
void f();
protected:
void g();
private:
int x;
};

class Derived_1 : public Base {
// f is public
// g is protected
// x is not accessible from Derived_1
};

class Derived_2 : protected Base {
// f is protected
// g is protected
// x is not accessible from Derived_2
};

class Derived_3 : private Base {
// f is private
// g is private
// x is not accessible from Derived_3
};
```