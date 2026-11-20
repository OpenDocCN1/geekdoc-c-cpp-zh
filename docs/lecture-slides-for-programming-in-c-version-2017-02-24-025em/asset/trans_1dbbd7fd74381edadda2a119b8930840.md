

## 第 2.4.4 节
## 杂项

```cpp
#include <iostream>
#include <vector>

class Sequence {
public:
    Sequence(std::initializer_list<int> list) {
        for (std::initializer_list<int>::const_iterator i =
             list.begin(); i != list.end(); ++i)
            elements_.push_back(*i);
    }
    void print() const {
        for (std::vector<int>::const_iterator i =
             elements_.begin(); i != elements_.end(); ++i)
            std::cout << *i << '\n';
    }
private:
    std::vector<int> elements_;
};

int main() {
    Sequence seq = {1, 2, 3, 4, 5, 6};
    seq.print();
}
```

## 显式构造函数

- 可用单个参数调用的构造函数可用于隐式转换（例如，在函数调用时尝试为函数参数获取匹配类型）
- 通常，希望防止构造函数用于隐式转换
- 为了实现此目的，可以将构造函数标记为 explicit
- *显式构造函数* 是不能用于执行隐式转换的构造函数
- 在构造函数声明前加上 **explicit** 关键字可使构造函数成为显式构造函数
- 示例：

```cpp
class Widget {
public:
    explicit Widget(int); // explicit constructor
    // ...
};
```

## 没有显式构造函数的示例

```cpp
#include <cstdlib>

// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    // following lines of code almost certain to be
    // incorrect, but valid due to implicit type
    // conversion provided by
    // IntArray::IntArray(std::size_t)
    IntArray a = 42;
    // probably incorrect
    // implicit conversion effectively yields code:
    // IntArray a = IntArray(42);
    processArray(42);
    // probably incorrect
    // implicit conversion effectively yields code:
    // processArray(IntArray(42));
}
```

## 带有显式构造函数的示例

```cpp
#include <cstdlib>
// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    explicit IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    IntArray a = 42; // ERROR: cannot convert
    processArray(42); // ERROR: cannot convert
}
```

- 可以显式默认或删除特殊成员函数（即，默认构造函数、拷贝构造函数、移动构造函数、析构函数、拷贝赋值运算符和移动赋值运算符）
- 也可以删除非特殊成员函数
- 示例：

```cpp
class Thing {
public:
    Thing() = default;

    // Prevent copying.
    Thing(const Thing&) = delete;
    Thing& operator=(const Thing&) = delete;

    Thing(Thing&&) = default;
    Thing& operator=(Thing&&) = default;
    ~Thing() = default;
    // ...
};
// Thing is movable but not copyable.
```

## 委托构造函数

- 有时，类的一个构造函数需要执行另一个构造函数的所有工作，然后再执行一些额外工作
- 与其在两个构造函数中重复通用代码，不如让一个构造函数使用其初始化列表调用另一个构造函数（初始化列表中只能有一个）
- 通过初始化列表调用另一个构造函数的构造函数称为委托构造函数
- 示例：

```cpp
class Widget {
public:
    Widget(char c, int i) : c_(c), i_(i) {}
    Widget(int i) : Widget('a', i) {}
    // delegating constructor
    ...
private:
    char c_;
    int i_;
};

int main() {
    Widget w('A', 42);
    Widget v(42);
}
```

## 静态数据成员

- 有时希望有一个由类的所有对象共享的对象
- 由类的所有对象共享的数据成员称为静态数据成员
- 要使数据成员成为静态，请使用 static 限定符进行声明
- 静态数据成员必须（在大多数情况下）在类体之外定义
- 示例：

```cpp
class Widget {
public:
    Widget () {++count_;}
    Widget (const Widget&) {++count_;}
    Widget (Widget&&) {++count_;}
    ~Widget () {--count_;}

    // ...

private:
    static int count_; // total number of Widget
                       // objects in existence
};

// Define (and initialize) count member.
int Widget::count_ = 0;
```

- 有时希望有一个不作用于类对象的成员函数
- 类中不作用于类对象（即没有 this 变量）的成员函数称为静态成员函数
- 要使成员函数成为静态，请使用 static 限定符进行声明
- 示例：

```cpp
class Widget {
public:
    // ...
    // convert degrees to radians
    static double degToRad(double deg)
    {return (M_PI / 180.0) * deg;}
private:
    // ...
};

void func() {
    Widget x; double rad;
    rad = Widget::degToRad(45.0);
    rad = x.degToRad(45.0); // x is ignored
}
```

- 与非成员函数一样，成员函数也可以用 **constexpr** 限定，以指示在函数的所有参数均为常量表达式时，函数可在 *编译时* 计算
- 相对于非成员函数情况，constexpr 成员函数有一些额外限制（例如，不能是虚函数）
- constexpr 成员函数 *隐式内联*
- constexpr 成员函数 *不隐式 const*（自 C++14 起）

- 构造函数也可以用 **constexpr** 限定，以指示在构造函数的所有参数均为常量表达式时，对象构造可在 *编译时* 执行
- constexpr 构造函数 *隐式内联*

```cpp
// Two-dimensional vector class.
class Vector {
public:
    constexpr Vector() : x_(0), y_(0) {}
    constexpr Vector(double x, double y) : x_(x), y_(y) {}
    constexpr Vector(const Vector& v) : x_(v.x_), y_(v.y_) {}
    constexpr Vector(Vector& v) : x_(v.x_), y_(v.y_) {}
    Vector& operator=(const Vector& v) {
        if (this != &v) {
            x_ = v.x_; y_ = v.y_;
        }
        return *this;
    }

    constexpr double x() const {return x_;}
    constexpr double y() const {return y_;}
    constexpr double squaredLength() const {
        return x_ * x_ + y_ * y_;
    }

    // ...

private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};
```

- 数据成员的类型可以用 **mutable** 限定，意味着该成员不影响类的外部可见状态
- 可变数据成员可以在 const 成员函数中修改
- **mutable** 限定符常用于互斥量、条件变量、缓存值、用于性能分析或调试的统计信息

## 示例：用于统计信息的 mutable 限定符

```cpp
#include <iostream>
#include <string>

class Employee {
public:
    Employee(int id, std::string& name, double salary) :
        id_(id), name_(name), salary_(salary), accessCount_(0) {}
    int getId() const {
        ++accessCount_; return id_;
    }
    std::string getName() const {
        ++accessCount_; return name_;
    }
    double getSalary() const {
        ++accessCount_; return salary_;
    }

    // ...
    // for debugging
    void outputDebugInfo(std::ostream& out) const {
        out << accessCount_ << '\n';
    }

private:
    int id_; // employee ID
    std::string name_; // employee name
    double salary_; // employee salary
    mutable unsigned long accessCount_; // for debugging
};
```

流插入符将数据写入输出流

重载 **operator<<**

一般形式为

std::ostream& **operator<<**(std::ostream&, T) 其中类型 T 通常是 const 左值引用类型

示例：

```cpp
std::ostream& **operator<<**(std::ostream& outStream,
                         **const** Complex& a)
{
    outStream << a.real() << ' ' << a.imag();
    **return** outStream;
}
```

插入符和提取符应使用 *兼容格式*（即，插入符写入的内容应能被提取符读取）

