

## 抛出多态

```cpp
#include <iostream>

class Base {
public:
    virtual void raise() { throw *this; }
};

class Derived : public Base {
public:
    virtual void raise() { throw *this; }
};

void func(Base& x) {
    x.raise();
}

int main() {
    Derived d;
    try { func(d); }
    catch (Derived& e) {
        std::cout << "Derived\n";
    }
    catch (...) {
        std::cout << "not Derived\n";
    }
}
```

- 被捕获的异常可以通过不带操作数的 **throw** 语句重新抛出

- 示例：

```cpp
try {
    // code that may throw exception
}
catch (...) {
    throw; // rethrow caught exception
}
```

## 重新抛出示例：异常分发器惯用法

```cpp
void handle_exception() {
    try {throw;};
    catch (const exception_1& e) {
        log_error("exception_1 occurred");
        // ...
    }
    catch (const exception_2& e) {
        log_error("exception_2 occurred");
        // ...
    }
    // ...
}
// ...
void func() {
    try {operation();};
    catch (...) {handle_exception();};
    // ...
    try {another_operation();};
    catch (...) {handle_exception();};
}
```

- 允许重用异常处理代码

## 从抛出点到处理程序的控制转移

- 当抛出异常时，控制权将转移到具有匹配类型的最近处理程序（在 catch 子句中），其中“最近”指的是线程最近进入且尚未退出的 try 块的处理程序
- 如果未找到匹配的处理程序，将调用 `std::terminate()`
- 当控制权从 throw 表达式传递给处理程序时，将为自进入 try 块以来构造的所有自动对象调用析构函数，自动对象按构造顺序的逆序销毁
- 调用从 try 块到 throw 表达式路径上构造的自动对象的析构函数的过程称为 **栈展开**
- 如果构造函数因异常而退出，则对象不被视为已构造（在这种情况下，不会调用析构函数）
- 不要在析构函数中抛出异常，因为异常处理期间会调用析构函数，而在异常处理期间抛出异常将终止程序

## 栈展开示例

```cpp
1 void func1() {
2   std::string dave("dave");
3   try {
4     std::string bye("bye");
5     func2();
6   }
7   catch (const std::runtime_error& e) { // Handler
8     std::cerr << e.what() << '\n';
9   }
10 }
11 
12 void func2() {
13   std::string world("world");
14   func3(0);
15 }
16 
17 void func3(int x) {
18   std::string hello("hello");
19   if (x == 0) {
20     std::string first("first");
21     std::string second("second");
22     throw std::runtime_error("yikes"); // Throw site
23   }
24 }
```

- 调用 func1 将导致在 func3 中抛出异常

- 在栈展开期间，析构函数按 second、first、hello、world 和 bye 的顺序调用（即构造顺序的逆序）；dave 不受影响

## 函数 try 块

- 函数 try 块允许将整个函数包装在 try 块中

- 当控制流到达 catch 块末尾时，函数返回（非 void 函数需要 return 语句）

- 示例：

```cpp
#include <iostream>
#include <stdexcept>

int main()
try {
    throw std::runtime_error("yikes");
}
catch (const std::runtime_error& e) {
    std::cerr << "runtime error " << e.what() << '\n';
}
```

- 虽然函数 try 块可用于任何函数，但最重要的用例是构造函数和析构函数

- 函数 try 块是捕获在数据成员或基类对象构造期间（在进入构造函数体之前）或数据成员或基类对象销毁期间（在析构函数体退出后）抛出的异常的唯一方法

- 构造顺序：
  1. 按类型定义中从左到右列出的基类对象
  2. 按类型定义中从上到下列出的数据成员
  3. 构造函数体

- 销毁顺序是构造顺序的精确逆序，即：
  1. 析构函数体
  2. 按类型定义中从下到上列出的数据成员
  3. 按类型定义中从右到左列出的基类对象

- 对象的生命周期在构造函数完成时开始

- 构造函数可能在以下情况中抛出：
  - 基类对象的构造函数
  - 数据成员的构造函数
  - 构造函数体

- 需要为构造函数体执行清理操作

