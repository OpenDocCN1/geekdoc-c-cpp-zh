+   for class T, constructor taking lvalue reference to T as first parameter that can be called with one argument known as copy constructor

+   used to *create* object by *copying* from already-existing object

+   copy constructor for class T typically is of form T(**const** T&)

+   if *no copy constructor* specified (and no move constructor or move assignment operator specified), copy constructor is *automatically provided* that copies each data member (using copy constructor for class and bitwise copy for built-in type)

```
class Vector { // Two-dimensional vector class.
public:
    Vector() {x_ = 0.0; y_ = 0.0;} // Default constructor
    Vector(const Vector& v) // Copy constructor.
    {x_ = v.x_; y_ = v.y_;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};
Vector v;
Vector w(v); // calls Vector::Vector(const Vector&)
Vector u = v; // calls Vector::Vector(const Vector&)
```