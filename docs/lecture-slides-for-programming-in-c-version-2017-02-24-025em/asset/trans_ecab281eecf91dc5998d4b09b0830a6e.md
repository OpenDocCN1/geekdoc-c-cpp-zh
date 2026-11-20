

## 成员访问说明符：protected

- 此前，已为类成员引入了 **公共** 和 **私有** 访问说明符

- 在继承的上下文中，另一个访问说明符变得相关，即 **受保护**

- 类中受保护部分声明的成员只能由以下内容访问：
  - 该类的成员函数和友元；以及
  - 由 *派生类* 的成员函数和友元访问

- 受保护成员用于为派生类的开发者提供访问基类某些内部工作机制的权限，而无需将这些内部机制暴露给所有人

- 通常，为数据成员使用受保护访问是个坏主意（原因与为数据成员使用公共访问通常是个坏主意类似）

- 受保护访问通常用于函数成员

## 继承类型

- 就访问保护而言，有三种继承类型：公共、受保护和私有

- 这三种继承类型在从基类继承的成员在派生类中的可访问性方面有所不同

- 基类的私有部分在派生类中始终不可访问，无论使用公共、受保护还是私有继承

- 如果不是这样，所有访问保护都可以简单地通过使用继承来绕过

- 派生类中可访问成员的访问说明符选择如下：

| 基类中的访问说明符 | Public 继承 | Protected 继承 | Private 继承 |
| :--- | :--- | :--- | :--- |
| public | public | protected | private |
| protected | protected | protected | private |
| private | inaccessible | inaccessible | inaccessible |

- 对于 struct，默认为公共继承

- 对于 class，默认为私有继承

- 公共继承和受保护/私有继承有不同的用例，稍后将会看到

## 继承与成员访问示例

```cpp
class Base {
public:
    void f();
protected:
    void g();
private:
    int x;
};

class Derived_1 : public Base {
    // f is public
    // g is protected
    // x is not accessible from Derived_1
};

class Derived_2 : protected Base {
    // f is protected
    // g is protected
    // x is not accessible from Derived_2
};

class Derived_3 : private Base {
    // f is private
    // g is private
    // x is not accessible from Derived_3
};
```

## Public 继承示例

```cpp
class Base {
public:
    void func_1();
protected:
    void func_2();
private:
    int x_;
};

class Derived : public Base {
public:
    void func_3() {
        func_1(); // OK
        func_2(); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4() { func_2(); } // OK
};

int main() {
    Derived d;
    d.func_1(); // OK
    d.func_2(); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
class Base {
public:
    void func_1 ();
protected:
    void func_2 ();
private:
    int x_;
};

class Derived : protected Base {
public:
    void func_3 () {
        func_1 (); // OK
        func_2 (); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4 () { func_2 (); } // OK
};

int main () {
    Derived d; // OK: defaulted constructor is public
    d.func_1 (); // ERROR: inaccessible
    d.func_2 (); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
class Base {
public:
    void func_1 ();
protected:
    void func_2 ();
private:
    int x_;
};

class Derived : private Base {
public:
    void func_3 () {
        func_1 (); // OK
        func_2 (); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4 () { func_2 (); } // ERROR: inaccessible
};

int main () {
    Derived d; // OK: defaulted constructor is public
    d.func_1 (); // ERROR: inaccessible
    d.func_2 (); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

## Public 继承

- 公共继承是传统面向对象编程意义上的继承

- 公共继承建模 is-a 关系（即，派生类对象是基类对象）

- 最常见的继承形式

- 继承关系对所有代码可见

```cpp
#include <string>

class Person {
public:
    Person(const std::string& family_name, const std::string&
    given_name) : family_name_(family_name),
    given_name_(given_name) {}
    std::string family_name() const
    {return family_name_;}
    std::string given_name() const
    {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

private:
    std::string family_name_;
    std::string given_name_;
};

class Student : public Person {
public:
    Student(const std::string& family_name, const std::string&
    given_name, const std::string& student_id) :
    Person(family_name, given_name), student_id_(student_id);
    std::string student_id() const
    {return student_id_;}

private:
    std::string student_id_;
};
```

## Protected 和 Private 继承

- 受保护和私有继承不是传统面向对象编程意义上的继承（即，没有 is-a 关系）

- 实现继承的一种形式

- *以...实现* 关系（即，派生类对象以基类对象的方式实现）

- 在受保护继承的情况下，继承关系仅对派生类及其友元以及类本身及其友元可见

- 在私有继承的情况下，继承关系仅对类本身及其友元可见（不包括派生类及其友元）

- 除特殊情况外，通常不建议使用继承来实现组合

- 私有/受保护继承的一个良好用例是基于策略的设计，它利用空基类优化（EBO）

## 基于策略的设计示例：内存使用效率低下

```cpp
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget {
    ThreadSafetyPolicy policy_;
    // ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // w.policy_ has no data members, but
    // sizeof(w.policy_) >= 1
    // inefficient use of memory
}
```

```cpp
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget : ThreadSafetyPolicy {
    // ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // empty-base optimization (EBO) can be applied
    // no memory overhead for no-op thread-safety policy
}
```

## 继承与构造函数

- 默认情况下，构造函数不被继承

- 通常，派生类会引入基类中没有的新数据成员

- 由于基类构造函数无法初始化派生类数据成员，因此默认从基类继承构造函数是个坏主意（例如，可能导致数据成员未初始化）

- 但是，在某些情况下，基类构造函数可能足以初始化派生类对象

- 在这种情况下，可以使用 *using* 语句继承所有非特殊基类构造函数

- 特殊构造函数（即，默认、拷贝和移动构造函数）不能被继承

- 要通过 *using* 语句继承的构造函数仍可能被派生类中的构造函数隐藏

## 继承构造函数示例

```cpp
class Base {
public:
    Base() : i_(0.0), j_(0) {}
    Base(int i) : i_(i), j_(0) {}
    Base(int i, int j) : i_(i), j_(j) {}
    // ... (other non-constructor members)
private:
    int i_, j_;
};

class Derived : public Base {
public:
    // inherit non-special constructors from Base
    // (default constructor not inherited)
    using Base::Base;
    // default constructor is implicitly declared and
    // not inherited
};

int main() {
    Derived a;
    // invokes non-inherited Derived::Derived()
    Derived b(42, 42);
    // invokes inherited Base::Base(int, int)
}
```

