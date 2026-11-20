

## 参数包（续 2）

- 在模板参数**无法推导**的上下文中（例如，主类模板），*仅最后一个*模板参数可以是参数包

- 在模板参数**可以推导**的上下文中（例如，函数模板和类模板偏特化），模板参数包*不必是最后一个*模板参数

- 示例：

```cpp
template <class U, class... Ts> class C1 { /* ... */ };
// OK: Ts is last template parameter

template <class... Ts, class U> class C2 { /* ... */ };
// ERROR: Ts not last and U not deduced

template <class... Ts, class U> void f1(Ts... ts)
{ /* ... */ } // NOT OK: Ts not last and U not deduced

template <class... Ts, class U> void f2(Ts... ts, U u)
{ /* ... */ } // OK: Ts not last but U is deduced

int main() {
    f1<int, int, bool>(1, 2, true);
    // ERROR: no matching function call

    f2<int, int>(1, 2, true); // OK
    f2(1, 2, true); // ERROR: one argument expected
}
```

- **参数包展开**：将包展开为其组成元素

- 表达式 *模式* 的参数包展开语法，其中必须包含参数包：
  - *模式*...

```cpp
template <class... Ts> void f(Ts... t) { /* ... */ }
template <class... Us> void g(Us... u) {
    f(u...);
    // u... is pack expansion
    // when g is called by main,
    // u... expands to 1, 2.0, 3.0f
}
int main() {
    g(1, 2.0, 3.0f);
}
```

## 可变参数模板示例

```cpp
#include <tuple>

// variadic alias template
template <class... T>
using My_tuple = std::tuple<bool, T...>;

// variadic class template
template <int... Values>
class Integer_sequence {
    // ...
};

// variadic function template
template <class... Ts>
void print(const Ts&... values) {
    // ...
}

// variadic variable template
template <typename T, T... Values>
constexpr T array[] = {Values...};

int main() {
    Integer_sequence<1, 3, 4, 2> x;
    auto a = array<int, 1, 2, 4, 8>;
    My_tuple<int, double> t(true, 42, 42.0);
    print(1'000'000, 1, 43.2, "Hello");
}
```

## 参数包展开

- 参数包展开允许在以下上下文中使用：
  - 函数调用运算符的括号内
  - 模板实参列表中
  - 函数参数列表中
  - 模板参数列表中
  - 类声明中的基类说明符
  - 成员初始化列表
  - 花括号初始化列表
  - lambda 捕获列表
  - 折叠表达式（C++17）

- sizeof... 运算符返回参数包中的元素数量

- 示例：

```cpp
template <int... Values>
constexpr int num_parms = sizeof...(Values);

static_assert(num_parms<1, 2, 3> == 3, "");
static_assert(num_parms<> == 0, "");
```

- 示例：

```cpp
#include <cassert>

template <typename... Ts>
int number_of_arguments(const Ts&... args) {
    return sizeof...(args);
}

int main() {
    assert(number_of_arguments(1, 2, 3) == 3);
    assert(number_of_arguments() == 0);
}
```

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
}
/* Output:
The answer is 42.
*/
```

## 可变参数函数模板：maximum

```cpp
#include <type_traits>
#include <string>
#include <cassert>

using namespace std::string_literals;

template <typename T>
T maximum(const T& a) {return a;}

template <typename T1, typename T2>
typename std::common_type_t<const T1&, const T2&>
maximum(const T1& a, const T2& b) {
    return a > b ? a : b;
}

template <typename T1, typename T2, typename... Args>
typename std::common_type_t<const T1&, const T2&,
    const Args&...>
maximum(const T1& a, const T2& b, const Args&... args) {
    return maximum(maximum(a, b), args...);
}

int main() {
    assert(maximum(1) == 1);
    assert(maximum(1, 2, 3, 4, -1.4) == 4);
    assert(maximum(-1'000'000L, -42L, 10, 42.42) == 42.42);
    assert(maximum("apple"s, "zebra"s, "c++"s) == "zebra"s);
}
```

## 带模板模板参数的可变参数函数模板：print_container

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <set>

template <template <class, class...>
class ContainerType, class ValueType, class... Args>
bool print_container(const ContainerType<ValueType, Args...>&
c) {
    for (auto i = c.begin(); i != c.end();) {
        std::cout << *i;
        if (++i != c.end()) {std::cout << ' ';}
    }
    std::cout << '\n';
    return bool(std::cout);
}

int main() {
    std::vector<int> vi{1, 2, 3, 4, 5};
    std::set<int> si{5, 4, 3, 2, 1};
    std::set<std::string> ss{"world", "hello"};
    print_container(vi);
    print_container(si);
    print_container(ss);
}
```

```cpp
#include <iostream>
#include <cstdlib>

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
    for (auto i : int_array<1, 2, 4, 8>) {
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

## 折叠表达式（C++17）

- 可能希望对参数包中的所有元素应用二元运算符（如 +）

- 折叠表达式通过二元运算符将参数包归约（即折叠）

- op：二元运算符

- E：包含未展开参数包的表达式

- I：不包含未展开参数包的表达式

| 折叠 | 语法 | 展开 |
| :--- | :--- | :--- |
| 一元左 | (... op E) | ((E1 op E2) op ...) op EN |
| 一元右 | (E op ...) | E1 op (... op (EN-1 op EN)) |
| 二元左 | (I op ... op E) | (((I op E1) op E2) op ...) op EN |
| 二元右 | (E op ... op I) | E1 op (... op (EN-1 op (EN op I))) |

- 空参数包的一元折叠：

| 运算符 | 空参数包的值 |
| :--- | :--- |
| && | true |
| || | false |
| , | void() |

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
}

/* Output:
The answer is 42.
*/
```

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class... Args>
auto sum(Args... args) {
    return (... + args);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
}

/* Output:
The answer is 42.
*/
```

