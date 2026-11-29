```
// ...
delete p;
// error : cannot destroy a Nonlocal
p.destroy(); // OK
}
```

# 17.2.5 virtual Destructors

A destructor can be declared to be virtual, and usually should be for a class with a virtual function.

For example:

ptg10564057

```
class Shape {
public:
// ...
virtual void draw() = 0;
virtual ~Shape();
};

class Circle {
public:
// ...
void draw();
~Circle(); // overrides ~Shape()
```