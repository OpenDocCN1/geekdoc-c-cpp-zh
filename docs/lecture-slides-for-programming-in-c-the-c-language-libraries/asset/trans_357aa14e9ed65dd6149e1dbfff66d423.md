

## 带有非虚析构函数的问题代码

```cpp
class Base {
public:
    Base() {}
    ~Base() {} // non-virtual destructor
    // ...
};

class Derived : public Base {
public:
    Derived() : buffer_(new char[10'000]) {}
    ~Derived() { delete[] buffer_; }
    // ...
private:
    char* buffer_;
};

void process(Base* bp) {
    // ...
    delete bp; // always invokes only Base::~Base
}

int main() {
    process(new Base);
    process(new Derived); // leaks memory
}
```

```cpp
1 class Base {
2 public:
3     Base() {}
4     virtual ~Base() {} // virtual destructor
5     // ...
6 };
7
8 class Derived : public Base {
9 public:
10     Derived() : buffer_(new char[10'000]) {}
11     ~Derived() { delete[] buffer_; }
12     // ...
13 private:
14     char* buffer_;
15 };
16
17 void process(Base* bp) {
18     // ...
19     delete bp; // invokes destructor polymorphically
20 }
21
22 int main() {
23     process(new Base);
24     process(new Derived);
25 }
```

## 防止创建派生类

- 在某些情况下，可能希望防止从类派生
- 语言提供了实现此目的的手段
- 在类/结构体声明中，在类名后可以添加关键字 **final** 以防止从类派生
- 示例：

```cpp
class Widget final { /* ... */ };
class Gadget : public Widget { /* ... */ };
// ERROR: cannot derive from Widget
```

- 可能希望防止从具有非虚析构函数的类派生
- 防止派生有时还可以促进更好的编译器优化（例如，通过去虚拟化）
- 可能希望防止派生，以便对象可以安全地复制而无需担心对象切割

## 协变返回类型

- 在某些特殊情况下，语言允许放宽重写函数 f 的类型必须与其重写的虚函数 f 的类型相同的规则
- 特别是，放宽了返回类型必须相同的要求
- 派生类函数的返回类型可以是基类函数返回类型的派生类型（直接或间接）
- 这种对返回类型的放宽更正式地称为协变返回类型
- 指针返回类型的情况：如果原始返回类型为 B*，重写函数的返回类型可以是 D*，前提是 B 是 D 的公有基类（即，可以返回更派生类型的指针）
- 引用返回类型的情况：如果原始返回类型为 B&（或 B&&），重写函数的返回类型可以是 D&（或 D&&），前提是 B 是 D 的公有基类（即，可以返回更派生类型的引用）
- 有时可以利用协变返回类型来避免类型转换的需要

```cpp
class Base {
public:
    virtual Base* clone() const {
        return new Base(*this);
    }
    // ...
};

class Derived : public Base {
public:
    // use covariant return type
    Derived* clone() const override {
        return new Derived(*this);
    }
    // ...
};

int main() {
    Derived* d = new Derived;
    Derived* d2 = d->clone();
    // OK: return type is Derived*
    // without covariant return type, would need cast:
    // Derived* d2 = static_cast<Derived*>(d->clone());
}
```

- 有时希望要求派生类重写虚函数
- 纯虚函数：必须在每个派生类中重写的虚函数
- 要将虚函数声明为纯虚函数，在声明末尾添加“= 0”
- 示例：

```cpp
class Widget {
public:
    virtual void doStuff() = 0; // pure virtual
    // ...
};
```

- 纯虚函数仍然可以定义，尽管可能仅在虚析构函数的情况下有用

- 具有一个或多个纯虚函数的类称为抽象类
- 不能直接实例化抽象类的对象（只能将其用作基类对象）
- 从抽象类派生的类不需要重写其所有纯虚方法
- 不重写抽象基类所有纯虚方法的类也将是抽象类
- 最常见的是，抽象类没有状态（即，数据成员）并用于提供接口，这些接口可以被其他类继承
- 如果类没有纯虚函数但希望它是抽象类，可以将析构函数设为纯虚函数（但必须提供析构函数的定义，因为派生类会调用它）

