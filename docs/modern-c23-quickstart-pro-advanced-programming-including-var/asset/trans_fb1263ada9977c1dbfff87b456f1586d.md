

int main() {
    std::cout << std::boolalpha << all_true(true, true, true) << std::endl; // Outputs true

    std::cout << std::boolalpha << all_true(true, false, true) << std::endl; // Outputs false

    return 0;
}

在这种情况下，(args && ...) 对参数包中的所有元素应用逻辑与操作。如果所有参数都是，结果将会是；否则，它将会是。此模式在对可变大小数据集执行逻辑归约时很有用。

## 消除样板代码

折叠表达式的一大显著优势在于它们允许你消除样板代码。在传统的可变参数模板编程中，处理参数包通常需要编写重复的递归代码来逐个处理每个参数。这很快就会变得笨拙，尤其是在处理复杂操作时。折叠表达式通过将整个参数包折叠为单一的优雅操作来简化这一过程。

为了说明这一点，请考虑这种情况：你需要对值列表中的每个元素应用一个操作，例如递增或修改。没有折叠表达式，你将不得不递归地将操作应用于每个元素，从而导致难以管理的样板代码。

以下是一个在参数包中递增每个元素的示例：

```
#include

// Variadic template function to increment all arguments by 1 using fold expression
template <typename... Args>

auto increment_all(Args... args) {

    return ((args + 1) + ...); // Fold expression to increment each argument

}

int main() {

    std::cout << increment_all(1, 2, 3) << std::endl; // Outputs 9 (2 + 3 + 4)

    return 0;

}
```

在这里，((args + 1) + ...) 在求和结果之前将每个参数递增 1。这展示了折叠表达式如何将多个操作折叠为一行，消除了对手动递归或复杂循环的需求。通过以这种方式链式操作，你可以在保持功能的同时简化代码。

在 C++23 中，折叠表达式也能与高级函数式模式无缝协作。例如，如果你正在使用高阶函数或 lambda 表达式，可以轻松地将折叠表达式与这些函数式工具结合，以对参数包执行复杂操作。

为此，我们将通过使用 lambda 在求和之前将每个元素乘以一个因子来扩展之前的示例：

```
#include

// Variadic template function using fold expressions and lambdas

template <typename... Args>

auto multiply_and_sum(int factor, Args... args) {
    return ((args * factor) + ...); // Multiply each argument by factor and sum
}

int main() {
    std::cout << multiply_and_sum(2, 1, 2, 3) << std::endl; // Outputs 12
// (((1*2) + (2*2) + (3*2)))
    return 0;
}
```

在上面的示例脚本中，lambda 在使用折叠表达式求和之前将每个参数乘以一个因子。这种方法展示了折叠表达式如何与更高级的函数式模式结合，使你能够以简洁高效的方式将自定义逻辑应用于参数包。

## 精通 ‘std::tuple’ 和 ‘std::variant’

异构数据是指需要一起处理的不同类型的数据元素。例如，在实际应用中，你可能有一组整数、浮点数、字符串和自定义对象的组合，这些必须以类型安全且高效的方式处理。C++23 中的两种多功能工具，即 std::tuple 和 std::variant，为管理这种异构数据提供了一种优雅的方式。虽然 std::tuple 允许你将不同类型的元素分组到单个容器中，但 std::variant 提供了使用类型安全联合体的能力，可以存储几种不同类型中的一种。

## 使用 std::tuple 管理异构数据

元组是固定大小的元素集合，其中每个元素可以是不同的类型。这使得元组非常适合需要将不一定共享相同类型但仍需作为单个单元处理的数据进行分组的场景。

请考虑以下示例，我们在其中使用 std::tuple 将不同类型的数据分组在一起：

```
#include

#include

#include

int main() {

    // Creating a tuple with different types

    std::tuple<int, double, std::string> data(42, 3.14, "Hello");

    // Accessing elements using std::get

    std::cout << std::get<0>(data) << std::endl; // Outputs 42

    std::cout << std::get<1>(data) << std::endl; // Outputs 3.14

    std::cout << std::get<2>(data) << std::endl; // Outputs "Hello"

    return 0;

}
```

在这个程序中，我们创建了一个存储整数、双精度浮点数和字符串的元组。std::get 函数允许我们按索引访问元组的元素，并且元组会自动确保类型安全——如果你尝试在特定索引处访问错误的类型，程序将无法编译。

## 操作和解包元组

虽然使用 std::get 访问单个元素很有用，但当你需要操作或解包元组时，元组会变得更加强大。假设我们想要一次处理元组的所有元素，而无需手动指定索引。在 C++23 中，我们可以使用结构化绑定和模板元编程来动态解包元组。

以下是一个使用结构化绑定解包元组元素的示例程序：

```
#include
#include
#include

int main() {

std::tuple<int, double, std::string> data(42, 3.14, "Hello");

// Unpacking the tuple using structured bindings

auto [integer, floating, text] = data;

std::cout << integer << std::endl; // Outputs 42

std::cout << floating << std::endl; // Outputs 3.14

std::cout << text << std::endl; // Outputs "Hello"

return 0;
}
```

在这种情况下，auto [integer, floating, text] 允许我们将元组的元素提取到单独的变量中，从而简化了处理异构数据的过程。

除了简单的访问之外，我们还可以使用 std::apply 对元组元素应用转换。当你想要将元组的内容传递给函数或批量处理元组元素时，这很有用。

以下是如何对元组的所有元素应用转换：

```
#include

#include

#include

// Function to print all elements of the tuple
void print(int i, double d, const std::string& s) {
    std::cout << i << ", " << d << ", " << s << std::endl;
}

int main() {
    std::tuple<int, double, std::string> data(42, 3.14, "Hello");

    // Applying the function to the tuple elements
    std::apply(print, data); // Outputs: 42, 3.14, Hello

    return 0;
}
```

在上面的示例脚本中，std::apply 自动解包元组的元素，并将它们作为参数传递给 print 函数。这种技术消除了手动解包的需求，并为你提供了一种将元组数据无缝集成到现有函数中的方法。

## 用于类型安全联合体的 'std::variant'

虽然 std::tuple 非常适合存储固定数量的不同类型元素，但有时你需要一个可以容纳几种可能类型中的一种（但不能同时容纳所有类型）的容器。这时 std::variant 就派上用场了。

std::variant 是一种类型安全的联合体，允许你存储几种类型中的一种，并确保只能访问活动类型。当你有一个变量可能采用几种不同类型之一，并且需要分别处理这些情况时，这很有用。

以下是使用示例程序：

```
#include

#include

#include

int main() {

// Creating a variant that can hold either an int, a double, or a string

std::variant<double, std::string> value;

// Assign an integer value
value = 42;
std::cout << std::get(value) << std::endl; // Outputs 42
// Change to a string
value = "Hello";
std::cout << std::get(value) << std::endl; // Outputs "Hello"
return 0;
}
```

在这个程序中，value 是一个可以容纳 double 或 string 的 std::variant。在任何时刻，这些类型中只有一种可以存储在 variant 中。std::get 函数允许我们访问活动值，如果我们尝试访问错误的类型，它会抛出运行时错误。

## 转换和访问 'std::variant' 值

虽然 std::get 允许你检索 variant 中存储的值，但当你需要以统一方式处理不同类型时，它并不总是实用。

