
```cpp
auto v = init(); // start heartbeat and initialize v
```

This makes resource handles, such as **Vector** and **thread**, an alternative to using pointers in many cases. In fact, the standard-library “smart pointers,” such as `unique_ptr`, are themselves resource handles (§5.2.1).

I used the standard-library **vector** to hold the **threads** because we don’t get to parameterize **Vector** with an element type until §3.4.1.

In very much the same way as **new** and **delete** disappear from application code, we can make pointers disappear into resource handles. In both cases, the result is simpler and more maintainable code, without added overhead. In particular, we can achieve **strong resource safety**; that is, we can eliminate resource leaks for a general notion of a resource. Examples are **vectors** holding memory, **threads** holding system threads, and **fstreams** holding file handles.

### 3.3.4 Suppressing Operations

Using the default copy or move for a class in a hierarchy is typically a disaster: given only a pointer to a base, we simply don’t know what members the derived class has (§3.2.2), so we can’t know how to copy them. So, the best thing to do is usually to _delete_ the default copy and move operations, that is, to eliminate the default definitions of those two operations:

```cpp
class Shape {
public:
    Shape(const Shape&) = delete;
    // no copy operations
    Shape& operator=(const Shape&) = delete;
    Shape(Shape&&) = delete;
    // no move operations
    Shape& operator=(Shape&&) = delete;

    Shape();
    // ...
};
```

Now an attempt to copy a Shape will be caught by the compiler. If you need to copy an object in a class hierarchy, write some kind of clone function (§22.2.4).

In this particular case, if you forgot to **delete** a copy or move operation, no harm is done. A move operation is *not* implicitly generated for a class where the user has explicitly declared a destructor. Furthermore, the generation of copy operations is deprecated in this case (§44.2.3). This can be a good reason to explicitly define a destructor even where the compiler would have implicitly provided one (§17.2.3).

A base class in a class hierarchy is just one example of an object we wouldn't want to copy. A resource handle generally cannot be copied just by copying its members (§5.2, §17.2.2).

The **=delete** mechanism is general, that is, it can be used to suppress any operation (§17.6.4).

## A Tour of C++: Abstraction Mechanisms

## Chapter 3

### 3.4 Templates

Someone who wants a vector is unlikely always to want a vector of **doubles**. A vector is a general concept, independent of the notion of a floating-point number. Consequently, the element type of a vector ought to be represented independently. A *template* is a class or a function that we parameterize with a set of types or values. We use templates to represent concepts that are best understood as something very general from which we can generate specific types and functions by specifying arguments, such as the element type double.

### 3.4.1 Parameterized Types

We can generalize our vector-of-doubles type to a vector-of-anything type by making it a template and replacing the specific type double with a parameter. For example:

```cpp
template<typename T>
class Vector {
private:
    T* elem; // elem points to an array of sz elements of type T
    int sz;
public:
    Vector(int s);
    // constructor: establish invariant, acquire resources
    ~Vector() { delete[] elem; }
    // destructor: release resources
    // ... copy and move operations ...
    T& operator[](int i);
    const T& operator[](int i) const;
    int size() const { return sz; }
};
```

The template<typename T> prefix makes T a parameter of the declaration it prefixes. It is C++’s version of the mathematical “for all T” or more precisely “for all types T.”

The member functions might be defined similarly:

```cpp
template<typename T>
Vector<T>::Vector(int s)
{
    if (s < 0) throw Negative_size{};
    elem = new T[s];
    sz = s;
}
```

```cpp
template<typename T>
const T& Vector<T>::operator[](int i) const
{
    if (i < 0 || size() <= i)
        throw out_of_range{"Vector::operator[]"};
    return elem[i];
}
```

Given these definitions, we can define Vectors like this:

```cpp
Vector<char> vc(200);
// vector of 200 characters
Vector<string> vs(17);
// vector of 17 strings
Vector<list<int>> vli(45);
// vector of 45 lists of integers
```

The >> in Vector<list<int>> terminates the nested template arguments; it is not a misplaced input operator. It is not (as in C++98) necessary to place a space between the two > s.

We can use Vectors like this:

```cpp
void write(const Vector<string>& vs)
// Vector of some strings
{
    for (int i = 0; i != vs.size(); ++i)
        cout << vs[i] << '\n';
}
```

To support the range-for loop for our Vector, we must define suitable begin() and end() functions:

```cpp
template<typename T>
T* begin(Vector<T>& x)
{
    return &x[0]; // pointer to first element
}
```

```cpp
template<typename T>
T* end(Vector<T>& x)
{
    return x.begin() + x.size(); // pointer to one-past-last element
}
```

Given those, we can write:

```cpp
void f2(const Vector<string>& vs) // Vector of some strings
{
    for (auto& s : vs)
        cout << s << "\n";
}
```

Similarly, we can define lists, vectors, maps (that is, associative arrays), etc., as templates (§4.4, §23.2, Chapter 31).

Templates are a compile-time mechanism, so their use incurs no run-time overhead compared to “handwritten code” (§23.2.2).

### 3.4.2 Function Templates

Templates have many more uses than simply parameterizing a container with an element type. In particular, they are extensively used for parameterization of both types and algorithms in the standard library (§4.4.5, §4.5.5). For example, we can write a function that calculates the sum of the element values of any container like this:

```cpp
template<typename Container, typename Value>
Value sum(const Container& c, Value v)
{
    for (auto x : c)
        v += x;
    return v;
}
```

The Value template argument and the function argument v are there to allow the caller to specify the type and initial value of the accumulator (the variable in which to accumulate the sum):

```cpp
void user(Vector<int>& vi, std::list<double>& ld, std::vector<complex<double>>& vc)
{
    int x = sum(vi,0);
    // the sum of a vector of ints (add ints)
    double d = sum(vi,0.0);
    // the sum of a vector of ints (add doubles)
    double dd = sum(ld,0.0);
    // the sum of a list of doubles
    auto z = sum(vc,complex<double>{});
    // the sum of a vector of complex<double>
    // the initial value is {0.0,0.0}
}
```

The point of adding ints in a double would be to gracefully handle a number larger than the largest int. Note how the types of the template arguments for sum<T,V> are deduced from the function arguments. Fortunately, we do not need to explicitly specify those types.

This sum() is a simplified version of the standard-library accumulate() (§40.6).

### 3.4.3 Function Objects

One particularly useful kind of template is the function object (sometimes called a functor), which is used to define objects that can be called like functions. For example:

```cpp
template<typename T>
class Less_than {
    const T val; // value to compare against
public:
    Less_than(const T& v) : val(v) {}
    bool operator()(const T& x) const { return x < val; } // call operator
};
```

The function called operator() implements the “function call,” “call,” or “application” operator ().

We can define named variables of type Less_than for some argument type:

```cpp
Less_than<int> lti {42}; // lti(i) will compare i to 42 using < (i < 42)
Less_than<string> lts {"Backus"}; // lts(s) will compare s to "Backus" using < (s < "Backus")
```

We can call such an object, just as we call a function:

```cpp
void fct(int n, const string& s)
{
    bool b1 = lti(n);
    // true if n < 42
    bool b2 = lts(s);
    // true if s < "Backus"
    // ...
}
```