## 抽象类示例

```cpp
#include <cmath>

class Shape {
public:
    virtual bool isPolygon() const = 0;
    virtual float area() const = 0;
    virtual ~Shape() {};
};

class Rectangle : public Shape {
public:
    Rectangle(float w, float h) : w_(w), h_(h) {}
    bool isPolygon() const override {return true;}
    float area() const override {return w_ * h_;}

private:
    float w_; // width of rectangle
    float h_; // height of rectangle
};

class Circle : public Shape {
public:
    Circle(float r) : r_(r) {}
    float area() const override {return M_PI * r_ * r_;}
    bool isPolygon() const override {return false;}

private:
    float r_; // radius of circle
};
```

```cpp
class Abstract {
public:
    virtual ~Abstract() = 0; // pure virtual destructor
    // ... (no other virtual functions)
};

inline Abstract::~Abstract()
{ /* possibly empty */ }
```

## dynamic_cast 运算符

- 在继承层次结构中，通常需要进行向上转型和向下转型（以及横向转型）
- dynamic_cast 可用于安全地对类的指针和引用执行类型转换
- 语法：dynamic_cast<T>(expr)
- 涉及的类型必须是多态的（即，至少有一个虚函数）
- 检查关于类型的运行时信息，以确定是否可以安全地执行转换
- 如果转换有效（即，expr 可以有效地转换为 T），则将 expr 转换为类型 T 并返回结果
- 如果转换无效，转换失败
- 如果 expr 是指针类型，失败时返回 nullptr
- 如果 expr 是引用类型，失败时会抛出 std::bad_cast 异常（异常将在后面讨论）

```cpp
#include <cassert>

class Base {
public:
    virtual void doStuff() { /* ... */ };
    // ...
};

class Derived1 : public Base { /* ... */ };
class Derived2 : public Base { /* ... */ };

bool isDerived1(Base& b) {
    return dynamic_cast<Derived1*>(&b) != nullptr;
}

int main() {
    Base b;
    Derived1 d1;
    Derived2 d2;
    assert(isDerived1(b) == false);
    assert(isDerived1(d1) == true);
    assert(isDerived1(d2) == false);
}
```

## 运行时多态的代价

- 通常，运行时多态并非没有运行时代价，无论是时间还是内存方面
- 在某些情况下，代价可能很大
- 通常，虚函数使用虚函数表实现
- 每个多态类都有一个包含该类所有虚函数指针的虚函数表
- 每个多态类对象都有一个指向虚函数表的指针
- 存储虚函数表以及每个多态对象中表指针的内存代价
- 在大多数情况下，编译器无法内联虚函数调用，因为要调用的函数直到运行时才能确定
- 每个虚函数调用都是通过指针进行的，这增加了开销

- 当在编译时知道派生类型时，可能希望获得类似虚函数的行为但没有运行时代价（通过在编译时而非运行时执行绑定）
- 可以使用一种称为奇异递归模板模式（CRTP）的技术来实现
- 类 Derived 从使用 Derived 本身作为模板参数的类模板实例化派生
- 示例：

```cpp
template <class Derived>
class Base {
  // ...
};

class Derived : public Base<Derived> {
  // ...
};
```

```cpp
#include <iostream>

template <class Derived>
class Base {
public:
    void interface() {
        std::cout << "Base::interface called\n";
        static_cast<Derived*>(this)->implementation();
    }
    // ...
};

class Derived : public Base<Derived> {
public:
    void implementation() {
        std::cout << "Derived::implementation called\n";
    }
    // ...
};

int main() {
    Derived d;
    d.interface();
    // calls Base::interface which, in turn, calls
    // Derived::implementation
    // no virtual function call, however
}
```

