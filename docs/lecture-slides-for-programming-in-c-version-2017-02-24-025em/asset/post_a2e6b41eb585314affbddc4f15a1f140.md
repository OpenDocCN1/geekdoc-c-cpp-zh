
```cpp
class IsGreater { // Functor class
public:
    IsGreater(int threshold) : threshold_(threshold) {}
    bool operator()(int x) const {
        return x > threshold_;
    }
private:
    // state information for functor
    int threshold_; // threshold for comparison
};

void myFunc() {
    IsGreater isGreater(5); // functor
    int x = 3;
    bool result = isGreater(x);
    // calls IsGreater::operator()(int)
    // result == false
}
```

## Section 2.5 Templates

- **generic programming**: algorithms written in terms of types to be specified later (i.e., algorithms are generic in sense of being applicable to any type that meets only some very basic constraints)
- templates facilitate generic programming
- extremely important language feature
- avoids code duplication
- leads to highly efficient and customizable code
- promotes code reuse
- C++ standard library makes very heavy use of templates (actually, most of standard library consists of templates)
- many other libraries make heavy use of templates (e.g., CGAL, Boost)

### Section 2.5.1 Function Templates

- consider following functions:

```cpp
int max(int x, int y)
{return x > y ? x : y;}

double max(double x, double y)
{return x > y ? x : y;}

// more similar-looking max functions...
```

- each of above functions has same general form; that is, for some type T, we have:

```cpp
T max(T x, T y)
{return x > y ? x : y;}
```

- would be nice if we did not have to repeatedly type, debug, test, and maintain nearly identical code
- in effect, would like code to be parameterized on type T

- function template is family of functions parameterized by one or more parameters
- each template parameter can be: non-type (e.g., integral constant), type, template, or parameter pack (in case of variadic template)
- syntax for template function has general form:
  `template <parameter_list> function_declaration`
- parameter_list: parameters on which template function depends
- function_declaration: function declaration or definition
- type parameter designated by `class` or `typename` keyword
- template parameter designated by `template` keyword
- template template parameter must use `class` keyword
- non-type parameter designated by its type (e.g., `bool`, `int`)
- example:

```cpp
// declaration of function template
template <class T> T max(T x, T y);
// definition of function template
template <class T> T max(T x, T y)
{return x > y ? x : y;}
```

### Function Templates (Continued)

- to explicitly identify particular instance of template, use syntax: function<parameters>
- example:
- for function template declaration:
- template <class T> T max(T x, T y);
- max<int> refers to int max(int, int)
- max<double> refers to double max(double, double)

- compiler only creates code for function template when it is instantiated (i.e., used)
- therefore, definition of function template must be visible in place where it is instantiated
- consequently, function template definitions usually appear in header file
- template code only needs to pass basic syntax checks, unless actually instantiated

```cpp
// compute minimum of two values
template <class T>
T min(T x, T y) {
    return x < y ? x : y;
}

// compute square of value
template <typename T>
T sqr(T x) {
    return x * x;
}

// swap two values
template <class T>
void swap(T& x, T& y) {
    T tmp = x;
    x = y;
    y = tmp;
}

// invoke function/functor multiple times
template <int N = 1, typename F, typename T>
void invoke(F func, const T& value) {
    for (int i = 0; i < N; ++i) {
        func(value);
    }
}
```

- overload resolution proceeds (in order) as follows:
- 1. look for an exact match with zero or more trivial conversions on (nontemplate) functions; if found call it
- 2. look for function template from which function that can be called with exact match with zero or more trivial conversions can be generated; if found, call it
- 3. try ordinary overload resolution for functions; if function found, call it; otherwise, call is error

- in each step, if more than one match found, call is ambiguous and is error
- template function only used in case of exact match, unless explicitly forced
- example:

```cpp
template <class T>
T max(T x, T y) {return x > y ? x : y;}

void func(int i, int j, double x, double y) {
    double z = max(x, y); // calls max<double>
    int k = max(i, j); // calls max<int>
    z = max(i, x); // ERROR: no match
    z = max<double>(i, x); // calls max<double>
}
```

- qualified name is name that specifies scope
- example:

```cpp
#include <iostream>

int main(int argc, char** argv) {
    for (int i = 0; i < 10; ++i) {
        std::cout << "Hello, world!" << std::endl;
    }
}
```

- in above example, names std::cout and std::endl are qualified, while names main, argc, argv, and i, are not qualified

- dependent name is name that depends on template parameter
- example:

```cpp
template <class T>
void func(const T& x) {
    int i = T::magicValue;
    // ...
}
```

- name T::magicValue is dependent

- to avoid any potential ambiguities, compiler will automatically assume qualified dependent name does not name type unless **typename** keyword is used
- must precede qualified dependent name that names type by **typename**
- in following example, note use of **typename** keyword:

```cpp
1 #include <vector>
2
3 template <class T>
4 void func(const T& x) {
5     std::vector<T> v(42, x);
6     // std::vector<T>::const_iterator is
7     // qualified dependent name
8     for (typename std::vector<T>::const_iterator i =
9         v.begin(); i != v.end(); ++i) {
10        // std::vector<T>::value_type is
11        // qualified dependent name
12        typename std::vector<T>::value_type x = *i;
13        // ...
14    }
15    // ...
16 }
```

### Why typename is Needed

```cpp
int x = 42;

template <class T> void func() {
    // The compiler must be able to check syntactic
    // correctness of this template code without
    // knowing T. Without knowing T, however, the
    // meaning of following line of code is ambiguous.
    // Is it a declaration of a variable x or an
    // expression consisting of a binary operator*
    // with operands T::foo and x?
    T::foo* x; // Does T::foo name a type or an object?
    // ...
}

struct ContainsType {
    using foo = int; // foo is type
    // ...
};

struct ContainsValue {
    static int foo; // foo is value
    // ...
};

int main() {
    // Only one of the following lines should be valid.
    func<ContainsValue>();
    func<ContainsType>();
}
```

```cpp
1 // templates_1_0.cpp
2
3 #include <iostream>
4 #include <complex>
5 #include "templates_1_1.hpp"
6
7 int main() {
8     std::complex<double> a(0.0, 1.0);
9     auto b = square(a);
10    std::cout << b << '\n';
11
12 }
```

```cpp
1 // templates_1_1.hpp
2
3 template <class T>
4 T square(const T&);
```

```cpp
1 // templates_1_1.cpp
2
3 #include "templates_1_1.hpp"
4
5 template <class T>
6 T square(const T& x) {
7     return x * x;
8 }
```

### Section 2.5.2 Class Templates

- consider almost identical complex number classes:

```cpp
class ComplexDouble {
public:
    ComplexDouble(double x = 0.0, double y = 0.0) : x_(x), y_(y) {}
    double real() const { return x_; }
    double imag() const { return y_; }
    // ...
private:
    double x_, y_; // real and imaginary parts
};
```

```cpp
class ComplexFloat {
public:
    ComplexFloat(float x = 0.0f, float y = 0.0f) : x_(x), y_(y) {}
    float real() const { return x_; }
    float imag() const { return y_; }
    // ...
private:
    float x_, y_; // real and imaginary parts
};
```

- both of above classes are special cases of following class parameterized on type T:

```cpp
template <class T>
class Complex {
public:
    Complex(T x = T(0), T y = T(0)) : x_(x), y_(y) {}
    T real() const { return x_; }
    T imag() const { return y_; }
    // ...
private:
    T x_, y_; // real and imaginary parts
};
```

- again, would be nice if we did not have to repeatedly type, debug, test, and maintain nearly identical code
