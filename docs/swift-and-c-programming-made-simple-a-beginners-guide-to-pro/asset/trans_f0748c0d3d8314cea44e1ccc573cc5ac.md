
std::cout << "Hello, world!" << std::endl;
}
...

在这个示例中，`greet` 函数的返回类型为 `void`，表示它不返回值。它只是将 "Hello, world!" 打印到控制台。

## 函数重载

函数重载允许我们定义名称相同但参数列表不同的多个函数。C++ 根据函数调用时提供的参数来确定调用哪个函数。以下是一个示例：

```cpp
int square(int number) {
    return number * number;
}

double square(double number) {
    return number * number;
}
```

在这个示例中，我们定义了两个 `square` 函数。一个接受整数参数，另一个接受双精度浮点数参数。根据所提供参数的数据类型来调用相应的函数。

## 模块化编程

模块化编程是一种强调将程序分解为称为模块或函数的模块化、自包含单元的方法。每个函数执行特定任务，并可以独立开发、测试和维护。这种模块化结构促进了代码重用、可扩展性和可维护性。

### 模块化编程的优点

模块化编程提供多种优点：

- **代码重用性**：函数可以在程序的多个部分中重复使用，减少代码重复并提高效率。
- **可读性**：将程序分解为函数使代码更易读、更易理解。函数提供能够传达其目的和功能的描述性名称。
- **易于维护**：通过模块化编程，修改程序或修复错误变得更加容易。可以对单个函数进行更改，而不会影响程序的其他部分。
- **可扩展性**：可以添加新函数或修改现有函数，而不会影响程序的其余部分。这允许轻松扩展和可扩展性。

### 示例：使用函数进行模块化编程

让我们考虑一个示例，其中我们想要计算矩形的面积和周长。我们可以通过为每个任务定义单独的函数来模块化程序：

```cpp
#include <iostream>

// Function to calculate the area of a rectangle
double calculateArea(double length, double width) {
    return length * width;
}

// Function to calculate the perimeter of a rectangle
double calculatePerimeter(double length, double width) {
    return 2 * (length + width);
}

int main() {
    double length, width;

    std::cout << "Enter the length of the rectangle: ";
    std::cin >> length;

    std::cout << "Enter the width of the rectangle: ";
    std::cin >> width;

    double area = calculateArea(length, width);
    double perimeter = calculatePerimeter(length, width);

    std::cout << "Area: " << area << std::endl;
    std::cout << "Perimeter: " << perimeter << std::endl;

    return 0;
}
```

在这个示例中，我们定义了两个函数，`calculateArea` 和 `calculatePerimeter`，以执行特定任务。这些函数以矩形的长和宽作为参数，并分别返回计算出的面积和周长。`main` 函数使用这些模块化函数，根据用户输入计算并显示矩形的面积和周长。

## 结论

在本章中，我们探讨了 C++ 中的函数和模块化编程。函数提供了一种模块化代码的方法，使代码更加有条理、可重用且易于维护。我们学习了如何声明和定义函数、向函数传递参数以及使用返回值。我们还探讨了函数重载，它允许我们定义名称相同但参数列表不同的多个函数。

模块化编程提供多种优点，包括代码重用性、可读性、易于维护性和可扩展性。通过将程序分解为更小的模块化函数，我们可以创建高效、可读且易于维护的代码。

## 第 8 章：指针和动态内存分配

在第 7 章中，我们探讨了 C++ 中的函数和模块化编程。在本章中，我们将深入探讨指针和动态内存分配。指针允许我们存储内存地址并直接操作内存，而动态内存分配使我们能够在运行时分配和释放内存。

### 指针

指针是存储另一个变量内存地址的变量。通过使用指针，我们可以间接访问和操作存储在内存中的数据。指针在内存管理中提供了灵活性和效率。

### 声明和初始化指针

在 C++ 中声明指针时，我们在指针变量名之前使用星号 (*) 符号。以下是一个示例：

```cpp
int* ptr; // Declaration of an integer pointer
```

要初始化指针，我们使用取地址运算符 (&) 将其赋值为另一个变量的地址。以下是一个示例：

```cpp
int number = 10; // Declaration and initialization of an integer variable
int* ptr = &number; // Initialization of the pointer with the address of 'number'
```

在这个示例中，指针 `ptr` 使用取地址运算符 (&) 被初始化为 `number` 变量的内存地址。

### 访问指针值和解引用

要访问指针所指向内存地址处存储的值，我们在指针变量名之前使用解引用运算符 (*)。以下是一个示例：

```cpp
int number = 10;
int* ptr = &number;

std::cout << "Value of 'number': " << *ptr << std::endl; // Accessing the value pointed to by 'ptr'
```

...

在这个示例中，`number` 变量的值通过指针 `ptr` 使用解引用运算符 (*) 进行访问。

### 空指针

空指针是一个不指向任何有效内存地址的特殊指针。它通常用于指示指针当前未指向任何对象或内存位置。以下是一个示例：

```cpp
int* ptr = nullptr; // Declaration and initialization of a null pointer
```

在这个示例中，指针 `ptr` 使用 `nullptr` 关键字被初始化为空指针。

### 指针运算

C++ 中的指针支持加法和减法等算术运算。这些运算是根据指针所指向的数据类型的大小来执行的。以下是一个示例：

```cpp
int numbers[] = {10, 20, 30, 40, 50};
int* ptr = numbers;

std::cout << "First element: " << *ptr << std::endl; // Accessing the first element of the array through the pointer

ptr++; // Moving the pointer to the next element

std::cout << "Second element: " << *ptr << std::endl; // Accessing the second element of the array through the pointer
```

在这个示例中，指针 `ptr` 最初被赋值为 `numbers` 数组第一个元素的地址。通过使用递增运算符 (ptr++)，指针被移动到下一个元素，从而允许我们通过指针访问数组的第二个元素。

### 动态内存分配

动态内存分配允许我们在运行时分配和释放内存。它使我们能够创建大小不一的数据结构并高效地使用内存。

### 分配内存：new 和 delete 运算符

要动态分配内存，我们使用 `new` 运算符，后跟要分配的对象的数据类型。以下是一个示例：

```cpp
int* ptr = new int; // Dynamic allocation of an integer variable

*ptr = 10; // Assigning a value to the dynamically allocated integer

std::cout << "Value: " << *ptr << std::endl; // Accessing the value through the pointer

delete ptr; // Deallocating the dynamically allocated memory
```

在这个示例中，`new` 运算符用于动态分配一个整数变量。值 10 被赋给分配的内存，并通过指针访问。使用动态分配的内存后，使用 `delete` 运算符将其释放以释放内存。

### 为数组分配内存

我们也可以动态分配数组的内存。以下是一个示例：
