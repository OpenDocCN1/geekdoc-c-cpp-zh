
- **Copy operation.** Propagating the value of the source object *source* to the destination object *destination* by copying.

![](img/c86dde5803a22b036ed54d757bc4f205_208_0.png)

- A copy operation **does not modify** the value of the source object.

- **Move operation.** Propagating the value of the source object *source* to the destination object *destination* by moving.

![](img/c86dde5803a22b036ed54d757bc4f205_208_1.png)

- A move operation is **not guaranteed to preserve** the value of the source object. After the move operation, the value of the source object is **unknown**.

## Constructors

- when new object created usually desirable to immediately initialize it to some known state
- prevents object from accidentally being used before it is initialized
- constructor is member function that is called automatically when object created in order to initialize its value
- constructor has same name as class (i.e., constructor for class T is function T::T)
- constructor has no return type (not even void)
- constructor cannot be called directly (although placement new provides mechanism for achieving similar effect, in rare cases when needed)
- constructor can be overloaded
- before constructor body is entered, all data members of class type are first constructed
- in certain circumstances, constructors may be automatically provided
- sometimes, automatically provided constructors will not have correct behavior

constructor that can be called with no arguments known as default constructor

if no constructors specified, default constructor automatically provided that calls default constructor for each data member of class type (does nothing for data member of built-in type)

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() // Default constructor.
    {x_ = 0.0; y_ = 0.0;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

Vector v; // calls Vector::Vector(); v set to (0,0)
Vector x (); // declares function x that returns Vector
```

- for class T, constructor taking lvalue reference to T as first parameter that can be called with one argument known as copy constructor
- used to create object by copying from already-existing object
- copy constructor for class T typically is of form T(const T&)
- if no copy constructor specified (and no move constructor or move assignment operator specified), copy constructor is automatically provided that copies each data member (using copy constructor for class and bitwise copy for built-in type)

```cpp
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

- for class T, constructor taking rvalue reference to T as first parameter that can be called with one argument known as **move constructor**
- used to *create* object by *moving* from already-existing object
- move constructor for class T typically is of form T(T&&)
- if *no move constructor* specified (and no destructor, copy constructor, or copy/move assignment operator specified), move constructor is *automatically provided* that moves each data member (using move for class and bitwise copy for built-in type)

```cpp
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

```cpp
Vector f(); // declares function f that returns Vector
Vector v = f();
// calls Vector::Vector(Vector&) if move not elided
```

## Constructor Example

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() // Default constructor.
    {x_ = 0.0; y_ = 0.0;}
    Vector(const Vector& v) // Copy constructor.
    {x_ = v.x_; y_ = v.y_;}
    Vector(Vector& v) // Move constructor.
    {x_ = v.x_; y_ = v.y_;}
    Vector(double x, double y) // Another constructor.
    {x_ = x; y_ = y;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

Vector u; // calls Vector::Vector(); u set to (0,0)
Vector v(1.0, 2.0); // calls Vector::Vector(double, double)
Vector w(v); // calls Vector::Vector(const Vector&)
Vector z = u; // calls Vector::Vector(const Vector&)
Vector f(); // declares function f that returns Vector
Vector y = f();
// calls Vector::Vector(Vector&) if move not elided
```

- four constructors provided

## Initializer Lists

- in constructor of class, often we want to control which constructor is used to initialize each data member
- since all data members are constructed before body of constructor is entered, this cannot be controlled inside body of constructor
- to allow control over which constructors are used to initialize individual data members, mechanism called initializer lists provided
- initializer list forces specific constructors to be used to initialize individual data members before body of constructor is entered
- data members always initialized in order of declaration, regardless of order in initializer list

```cpp
class ArrayDouble { // array of doubles class
public:
    ArrayDouble(); // create empty array
    ArrayDouble(int size); // create array of specified size
    // ...
private:
    // ...
};
```

```cpp
class Vector { // n-dimensional real vector class
public:
    Vector(int size) : data_(size) {}
    // force data_ to be constructed with
    // ArrayDouble::ArrayDouble(int)
    // ...
private:
    ArrayDouble data_; // elements of vector
};
```

## Destructors

- when object reaches end of lifetime, typically some cleanup required before object passes out of existence

- destructor is member function that is automatically called when object reaches end of lifetime in order to perform any necessary cleanup

- often object may have allocated resources associated with it (e.g., memory, files, devices, network connections, processes/threads)

- when object destroyed, must ensure that any resources associated with object are released

- destructors often serve to release resources associated with object

- destructor for class T always has name T::~T

- destructor has no return type (not even void)

- destructor cannot be overloaded

- destructor always takes no parameters

- if no destructor is specified, destructor automatically provided that calls destructor for each data member of class type

- sometimes, automatically provided destructor will not have correct behavior

- example:

```cpp
class Widget {
public:
  Widget(int bufferSize) { // Constructor.
    // allocate some memory for buffer
    bufferPtr_ = new char[bufferSize];
  }
  ~Widget() { // Destructor.
    // free memory previously allocated
    delete [] bufferPtr_;
  }
  // copy constructor, assignment operator, ...
private:
  char* bufferPtr_; // pointer to start of buffer
};
```

- without explicitly-provided destructor (i.e., with destructor automatically provided by compiler), memory associated with `bufferPtr_` would not be freed

## Section 2.4.3

## Operator Overloading

### Operator Overloading

- can specify meaning of operator whose operands are one or more user-defined types through process known as operator overloading

- operators that can be overloaded:

| Category | Operators |
| :--- | :--- |
| arithmetic | + - * / % |
| bitwise | ^ & ~ << >> |
| logical | ! && || |
| relational | < > <= >= == != |
| assignment | = |
| compound assignment | += -= *= /= %= ^= &= |= <<= >>= |
| increment/decrement | ++ -- |
| subscript | [] |
| function call | () |
| address, indirection | & * |
| others | ->* , -> new delete |

- not possible to change precedence/associativity or syntax of operators

- meaning of operator specified by specially named function
