

## Class Templates

- 类模板是对一个或多个参数进行参数化的一组类
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 语法的一般形式为：
- `template <parameter_list> class_declaration`
- parameter_list：类的参数列表
- class_declaration：类/结构体声明或定义
- 示例：

```cpp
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

- 编译器仅在实例化（即使用）类模板时才生成代码
- 由于编译器仅在实例化类模板时才生成代码，因此模板定义在实例化点必须可见
- 因此，类模板代码通常放在头文件中
- 模板代码只需通过基本语法检查，除非实际实例化
- 与类模板相关的编译错误通常非常长且难以解析（尤其是当模板类具有参数为模板类的情况，而这些模板类又具有参数为模板类，依此类推）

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

- 类模板参数可以有 *默认值*
- 示例：

```cpp
template <class T = int, unsigned int size = 2>
struct MyArray {
    T data[size];
};

MyArray<> a; // MyArray<int, 2>
MyArray<double> b; // MyArray<double, 2>
MyArray<double, 10> b; // MyArray<double, 10>
```

## Qualified Dependent Names

- 限定依赖名称默认不被视为类型名称，除非前面有 **typename** 关键字
- 在以下示例中，请注意 **typename** 关键字的使用：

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

template <template <class, class> class Container,
typename Value>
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

## Section 2.5.3

### Variable Templates

- 变量模板是对一个或多个参数进行参数化的一组变量
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 虽然不如函数模板和类模板常用，但变量模板在某些情况下非常有用
- 语法的一般形式为：
- `template <parameter_list> variable_declaration`
- parameter_list：变量模板的参数列表
- variable_declaration：变量声明或定义
- 示例：

```cpp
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
    std::cout
        << pi<int> << '\n'
        << pi<float> << '\n'
        << pi<double> << '\n'
        << pi<long double> << '\n'
        << pi<std::complex<float>> << '\n'
        << pi<std::complex<double>> << '\n'
        << pi<std::complex<long double>> << '\n';
}
```

## Section 2.5.4

### Alias Templates

- 别名模板是对一个或多个参数进行参数化的一组类型
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 语法的一般形式为：
- `template <parameter_list> alias_declaration`
- parameter_list：别名模板的参数列表
- alias_declaration：别名声明（即使用 **using**）
- 示例：

```cpp
template <class Value,
class Alloc = std::allocator<Value>>
using GreaterMultiSet =
std::multiset<Value, std::greater<Value>, Alloc>;

GreaterMultiSet<int> x{4, 1, 3, 2};
```

```cpp
#include <iostream>
#include <set>

// alias template for set that employs std::greater for
// comparison
template <typename Value,
typename Alloc = std::allocator<Value>>
using GreaterSet = std::set<Value,
std::greater<Value>, Alloc>;

int main() {
	std::set<int> x{1, 4, 3, 2};
	GreaterSet<int> y{1, 4, 3, 2};
	for (auto i : x) {
		std::cout << i << '\n';
	}
	std::cout << '\n';
	for (auto i : y) {
		std::cout << i << '\n';
	}
}
```

## Section 2.5.5

### Variadic Templates

- 语言提供指定可接受可变数量参数的模板的能力
- 可接受可变数量参数的模板称为可变模板
- 别名模板、类模板、函数模板和变量模板都可以是可变的
- 可变数量的参数通过使用所谓的参数包来指定
- 参数包是接受（即作为占位符）零个或多个参数（同一种类）的参数
- 参数包用于模板的参数列表中，以允许可变数量的模板参数
- 省略号（即“...”）在与参数包相关的各种上下文中使用
- 模板参数列表中，模板参数类型指示符后的省略号将该参数指定为参数包
- 参数包参数后的省略号以上下文相关的方式展开参数包

### Parameter Packs

- 名为 Args 且包含类型为 type（例如，bool、int、unsigned int）的元素的非类型模板参数包的语法：

```
type... Args
```

- 示例：

```cpp
template <int... Is> /* ... */
```

`Is` 是（非类型）模板参数包，对应于零个或多个类型为 `int` 的（编译时常量）值

- 名为 Args 的类型模板参数包的语法：

```
typename... Args
```

或等价地

```
class... Args
```

- 示例：

```cpp
template <typename... Ts> /* ... */
```

```cpp
template <class... Ts> /* ... */
```

`Ts` 是（类型）模板参数包，对应于零个或多个类型

- 名为 `Args` 的模板模板参数包的语法：
  - `template <parameter_list> typename... Args`（C++17）
  - 或等价地
  - `template <parameter_list> class... Args`

- 示例：
  - `template <template <class T> class... Ts>`
  - `/* ... */`
- `Ts` 是（模板）模板参数包，对应于零个或多个模板

- 名为 `args` 且其元素类型与类型模板参数包 `Args` 的元素对应的函数参数包的语法：
  - `Args... args`

- 示例：
  - `template <class... Ts> void func(Ts... args);`
- `args` 是（函数）参数包，对应于零个或多个函数参数，其类型与类型参数包 `Ts` 的元素对应

