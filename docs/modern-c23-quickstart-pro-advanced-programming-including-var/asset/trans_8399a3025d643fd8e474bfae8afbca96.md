

#include <iostream>

template<typename T>
constexpr bool is_numeric = std::is_arithmetic_v<T>;

template<typename... Args>
auto sum_numeric(Args&... args) {
    return (0 + ... + (is_numeric<Args> ? args : 0)); // Fold expression with conditional
}

int main() {
    std::cout << sum_numeric(1, 2.5, "Hello", 42, 'A') << std::endl; // Outputs: 45.5
    return 0;
}

在此程序中，我们使用 `std::is_arithmetic` 检查参数是否为数值。如果是，则将其包含在求和中；否则，我们将其忽略。折叠表达式 `(0 + ... + (is_numeric ? args : 0))` 遍历参数包中的每个元素，将数值相加，同时忽略非数值。

这展示了如何将参数包与类型特征和条件逻辑相结合，在单个函数签名中操作和组合多种类型。你可以根据参数的类型应用不同的操作，使你的函数既灵活又强大。

## 摘要

总之，本章让你深入了解了可变参数模板的强大功能和实际用途。本章从可变参数模板简介开始，重点介绍了其灵活的参数处理方式。演示了递归模板实例化如何简化针对多样且动态数据的代码，突显了其强大之处。接下来，你学习了折叠表达式如何减少样板代码，并在折叠参数列表时使手动递归成为不必要。

接下来，本章介绍了 `std::tuple` 和 `std::variant` 作为管理异构数据的多功能类型。通过示例，你了解到 `std::tuple` 如何将不同类型的数据分组，从而实现轻松的访问、操作和转换，而 `std::variant` 则提供了类型安全的联合体，用于一次管理多种可能类型中的一种。最后讨论了参数包，并演示了其允许灵活函数签名的能力。还展示了如何使用通用引用和完美转发，以便你理解如何在保持原始类型和值类别完整的同时组合和转发多种类型。总的来说，本章教你了解高效处理多样且变化数据所需的关于高级 C++23 概念的所有内容。

## 第 2 章：变形函数和 Lambda

## 概览

本章的主要重点是 C++23 函数和 Lambda 的变形与适应，以应对不同类型的动态情况。首先，我们将探讨参数包如何通过使函数能够处理无限数量的参数来增强代码的灵活性和可重用性。之后，我们将介绍 Lambda 及其在 C++23 中如何动态处理作为变量传递的参数。接下来是对变形 Lambda 的解释，它将教你如何动态修改 Lambda 以处理各种数据类型和数量。

之后，我们将深入探讨更高级的函数重载方法，向你展示如何通过创建能够处理不同参数和场景的重载函数来对你的代码进行巧妙修改。最后，我们将深入探讨 `std::function` 和可调用对象，它们允许你动态存储、管理和调用函数。到本章结束时，你将知道如何编写能够处理多种参数类型的动态、可适应函数，使你的代码更加强大。

## 使用参数包变形函数

当函数被“变形”时，它在运行时会变得更加动态和可适应，能够处理各种类型和数量的输入。这一理念与之前提到的参数包提供的灵活性密切相关，参数包使函数能够接受任意数量的参数。借助 C++23，得益于模板元编程、完美转发和参数包的进步，函数变形变得更加强大和流畅。这些工具使我们能够构建高度可重用和灵活的 API，能够响应动态输入，而无需为同一函数编写多个重载版本。

## 使用参数包动态变形函数

以下是一个简单示例，演示了如何使用参数包动态变形函数。该函数将打印传递参数的值：

```cpp
#include <iostream>

template<typename... Args>
void print_args(Args... args) {
  (std::cout << ... << args) << std::endl; // Fold expression to print all arguments
}

int main() {
  print_args(1, 2.5, "Hello", 'A'); // Outputs: 1 2.5 Hello A
  return 0;
}
```

在上面的示例脚本中，print_args 函数使用参数包接受任意数量的参数。通过使用折叠表达式 `(std::cout << ... << args)`，它将输出流运算符 `<<` 应用于参数包中的所有参数，并按顺序打印它们。该函数在运行时动态调整，以处理不同数量和类型的参数。

我们在这里所做的是创建一个可变形函数，它根据输入参数改变其行为。这种技术使我们能够避免为同一函数编写多个重载版本来处理不同数量的参数，从而使代码更加简洁和可重用。

## 创建可重用且灵活的 API

参数包的真正威力在于其使 API 高度灵活的能力。通过将参数包与模板元编程和完美转发相结合，我们可以构建在保持类型安全和效率的同时动态调整行为的函数。

我们将在之前的示例基础上，创建一个更灵活的函数，以更有意义的方式处理每个参数。例如，我们可能需要一个函数，它打印每个参数，然后计算传递给它的所有数值的总和：

```cpp
#include <iostream>

template<typename T>
void process_arg(T arg) {
    std::cout << "Processing: " << arg << std::endl;
}
```

```cpp
#include <iostream>

template<typename... Args>
auto process_args(Args... args) {
    (process_arg(args), ...); // Fold expression to process each argument
    return (0 + ... + (std::is_arithmetic_v<Args> ? args : 0)); // Sum numeric values
}

int main() {
    auto sum = process_args(1, 2.5, "Hello", 42, 'A');
    std::cout << "Sum of numeric values: " << sum << std::endl; // Outputs: Sum of numeric values: 45.5
    return 0;
}
```

在上面的示例脚本中，process_args 函数接受任意数量的参数，使用 process_arg 函数（它只是打印参数）处理每个参数，然后计算所有数值的总和。我们使用类型特征库中的 `std::is_arithmetic` 来检查每个参数是否为数值。如果是，则将该值添加到总和中；否则，将其忽略。该函数高度可重用，因为它可以处理任何参数类型组合。代码不关心输入是否包含字符串、整数或其他类型；它会自动调整以处理每个参数并求和数值。这是可变形函数的一个明确示例：它会根据传递的参数类型动态改变其行为。

## 使用参数包的完美转发

为了进一步增强变形函数的灵活性和效率，我们可以引入完美转发。通过它，我们确保参数按原样转发到目标函数，而无需进行不必要的副本。在处理昂贵的复制对象（例如大型容器或自定义对象）时，这一点尤其重要。

为此，我们将修改 process_args 函数以支持完美转发：

```cpp
#include <utility> // For std::forward
#include <iostream>

// Function to process individual arguments with perfect forwarding

template<typename T>
void process_arg(T&& arg) {
    std::cout << "Processing: " << std::forward<T>(arg) << std::endl;
}

// Variadic template function with perfect forwarding

template<typename... Args>
auto process_args(Args&&... args) {
    (process_arg(std::forward<Args>(args)), ...); // Forward each argument to process_arg
    return (0 + ... + (std::is_arithmetic_v<Args> ? args : 0)); // Sum numeric values
}

int main() {

