

## 向文件写入

在此示例中，我们创建一个名为 `outputFile` 的 `ofstream` 对象，并使用 `open()` 方法打开名为 "example.txt" 的文件以进行写入。执行文件操作后，我们使用 `close()` 方法关闭文件。

```cpp
#include <fstream>

int main() {
    std::ofstream outputFile;
    outputFile.open("example.txt"); // Open a file for writing

    outputFile << "Hello, World!" << std::endl; // Write data to the file

    outputFile.close(); // Close the file

    return 0;
}
```

在此示例中，我们打开文件 "example.txt" 以进行写入，并使用 `<<` 运算符将字符串 "Hello, World!" 写入文件。`std::endl` 操作符用于在文本后插入换行符。最后，我们使用 `close()` 方法关闭文件。

## 从文件读取

要从文件读取数据，我们使用输入文件流（`ifstream`）和提取运算符（`>>`）从文件中读取数据。示例如下：

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::ifstream inputFile;
    inputFile.open("example.txt"); // Open a file for reading

    std::string line;
    while (std::getline(inputFile, line)) { // Read data from the file line by line
        std::cout << line << std::endl; // Print the read data
    }

    inputFile.close(); // Close the file

    return 0;
}
```

在此示例中，我们使用 `open()` 方法打开文件 "example.txt" 以进行读取。我们使用 `std::getline()` 逐行从文件读取数据，该函数从文件读取一行并将其存储在 `line` 变量中。然后我们使用 `std::cout` 打印读取的数据。最后，我们使用 `close()` 方法关闭文件。

## 错误处理

使用文件时，处理潜在错误至关重要。我们可以检查文件流的状态以确保文件操作成功。示例如下：

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
  std::ifstream inputFile;
  inputFile.open("example.txt"); // Open a file for reading

  if (inputFile.is_open()) {
    std::string line;
    while (std::getline(inputFile, line)) { // Read data from the file line by line
      std::cout << line << std::endl; // Print the read data
    }

    inputFile.close(); // Close the file
  } else {
    std::cout << "Failed to open the file." << std::endl;
  }

  return 0;
}
```

在此示例中，我们使用 `is_open()` 方法检查文件是否成功打开。如果文件已打开，我们继续读取和打印数据。否则，我们显示一条错误消息。

## 文件模式

打开文件时，我们可以根据要求指定不同的文件模式。常见的文件模式包括：

- `std::ios::in`: 以读取方式打开文件。
- `std::ios::out`: 以写入方式打开文件。
- `std::ios::app`: 将数据追加到现有文件末尾。
- `std::ios::binary`: 以二进制模式打开文件。
- `std::ios::ate`: 将文件指针的初始位置设置为文件末尾。

文件模式可以使用二进制 OR 运算符（'|'）组合。示例如下：

```cpp
#include <fstream>

int main() {
    std::ofstream outputFile;
    outputFile.open("example.txt", std::ios::out | std::ios::app); // Open a file for writing and append data to it

    // File operations

    outputFile.close(); // Close the file

    return 0;
}
```

在此示例中，我们打开文件 "example.txt" 以进行写入，并使用 `std::ios::out | std::ios::app` 文件模式向其中追加数据。

## 文件指针

文件指针在读取或写入操作期间跟踪文件中的当前位置。当前位置决定下一次操作将在哪里进行。文件指针可以使用 `seekg()` 和 `seekp()` 方法进行调整。示例如下：

```cpp
#include <fstream>

int main() {
    std::fstream file;
    file.open("example.txt", std::ios::in | std::ios::out); // Open a file for reading and writing

    file.seekg(0, std::ios::end); // Move the get pointer to the end of the file

    // File operations

    file.close(); // Close the file

    return 0;
}
```

在此示例中，我们打开文件 "example.txt" 以同时进行读取和写入。我们使用 `seekg()` 方法和 `std::ios::end` 参数将获取指针移动到文件末尾。

## 结论

在本章中，我们探讨了 C++ 中的文件处理。我们学习了如何打开和关闭文件、向文件写入数据以及从文件读取数据。我们看到了从文件写入和读取文本、处理错误以及使用不同文件模式的示例。此外，我们还讨论了文件指针及其在文件操作中的作用。

文件处理对于需要数据持久性或与外部数据源交互的各种应用程序至关重要。

理解文件处理使我们能够有效地处理文件并操作其中存储的数据。

## 第 13 章：异常处理

异常处理是 C++ 中一种强大的机制，允许我们处理并从程序执行期间发生的意外情况或错误中恢复。它提供了一种结构化的方式来捕获和处理异常，确保程序不会突然终止。

## 异常处理简介

在 C++ 中，异常是表示异常情况（例如运行时错误或意外事件）的对象或值。当发生异常情况时，可以使用 `throw` 语句将其“抛出”。`throw` 语句将控制权转移到可以处理异常的异常处理程序。

处理异常的过程涉及三个关键组件：

- 1. 抛出异常：当发生异常情况时，我们使用 `throw` 语句抛出异常。
- 2. 捕获异常：我们定义异常处理程序来捕获和处理特定类型的异常。这是通过使用 `try` 和 `catch` 块完成的。
- 3. 处理异常：在 `catch` 块中，我们指定捕获特定类型异常时要采取的操作。这使我们能够优雅地从错误中恢复或采取适当措施。

## 异常处理语法

C++ 中异常处理的语法涉及使用 `try`、`catch` 和 `throw` 语句：

```cpp
try {
    // Code that might throw an exception
} catch (ExceptionType1 ex1) {
    // Handler for ExceptionType1
} catch (ExceptionType2 ex2) {
    // Handler for ExceptionType2
} catch (...) {
    // Handler for any other exception
}
```

在此语法中：

- `try` 块包含可能抛出异常的代码。
- `catch` 块指定特定类型异常的处理程序。异常类型在括号内指定。
- 最后一个 `catch` 块中的 `...` 表示任何其他未明确捕获的异常类型。

当在 `try` 块中抛出异常时，程序流将根据抛出的异常类型转移到相应的 `catch` 块。

## 处理标准异常

C++ 提供了一组表示常见异常类型的标准异常类。这些类定义在 `<stdexcept>` 头文件中。以下是一些常用的标准异常类：

- `std::exception`: 所有标准异常的基类。它提供一个 `what()` 方法，用于返回描述性错误消息。
- `std::runtime_error`: 表示运行时发生的错误，例如逻辑错误或资源失败。
- `std::logic_error`: 表示由于代码中的逻辑错误而发生的错误，例如无效参数或函数使用不当。
- `std::out_of_range`: 表示访问超出有效范围的元素时发生的错误，例如索引越界。

