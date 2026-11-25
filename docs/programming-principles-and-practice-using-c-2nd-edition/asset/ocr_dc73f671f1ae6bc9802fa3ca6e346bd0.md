calls Shape's destructor ~Shape(). But ~Shape() is virtual, so – using the virtual call mechanism (§14.3.1) – that call invokes the destructor of Shape's derived class, in this case ~Text(). Had Shape::~Shape() not been virtual, Text::~Text() would not have been called and Text's string member wouldn't have been properly destroyed.

As a rule of thumb: if you have a class with a virtual function, it needs a virtual destructor. The reason is:

+   1. If a class has a virtual function it is likely to be used as a base class, and
+   2. If it is a base class its derived class is likely to be allocated using new, and
+   3. If a derived class object is allocated using new and manipulated through a pointer to its base, then
+   4. It is likely to be deleted through a pointer to its base

Note that destructors are invoked implicitly or indirectly through delete. They are not called directly. That saves a lot of tricky work.

# TRY THIS

Write a little program using base classes and members where you define the constructors and destructors to output a line of information when they are called. Then, create a few objects and see how their constructors and destructors are called.

# 17.6 Access to elements

For vector to be usable, we need a way to read and write elements. For starters, we can provide simple get() and set() member functions:

```
// a very simplified vector of doubles
class vector {
    int sz;          // the size
    double* elem;    // a pointer to the elements
public:
    vector(int s) :sz(s), elem(new double[s]) { /* ... */ } // constructor
    ~vector() { delete[] elem; }        // destructor

    int size() const { return sz; }     // the current size

    double get(int n) const { return elem[n]; } // access: read
    void set(int n, double v) { elem[n]=v; }    // access: write
};
```