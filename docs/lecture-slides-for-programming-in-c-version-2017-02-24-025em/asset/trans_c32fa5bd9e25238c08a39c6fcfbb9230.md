

## 捕获对象

- 局部变量仅在被捕获时可用；非局部变量始终可用
- 可以按值或按引用捕获
- 不同的局部变量可以以不同方式捕获
- 可以指定默认捕获模式
- 可以显式列出要捕获或不捕获的对象
- 显式列出所有要捕获的对象（在可行时）可能是明智的，以避免意外捕获对象（例如，由于拼写错误）
- 在成员函数中捕获类成员时，捕获 **this**
- **this** 的捕获必须按值进行

- std::transform 的一元版本将给定的一元运算符应用于由一对迭代器指定的范围中的每个元素，并将结果写入由另一个迭代器指定的位置
- std::transform 的定义通常类似于：

```cpp
template <class InputIterator, class OutputIterator,
          class UnaryOperator>
OutputIterator transform(InputIterator first,
                         InputIterator last, OutputIterator result,
                         UnaryOperator op) {
  while (first != last) {
    *result = op(*first);
    ++result;
    ++first;
  }
  return result;
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(),
                   [m](int x){return x % m;});
    for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

class mod {
public:
    mod(int m_) : m(m_) {}
    int operator()(int x) const {return x % m;}
private:
    int m;
};

int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(), mod(m));
    for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
class mod {
public:
    mod(int m_) : m(m_) {}
    int operator()(int x) const {return x % m;}
private:
    int m;
};

int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(), mod(m));
    for (auto x : v) std::cout << x << '\n';
}
```

- 生成仿函数大约需要 8.5 行代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(),
                   [m](int x){return x % m;});
    for (auto x : v) std::cout << x << '\n';
}
```

- m 按值捕获
- 生成仿函数大约需要 0.5 行代码

- std::for_each 将给定的函数/仿函数应用于由一对迭代器指定的范围中的每个元素
- std::for_each 的定义通常类似于：

```cpp
template<class InputIterator, class Function>
Function for_each(InputIterator first,
                  InputIterator last, Function func) {
    while (first != last) {
        func(*first);
        ++first;
    }
    return std::move(func);
}
```

## 产品示例

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(),
        [&prod](int x) ->void{prod *= x;});
    std::cout << prod << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
class cum_prod {
public:
    cum_prod(int& prod_) : prod(prod_) {}
    void operator()(int x) const {prod *= x;}
private:
    int& prod;
};
int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(), cum_prod(prod));
    std::cout << prod << '\n';
}
```

## 产品示例：不使用 Lambda 表达式

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

class cum_prod {
public:
    cum_prod(int& prod_) : prod(prod_) {}
    void operator()(int x) const {prod *= x;}
private:
    int& prod;
};

int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(), cum_prod(prod));
    std::cout << prod << '\n';
}
```

- 生成仿函数大约需要 8.5 行代码

## 产品示例：使用 Lambda 表达式

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(),
        [&prod](int x)->void{prod *= x;});
    std::cout << prod << '\n';
}
```

- prod 按引用捕获
- 生成仿函数大约需要 1 行代码

## 捕获的更多变体

```cpp
double a = 2.14;
double b = 3.14;
double c = 42.0;
```

```cpp
// capture all objects by reference (i.e., a, b, and c)
[&](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by value (i.e., a, b, and c)
[=](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by value, except a
// which is captured by reference
[=,&a](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by reference, except a
// which is captured by value
[&,a](double x, double y){return a * x + b * y + c;}
```

## 泛化 Lambda 捕获

- 可以在闭包类型中为捕获对象指定名称
- 可以捕获表达式的结果（例如，为了执行移动而不是复制，或向闭包类型添加任意新状态）

```cpp
int a = 1;
auto f = [x = a]() {return x;};
```

```cpp
std::vector<int> v(1000, 1);
auto f = [v = std::move(v)]() ->
const std::vector<int>& {return v;};
```

```cpp
#include <iostream>

int main() {
    int x = 0;
    int y = 1;
    auto f = [&count = x, inc = y + 1]() {
        return count += inc;
    };
    std::cout << f() << ',';
    std::cout << f() << '\n';
}

// output: 2 4
```

## 泛型 Lambda 表达式

- 可以允许编译器推断 Lambda 函数参数的类型
- 生成带有模板函数调用运算符的闭包类型
- Lambda 表达式参数声明子句中每个 **auto** 出现对应一个模板类型参数

```cpp
#include <iostream>
#include <complex>
#include <string>

int main() {
    using namespace std::literals;
    auto add = [](auto x, auto y) {return x + y;};
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
        << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```

```cpp
#include <iostream>
#include <complex>
#include <string>

struct Add {
    template <class T, class U>
    auto operator()(T x, U y) {return x + y;};
};

int main() {
    using namespace std::literals;
    Add add;
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
        << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
  std::vector<int> v{0, 1, 2, 3, 4, 5, 6, 7};
  // sort elements of vector in descending order
  std::sort(v.begin(), v.end(),
    [](auto i, auto j) {return i > j;});
  std::for_each(v.begin(), v.end(),
    [](auto i) {std::cout << i << '\n';});
}
```

- 闭包类型未命名的事实在需要引用闭包类型时会造成复杂性
- 有用的语言特性：**auto, decltype**
- 有用的库特性：`std::function`
- 可以使用 **auto** 或 `std::function` 存储闭包
- 不捕获的闭包可以通过赋值给函数指针来“存储”

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [](double x){return a * x + b;};
}
int main() {
    // type of f is std::function<double(double)>
    auto f = linear(2.0, -1.0);
    // g has closure type
    auto g = [](double x){return 2.0 * x - 1.0;};
    double (*u)(double) = [](double x){return 2.0 * x - 1.0;};
    // h has same type as g
    decltype(g) h = g;
    for (double x = 0.0; x < 10.0; x += 1.0) {
        std::cout << x << ' ' << f(x) << ' ' << g(x) <<
            ' ' << h(x) << ' ' << (*u)(x) << '\n';
    }
}
```

- 对 f 应用函数调用运算符比对 g 和 h 慢得多
- 使用 std::function 时，被调用函数可能无法内联
- 直接使用仿函数（通过函数调用运算符）时，内联的可能性很大
- 存储闭包时优先使用 auto 而非 std::function

