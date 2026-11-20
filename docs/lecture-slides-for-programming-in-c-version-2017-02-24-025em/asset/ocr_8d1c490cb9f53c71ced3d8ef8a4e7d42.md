+   - for class T, constructor taking rvalue reference to T as first parameter that can be called with one argument known as **move constructor**
+   - used to *create* object by *moving* from already-existing object
+   - move constructor for class T typically is of form T (T&&)
+   - if *no move constructor* specified (and no destructor, copy constructor, or copy/move assignment operator specified), move constructor is *automatically provided* that moves each data member (using move for class and bitwise copy for built-in type)

```
class Vector { // Two-dimensional vector class.
public:
// ...
Vector(Vector&& v) // Move constructor.
{ x_ = v.x_; y_ = v.y_; }
// ...
private:
double x_; // The x component of the vector.
double y_; // The y component of the vector.
};
```

```
Vector f(); // declares function f that returns Vector
Vector v = f();
// calls Vector::Vector(Vector&) if move not elided
```