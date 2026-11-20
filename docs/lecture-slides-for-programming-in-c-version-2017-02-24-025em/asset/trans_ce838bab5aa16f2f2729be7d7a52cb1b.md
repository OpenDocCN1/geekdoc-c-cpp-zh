
- 如果发生任何错误，终止程序
- 过于严苛
- 从函数返回错误代码（通过返回值、引用参数或全局对象），并让调用者检查错误代码
- 默认情况下忽略错误（即，需要显式操作来检查错误条件）
- 调用者可能忘记检查错误代码，导致错误未被发现
- 代码可能因大量错误代码检查而变得杂乱，从而不利于代码的可读性和可维护性
- 如果检测到错误，调用错误处理程序
- 处理程序可能无法或不切实际地从特定错误中恢复（例如，处理程序可能无法访问恢复错误所需的所有信息）

```cpp
#include <iostream>

bool func3() {
    bool success = false;
    // ...
    return success;
}

bool func2() {
    if (!func3()) {return false;}
    // ...
    return true;
}

bool func1() {
    if (!func2()) {return false;}
    // ...
    return true;
}

int main() {
    if (!func1()) {
        std::cout << "failed\n";
        return 1;
    }
    // ...
}
```

- 当检测到错误条件时，通过抛出异常（使用 *throw* 语句）来发出信号
- 异常是描述错误条件的对象
- 抛出的异常由处理程序捕获（**try** 语句的 **catch** 子句中），该处理程序采取适当措施处理与异常相关的错误条件
- 处理程序可以位于与抛出异常的函数不同的函数中
- 无错误代码路径通常相对简单，因为不需要显式检查错误条件
- 错误条件不太可能未被发现，因为未捕获的异常会终止程序

## 示例：异常

```cpp
#include <iostream>
#include <stdexcept>

void func3() {
    bool success = false;
    // ...
    if (!success) { throw std::runtime_error("Yikes!" ); }
}

void func2() {
    func3();
    // ...
}

void func1() {
    func2();
    // ...
}

int main() {
    try { func1(); }
    catch (...) {
        std::cout << "failed\n";
        return 1;
    }
    // ...
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

std::pair<bool, int> safe_divide(int x, int y) {
    if (!y) {
        return std::make_pair(false, 0);
    }
    return std::make_pair(true, x / y);
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        auto result = safe_divide(p.first, p.second);
        if (result.first) {
            int quotient = result.second;
            std::cout << quotient << '\n';
        } else {
            std::cerr << "division by zero\n";
        }
    }
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

class divide_by_zero {};

int safe_divide(int x, int y) {
    if (!y) {
        throw divide_by_zero();
    }
    return x / y;
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        try {
            std::cout << safe_divide(p.first, p.second) <<
            '\n';
        }
        catch(const divide_by_zero& e) {
            std::cerr << "division by zero\n";
        }
    }
}
```

## 异常与传统错误处理的对比

- 异常的优点：
  - 异常允许将错误处理代码与检测错误的代码轻松分离
  - 异常可以轻松将错误信息向上传递多个调用层级
  - 向上传递错误信息由语言管理（无需显式代码）

- 异常的缺点：
  - 编写在存在异常时始终表现正确的代码需要格外小心（我们将会看到）
  - 尽管在未抛出异常时可能没有执行时间开销，但仍有内存开销（用于存储异常抛出时所需的栈展开信息）

## 第 3.2.2 节

### 异常

- 异常是对象
- 对象类型用于指示错误类型
- 对象值用于提供特定错误发生的详细信息
- 异常对象可以是任何类型（内置类型或类类型）
- 为方便起见，标准库提供了一些基本异常类型
- 标准库中的所有异常类都直接或间接派生自 `std::exception` 类
- 异常对象通过抛出和捕获从代码的一个部分传播到另一部分
- 异常处理会中断正常的控制流

## 派生自 exception 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| logic_error | 程序中的逻辑错误 |
| runtime_error | 由程序范围之外的情况引起的错误 |
| bad_typeid | typeid 运算符的无效操作数 |
| bad_cast | dynamic_cast 的无效表达式 |
| bad_weak_ptr | 提供了错误的 weak_ptr |
| bad_function_call | 函数没有目标 |
| bad_alloc | 存储分配失败 |
| bad_exception | 在某些上下文中使用了无效的异常类型 |

## 派生自 logic_error 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| `domain_error` | 域错误（例如，负数的平方根） |
| `invalid_argument` | 无效参数 |
| `length_error` | 长度过大（例如，将 `vector` 调整超过 `max_size`） |
| `out_of_range` | 超出范围的参数（例如，`vector::at` 中的下标错误） |
| `future_error` | 对 `future` 对象的无效操作 |

## 派生自 runtime_error 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| `range_error` | 范围错误 |
| `overflow_error` | 算术溢出错误 |
| `underflow_error` | 算术下溢错误 |
| `regex_error` | 正则表达式库中的错误 |
| `system_error` | 操作系统或其他低级错误 |

## 第 3.2.3 节

### 抛出和捕获异常

### 抛出异常

- 抛出异常通过 **throw** 语句完成
- 抛出异常将控制权转移给处理程序
- 传递对象
- 对象的类型决定哪些处理程序可以捕获它
- 处理程序通过 **try** 块的 **catch** 子句指定
- 例如

```cpp
throw "OMG !";
```

可以由 **const char*** 类型的处理程序捕获，如：

```cpp
try { // ... }
catch (const char* p) {
// handle character string exceptions here
}
```

### 抛出异常（续）

- **throw** 语句初始化一个称为异常对象的临时对象
- 异常对象的类型由 throw 操作数的静态类型确定（因此可能发生对象切割）
- 如果抛出的对象是类对象，则拷贝/移动构造函数和析构函数必须可访问
- 临时对象在被捕获前可能被移动/拷贝多次
- 建议异常对象的类型为用户定义，以减少代码不同部分以冲突方式使用该类型的可能性

### 捕获异常

- 异常可以由 try-catch 块的 catch 子句捕获
- 可能抛出异常的代码放在 try 块中
- 处理异常的代码放在 catch 块中
- try-catch 块可以有多个 catch 子句
- 按指定顺序检查 catch 子句是否匹配，仅使用第一个匹配项
- 可以使用 catch (...) 捕获任何异常
- 示例：

```cpp
try {
    // code that might throw exception
}
catch (const std::logic_error& e) {
    // handle logic_error exception
}
catch (const std::runtime_error& e) {
    // handle runtime_error exception
}
catch (...) {
    // handle other exception types
}
```

- 按引用捕获异常，以便：
  - 避免可能抛出异常的拷贝
  - 允许修改异常对象并重新抛出
  - 避免对象切割

### 异常期间的异常：按值捕获

```cpp
#include <iostream>
#include <stdexcept>

class Error {
public:
    Error(int value) : value_(value) {}
    Error(Error& e) : value_(e.value_) {}
    Error(const Error&) {throw std::runtime_error("copy");}
    int get() const {return value_;}
private:
    int value_; // error code
};

void func2() {throw Error(42);} // might move

void func1() {
    try {func2();}
    // catch by value (copy throws)
    catch (Error e) {
        std::cerr << "yikes\n";
    }
}

int main() {
    try {func1();}
    catch (...) {std::cerr << "exception\n";}
}
```

