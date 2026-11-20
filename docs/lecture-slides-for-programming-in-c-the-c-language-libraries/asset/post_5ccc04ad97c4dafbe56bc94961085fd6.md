
## Variadic Class Template: Integer_sequence

```cpp
#include <iostream>
#include <cstdint>

template <class T, T... Values>
class Integer_sequence {
public:
    using value_type = T;
    using const_iterator = const T*;
    constexpr std::size_t size() const
    {return sizeof...(Values);}
    constexpr T operator[](int i) const {return values_[i];}
    constexpr const_iterator begin() const
    {return &values_[0];}
    constexpr const_iterator end() const
    {return &values_[size()];}
private:
    static constexpr T values_[sizeof...(Values)] =
    {Values...};
};

template <class T, T... Values>
constexpr T
Integer_sequence<T, Values...>::values_[sizeof...(Values)];

int main() {
    Integer_sequence<std::size_t, 1, 2, 4, 8> seq;
    std::cout << seq.size() << '\n' << seq[0] << '\n';
    for (auto i : seq) {std::cout << i << '\n';}
}
```

```cpp
#include <iostream>

template <int... Args>
constexpr int int_array[] = {Args...};

int main() {
    for (auto i : int_array<1,2,4,8>) {
        std::cout << i << '\n';
    }
}

/* Output:
1
2
4
8
*/
```

```cpp
#include <iostream>
#include <string>
#include <tuple>

template <class... Ts>
using My_tuple = std::tuple<bool, Ts...>;

int main() {
    My_tuple<int, std::string> t(true, 42,
       "meaning of life");
    std::cout << std::get<0>(t) << ' '
       << std::get<1>(t) << ' '
       << std::get<2>(t) << '\n';
}

/* Output:
1 42 meaning of life
*/
```

## Fold Expressions

- may want to apply binary operator (such as +) across all elements in parameter pack
- fold expression reduces (i.e., folds) parameter pack over binary operator
- op: binary operator
- E: expression that contains unexpanded parameter pack
- I: expression that does not contain unexpanded parameter pack

| Fold | Syntax | Expansion |
|---|---|---|
| unary left | `( ... op E )` | `( (E1 op E2) op ... ) op EN` |
| unary right | `(E op ... )` | `E1 op ( ... op (EN-1 op EN) )` |
| binary left | `(I op ... op E)` | `( ( (I op E1) op E2 ) op ... ) op EN` |
| binary right | `(E op ... op I)` | `E1 op ( ... op (EN-1 op (EN op I) ) )` |

- unary fold of empty parameter pack:

| Operator | Value for Empty Parameter Pack |
|---|---|
| `&&` | `true` |
| `||` | `false` |
| `,` | `void()` |

## Sum Example Without Fold Expression

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class T>
auto sum(T x) {
    return x;
}

template <class T, class... Args>
auto sum(T x, Args... args) {
    return x + sum(args...);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
    // sum(); // ERROR: no matching function call
}

/* Output:
The answer is 42.
*/
```

## Sum Example With Fold Expression

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class T, class... Args>
auto sum(T x, Args... args) {
    return x + (... + args);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
    // sum(); // ERROR: no matching function call
}

/* Output:
The answer is 42.
*/
```

## Print Example Without Fold Expression

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

std::ostream& print() {return std::cout;}

template <class T>
std::ostream& print(const T& value) {
    return std::cout << value;
}

template <class T, class... Args>
std::ostream& print(const T& value, const Args&... args) {
    if (!(std::cout << value)) {
        return std::cout;
    }
    return print(args...);
}

int main() {
    print("The "s, "answer "s, "is "s, 42, ".\n"s);
    print(); // OK: no-op
}

