
#include <cstdlib>

// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    explicit IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    IntArray a = 42; // ERROR: cannot convert
    processArray(42); // ERROR: cannot convert
}

- can explicitly default or delete special member functions (i.e., default constructor, copy constructor, move constructor, destructor, copy assignment operator, and move assignment operator)

- can also delete non-special member functions

- example:

```cpp
class Thing {
public:
    Thing() = default;

    // Prevent copying.
    Thing(const Thing&) = delete;
    Thing& operator=(const Thing&) = delete;

    Thing(Thing&&) = default;
    Thing& operator=(Thing&&) = default;
    ~Thing() = default;
    // ...
};
// Thing is movable but not copyable.
```

## Delegating Constructors

- sometimes, one constructor of class needs to perform all work of another constructor followed by some additional work
- rather than duplicate common code in both constructors, one constructor can use its initializer list to invoke other constructor (which must be only one in initializer list)
- constructor that invokes another constructor via initializer list called delegating constructor
- example:

```cpp
class Widget {
public:
    Widget(char c, int i) : c_(c), i_(i) {}
    Widget(int i) : Widget('a', i) {}
    // delegating constructor
    ...
private:
    char c_;
    int i_;
};

int main() {
    Widget w('A', 42);
    Widget v(42);
}
```

- sometimes want to have object that is shared by all objects of class
- data member that is shared by all objects of class is called static data member
- to make data member static, declare using static qualifier
- static data member must (in most cases) be defined outside body of class
- example:

```cpp
class Widget {
public:
    Widget() {++count_;}
    Widget(const Widget&) {++count_;}
    Widget(Widget&&) {++count_;}
    ~Widget() {--count_;}
    // ...
private:
    static int count_; // total number of Widget
                     // objects in existence
};

// Define (and initialize) count member.
int Widget::count_ = 0;
```

## Static Member Functions

- sometimes want to have member function that does not operate on objects of class

- member function of class that does not operate on object of class (i.e., has no this variable) called **static member function**

- to make member function static, declare using **static** qualifier

- example:

```cpp
class Widget {
public:
    // ...
    // convert degrees to radians
    static double degToRad(double deg)
    {return (M_PI / 180.0) * deg;}
private:
    // ...
};

void func() {
    Widget x; double rad;
    rad = Widget::degToRad(45.0);
    rad = x.degToRad(45.0); // x is ignored
}
```

- like non-member functions, member functions can also be qualified as **constexpr** to indicate function can be computed *at compile time* provided that all arguments to function are constant expressions

- some additional restrictions on constexpr member functions relative to nonmember case (e.g., cannot be virtual)

- constexpr member function *implicitly inline*

- constexpr member function *not implicitly const* (as of C++14)

- constructors can also be qualified as **constexpr** to indicate object construction can be performed *at compile time* provided that all arguments to constructor are constant expressions
- constexpr constructor *implicitly inline*

```cpp
#include <cmath>
#include <iostream>

// Two-dimensional vector class.
class Vector {
public:
    constexpr Vector() : x_(0), y_(0) {}
    constexpr Vector(double x, double y) : x_(x), y_(y) {}
    constexpr Vector(const Vector& v) : x_(v.x_), y_(v.y_) {}
    constexpr Vector& operator=(const Vector& v)
    {x_ = v.x_; y_ = v.y_; return *this;}
    constexpr double x() const {return x_;}
    constexpr double y() const {return y_;}
    constexpr double norm() const
    {return std::sqrt(x_ * x_ + y_ * y_);}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

int main() {
    constexpr Vector v(3.0, 4.0);
    static_assert(v.x() == 3.0 && v.y() == 4.0);
    constexpr double d = v.norm();
    std::cout << d << '\n';
}
```

```cpp
class Widget {
public:
    constexpr Widget() : i_(42) {}
    constexpr const int& get() const {return i_;}
    constexpr int& get() /* what if implicitly const? */
        {return i_;}
    // ...
private:
    int i_;
};

constexpr int i = ++Widget().get();
static_assert(i == 43);
```

- in above code example, we want to have const and non-const overloads of get member function that can each be used in constant expressions

- so both overloads of get need to be constexpr

- if constexpr member functions were implicitly const, it would be impossible to overload on const in manner we wish to do here, since second overload of get would automatically become const member function (resulting in multiple conflicting definitions of const member function get)

- type for data member can be qualified as **mutable** meaning that member does not affect externally visible state of class
- mutable data member can be modified in const member function
- **mutable** qualifier often used for mutexes, condition variables, cached values, statistical information for performance analysis or debugging

## Example: Mutable Qualifier for Statistical Information

```cpp
#include <iostream>
#include <string>

class Employee {
public:
    Employee(int id, std::string& name, double salary) :
        id_(id), name_(name), salary_(salary), accessCount_(0) {}
    int getId() const {
        ++accessCount_; return id_;
    }
    std::string getName() const {
        ++accessCount_; return name_;
    }
    double getSalary() const {
        ++accessCount_; return salary_;
    }
    // ...
    // for debugging
    void outputDebugInfo(std::ostream& out) const {
        out << accessCount_ << '\n';
    }
private:
    int id_; // employee ID
    std::string name_; // employee name
    double salary_; // employee salary
    mutable unsigned long accessCount_; // for debugging
};
```

## Pointers to Members

- pointer to member is offset-like construct that provides means to indirectly refer to member of class

- type corresponding to pointer to member of class T written as T::*

- pointer to member m in class T can be obtained by applying address-of operator to T::m (i.e., using expression &T::m)

- given object x of type T, can access member through pointer to member ptm by applying member-selection operator .* to x using expression x.*ptm

- given pointer p to object of type T, can access member through pointer to member ptm by applying member-selection operator ->* to p using expression p->*ptm

- null pointer can be assigned to pointer to member to represent no member

- one can approximately think of pointer to member as offset from start of object to particular member

- pointer to member needs to be used in conjunction with object

```cpp
#include <iostream>

class Widget {
public:
    Widget(bool flag) {
        op_ = flag ? &Widget::op_2 : &Widget::op_1;
    }

    void modify() {
        // ...
        (this->*op_)(); // invoke member function
        // ...
    }

    // ...

private:
    void op_1() {std::cout << "op_1 called\n";}
    void op_2() {std::cout << "op_2 called\n";}
    void (Widget::*op_)();
    // pointer to member function of Widget class that
    // takes no parameters and returns no value
    // ...
};

int main() {
    Widget u(false);
    Widget v(true);
    u.modify(); // modify invokes op_1
    v.modify(); // modify invokes op_2
}
```
