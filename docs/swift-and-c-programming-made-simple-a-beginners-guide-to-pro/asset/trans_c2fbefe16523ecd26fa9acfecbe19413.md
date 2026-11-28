
下面是一个使用标准异常演示异常处理的示例：

```cpp
#include <iostream>
#include <stdexcept>

int divide(int a, int b) {
    if (b == 0) {
        throw std::runtime_error("Division by zero!");
    }

    return a / b;
}

int main() {
    try {
        int result = divide(10, 0);
        std::cout << "Result: " << result << std::endl;
    } catch (const std::exception& ex) {
        std::cout << "Exception caught: " << ex.what() << std::endl;
    }

    return 0;
}
```

在这个示例中，`divide()` 函数用于除两个数字。如果除数（`b`）为零，则会抛出 `std::runtime_error` 异常。在 `main()` 函数中，我们使用 `try` 块来捕获 `std::exception` 类型或其派生类的任何异常。捕获的异常随后在 `catch` 块中处理，我们使用 `what()` 方法打印错误消息。

## 创建自定义异常

除了使用标准异常外，我们还可以通过从 `std::exception` 或其派生类派生来创建自己的自定义异常类。自定义异常允许我们表示应用程序特定的错误，并提供关于异常情况的更多信息。

下面是一个演示自定义异常创建和用法的示例：

```cpp
#include <iostream>
#include <stdexcept>

class MyException : public std::exception {
public:
    const char* what() const noexcept override {
        return "Custom Exception: Something went wrong!";
    }
};

void process() {
    throw MyException();
}

int main() {
    try {
        process();
    } catch (const std::exception& ex) {
        std::cout << "Exception caught: " << ex.what() << std::endl;
    }

    return 0;
}
```

在这个示例中，我们定义了一个从 `std::exception` 派生的自定义异常类 `MyException`。我们重写 `what()` 方法以提供自定义错误消息。`process()` 函数抛出 `MyException` 的一个实例。在 `main()` 函数中，我们捕获 `std::exception` 类型或其派生类的任何异常并相应地处理它们。

## 异常处理最佳实践

在使用 C++ 进行异常处理时，请牢记以下一些最佳实践：

- 捕获特定异常：捕获特定类型的异常以便适当处理。这允许有针对性的错误处理，并更好地控制程序流程。
- 按引用捕获异常：按引用捕获异常（`const std::exception&`）以确保对象被正确销毁并避免对象切片。
- 在适当级别处理异常：在程序能够有效从错误中恢复或采取必要措施的级别处理异常。避免在程序中过早或过晚地捕获异常。
- 谨慎使用异常规范：异常规范（`throw()` 或 `noexcept`）限制函数可以抛出的异常类型。然而，在现代 C++ 中通常不鼓励使用它们，因为它们可能会干扰灵活性和错误报告。
- 清理资源：当发生异常时，请确保清理任何已获取的资源（例如，内存、文件句柄）以避免资源泄漏。

## 结论

异常处理是 C++ 中的一种强大机制，允许我们在程序执行期间处理并从意外情况或错误中恢复。通过使用 `try`、`catch` 和 `throw` 语句，我们可以创建健壮且容错的程序。

在本章中，我们探讨了异常处理的基础知识，包括抛出异常、捕获异常和处理标准异常。我们还学习了如何创建自定义异常以表示应用程序特定的错误。通过遵循最佳实践，我们可以有效地处理异常并构建更可靠的软件。

## 第 14 章：模板和标准模板库 (STL)

模板和标准模板库（STL）是 C++ 的强大功能，它们增强了代码可重用性，并提供了一组有用的数据结构和算法。在本章中，我们将探讨模板和 STL，并学习如何在程序中利用它们。

## 模板

C++ 中的模板允许泛型编程，我们可以编写适用于不同数据类型的代码，而无需为每种类型重复代码。模板提供了一种定义可以对多种类型（称为模板参数）进行操作的类或函数的方法。

### 函数模板

函数模板允许我们创建可以对不同类型进行操作的泛型函数。函数模板的语法包括 `template` 关键字，后跟尖括号（`< >`）中的模板参数。下面是一个示例：

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
```

在这个示例中，我们定义了一个函数模板 `add()`，它接受两个类型为 `T` 的参数并返回它们的和。`T` 是函数调用时将使用的实际类型的占位符。

我们可以使用不同类型调用 `add()` 函数模板，编译器会为每种类型生成相应的代码：

```cpp
int result1 = add(3, 4);  // Calling add() with int arguments
double result2 = add(2.5, 1.5); // Calling add() with double arguments
```

## 类模板

类模板允许我们创建可以处理不同类型的泛型类。类模板的语法与普通类类似，模板参数指定在尖括号（'<>'）中。下面是一个示例：

```cpp
template <typename T>
class Stack {
private:
    std::vector<T> elements;

public:
    void push(const T& value) {
        elements.push_back(value);
    }

    void pop() {
        elements.pop_back();
    }

    T top() const {
        return elements.back();
    }

    bool empty() const {
        return elements.empty();
    }
};
```

在这个示例中，我们定义了一个表示栈数据结构的类模板 `Stack`。栈的元素存储在 `std::vector` 容器中，它是 STL 的一部分。

我们可以为不同类型创建 `Stack` 类模板的实例：

```cpp
Stack<int> intStack; // Stack of integers
Stack<double> doubleStack; // Stack of doubles

intStack.push(42);
doubleStack.push(3.14);
```

## 模板特化

模板特化允许我们为特定类型提供专门的实现。它使我们能够为特定情况自定义模板的行为。下面是 `add()` 函数模板的模板特化示例：

```cpp
template <>
std::string add(std::string a, std::string b) {
    return a + " " + b;
}
```

在这个示例中，我们为 `std::string` 类型特化了 `add()` 函数模板。特化版本在两个字符串之间用空格连接它们。

## 标准模板库 (STL)

标准模板库（STL）是 C++ 提供的泛型数据结构和算法库。它提供了一组容器、迭代器、算法和函数对象，使编写高效且可重用的代码更加容易。

### 容器

STL 提供了存储元素集合的各种容器类。一些常用的容器包括：

- `std::vector`：一种动态数组，在添加元素时会自动增长。
- `std::list`：一个双向链表。
- `std::deque`：一个双端队列。
- `std::set`：一个按排序顺序存储唯一元素的容器。
- `std::map`：一个存储键值对的关联容器。

### 迭代器

迭代器提供了一种遍历容器元素的方法。它们充当广义指针，允许我们顺序访问元素。STL 提供了不同类型的迭代器，包括：

- `std::begin()` 和 `std::end()`：返回指向容器起始位置和末尾位置之后的迭代器。
- `std::advance()`：将迭代器移动指定的位置数。
- `std::next()`：返回给定迭代器之后的迭代器。
- `std::prev()`：返回给定迭代器之前的迭代器。

### 算法

STL 提供了大量作用于容器的算法。这些算法执行各种操作，
