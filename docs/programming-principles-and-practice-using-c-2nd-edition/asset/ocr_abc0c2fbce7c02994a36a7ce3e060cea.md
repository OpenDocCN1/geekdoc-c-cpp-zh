```
Date d4 = Date(2007*12*31+6*31+5); // OK
f(Date(2007*12*31+6*31+5)); // OK
```

Unless a class has bases or members that require explicit arguments, and unless the class has other constructors, a default constructor is automatically generated. This default constructor initializes each base or member that has a default constructor (leaving members without default constructors uninitialized). For example:

```
struct S {
    string name, address;
    int x;
};
```

This S has an implicit constructor S() that initializes name and address, but not x. In addition, a class without a constructor can be initialized using an initializer list:

```
S s1 ("Hello!"); // s1 becomes {"Hello!", "0"}
S s2 ("Howdy!", 3);
S* p = new S("G'day!"); // *p becomes {'G'day', 0};
```

As shown, trailing unspecified values become the default value (here, 0 for the int).

# A.12.3.1 Destructors

You can define the meaning of an object being destroyed (e.g., going out of scope) by defining a destructor. The name of a destructor is ~ (the complement operator) followed by the class name:

```
class Vector { // vector of doubles
public:
    explicit Vector(int s) : sz(s), p(new double[s]) { } // constructor
    ~Vector() { delete[] p; } // destructor
    // ...
private:
    int sz;
    double* p;
};

void f(int ss)
{
    Vector v(ss);
    // ...
} // v will be destroyed upon exit from f(); Vector's destructor will be called for v
```