- 将假设析构函数不抛出异常（因为在析构函数中抛出异常是非常糟糕的主意）

- 在构造函数或析构函数的函数 try 块中捕获的任何异常都会在 catch 块末尾被隐式重新抛出

```cpp
#include <string>
#include <iostream>

struct Base {
    Base() {}
    ~Base() {};
};

class Widget : public Base {
public:
    Widget() {}
    ~Widget() {}
    // ...

private:
    std::string s_;
    std::string t_;
};

int main() {
    Widget w;
    // ...
}
```

```cpp
#include <iostream>
#include <stdexcept>

class Gadget {
public:
    Gadget() {throw std::runtime_error("ctor");}
    ~Gadget() {}
};

class Widget {
public:
    // constructor uses function try block
    Widget()
    try {std::cerr << "ctor body\n";}
    catch (...) {std::cerr << "exception in ctor\n";}
    ~Widget() {std::cerr << "dtor body\n";}
private:
    Gadget g_;
};

int main()
try {Widget w;}
catch (...) {
    std::cerr << "terminating due to exception\n";
    return 1;
}
```

## 第 3.3.4 节

### 异常规范

## noexcept 说明符

- 函数声明中的 noexcept 说明符指示函数是否可以抛出异常

- 带有布尔常量表达式参数的 noexcept 说明符指示如果表达式为真，则函数不抛出异常（否则，可能会抛出）

- 无参数的 noexcept 等同于 noexcept(true)

- 除了析构函数外，不提供 noexcept 说明符等同于 noexcept(false)

- 如果未为析构函数提供 noexcept 说明符，则说明符与隐式声明的说明符相同（在实践中，通常为 noexcept）

- 示例：

```cpp
void func1(); // may throw anything
void func2() noexcept(false); // may throw anything
void func3() noexcept(true); // does not throw
void func4() noexcept; // does not throw
template <class T>
void func5(T) noexcept(sizeof(T) <= 4);
// does not throw if sizeof(T) <= 4
```

- 函数的异常规范是函数类型的一部分

- 示例：
  ```
  void f() noexcept;
  auto g = f; // g is noexcept
  ```

- 函数的异常规范不是函数签名的一部分

- 因此，不能基于 noexcept 说明符进行重载

- 示例：
  ```
  void f();
  void f() noexcept;
  // ERROR: both functions have same signature
  ```

- 用于 **noexcept** 说明符的非平凡 **bool** 表达式在模板中通常很有用

- 示例（交换函数）：

```cpp
#include <type_traits>
#include <utility>

// swap two values
template <class T>
void exchange(T& a, T& b) noexcept (
  std::is_nothrow_move_constructible<T>::value &&
  std::is_nothrow_move_assignable<T>::value) {
  T tmp (std::move(a)); // move construction
  a = std::move(b); // move assignment
  b = std::move(tmp); // move assignment
}
```

- 如果带有 **noexcept(true)** 说明符的函数抛出异常，将立即调用 std::terminate

- 示例：

```cpp
// This function will terminate the program.
void die_die_die() noexcept {
    throw 0;
}
```

- 除非清楚函数的任何合理用法（在当前或 *任何未来* 版本的代码中）都不会抛出异常，否则不宜使用 **noexcept(true)** 说明符

- 在实践中，通常很难保证函数永远不会抛出异常（尤其是在考虑 *所有未来* 版本的代码时）

## 异常和函数调用

- 对于某些（非引用）类类型 T 和某个布尔常量表达式 expr，请考虑如下代码：

```cpp
T func(T) noexcept(expr);
T x;
T y = func(x); // function call
```

- 函数调用可能因以下原因抛出异常：
  1. 参数传递（如果按值传递）
  2. 函数执行（包括 return 语句）

- 在参数传递中，每个参数的构造和销毁发生在调用函数的上下文中

- 因此，调用 noexcept 函数仍可能因参数传递而抛出异常

- 在按值返回的情况下，用于保存返回值的临时对象（如果未被省略）的构造发生在被调用函数的上下文中

- 因此，如果 noexcept 函数按值返回，必须小心不要违反 noexcept 契约

