
```cpp
class Array10 { // Ten-element real array class
public:
    Array10() {
        for (int i = 0; i < 10; ++i) { // Zero array
            data_[i] = 0;
        }
    }
    const double& operator[](int index) const {
        return data_[index];
    }
    double& operator[](int index) {
        return data_[index];
    }
private:
    double data_[10]; // array data
};

void func() {
    Array10 v;
    v[1] = 3.5; // calls Array10::operator[](int)
    double c = v[1]; // calls Array10::operator[](int)
    const Array10 u;
    u[1] = 2.5; // ERROR: u[1] is const
    double d = u[1]; // calls Array10::operator[](int) const
}
```

- some considerations: access to private members; whether first operand has class type

```cpp
class Complex { // Complex number type.
public:
    Complex(double x, double y) : x_(x), y_(y) {}
    double real() const { return x_; }
    double imag() const { return y_; }
    // Alternatively, overload as a member function.
    // Complex operator+(double b) const
    // {return Complex(real() + b, imag());}
private:
    double x_; // The real part.
    double y_; // The imaginary part.
};
// Overload as a nonmember function.
// (A member function could instead be used. See above.)
Complex operator+(const Complex& a, double b)
{return Complex(a.real() + b, a.imag());}
// This can only be accomplished with a nonmember function.
Complex operator+(double b, const Complex& a)
{return Complex(b + a.real(), a.imag());}
void myFunc() {
    Complex a(1.0, 2.0);
    Complex b(1.0, -2.0);
    double r = 2.0;
    Complex c = a + r; // could use nonmember or member function
    // operator+(a, r) or a.operator+(r)
    Complex d = r + a; // must use nonmember function
    // operator+(r, a)
    // since r.operator+(a) will not work
}
```

- for class T, T::operator= having exactly one parameter that is lvalue reference to T known as copy assignment operator
- used to assign, to already-existing object, value of another object by copying
- if no copy assignment operator specified (and no move constructor or move assignment operator specified), copy assignment operator automatically provided that copy assigns to each data member (using data member's copy assignment operator for class and bitwise copy for built-in type)
- copy assignment operator for class T typically is of form T& operator=(const T&) (returning reference to *this)
- copy assignment operator returns (nonconstant) reference in order to allow for statements like following to be valid (where x, y, and z are of type T and T::modify is a non-const member function):

```cpp
x = y = z; // x.operator=(y.operator=(z))
(x = y) = z; // (x.operator=(y)).operator=(z)
(x = y).modify(); // (x.operator=(y)).modify()
```

- be careful to correctly consider case of self-assignment

- in practice, self assignment typically occurs when references (or pointers) are involved
- example:

```cpp
void doSomething(SomeType& x, SomeType& y) {
    x = y; // self assignment if &x == &y
    // ...
}
```

```cpp
void myFunc() {
    SomeType z;
    // ...
    doSomething(z, z); // results in self assignment
    // ...
}
```

- for class T, T::operator= having exactly one parameter that is rvalue reference to T known as move assignment operator
- used to assign, to already-existing object, value of another object by moving
- if no move assignment operator specified (and no destructor, copy/move constructor, or copy assignment operator specified), move assignment operator automatically provided that move assigns to each data member (using move for class and bitwise copy for built-in type)
- move assignment operator for class T typically is of form T& operator=(T&&) (returning reference to *this)
- move assignment operator returns (nonconstant) reference for same reason as in case of copy assignment operator
- self-assignment should probably not occur in move case (but might be prudent to protect against “insane” code with assertion) (library effectively forbids self-assignment for move)

```cpp
class Complex {
public:
    Complex(double x = 0.0, double y = 0.0) :
        x_(x), y_(y) {}
    Complex(const Complex& a) : x_(a.x_), y_(a.y_) {}
    Complex(Complex&& a) : x_(a.x_), y_(a.y_) {}
    Complex& operator=(const Complex& a) { // Copy assign
        if (this != &a) {
            x_ = a.x_; y_ = a.y_;
        }
        return *this;
    }
    Complex& operator=(Complex&& a) { // Move assign
        x_ = a.x_; y_ = a.y_;
        return *this;
    }

private:
    double x_; // The real part.
    double y_; // The imaginary part.
};

int main() {
    Complex z(1.0, 2.0);
    Complex v(1.5, 2.5);
    v = z; // v.operator=(z)
    v = Complex(0.0, 1.0); // v.operator=(Complex(0.0, 1.0))
}
```

```cpp
class Buffer { // Character buffer class.
public:
    Buffer(int bufferSize) { // Constructor.
        bufSize_ = bufferSize;
        bufPtr_ = new char[bufferSize];
    }
    Buffer(const Buffer& buffer) { // Copy constructor.
        bufSize_ = buffer.bufSize_;
        bufPtr_ = new char[bufSize_];
        for (int i = 0; i < bufSize_; ++i)
            bufPtr_[i] = buffer.bufPtr_[i];
    }
    ~Buffer() { // Destructor.
        delete [] bufPtr_;
    }
    Buffer& operator=(const Buffer& buffer) { // Copy assignment operator.
        if (this != &buffer) {
            delete [] bufPtr_;
            bufSize_ = buffer.bufSize_;
            bufPtr_ = new char[bufSize_];
            for (int i = 0; i < bufSize_; ++i)
                bufPtr_[i] = buffer.bufPtr_[i];
        }
        return *this;
    }
    // ...
private:
    int bufSize_; // buffer size
    char* bufPtr_; // pointer to start of buffer
};
```

without explicitly-provided assignment operator (i.e., with assignment operator automatically provided by compiler), memory leaks and memory corruption would result

## Section 2.4.4

### Miscellany

- class template std::initializer_list provides lightweight list type
- in order to use initializer_list, need to include header file initializer_list
- declaration:
- template <class T> initializer_list;
- T is type of elements in list
- initializer_list is very lightweight
- can query number of elements in list and obtain iterators to access these elements
- initializer_list often useful as parameter type for constructor

```cpp
#include <iostream>
#include <vector>

class Sequence {
public:
    Sequence(std::initializer_list<int> list) {
        for (std::initializer_list<int>::const_iterator i =
             list.begin(); i != list.end(); ++i)
            elements_.push_back(*i);
    }
    void print() const {
        for (std::vector<int>::const_iterator i =
             elements_.begin(); i != elements_.end(); ++i)
            std::cout << *i << '\n';
    }
private:
    std::vector<int> elements_;
};

int main() {
    Sequence seq = {1, 2, 3, 4, 5, 6};
    seq.print();
}
```

## Explicit Constructors

- constructor callable with *single* argument can be used in implicit conversions (e.g., when attempting to obtain matching type for function parameter in function call)
- often, desirable to prevent constructor from being used for implicit conversions
- to accommodate this, constructor can be marked as explicit
- **explicit constructor** is constructor that cannot be used to perform implicit conversions
- prefixing constructor declaration with **explicit** keyword makes constructor explicit
- example:

```cpp
class Widget {
public:
    explicit Widget(int); // explicit constructor
    // ...;
};
```

## Example Without Explicit Constructor

```cpp
#include <cstdlib>
// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    // following lines of code almost certain to be
    // incorrect, but valid due to implicit type
    // conversion provided by
    // IntArray::IntArray(std::size_t)
    IntArray a = 42;
    // probably incorrect
    // implicit conversion effectively yields code:
    // IntArray a = IntArray(42);
    processArray(42);
    // probably incorrect
    // implicit conversion effectively yields code:
    // processArray(IntArray(42));
}
```
