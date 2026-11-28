

让我们探讨两个基本的 I/O 操作：使用 `std::cout` 进行输出和使用 `std::cin` 进行输入。

### 使用 `std::cout` 进行输出

`std::cout` 对象用于向控制台显示输出。我们可以使用它来打印消息、变量值或任何其他信息。

以下示例显示一条问候消息：

```cpp
#include <iostream>

int main() {
    std::cout << "Welcome to C++ Programming!" << std::endl;
    return 0;
}
```

在上述代码中，消息 "欢迎学习 C++ 编程！" 通过插入运算符（`<<`）传递给 `std::cout`。`std::endl` 操作符用于插入换行符并刷新输出流。

### 使用 `std::cin` 进行输入

`std::cin` 对象允许我们接收用户的输入。我们可以使用它将用户输入的值存储到变量中。

以下示例提示用户输入年龄，并将其存储在 `age` 变量中：

```cpp
#include <iostream>

int main() {
    int age;

    std::cout << "Enter your age: ";
    std::cin >> age;

    std::cout << "Your age is: " << age << std::endl;
    return 0;
}
```

在上述代码中，`std::cin` 对象与提取运算符（`>>`）一起用于接收用户输入并将其存储在 `age` 变量中。然后使用 `std::cout` 显示输入的年龄。

### 基本算术运算

C++ 提供了多种算术运算符用于执行基本数学计算。让我们探讨一些常用的运算符：

- 加法（`+`）：将两个值相加。
- 减法（`-`）：用一个值减去另一个值。
- 乘法（`*`）：将两个值相乘。
- 除法（`/`）：用一个值除以另一个值。
- 取模（`%`）：返回除法运算的余数。

以下示例演示了这些运算符的用法：

```cpp
#include <iostream>

int main() {
    int a = 10;
    int b = 5;

    int sum = a + b;     // Addition
    int difference = a - b; // Subtraction
    int product = a * b;    // Multiplication
    int quotient = a / b;   // Division
    int remainder = a % b;  // Modulo

    std::cout << "Sum: " << sum << std::endl;
    std::cout << "Difference: " << difference << std::endl;
    std::cout << "Product: " << product << std::endl;
    std::cout << "Quotient: " << quotient << std::endl;
    std::cout << "Remainder: " << remainder << std::endl;

    return 0;
}
```

在上述代码中，变量 `a` 和 `b` 分别存储值 10 和 5。算术运算符用于执行加法、减法、乘法、除法和取模运算。然后使用 `std::cout` 显示结果。

### 结论

在本章中，我们探讨了 C++ 编程的基础知识。我们学习了变量和数据类型，包括整数、浮点数、字符和布尔值。此外，我们还了解了如何使用 `std::cout` 和 `std::cin` 执行输入/输出操作，以显示消息和接收用户输入。

此外，我们还探讨了使用加法、减法、乘法、除法和取模等运算符进行基本算术运算。这些运算使我们能够在程序中执行数学计算。

现在你已经牢固掌握了这些基本概念，准备好在即将到来的章节中探索更高级的主题了。敬请期待，我们将深入 C++ 编程的世界，扩展你的编程技能！

## 第 3 章：变量和数据类型

在第 2 章中，我们简要介绍了 C++ 中的变量和数据类型。在本章中，我们将深入探讨这些概念，并探索语言中可用的各种数据类型。理解变量和数据类型对于有效地管理和操作程序中的数据至关重要。

### C++ 中的变量

在 C++ 中，变量用于存储和操作数据。在使用变量之前，我们需要声明它，指定其数据类型和名称。C++ 支持多种数据类型，每种都适用于特定类型的数据。

#### 声明和初始化

要声明一个变量，我们指定其数据类型，后跟其名称。以下是一个示例：

```cpp
int age; // Declaration of an integer variable named 'age'
float pi; // Declaration of a floating-point variable named 'pi'
```

```cpp
char grade; // Declaration of a character variable named 'grade'
bool isValid; // Declaration of a boolean variable named 'isValid'
...
```

声明后，我们可以使用赋值运算符（`=`）为变量赋值。例如：

```cpp
age = 25; // Assigning the value 25 to the 'age' variable
pi = 3.14159; // Assigning the value 3.14159 to the 'pi' variable
grade = 'A'; // Assigning the character 'A' to the 'grade' variable
isValid = true; // Assigning the boolean value 'true' to the 'isValid' variable
...
```

或者，我们可以将声明和赋值合并为一步：

```cpp
int score = 100; // Declaration and assignment of an integer variable named 'score'
double temperature = 98.6; // Declaration and assignment of a double variable named 'temperature'
char symbol = '$'; // Declaration and assignment of a character variable named 'symbol'
bool isReady = false; // Declaration and assignment of a boolean variable named 'isReady'
...
```

### 变量名和命名规范

选择变量名时，遵循某些规范非常重要，以确保代码的可读性和可维护性。以下是一些常见的规范：

- 变量名应具有描述性和意义。例如，不要使用 `x` 或 `a`，而应使用 `age`、`score` 或 `isValid` 等名称。
- 变量名应以小写字母开头。如果名称由多个单词组成，可以使用驼峰命名法或下划线分隔它们。例如，`studentName`、`temperatureInCelsius` 或 `is_valid`。
- 避免使用保留关键字作为变量名。C++ 有一组保留关键字，在语言中具有预定义含义。保留关键字的示例包括 `int`、`float`、`char`、`bool` 等。

### 变量的作用域和生命周期

变量在程序中具有作用域和生命周期。变量的作用域决定了变量可访问的程序部分。变量的生命周期定义了变量在内存中存在的持续时间。

在 C++ 中，变量可以具有局部作用域或全局作用域。局部变量在特定块或函数中定义，仅在该块或函数内可访问。相比之下，全局变量在任何函数外部声明，可以从程序的任何部分访问。

局部变量的生命周期从声明时开始，在包含它的块或函数退出时结束。相比之下，全局变量在整个程序运行期间都存在。

最佳实践是尽可能限制变量的作用域，以避免潜在的命名冲突并提高代码可读性。

### C++ 中的常见数据类型

C++ 提供了各种数据类型，使我们能够处理不同种类的数据。让我们探讨一些常用的数据类型：

#### 整数类型

整数类型用于存储整数。C++ 提供了多种存储容量不同的整数类型。以下是一些常用的整数类型：

- `int`：用于存储整数，大多数系统上的典型范围为 -2,147,483,648 到 2,147,483,647。
- `short`：用于存储较短的整数，范围约为 -32,768 到 32,767。
- `long`：用于存储较长的整数，范围约为 -2,147,483,648 到 2,147,483,647。
- `long long`：用于存储更长的整数，范围约为 -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807。

示例：

```cpp
int score = 100;
short numStudents = 25;
long population = 789456123;
long long veryLargeNumber = 9876543210123456789LL;
```

#### 浮点类型

浮点类型用于存储小数。C++ 提供了两种主要的浮点类型：