/* Output:
The answer is 42.
*/
```

## Print Example With Fold Expression

```cpp
#include <iostream>
#include <string>
using namespace std::string_literals;
template <class... Args>
std::ostream& print(const Args&... args) {
    return (std::cout << ... << args);
}
int main() {
    print("The "s, "answer "s, "is "s, 42, ".\n"s);
    print(); // OK: no-op
}
/* Output:
The answer is 42.
*/
```

```cpp
#include <cassert>
template <class... Args>
bool all(Args... args)
{return (... && args);}
template <class... Args>
bool any(Args... args)
{return (... || args);}
template <class... Args>
bool one(Args... args)
{return (0 + ... + args) == 1;}
template <class... Args>
bool even(Args... args)
{return (1 + ... + args) % 2;}
int main() {
    assert(all(false, true, true) == false);
    assert(all(true, true, true) == true);
    assert(any(false, false, true) == true);
    assert(any(false, false, false) == false);
    assert(one(true, false, false) == true);
    assert(one(true, true, false) == false);
    assert(even(true, true, false) == true);
    assert(even(true, false, false) == false);
    assert(even() == true && one() == false);
}
```

## Constexpr-Friendly Heterogeneous List Example

```cpp
#include <iostream>
#include <tuple>
// heterogeneous list of constant values
template <auto... vs> class value_list {
public:
    constexpr value_list() : v_(vs...) {}
    template <int n> constexpr auto get() const
    {return std::get<n>(v_);}
    constexpr int size() const {return sizeof...(vs);}
private:
    std::tuple<decltype(vs)...> v_;
};

int main() {
    constexpr value_list<42, true, 'A'> v;
    constexpr auto n = v.size();
    constexpr auto a = v.get<0>();
    constexpr auto b = v.get<1>();
    constexpr auto c = v.get<2>();
    std::cout << n << ' ' << a << ' ' << b << ' ' << c << '\n';
}
```

## Constexpr-Friendly Homogeneous List Example

```cpp
#include <iostream>
#include <tuple>

// homogeneous list of constant values
template <auto v1, decltype(v1)... vs> class value_list {
public:
    constexpr value_list() : v_(v1, vs...) {}
    template <int n> constexpr auto get() const
    {return std::get<n>(v_);}
    constexpr int size() const {return 1 + sizeof...(vs);}
private:
    std::tuple<decltype(v1), decltype(vs)...> v_;
};

int main() {
    constexpr value_list<1, 2, 3> v;
    constexpr auto n = v.size();
    constexpr auto a = v.get<0>();
    constexpr auto b = v.get<1>();
    constexpr auto c = v.get<2>();
    std::cout << n << ' ' << a << ' ' << b << ' ' << c << '\n';
}
```

## Section 2.5.6

## Template Specialization

## Template Specialization

- sometimes can be desirable to provide customized version of template for certain choices of template parameters
- customized version of templates can be specified through language feature known as template specialization
- two kinds of specialization: explicit and partial
- explicit specialization (less formally known as full specialization): customized version of template where all template parameters are fixed
- partial specialization: customized version of template where only some of template parameters are fixed
- class templates, function templates, and variable templates can all be specialized
- alias templates cannot be specialized
- class templates and variable templates can be partially or explicitly specialized
- function templates can only be explicitly specialized (not partially)

- syntax for explicit specialization:
  `template <> declaration`

- _declaration_: declaration of templated entity (e.g., function, class, variable)

- example:

```cpp
// unspecialized template
template <class T, class U>
void func(T x, U y) { /* ... */ }

// explicit specialization of template
// (for when template parameters are bool, bool)
template <>
void func<bool, bool>(bool x, bool y) { /* ... */ }
```

## Partial Specialization

- syntax for partial specialization of class template:
  template <parameter_list> class_key
  class_name <argument_list> declaration

- syntax for partial specialization of variable template:
  template <parameter_list> type_name
  variable_name <argument_list> declaration

- class_key: class or struct keyword (for class template)

- class_name: class being specialized (for class template)

- type_name: type of variable (for variable template)

- variable_name: variable being specialized (for variable template)

- argument_list: template argument list

- declaration: declaration of templated entity (e.g., class, variable)

- example:

```cpp
// unspecialized template
template <class T, int N> class Widget { /* ... */ };

// partial specialization of template
// (for when first template parameter is bool)
template <int N> class Widget<bool, N> { /* ... */ };
```
