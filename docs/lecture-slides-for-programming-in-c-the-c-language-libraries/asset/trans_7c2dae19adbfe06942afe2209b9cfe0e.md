

如果右值引用可以绑定到左值，这将违反类型安全重载的原则。

```
1 #include <iostream>
2 #include <string>
3
4 template <class T>
5 class Container {
6 public:
7 // ...
8 // Forget to provide the following function:
9 // void push_back(const T& value); // Copy semantics
10 void push_back(T&& value); // Move semantics
11 private:
12 // ...
13 };
14
15 int main() {
16 std::string s("Hello");
17 Container<std::string> c;
18 // What would happen here if lvalues
19 // could bind to rvalue references?
20 c.push_back(s);
21 std::cout << s << '\n';
22 }
```

## Section 3.4.5

### Moving

- 如果类 T 的非模板构造函数可以用一个类型为 T&&、const T&&、volatile T&& 或 const volatile T&& 的参数来调用，则它是移动构造函数。

- 示例（假设未进行优化）：

```
struct T {
    T();
    T(const T&); // copy constructor
    T(T&&); // move constructor
};
T func(int);
T a(func(1)); // calls T::T(T&&)
T b = a; // calls T::T(const T&)
```

移动赋值运算符 T::operator= 是类 T 的非静态非模板成员函数，且恰有一个类型为 T&、const T&、volatile T& 或 const volatile T& 的参数。

示例（假设未进行优化）：

```
class T {
public:
    T();
    T(const T&); // copy constructor
    T(T&&); // move constructor
    T& operator=(const T&); // copy assignment operator
    T& operator=(T&&); // move assignment operator
    // ...
};
T func(int);

T a;
T b;
a = func(1); // calls T::operator=(T&&)
b = a; // calls T::operator=(const T&)
```

- 回顾前面表示一维数组的类。

```
template <class T>
class Vector {
public:
    // ...
private:
    T* data_; // pointer to element data
             // (allocated with new)
    unsigned int size_; // number of elements
};
```

- 从图示上看，该数据结构如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_892_0.png)

### 无移动构造/赋值的示例

```
#include <algorithm>
#include <complex>

template <class T>
class Vector {
public:
    Vector(unsigned int size, T value = 0) : data_(new T[size]), size_(size)
        {std::fill_n(data_, size, value);}
    Vector(const Vector& a) : data_(new T[a.size_]), size_(a.size_)
        {std::copy_n(a.data_, a.size_, data_);}
    Vector& operator=(const Vector& a) {
        if (this != &a) {
            delete[] data_; size_ = a.size_; data_ = new T[a.size_];
            std::copy_n(a.data_, a.size_, data_);
        }
        return *this;
    }
    ~Vector() { delete[] data_; }
    // ...

private:
    T* data_; // pointer to element data
    unsigned int size_; // number of elements
};

using Vec = Vector<std::complex<double>>;
Vec getVector() {return Vec(1000, {0.0, 1.0});}

int main() {
    Vec v(0);
    Vec w = getVector(); // construct from temporary object
    v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

```
#include <algorithm>
#include <complex>

template <class T>
class Vector {
public:
    Vector(unsigned int size, T value = 0) : data_(new T[size]), size_(size)
        {std::fill_n(data_, size, value);}
    Vector(const Vector& a) : data_(new T[a.size_]), size_(a.size_)
        {std::copy_n(a.data_, a.size_, data_);}
    Vector& operator=(const Vector& a) {
        if (this != &a) {
            delete[] data_;
            size_ = a.size_; data_ = new T[a.size_];
            std::copy_n(a.data_, a.size_, data_);
        }
        return *this;
    }
    // Move constructor
    Vector(Vector&& a) : data_(a.data_), size_(a.size_)
        {a.size_ = 0; a.data_ = nullptr;}
    // Move assignment operator
    Vector& operator=(Vector&& a) {
        std::swap(size_, a.size_); std::swap(data_, a.data_);
        return *this;
    }
    ~Vector() {delete[] data_;}
    // ...
private:
    T* data_; // pointer to element data
    unsigned int size_; // number of elements
};
using Vec = Vector<std::complex<double>>;
Vec getVector() {return Vec(1000, {0.0, 1.0});}

