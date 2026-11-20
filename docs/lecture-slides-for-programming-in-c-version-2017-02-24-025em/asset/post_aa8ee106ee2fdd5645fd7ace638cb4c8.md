
## Section 2.5.7 Miscellany

### Overload Resolution and Substitution Failure

- when creating candidate set (of functions) for overload resolution, some or all candidates of that set may be result of instantiated templates with template arguments substituted for corresponding template parameters
- process of substituting template arguments for corresponding template parameters can lead to invalid code, known as substitution failure
- substitution failure not treated as error
- instead, substitution failure simply causes overload to be removed from candidate set
- this behavior often referred to by term “substitution failure is not an error (SFINAE)”
- if substitution failure were treated as error, this would place heavy burden on programmer to avoid compile errors when using function templates
- SFINAE behavior often exploited in template metaprogramming

### Some Kinds of Substitution Failures

- attempting to instantiate pack expansion containing multiple parameter packs of differing lengths
- attempting to create array with element type that is **void**, function type, reference type, or abstract class type
- attempting to create array with size that is zero or negative
- attempting to use type that is not class or enumeration type in qualified name
- attempting to use type in nested name specifier of qualified ID, when type does not contain specified member, or
  - specified member is not type where type is required
  - specified member is not template where template is required
  - specified member is not non-type where non-type is required
- attempting to create pointer to reference type
- attempting to create reference to **void**
- attempting to create pointer to member of T when T is not class type
- attempting to give invalid type to non-type template parameter
- attempting to perform invalid conversion in either template argument expression, or expression used in function declaration
- attempting to create function type in which parameter has type of **void**, or in which return type is function type or array type
- attempting to create function type in which parameter type or return type is abstract class

- to make SFINAE more convenient to exploit, class template `std::enable_if` and alias template `std::enable_if_t` are provided

- declaration of class template enable_if:
  ```
  template <bool B, class T = void>
  struct enable_if;
  ```

- if B is true, class has member type type defined as T; otherwise, class has no type member

- possible implementation of enable_if:
  ```
  1 template <bool B, class T = void>
  2 struct enable_if {};
  3
  4 template <class T>
  5 struct enable_if<true, T> {
  6     typedef T type;
  7 };
  ```

- declaration of alias template enable_if_t:
  ```
  template <bool B, class T = void>
  using enable_if_t = typename enable_if<B, T>::type;
  ```

- if enable_if_t is used with its first parameter as false, substitution failure will result

```cpp
#include <iostream>
#include <type_traits>
#include <cmath>

// integral version (uses left shift)
template <class T>
std::enable_if_t<std::is_integral<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "integral version\n";
    return x << n;
}

// floating-point version (uses pow)
template <class T>
std::enable_if_t<std::is_floating_point<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "floating-point version\n";
    return x * std::pow(2.0, n);
}

int main() {
    std::cout << mult_by_pow_2(2, 2) << '\n';
    // will call integral version
    std::cout << mult_by_pow_2(0.5, 4) << '\n';
    // will call floating-point version
}
```

## Section 2.5.8 References

- 1. D. Vandevoorde and N. M. Josuttis. *C++ Templates: The Complete Guide*. Addison Wesley, 2002.
- 2. P. Sommerlad. *Variadic and variable templates*. *Overload*, 126:14–17, Apr. 2015. Available online at http://accu.org/index.php/journals/2087.
- 3. A. Sutton. *Introducing concepts*. *Overload*, 129:4–8, Oct. 2015. Available online at http://accu.org/index.php/journals/2157.
- 4. A. Sutton. *Defining concepts*. *Overload*, 131:4–8, Feb. 2016. Available online at http://accu.org/index.php/journals/2198.
- 1. Peter Sommerlad. Variadic Templates in C++11/C++14: An Introduction, CppCon, Bellevue, WA, USA, Sept 19–25, 2015. https://youtu.be/R1G3P5SRXCw.
- 2. Arthur O'Dwyer. Template Normal Programming. CppCon, Bellevue, WA, USA, Sept. 18–23, 2016. https://youtu.be/vwrXHznaYLA and https://youtu.be/VIz6xBvwYd8. [This talk is split into two parts.]

## Section 2.6 Lambda Expressions

### Motivation for Lambda Expressions

- functor classes extremely useful, especially for generic programming
- writing definitions of functor classes somewhat tedious, especially if many such classes
- functor classes all have same general structure (i.e., constructor, function-call operator, zero or more data members)
- would be nice if functor could be created without need to explicitly write functor-class definition
- lambda expressions provide compact notation for creating functors
- convenience feature (not fundamentally anything new that can be done with lambda expressions that could not already have been done without them)

- lambda expression consists of:
  1. introducer: capture list in square brackets
  2. declarator: parameter list in parentheses followed by return type using trailing return-type syntax
  3. compound statement in brace brackets
- capture list specifies objects to be captured as data members
- declarator specifies parameter list and return type of function-call operator
- compound statement specifies body of function-call operator
- if no declarator specified, defaults to ()
- if no return type specified, defaults to type of expression in return statement, or void if no return statement
- when evaluated, lambda expression yields object called closure (which is essentially a functor)
- examples:

```
[] (double x) ->int{return floor(x);}
[] (int x, int y){return x < y;}
[] {std::cout << "Hello, World!\n";}
```

- closure object is unnamed (temporary object)
- closure type is unnamed
- **operator**() is always inline
- **operator**() is const member function unless **mutable** keyword used
- if no capture, closure type provides conversion function to pointer to function having same parameter and return types as closure type's function call operator; value returned is address of function that, when invoked, has same effect as invoking closure type's function call operator (function pointer not tied to lifetime of closure object)
- although **operator**() in closure very similar to case of normal functor, not everything same (e.g., **operator**() member in closure type cannot access **this** pointer for closure type)

```cpp
#include <iostream>

int main() {
    [](std::cout << "Hello, World!\n";)();
}
```

```cpp
#include <iostream>

struct Hello {
    void operator()() const {
        std::cout << "Hello, World!\n";
    }
};

int main() {
    Hello hello;
    hello();
}
```

### Comparison Functor Example

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(),
              [](int x, int y) {return abs(x) < abs(y);});
    for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

struct abs_less {
    bool operator()(int x, int y) const
    {return abs(x) < abs(y);}
};

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(), abs_less());
    for (auto x : v) std::cout << x << '\n';
}
```
