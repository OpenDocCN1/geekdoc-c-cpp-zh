

std::function 的另一个优势是它可以存储在容器中，允许你构建可调用对象的列表或映射。这在需要存储一组函数并根据条件动态调用它们的场景中特别有用。

以下示例展示了如何将多个 std::function 对象存储在容器中并调用它们：

```cpp
#include <iostream>
#include <vector>
#include <functional>

// A simple set of operations

int add(int x, int y) { return x + y; }

int subtract(int x, int y) { return x - y; }

int multiply(int x, int y) { return x * y; }

int main() {

// Define a vector of std::function objects
std::vector<std::function<int(int, int)>> operations;
// Store different operations in the container
operations.push_back(add);
operations.push_back(subtract);
operations.push_back(multiply);
// Execute all the stored operations with the same arguments
for (const auto& operation : operations) {
    std::cout << "Result: " << operation(10, 5) << std::endl;
}
return 0;
}
```

在上述程序中，我们定义了三个函数并将它们存储在 std::vector<std::function> 中。然后遍历容器并用相同的参数调用每个函数，从而展示了如何使用 std::function 创建可调用对象的集合，这些对象可以根据情况动态调用。

### 带有成员函数的 'std::function'

除了处理自由函数、lambda 表达式和仿函数外，std::function 还可以存储类的成员函数。存储成员函数时，需要同时传递对象实例和成员函数指针。

以下是使用 std::function 处理成员函数的示例程序：

```cpp
#include <iostream>
#include <functional>

class Calculator {
public:
    int add(int x, int y) const {
        return x + y;
    }
    int multiply(int x, int y) const {
        return x * y;
    }
};

int main() {
    Calculator calc;
    // Store a member function in a std::function
    std::function<int(Calculator&, int, int)> operation;
    // Store and call the add member function
    operation = &Calculator::add;
    std::cout << "Addition: " << operation(calc, 3, 4) << std::endl; // Outputs: Addition: 7
    // Store and call the multiply member function
    operation = &Calculator::multiply;
    std::cout << "Multiplication: " << operation(calc, 3, 4) << std::endl; // Outputs: Multiplication: 12
    return 0;
}
```

在上述示例脚本中，我们将 Calculator 类的成员函数 add 和 multiply 存储在 std::function 中。调用成员函数时，将对象 calc 传递给 std::function。这种技术允许你动态存储和调用成员函数，进一步增强了 std::function 的灵活性。无论你使用的是 lambda 表达式、常规函数、仿函数还是成员函数，std::function 都为处理所有类型的可调用对象提供了统一的接口。

## 总结

总的来说，目标是使 C++23 中的函数更加动态和灵活。本章开头，我们探讨了如何利用参数包来转换函数，使其能够轻松处理参数数量不固定的函数。示例演示了如何将可变参数模板与完美转发相结合，为各种数据类型和数量构建适应性强的 API。接下来，我们将注意力转向 lambda 表达式，首次了解了变形 lambda 表达式。这些 lambda 表达式可以动态处理不同类型的参数，进一步提高了匿名函数的灵活性。示例表明，lambda 表达式对于动态操作非常有用，因为它们是可以处理不同类型参数的可调用对象。

本章最后探讨了高级函数重载，演示了如何将此技术扩展以处理歧义和消歧等棘手情况。展示了使用类型特征和其他技术进行重载解析，为开发动态、类型安全的解决方案铺平了道路。它还通过详细介绍 std::function 和可调用对象，演示了如何构建能够在运行时传递、存储和调用函数的动态、灵活系统。本章涵盖了使用函数的方方面面，使你具备编写能够即时更改和适应的代码的技能。

## 第 3 章：驾驭低级 I/O 操作

### 概述

本章重点介绍掌握低级 I/O 操作。所涵盖的主题将使你能够精确控制程序如何与文件和数据流交互。我们首先介绍文件描述符，它是低级 I/O 的基本构建块。你将学习如何精确管理和操作文件描述符，从而能够以比高级抽象更深层次的方式与文件系统和资源交互。

接下来，我们将探讨直接文件操作，它超越了传统的文件 I/O。本节描述了如何绕过标准缓冲机制并直接访问数据，从而提高性能并对文件操作进行精细控制。接下来，我们将优化低级 I/O 流。你将学习如何简化数据传输过程，使 I/O 操作运行得更快、更高效。

最后，我们将介绍自定义流缓冲区和微调 I/O 流的高级技术。本章结束时，你将了解如何高效管理低级 I/O 操作，从而完全控制文件和流的处理。

### 精确掌控文件描述符

文件描述符是表示打开的文件、套接字或管道的小整数。在低级 I/O 操作中，文件描述符是 UNIX 类系统中管理输入和输出的关键组件。C++23 虽然主要是高级语言，但能与文件描述符等系统级资源无缝集成，使你能够以更直接、更受控的方式与操作系统的 I/O 子系统交互。文件描述符让你对如何从这些资源读取或写入数据进行精细控制，从而支持非阻塞操作、资源监控，并在对性能敏感的应用中更高效地处理 I/O。我们将探讨一些掌握文件描述符的高级技术。

### 打开和管理文件描述符

使用文件描述符时的核心操作之一是打开文件。虽然 C++ 流使用 std::ifstream 和 std::ofstream 等抽象来处理文件输入和输出，但文件描述符提供了一种使用 open() 和 close() 等系统调用更直接地与文件交互的方式。<fcntl.h> 中的 open() 函数用于打开文件并返回一个文件描述符，该描述符是一个整数，用作执行文件读写操作的句柄。

以下是 C++ 中打开和管理文件描述符的实际演示：

```cpp
#include <iostream>
#include <fcntl.h>
#include <unistd.h>

int main() {
    // Open a file with read-only permissions

    int fd = open("example.txt", O_RDONLY);

    // Check if the file descriptor is valid

    if (fd == -1) {
        std::cerr << "Failed to open file" << std::endl;

        return 1;
    }

    std::cout << "File opened with file descriptor: " << fd << std::endl;

    // Perform operations with the file descriptor (e.g., reading, writing)

    // Close the file descriptor
    if (close(fd) == -1) {
        std::cerr << "Failed to close file descriptor" << std::endl;
        return 1;
    }

    std::cout << "File descriptor closed successfully" << std::endl;

    return 0;
}
```

在上述脚本中，open() 函数以只读模式打开文件 example.txt 并返回一个文件描述符。如果文件成功打开，则打印文件描述符，随后使用 close() 函数将其关闭以释放关联的系统资源。

使用文件描述符时，确保正确管理它们至关重要——必须关闭文件以避免资源泄漏，未能关闭文件描述符可能导致内存或资源耗尽，尤其是在打开大量文件或连接的应用程序中。

### 控制文件访问和非阻塞操作

