constructor is not quite an ordinary function. In particular, it interacts with memory management routines in ways ordinary member functions don't.

So, you cannot take a pointer to a constructor and pass that to an object creation function.

Both of these restrictions can be circumvented by defining a function that calls a constructor and returns a constructed object. This is fortunate because creating a new object without knowing its exact type is often useful. The Ival_box_maker (§21.2.4) is an example of a class designed specifically to do that.

# 20.4 Abstract Classes

Many classes resemble class Employee in that they are useful as themselves, as interfaces for derived classes, and as part of the implementation of derived classes. For such classes, the techniques described in §20.3.2 suffice. However, not all classes follow that pattern. Some classes, such as a class Shape, represent abstract concepts for which objects cannot exist. A Shape makes

# 598 Derived Classes

# Chapter 20

sense only as the base of some class derived from it. This can be seen from the fact that it is not possible to provide sensible definitions for its virtual functions:

```
class Shape {

public:

virtual void rotate(int) { throw runtime_error{"Shape::rotate"}; }

// inelegant

virtual void draw() const { throw runtime_error{"Shape::draw"}; }
```