int main() {
    Vec v(0);
    Vec w = getVector(); // construct from temporary object
    v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

如我们所见，绑定到可修改右值的函数引用参数可以安全地被修改（即，函数外部行为无可观察变化）。

有时，我们可能希望在通常不允许的情况下使用移动而非拷贝。

我们可以通过强制转换为非常量右值引用来允许移动。

此强制转换可通过 `std::move` 完成，其声明（在头文件 `utility` 中）如下：

```
template <class T>
constexpr typename std::remove_reference<T>::type&
move(T&&) noexcept;
```

对于类型 `T` 的对象 `x`，`std::move(x)` 类似于 `static_cast<T&&>(x)`，但节省了敲击次数，并且当 `T` 是引用类型时仍能正确工作（这是一个尚未讨论的技术细节）。

### 旧式交换

在 C++11 之前，交换函数（如 `std::swap`）通常如下所示：

```
template <class T>
void swap(T& x, T& y) {
  T tmp(x); // copy x to tmp
  x = y; // copy y to x
  y = tmp; // copy tmp to y
}
```

- 在上述代码中，交换需要三次 *拷贝* 操作（即一次拷贝构造函数调用和两次拷贝赋值运算符调用）。

- 对于许多类型 T，这种拷贝的使用是 *非常低效* 的。

- 此外，上述代码要求 T *必须可拷贝*（即，T 具有拷贝构造函数和拷贝赋值运算符）。

- 在 C++11 中，我们可以编写一个好得多的交换函数。

### 改进的交换

- 从 C++11 开始，交换函数通常如下所示：

```
template <class T>
void swap(T& x, T& y) {
    T tmp(std::move(x)); // move x to tmp
    x = std::move(y); // move y to x
    y = std::move(tmp); // move tmp to y
}
```

- 函数 std::move 将其参数强制转换为右值引用。

- 假设 T 提供移动构造函数和移动赋值运算符，交换需要三次移动操作（即一次移动构造函数调用和两次移动赋值运算符调用），且无拷贝。

- 上述使用 std::move 是避免拷贝所必需的。

```
#include <iostream>
#include <utility>

class Widget {
public:
    Widget() {}
    ~Widget() {}
    Widget(Widget&&) {std::cout << "move construct\n";}
    Widget(const Widget&) {std::cout << "copy construct\n";}
    Widget& operator=(Widget&&)
    {std::cout << "move assign\n"; return *this;}
    Widget& operator=(const Widget&)
    {std::cout << "copy assign\n"; return *this;}
    // ...
};

Widget make_widget_1() {
    return Widget(); // NOTE: Returns temporary.
}

Widget make_widget_2() {
    Widget w;
    return w; // NOTE: Returns named object.
}

int main() {
    Widget a;
    Widget b(a); // copy construct
    Widget c(std::move(b)); // move construct
    Widget d(make_widget_1()); // guaranteed copy/move elision
    Widget e(make_widget_2()); // move construct if no NRVO
    c = a; // copy assign
    b = std::move(c); // move assign
    a = make_widget_1(); // move assign
    b = make_widget_2(); // move construct if no NRVO; move assign
}
```

### 右值引用类型函数参数的含义

- 由于右值引用的特性，右值引用类型的函数参数可被视为绑定到一个对象，调用者不会依赖该对象的值。

- 因此，与右值引用类型函数参数关联的对象始终可以安全地被修改（即，无需担心对调用者造成不利影响）。

- 这一事实常可被利用以获得更高效的代码。

- 考虑具有以下声明的函数的代码：

```
void func(std::vector<double>&& x);
```

- 由于 x 是右值引用类型，我们保证调用者不会依赖 x 所引用对象的值。

- 如果销毁 x 的值能让我们更高效地实现 func，我们可以安全地这样做。

- 例如，我们可以安全地就地修改 x 或从中移动，而无需担心对调用者造成不利影响。

