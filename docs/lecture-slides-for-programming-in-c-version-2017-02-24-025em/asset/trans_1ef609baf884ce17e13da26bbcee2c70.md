

class Worker {
public:
    virtual void prepareEnvelope();
    // ...
};

class SpecialWorker : public Worker {
public:
    // prevent overriding function responsible for
    // overall envelope preparation process
    // but allow functions for individual steps in
    // process to be overridden
    void prepareEnvelope() final {
        stuffEnvelope(); // step 1
        lickEnvelope(); // step 2
        sealEnvelope(); // step 3
    }
    virtual void stuffEnvelope();
    virtual void lickEnvelope();
    virtual void sealEnvelope();
    // ...
};

## 构造函数、析构函数和虚函数

- 除极少数情况外，类层次结构中的析构函数需要是虚函数
- 否则，通过基类指针/引用调用析构函数只会销毁对象的基类部分，而派生类对象的其余部分将保持不变
- 通常，在构造函数或析构函数内部调用虚函数不是个好主意
- 对象的动态类型在构造过程中会发生变化，在销毁过程中又会发生变化
- 虚函数的最终覆盖函数将取决于在层次结构中的哪个位置进行虚函数调用
- 当构造函数/析构函数正在执行时，对象的类型正是该类型，永远不是从它派生的类型
- 虽然构造和销毁期间虚函数调用的语义有明确定义，但很容易编写出实际覆盖函数不是预期那样的代码（甚至可能是纯虚函数）

## 带有非虚析构函数的有问题代码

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
class Base {
public:
    Base() {}
    virtual ~Base() {} // virtual destructor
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
    delete bp; // invokes destructor polymorphically
}

int main() {
    process(new Base);
    process(new Derived);
}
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
- 可能希望防止从析构函数不是虚函数的类派生
- 防止派生有时还可以促进更好的编译器优化（例如，通过去虚拟化）
- 可能希望防止派生，以便对象可以安全地复制，而无需担心对象切割

- 在某些特殊情况下，语言允许放宽覆盖函数 f 的类型必须与其覆盖的虚函数 f 的类型相同的规则
- 特别是，放宽了返回类型必须相同的要求
- 允许派生类函数的返回类型是基类函数返回类型的派生类型（直接或间接）
- 这种返回类型的放宽更正式地称为协变返回类型
- 指针返回类型的情况：如果原始返回类型为 B*，覆盖函数的返回类型可以是 D*，前提是 B 是 D 的公共基类（即，可以返回更派生类型的指针）
- 引用返回类型的情况：如果原始返回类型为 B&（或 B&&），覆盖函数的返回类型可以是 D&（或 D&&），前提是 B 是 D 的公共基类（即，可以返回更派生类型的引用）
- 协变返回类型有时可以被利用以避免类型转换的需要

## 协变返回类型示例：克隆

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

- 有时希望要求派生类覆盖虚函数
- 纯虚函数：必须在每个派生类中覆盖的虚函数
- 要将虚函数声明为纯虚函数，在声明末尾添加 "= 0"
- 示例：

```cpp
class Widget {
public:
    virtual void doStuff() = 0; // pure virtual
    // ...
};
```

- 纯虚函数仍然可以定义，尽管可能仅在虚析构函数的情况下有用

## 抽象类

- 具有一个或多个纯虚函数的类称为抽象类
- 不能直接实例化抽象类的对象（只能将它们用作基类对象）
- 从抽象类派生的类不需要覆盖其所有纯虚方法
- 不覆盖抽象基类所有纯虚方法的类也将是抽象类
- 最常见的是，抽象类没有状态（即数据成员），并用于提供接口，这些接口可以被其他类继承
- 如果类没有纯虚函数但希望它是抽象类，可以将析构函数设为纯虚函数（但必须提供析构函数的定义，因为派生类会调用它）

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
    bool isPolygon() const override { return true; }
    float area() const override { return w_ * h_; }
private:
    float w_; // width of rectangle
    float h_; // height of rectangle
};

class Circle : public Shape {
public:
    Circle(float r) : r_(r) {}
    float area() const override { return M_PI * r_ * r_; }
    bool isPolygon() const override { return false; }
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
- **dynamic_cast** 可用于安全地对类的指针和引用执行类型转换
- 语法：**dynamic_cast**<T>(expr)
- 涉及的类型必须是 *多态* 的（即，至少有一个虚函数）
- 检查关于类型的运行时信息，以确定是否可以安全地执行转换
- 如果转换有效（即，expr 可以有效地转换为 T），则将 expr 转换为类型 T 并返回结果
- 如果转换无效，转换失败
- 如果 expr 是指针类型，失败时将返回 **nullptr**
- 如果 expr 是引用类型，失败时将抛出 `std::bad_cast` 异常（异常将在后面讨论）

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

