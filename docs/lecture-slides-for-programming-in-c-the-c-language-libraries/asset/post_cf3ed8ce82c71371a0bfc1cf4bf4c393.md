
- class template is family of classes parameterized on one or more parameters

- each template parameter can be: non-type (e.g., integral constant), type, template, or parameter pack (in case of variadic template)

- syntax has general form:

```
template <parameter_list> class_declaration
```

- parameter_list: parameter list for class

- class_declaration: class/struct declaration or definition

- example:

```
// declaration of class template
template <class T, unsigned int size>
class MyArray;

// definition of class template
template <class T, unsigned int size>
class MyArray {
// ...
T array_[size];
};

MyArray<double, 100> x;
```

- compiler only generates code for class template when it is instantiated (i.e., used)

- since compiler only generates code for class template when it is instantiated, definition of template must be visible at point where instantiated

- consequently, class template code usually placed in header file

- template code only needs to pass basic syntax checks, unless actually instantiated

- compile errors related to class templates can often be very long and difficult to parse (especially, when template class has parameters that are template classes which, in turn, have parameters that are template classes, and so on)

## Class Template Example

```cpp
// complex number class template
template <class T>
class Complex {
public:
    Complex(T x = T(0), T y = T(0)) :
        x_(x), y_(y) {}
    T real() const {
        return x_;
    }
    T imag() const {
        return y_;
    }
    // ...
private:
    T x_; // real part
    T y_; // imaginary part
};

Complex<int> zi;
Complex<double> zd;
```

- class template parameters can have *default values*

- example:

```
template <class T = int, unsigned int size = 2>
struct MyArray {
    T data[size];
};

MyArray<> a; // MyArray<int, 2>
MyArray<double> b; // MyArray<double, 2>
MyArray<double, 10> b; // MyArray<double, 10>
```

## Qualified Dependent Names

- qualified dependent name assumed not to name type, unless preceded by **typename** keyword

- in following example, note use of **typename** keyword:

```cpp
#include <vector>

template <class T> class Vector {
public:
    using Coordinate = typename T::Coordinate;
    using Distance = typename T::Distance;
    Vector(const std::vector<Coordinate>& coords) :
        coords_(coords) {}
    Distance squaredLength() const {
        Distance d = Distance(0);
        for (typename
             std::vector<Coordinate>::const_iterator i =
             coords_.begin(); i != coords_.end(); ++i) {
            typename std::vector<Coordinate>::value_type
                x = *i;
            d += x * x;
        }
        return d;
    }
// ...
private:
    std::vector<Coordinate> coords_;
};
```

```cpp
#include <vector>
#include <list>
#include <deque>
#include <memory>

template <template <class, class> class Container, class Value>
class Stack {
public:
    // ...
private:
    Container<Value, std::allocator<Value>> data_;
};

int main() {
    Stack<std::vector, int> s1;
    Stack<std::list, int> s2;
    Stack<std::deque, int> s3;
}
```

- template parameters for class template can be deduced based on arguments passed to constructor

- example:

```
std::tuple t(42, 'A');
// OK: deduced as tuple<int, char>
```

- deduction only performed if no template arguments provided

- example:

```
std::tuple<int> t(1, 2);
// ERROR: missing template parameter, as
// no template parameter deduction takes place
```

```cpp
#include <vector>
#include <tuple>
#include <set>
#include <string>

using namespace std::string_literals;

auto get_tuple() {
    return std::tuple("Zaphod"s, 42);
    // deduces tuple<std::string, int>
}

int main() {
    std::vector v{1, 2, 3};
    // deduces vector<int>
    std::tuple t{true, 'A', 42};
    // deduces tuple<bool, char, int>
    std::pair p(42, "Hello"s);
    // deduces pair<int, std::string>
    std::set s{0.5, 0.25};
    // deduces set<double>
    //auto ptr = new std::tuple(true, 42);
    // should deduce tuple<bool, int>?
    // fails to compile with GCC 7.1.0
}
```

One can provide additional rules to be used to determine how class template parameters should be deduced when not provided.

Such rules are called deduction guides.

A deduction guide itself can be either a template or a non-template.

Deduction guides must be introduced in the same scope as the class template.

Example:
// class definition
template <class T> smart_ptr {/* ... */};
// deduction guide
template <class T>
smart_ptr(T*) -> smart_ptr<T>;

Example:
// class definition
template <class T> name {/* ... */};
// deduction guide
name(const char*) -> name<std::string>;

```cpp
#include <string>
#include <type_traits>

using namespace std::string_literals;

template <class T>
class Name {
public:
    Name(T first, T last) : first_(first), last_(last) {}

    // ...
private:
    T first_;
    T last_;
};

// deduction guide
Name(const char*, const char*) -> Name<std::string>;

int main() {
    Name n("Zaphod", "Beeblebrox");
    // deduces Name<std::string> via deduction guide
    static_assert(std::is_same_v<decltype(n), Name<std::string>>);
    Name n2("Jane", "Doe");
    // deduces Name<std::string> (without deduction guide)
    static_assert(std::is_same_v<decltype(n2), Name<std::string>>);
}
```

- can use auto keyword for non-type template parameter

- in such case, type of non-type template parameter will be deduced

- example:

```cpp
template <auto v>
struct constant {
    static constexpr decltype(v) value = v;
};
using forty_two_type = constant<42>;
// template parameter v deduced to have type int
```

- non-type template parameter type deduction is probably most useful for template metaprogramming

## Example Without Auto Non-Type Template Parameter

```cpp
#include <cstdlib>
#include <iostream>

template<class T, T v>
struct integral_constant {
    using value_type = T;
    static constexpr value_type value = v;
    using type = integral_constant;
    constexpr operator value_type() const noexcept {
        return value;
    }
    constexpr value_type operator()() const noexcept {
        return value;
    }
};

using forty_two_type = integral_constant<int, 42>;

int main() {
    constexpr forty_two_type x;
    constexpr auto v = x.value;
    std::cout << v << '\n';
}
```

```cpp
#include <cstdint>
#include <iostream>

template<auto v>
struct integral_constant {
    using value_type = decltype(v);
    static constexpr value_type value = v;
    using type = integral_constant;
    constexpr operator value_type() const noexcept {
        return value;
    }
    constexpr value_type operator()() const noexcept {
        return value;
    }
};

using forty_two_type = integral_constant<42>;

int main() {
    constexpr forty_two_type x;
    constexpr auto v = x.value;
    std::cout << v << '\n';
}
```

## Section 2.5.3

## Variable Templates

A variable template is a family of variables parameterized on one or more parameters.

Each template parameter can be: non-type (e.g., integral constant), type, template, or parameter pack (in case of variadic templates).

Although less frequently used than function and class templates, variable templates are quite useful in some situations.

Syntax has general form:
template <parameter_list> variable_declaration

parameter_list: parameter list for variable template

variable_declaration: variable declaration or definition

Example:

```
template <class T>
T meaning_of_life = T(42);

int x = meaning_of_life<int>;
```

```cpp
#include <limits>
#include <complex>
#include <iostream>

template <typename T>
constexpr T pi =
    T(3.14159265358979323846264338327950288419716939937510L);

int main() {
    std::cout.precision(
        std::numeric_limits<long double>::max_digits10);
    std::cout << pi<int> << '\n';
    std::cout << pi<float> << '\n';
    std::cout << pi<double> << '\n';
    std::cout << pi<long double> << '\n';
    std::cout << pi<std::complex<float>> << '\n';
    std::cout << pi<std::complex<double>> << '\n';
    std::cout << pi<std::complex<long double>> << '\n';
}
```
