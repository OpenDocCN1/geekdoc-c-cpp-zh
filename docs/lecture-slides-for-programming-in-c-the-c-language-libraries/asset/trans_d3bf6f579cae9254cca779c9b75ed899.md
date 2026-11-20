

## 可变参数类模板：Integer_sequence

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

## 折叠表达式

- 可能希望对参数包中的所有元素应用二元运算符（如 +）
- 折叠表达式通过二元运算符将参数包归约（即折叠）
- op：二元运算符
- E：包含未展开参数包的表达式
- I：不包含未展开参数包的表达式

| 折叠 | 语法 | 展开 |
|---|---|---|
| 一元左 | `( ... op E )` | `( (E1 op E2) op ... ) op EN` |
| 一元右 | `(E op ... )` | `E1 op ( ... op (EN-1 op EN) )` |
| 二元左 | `(I op ... op E)` | `( ( (I op E1) op E2 ) op ... ) op EN` |
| 二元右 | `(E op ... op I)` | `E1 op ( ... op (EN-1 op (EN op I) ) )` |

- 对空参数包的一元折叠：

| 运算符 | 空参数包的值 |
|---|---|
| `&&` | `true` |
| `||` | `false` |
| `,` | `void()` |

## 未使用折叠表达式的求和示例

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

## 使用折叠表达式的求和示例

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

## 未使用折叠表达式的打印示例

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

## 使用折叠表达式的打印示例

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

## constexpr 友好的异构列表示例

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

## constexpr 友好的同构列表示例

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

## 第 2.5.6 节

## 模板特例化

## 模板特例化

- 有时为特定模板参数选择提供模板的定制版本是可取的
- 模板的定制版本可以通过称为模板特例化的语言特性来指定
- 两种特例化：显式和偏特化
- 显式特例化（较非正式地称为全特化）：所有模板参数均固定的模板定制版本
- 偏特化：仅部分模板参数固定的模板定制版本
- 类模板、函数模板和变量模板均可特例化
- 别名模板不能特例化
- 类模板和变量模板可以偏特化或显式特例化
- 函数模板只能显式特例化（不能偏特化）

- 显式特例化的语法：
  `template <> declaration`

- _declaration_: 模板化实体（例如，函数、类、变量）的声明

- 示例：

```cpp
// unspecialized template
template <class T, class U>
void func(T x, U y) { /* ... */ }

// explicit specialization of template
// (for when template parameters are bool, bool)
template <>
void func<bool, bool>(bool x, bool y) { /* ... */ }
```

## 偏特化

- 类模板偏特化的语法：
  template <parameter_list> class_key
  class_name <argument_list> declaration

- 变量模板偏特化的语法：
  template <parameter_list> type_name
  variable_name <argument_list> declaration

- class_key：class 或 struct 关键字（用于类模板）

- class_name：正在被特例化的类（用于类模板）

- type_name：变量的类型（用于变量模板）

- variable_name：正在被特例化的变量（用于变量模板）

- argument_list：模板参数列表

- declaration：模板化实体（例如，类、变量）的声明

- 示例：

```cpp
// unspecialized template
template <class T, int N> class Widget { /* ... */ };

// partial specialization of template
// (for when first template parameter is bool)
template <int N> class Widget<bool, N> { /* ... */ };
```

