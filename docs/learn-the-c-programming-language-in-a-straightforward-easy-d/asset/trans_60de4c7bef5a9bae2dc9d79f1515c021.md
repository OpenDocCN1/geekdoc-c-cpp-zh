

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> mymap = { {1, "First"}, {2, "Second"},
        {3, "Third"}, {4, "Fourth"} };
    int findbykey = 2;
    auto foundit = mymap.find(findbykey);

    if (foundit != mymap.end())
    {
        std::cout << "Key found." << '\n';
        std::cout << "Deleting the element..." << '\n';
        mymap.erase(foundit);
    }
    else
    {
        std::cout << "Key not found." << '\n';
    }

    for (const auto& el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

## 39.12 Lambda 表达式

编写一个程序，定义一个整数向量。使用 `std::sort` 函数和用户提供的 lambda 函数作为谓词，将向量按降序排列。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 15 };
    std::sort(std::begin(v), std::end(v), [](int x, int y) { return x > y; });
    for (const auto& el : v)
    {
        std::cout << el << '\n';
    }
}
```

## 第 39 章 练习

编写一个程序，定义一个整数向量。使用 `std::count_if` 函数和用户提供的 lambda 函数仅计算偶数。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 8 };
    int mycount = std::count_if(std::begin(v), std::end(v), [](int x)
    {return x % 2 == 0; });
    std::cout << "The number of even numbers is: " << mycount;
}
```

编写一个程序，定义一个可以捕获并修改 main() 函数内定义的变量的局部 lambda 表达式：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    std::cout << "The value of a local variable is: " << x << '\n';
    auto mylambda = [&x](){ x++; };
    mylambda();
    std::cout << "Lambda captured and changed the local variable to: "
    << x << '\n';
}
```

## 第 40 章

## C++ 标准

C++ 是一种 ISO 标准化的编程语言。存在不同的 C++ 标准：

- C++98
- C++03
- C++11
- C++14
- C++17
- C++20

凡是从 C++11 开始的标准都被称为“现代 C++”。这些标准以极大的技术细节定义了语言。它们也作为 C++ 编译器编写者的手册。这是一套令人眼花缭乱的规则和规范。C++ 标准可以购买，或者可以免费下载草稿版本。这些草稿与最终的 C++ 标准非常相似。当 C++ 代码可以成功地在不同平台（机器或编译器）上传输和编译，并且 C++ 实现紧密遵循标准时，我们说该代码是可移植的。这通常被称为可移植 C++。

用大括号括起来的标准代表所谓的“现代 C++”。每个标准都描述了语言并引入新的语言和库特性。它还可能对现有规则进行更改。我们将描述这些标准中的每一个中的显著特性。

## 40.1 C++11

C++11 是一个 ISO C++ 标准，发布于 2011 年。若要针对该标准进行编译，如果使用 g++ 或 clang，请在命令行编译字符串中添加 `-std=c++11` 标志。如果使用 Visual Studio，请选择 Project / Options / Configuration Properties / C/C++ / Language / C++ Language Standard 并选择 C++11。新版 Visual Studio 已原生支持此标准。我们在前面的章节中已经描述过 C++11 的显著特性，这里将再次简要回顾，并介绍一些新特性：

### 40.1.1 自动类型推导

该标准引入了 auto 关键字，它根据变量的初始化器推导变量的类型：

```cpp
int main()
{
    auto mychar = 'A';
    auto myint = 123 + 456;
    auto mydouble = 456.789;
}
```

### 40.1.2 基于范围的循环

基于范围的循环允许我们遍历范围，例如 C++ 标准库容器：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 20, 40, 5, -20, 75 };
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

基于范围的 for 循环采用以下形式：for ( type element : container )。读作：对容器中的每个元素（执行某些操作）。

### 40.1.3 初始化列表

初始化列表由花括号 { } 表示，允许我们以统一的方式初始化对象。

我们可以初始化单个对象：

```cpp
int main()
{
    int x{ 123 };
    int y = { 456 };
    double d{ 3.14 };
}
```

以及容器：

```cpp
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
}
```

列表初始化还可防止缩窄转换。如果我们尝试在初始化列表中用 double 值初始化整数对象，编译将失败：

```cpp
int main()
{
    int x = { 123.45 }; // Error, does not allow narrowing
}
```

初始化对象时，应优先使用初始化列表 {} 而非旧式圆括号 ()。

### 40.1.4 移动语义

C++11 标准为类引入了移动语义。我们可以通过从其他对象移动数据来初始化我们的对象。这是通过移动构造函数和移动赋值运算符实现的。两者都接受所谓的右值引用作为参数。左值是可以用于赋值操作左侧的表达式。右值是可以用于赋值操作右侧的表达式。右值引用的签名为 some_type&&。要将表达式转换为右值引用，我们使用 std::move 函数。简单的移动构造函数和移动赋值签名如下：

```cpp
class MyClass
{
public:
    MyClass(MyClass&& otherobject) // move constructor
    {
        //implement the move logic here
    }

    MyClass& operator=(MyClass&& otherobject) // move assignment operator
    {
        // implement the copy logic here
        return *this;
    }
};
```

### 40.1.5 Lambda 表达式

Lambda 表达式是匿名函数对象。它们允许我们编写一小段代码片段，用作标准库函数的谓词。Lambda 具有捕获列表，由 [] 标记，我们可以在其中按引用或按值捕获局部变量；带有可选参数的参数列表，由 () 标记；以及 Lambda 体，由 {} 标记。一个空的 Lambda 看起来像 [] () {};。下面是一个使用 Lambda 作为谓词仅计算集合中偶数的简单示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto counteven = std::count_if(std::begin(v), std::end(v),
        [](int x) {return x % 2 == 0; }); // lambda expression
    std::cout << "The number of even vector elements is: " << counteven;
}
```

### 40.1.6 constexpr 说明符

constexpr 说明符承诺变量或函数可以在编译时求值。如果表达式无法在编译时求值，编译器将发出错误：

```cpp
int main()
{
    constexpr int n = 123;        //OK, 123 is a compile-time constant
                                  // expression
    constexpr double d = 456.78;  //OK, 456.78 is a compile-time constant
                                  // expression
    constexpr double d2 = d;      //OK, d is a constant expression
    int x = 123;
    constexpr int n2 = x;         //compile-time error
    // the value of x is not known during
    // compile-time
}
```

### 40.1.7 作用域枚举

C++11 标准引入了作用域枚举。与旧枚举不同，作用域枚举不会将其名称泄漏到周围作用域。作用域枚举具有以下签名：`enum class Enumerator_Name [value1, value2 etc]`。作用域枚举的简单示例如下：

```cpp
enum class MyEnum
{
    myFirstvalue,
    mysecondvalue,
    mythirdvalue
};
int main()
{
    MyEnum myenum = MyEnum::myfirstvalue;
}
```

### 40.1.8 智能指针

智能指针指向对象，当指针超出作用域时，对象会被销毁。这使它们变得“智能”，意味着我们不必担心手动释放已分配的内存。智能指针为我们完成所有繁重工作。

智能指针有两种：带有 `std::unique_ptr<type>` 签名的唯一指针和带有 `std::shared_ptr<type>` 签名的共享指针。两者的区别在于，只能有一个唯一指针指向对象。相比之下，可以有多个共享指针指向对象。当唯一指针超出作用域时，对象会被销毁，内存将被

