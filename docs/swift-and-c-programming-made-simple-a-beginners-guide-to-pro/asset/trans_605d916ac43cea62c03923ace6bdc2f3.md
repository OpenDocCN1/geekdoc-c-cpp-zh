

一旦声明，我们就可以使用索引访问数组的单个元素。第一个元素的索引是 0，第二个元素的索引是 1，依此类推。示例如下：

```cpp
int numbers[5]; // Declaration of an integer array named 'numbers' with a size of 5

numbers[0] = 10; // Assigning the value 10 to the first element of 'numbers'
numbers[1] = 20; // Assigning the value 20 to the second element of 'numbers'
numbers[2] = 30; // Assigning the value 30 to the third element of 'numbers'
```

我们也可以在声明期间使用初始化列表初始化数组。示例如下：

```cpp
int numbers[] = {10, 20, 30, 40, 50}; // Declaration and initialization of an integer array 'numbers'
```

## 访问数组元素

要访问数组元素，我们使用数组名后跟方括号中的索引。示例如下：

```cpp
int numbers[] = {10, 20, 30, 40, 50};

std::cout << numbers[0] << std::endl; // Accessing and printing the value of the first element
std::cout << numbers[2] << std::endl; // Accessing and printing the value of the third element
```

在此示例中，`numbers` 数组的第一个和第三个元素的值被打印到控制台。

### 数组大小和边界

数组的大小决定了它能容纳的元素数量，并在声明时指定。需要注意的是，数组索引从 0 开始，一直到 `size - 1`，其中 `size` 表示数组中的元素数量。访问此范围之外的元素可能导致未定义行为，应予以避免。

要获取数组的大小，我们可以使用 `sizeof` 运算符。示例如下：

```cpp
int numbers[] = {10, 20, 30, 40, 50};
int size = sizeof(numbers) / sizeof(numbers[0]); // Calculating the size of the 'numbers' array
std::cout << "Size of 'numbers' array: " << size << std::endl;
```

在此示例中，`numbers` 数组的大小是通过将数组的总大小除以单个元素的大小来计算的。然后显示结果。

## 多维数组

C++ 还支持多维数组，即数组的数组。多维数组可用于表示矩阵、表格或任何其他具有多个维度的数据结构。下面是一个二维数组的示例：

```cpp
int matrix[3][3]; // Declaration of a 2D array named 'matrix' with dimensions 3x3
```

要访问多维数组的元素，我们使用多个索引。示例如下：

```cpp
int matrix[3][3];

matrix[0][0] = 1; // Assigning the value 1 to the element at row 0, column 0
matrix[1][2] = 3; // Assigning the value 3 to the element at row 1, column 2
```

### 字符串

在 C++ 中，字符串表示为字符数组。字符串是用双引号 (" ") 括起来的字符序列。C++ 在 `<string>` 头文件中提供了 `string` 类，以便高效地处理字符串。

下面是声明和初始化字符串的示例：

```cpp
#include <iostream>
#include <string>

int main() {
    std::string greeting = "Hello, world!"; // Declaration and initialization of a string
    std::cout << greeting << std::endl; // Printing the string to the console

    return 0;
}
```

在此示例中，`greeting` 字符串被声明并初始化为值 "Hello, world!"。然后使用 `std::cout` 将字符串打印到控制台。

## 字符串操作

C++ 提供了多种操作来处理和操作字符串。以下是一些常用的字符串操作：

- 连接：字符串可以使用 `+` 运算符或 `+=` 复合赋值运算符进行连接。示例如下：

```cpp
std::string firstName = "John";
std::string lastName = "Doe";
std::string fullName = firstName + " " + lastName; // Concatenating strings

std::cout << "Full name: " << fullName << std::endl;
```

- 长度：可以使用 `length()` 或 `size()` 成员函数获取字符串的长度。示例如下：

```cpp
std::string message = "Hello, world!";

int length = message.length(); // Getting the length of the string

std::cout << "Length of the string: " << length << std::endl;
```

- 访问字符：可以使用类似数组的索引表示法访问字符串中的单个字符。示例如下：

```cpp
std::string message = "Hello, world!";

char firstCharacter = message[0]; // Accessing the first character
char lastCharacter = message[message.length() - 1]; // Accessing the last character

std::cout << "First character: " << firstCharacter << std::endl;
std::cout << "Last character: " << lastCharacter << std::endl;
```

- 子字符串：可以使用 `substr()` 成员函数从字符串中提取子字符串。示例如下：

```cpp
std::string message = "Hello, world!";

std::string substring = message.substr(7, 5); // Extracting a substring starting at index 7 with length 5

std::cout << "Substring: " << substring << std::endl;
```

## 总结

在本章中，我们探讨了 C++ 中的数组和字符串。数组允许我们高效地存储和访问相同数据类型的多个元素，为处理相关数据集合提供了一种便捷的方式。我们学习了如何声明数组、访问其元素以及计算其大小。我们还探讨了用于表示多维数据的多维数组。

此外，我们讨论了字符串，在 C++ 中字符串表示为字符数组。我们学习了如何声明和初始化字符串，执行连接和子字符串提取等字符串操作，并获取字符串的长度。

数组和字符串是强大的工具，使我们能够在 C++ 中有效地处理和操作数据。通过掌握这些概念，您可以开发出能够高效管理和处理元素集合的程序。

## 第 7 章：函数与模块化编程

在第 6 章中，我们探讨了 C++ 中的数组和字符串。在本章中，我们将深入探讨函数和模块化编程。函数允许我们将复杂的程序分解为更小、更易管理的代码片段，使我们的程序更加有条理、模块化和可重用。

## 函数

函数是一个命名的代码块，用于执行特定任务或一组相关任务。函数通过将一系列语句封装为一个单元，为模块化代码提供了一种方式。它们促进代码重用、可读性和可维护性。

### 函数声明与定义

要在 C++ 中定义函数，我们需要提供函数签名，包括其返回类型、名称以及它接受的任何参数。函数体包含调用函数时要执行的语句。下面是函数声明和定义的示例：

```cpp
// Function declaration
int addNumbers(int a, int b);
```

```cpp
// Function definition
int addNumbers(int a, int b) {
    int sum = a + b;
    return sum;
}
```

在此示例中，我们声明并定义了一个名为 `addNumbers` 的函数，它接受两个整数参数 `a` 和 `b` 并返回一个整数值。该函数计算 `a` 和 `b` 的和，并使用 `return` 语句返回结果。

## 函数调用

要使用函数，我们需要按名称调用它并提供所需的参数（如果有）。下面是调用 `addNumbers` 函数的示例：

```cpp
int result = addNumbers(5, 3);
```

在此示例中，`addNumbers` 函数使用参数 5 和 3 进行调用。函数的返回值（即两个数字的和）存储在 `result` 变量中。

### 函数参数

函数参数允许我们将值传递给函数。参数在函数作用域内充当变量，其值可在函数执行期间使用。下面是一个示例：

```cpp
int multiplyNumbers(int a, int b) {
    int product = a * b;
    return product;
}
```

在此示例中，`multiplyNumbers` 函数接受两个整数参数 `a` 和 `b`。它计算 `a` 和 `b` 的乘积并返回结果。

### 函数返回类型

函数的返回类型指定函数返回的值的类型。它可以是任何有效的数据类型，包括基本类型、用户定义类型，甚至是 `void`（如果函数不返回值）。下面是一个示例：

```cpp
void greet() {
```

