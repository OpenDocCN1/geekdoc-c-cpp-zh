
## constexpr Lambda 表达式

```cpp
#include <iostream>
#include <array>

template <typename T>
constexpr auto multiply_by(T i) {
    return [i](auto j) {return i * j;};
    // OK: lambda is literal type so members
    // are automatically constexpr
}

int main() {
    constexpr auto mult_by_2 = multiply_by(2);
    std::array<int, mult_by_2(8)> a;
    std::cout << a.size() << '\n';
}
```

## 容器的比较仿函数

```cpp
#include <iostream>
#include <vector>
#include <set>

int main() {
   // The following two lines are the only important ones:
   auto cmp = [](int* x, int* y){return *x < *y;};
   std::set<int*, decltype(cmp)> s(cmp);

   // Just for something to do:
   // Print the elements of v in sorted order with
   // duplicates removed.
   std::vector<int> v = {4, 1, 3, 2, 1, 1, 1};
   for (auto& x : v) {
      s.insert(&x);
   }
   for (auto x : s) {
      std::cout << *x << '\n';
   }
}
```

- 请注意 s 不是默认构造的
- 由于闭包类型不可默认构造，以下代码将失败：
  std::set<int*, decltype(cmp)> s;
- 请注意使用 decltype 来指定仿函数的类型

```cpp
#include <iostream>
#include <vector>
#include <functional>

std::vector<int> vec{2000, 4000, 6000, 8000, 10000};
std::function<int(int)> func;

void do_stuff()
{
    int modulus = 10000;
    func = [&](int x){return x % modulus;};
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}

int main()
{
    do_stuff();
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}
```

上述代码存在非常严重的 bug；是什么？

- 如果某些对象按引用捕获，闭包可能持有悬空引用
- 程序员有责任避免此类问题
- 如果不会导致性能问题，可能最好按值捕获（以避免悬空引用的问题）
- 悬空引用示例：

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [&](double x){return a * x + b;};
}
int main() {
    auto f = linear(2.0, -1.0);
    // bad things will happen here
    std::cout << f(1.0) << '\n';
}
```

## 第 2.6.1 节

### 参考文献

- 1. Herb Sutter. Lambda 表达式，随处皆是，Professional Developers Conference (PDC)，Redmond, WA, USA，2010 年 10 月 27–29 日。可在线查阅 https://youtu.be/rcgRY7s0A58.
- 2. Herb Sutter. C++0x Lambda 函数，Northwest C++ Users' Group (NWCPP)，Redmond, WA, USA，2011 年 5 月 18 日。可在线查阅 https://vimeo.com/23975522.

## 第 2.7 节

### 类和继承

## 第 2.7.1 节

### 派生类和类层次结构

### 派生类

- 有时，希望表达类之间的共性
- 希望通过添加新成员或替换（即隐藏/重写）现有成员，从现有类创建新类
- 可以通过称为继承的语言特性实现
- 生成一个新类，包含已存在类的所有成员，但特殊成员函数除外（即构造函数、赋值运算符和析构函数）
- 新类称为派生类，原始类称为基类
- 派生类据说从基类继承
- 可以向派生类添加新成员（基类中不存在的成员）
- 可以用新版本隐藏或重写基类中的成员函数
- 指定派生类的语法：
  `class derived_class : base_class_specifiers`
- derived_class 是派生类的名称；base_class_specifiers 提供基类信息

- 可以通过明确识别类之间的关系来更清晰地表达意图
- 可以通过利用现有代码来促进代码复用
- 接口继承：允许通过公共基类提供的接口，使不同的派生类可以互换使用
- 实现继承：通过共享基类提供的功能来节省实现工作

```cpp
#include <string>

class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

    // ...

private:
    std::string family_name_;
    std::string given_name_;
};
```

```cpp
1 #include <string>
2
3 class Student {
4 public:
5     Student(const std::string& family_name,
6             const std::string& given_name) :
7             family_name_(family_name), given_name_(given_name) {}
8     // NEW
9     std::string family_name() const {return family_name_;}
10    std::string given_name() const {return given_name_;}
11    std::string full_name() const
12    {return family_name_ + ", " + given_name_;}
13    std::string student_id() {return student_id_;} // NEW
14 private:
15    std::string family_name_;
16    std::string given_name_;
17    std::string student_id_; // NEW
18 };
```

```cpp
// 此处包含 Person 类的定义

class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### 完整的继承示例

```cpp
#include <string>
class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}
    // ... (包括虚析构函数)
private:
    std::string family_name_;
    std::string given_name_;
};
class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### 类层次结构

- 类之间的继承关系形成所谓的类层次结构
- 类层次结构通常由有向（无环）图表示，其中节点对应类，边对应继承关系
- 类定义：
```cpp
class A { /* ... */ };
class B : public A { /* ... */ };
class C : public A { /* ... */ };
class D : public B { /* ... */ };
class E : public B { /* ... */ };
```
- 继承图：
![](img/da2ec4e77cea642206efbf3f8d9a5caf_426_0.png)

### 类定义：

```cpp
class Person { /* ... */ };
class Employee : public Person { /* ... */ };
class Student : public Person { /* ... */ };
class Alumnus : public Person { /* ... */ };
class Faculty : public Employee { /* ... */ };
class Staff : public Employee { /* ... */ };
class Grad : public Student { /* ... */ };
class Undergrad : public Student { /* ... */ };
```

### 继承图：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_427_0.png)

Employee、Student 和 Alumnus 均为 Person；Faculty 和 Staff 均为 Employee；Undergrad 和 Grad 均为 Student

- 此前，介绍了类成员的 **public** 和 **private** 访问说明符
- 在继承的上下文中，另一个访问说明符变得相关，即 **protected**
- 在类的 protected 部分声明的成员只能由以下内容访问：
  - 该类的成员函数和友元；以及
  - *派生类*的成员函数和友元
- protected 成员用于为派生类的开发者提供访问基类某些内部工作机制的途径，而无需将这些内部工作机制暴露给所有人
- 通常，为数据成员使用 protected 访问是不好的主意（原因与为数据成员使用 public 访问通常是不好的主意类似）
- protected 访问通常用于函数成员

