# 现代 C++23 快速启动高级指南：高级编程包括可变参数模板、lambda、异步 IO、多线程和线程同步






## 前言

使用《现代 C++23 快速启动专业版》学习 C++23 的最新特性，这是一本适合希望扩展知识和技能的资深开发者的完美图书。本书采用实践导向的方法，通过解决 C++ 中复杂编程挑战的真实示例和场景，实现快速学习。本书首先展示可变参数模板的强大功能及其如何用于动态函数签名。在熟悉用于参数处理的折叠表达式后，您将探索 std::tuple 和 std::variant 以处理异构数据。随后，本书介绍使用参数包和变形 Lambda 表达式的高级函数变形，以及动态编程技术。它还教授使用 future、promise 和 可调用对象 进行复杂函数重载和高级线程编排。

接下来，我们将介绍一些低级 IO 操作，例如控制 IO 流、高效处理文件描述符以及直接操作文件。随后，您将学习如何使用 shared、unique 和 weak 指针优化内存管理，以及如何使用自定义分配器和缓存感知编程来设计内存性能。您将学习高级同步，包括原子操作、互斥锁、锁和线程池，以及用于峰值性能的无锁数据结构。此外，本书还涵盖最佳整数和浮点运算、任意精度算术、使用定点算术进行精确舍入，以及使用数学常数集成进行高性能计算。

在本书中，您将学习如何：

- 使用 C++23 可变参数模板创建动态函数签名。
- 使用折叠表达式简化复杂的函数操作和参数处理。
- 在高性能应用程序中使用 std::tuple 和 std::variant 管理异构数据。
- 使用参数包和完美转发创建灵活的函数签名。
- 使用变形 Lambda 表达式实现灵活的参数模式。
- 掌握文件操作和流管理，以创建高效的低级 IO 系统。
- 使用 unique、shared 和 weak 指针自定义内存管理以控制资源。
- 使用互斥锁、锁和线程池增强并行处理。
- 创建无锁数据结构以减少并发系统中的锁定开销。
- 使用数学常数和精确舍入来改进数值计算。

## 前提条件

这本实用书籍非常适合希望最大限度地利用 C++23 优势的高级 C++ 用户。了解 C++11 及以上版本有助于充分利用本书。

## 代码使用

您是否需要一些有用的代码示例来协助您的编程和文档工作？无需再找！我们的书提供了丰富的补充材料，包括代码示例和练习。

本书不仅旨在帮助您完成工作，而且我们还允许您在程序和文档中使用示例代码。但是，请注意，如果您要复制大部分代码，我们要求您联系我们获取许可。

但请放心，在程序中使用本书中的几段代码，或通过引用本书和引用示例代码来回答问题，均无需许可。但如果您选择署名，署名通常包括标题、作者、出版商和 ISBN。例如，“Modern C++ QuickStart Pro by Jarek Thalor”。

如果您不确定您打算使用的代码示例是否属于合理使用或上述许可范围，请随时通过以下方式联系我们：

我们很乐意提供帮助并澄清任何疑虑。

## 序言

几年前，当我最初接触 C++ 时，我对其能够如此精确地塑造复杂系统感到惊叹。在我的探索过程中，我发现 C++ 显然不是普通的编程语言。它是开发强大、高性能应用程序的工具。通过使用语言发展过程中引入的新功能，我能够提高控制力和灵活性。现代编程需要强大的性能和效率，而 C++23 标志着该时代的开始。本书捕捉了这一需求。要将您的 C++ 技能提升到新水平，《现代 C++23 快速启动专业版》是必备之书。本书不仅仅关于概念。它是关于创建和拆解真实世界示例。您将发现可以立即应用到自己工作中的技术。我决心全身心投入学习该语言的最新功能，并暂时避免理论上的偏题。

我们将从 C++ 最迷人的功能之一：可变参数模板开始。如果您曾经为在函数中管理动态、未知数量的参数而苦恼，可变参数模板就是答案。接下来，我们将探讨折叠表达式，这是一种简化可变参数操作的优雅方式。这种方法消除了样板代码的需求，让您能够专注于逻辑。我将在前几章中演示如何将这些想法结合到高度适应性和可重用的函数中。

在 C++23 中，使用类型将是一场全新的游戏。在管理和操作不同数据类型方面，std::tuple 和 std::variant 将成为您的新朋友。这些功能将使您能够在保持类型安全的同时，使代码既可读又高性能，无论您是在处理数据库、处理数据流还是管理复杂系统。最后，我们将介绍复杂的数值运算，例如具有可控精度的任意精度和定点算术。在科学计算、实时系统和金融等领域，即使是微小的舍入错误也可能导致重大问题，因此这些想法对于取得成功至关重要。

本书远非仅提供浅显的解释，而是深入探讨。我将教您如何突破 C++23 中可能的边界。我们将从理解概念进步到掌握语言的最先进功能。您还将发现低级 I/O 的迷人世界。直接文件操作和 IO 流将在硬件控制方面推动 C++ 对开发者所能做的事情的边界。这些部分将改变人们对待性能关键型应用程序的方式，在这些应用程序中，高效的 IO 意味着成功与失败的区别。

本书还涵盖内存管理。我见过无数项目因内存泄漏、使用效率低下或资源管理不善而失败。这些问题可以避免。我演示了共享指针、弱指针和独占指针的用法，还介绍了自定义分配器和缓存感知编程。您将更好地了解如何分配和管理资源，同时学习构建性能优于传统方法的内存系统。最后，我们必须讨论多线程；否则，对现代 C++ 的任何研究都将不完整。我将演示如何轻松生成和同步线程，使用互斥锁和锁来避免死锁，并使用线程池优化并行执行。我特别兴奋地向您展示如何使用无锁数据结构来避免在高度并发环境中锁定的开销。最后，我们将探讨高级数值运算，包括任意精度算术和定点算术，后者提供更精确的控制。这些想法在科学计算、实时系统和金融领域至关重要，因为即使是小小的舍入错误也可能产生重大影响。

本书的目的绝非仅仅浅尝辄止。帮助您变得足够熟练以探索 C++23 的极限，是本书的主要目标。

![](img/e0588debbc6effe659bb1966efec1114_8_0.png)

## 索引

## 后记



## Chapter 1: C++23 中可变参数特性的潜力

### 概览

在本章中，我们将探讨 C++23 中可变参数特性的巨大潜力，具体了解它们如何使你的代码能够以动态且高效的方式处理不同数量的数据。首先，我们将了解可变参数模板，这是一种让代码更加通用的好方法，因为它们允许函数和类接受多个参数。当你学习如何编写能够处理可变数据类型和大小的高度适应性函数时，你的编程效率将得到提升。

一种简化对参数包操作的特性是折叠表达式，我们将在下一部分探讨它。通过学习如何使用折叠表达式，你可以简化代码，并在处理大量参数时消除对类似循环结构或手动递归的需求。接着，我们将学习掌握 `std::tuple` 以及 C++23 中两个关键工具，它们提供了管理异构数据的强大方式。你将学会运用这些类型来在单一结构中封装和操作不同种类的数据，为复杂问题提供优雅的解决方案。在处理类型事先未知的数据集时，这一知识尤其有用，能够实现更具类型安全性和灵活性的编程。

最后，你将发现如何充分利用参数包，从而能够编写适应应用程序需求的函数签名。在这一部分，我们将介绍完美转发以及高效处理和处理可变数量函数参数的最佳实践，且开销极小。借助本章获得的知识，你将能够应用这些可变参数特性，使你的代码更加高效、可扩展和适应性强。

### 可变参数模板的威力

#### 背景

可变参数模板是 C++ 中引入的最强大的工具之一，允许函数和类处理可变数量的模板参数。该特性在 C++11 中引入，但在 C++23 中，随着更多高级技术和扩展的出现，其全部潜力得以实现，使其使用更加高效，并成为高性能编程中不可或缺的一部分。可变参数模板背后的核心思想是允许开发者向模板传递不定数量的参数，使其在可处理的数据类型和数量方面具有高度灵活性。凭借这一能力，可变参数模板为开发者提供了一种编写泛型代码的方式，该代码可以适应不同情况，而无需重载或其他复杂结构。

在典型的函数模板中，参数的数量和类型必须显式指定。然而，使用可变参数模板后，这一要求被放宽。模板不再绑定到固定数量的参数或特定的类型集。相反，它可以接受任意数量的参数，从而实现更大程度的代码抽象和可重用性。C++23 通过提高模板实例化和参数包展开的效率来增强这种灵活性，这使得处理可变数据类型和大小变得更加平滑和简化。

#### 什么使可变参数模板强大？

可变参数模板解锁了一系列功能，这些功能以前要么很难实现，要么如果不引入显著复杂性就无法实现。其强大之处主要在于其接受无限数量参数的能力。这是通过参数包实现的，参数包本质上是一组可以在需要时展开的参数。参数包是代表未知数量参数的占位符，这使它们具有极强的通用性。

可变参数模板的另一个关键特性是，它们允许函数和类根据接收到的参数数量动态适应。这种适应性消除了对不同参数计数进行重载或特殊处理的需求，这在早期版本的 C++ 中是一种常见做法。通过提供一种干净高效的方式来处理多个参数，可变参数模板能够创建高度泛型的代码，这在库和框架中尤其有用，因为在这些场景中灵活性和抽象性至关重要。

C++23 在参数包处理方面引入了进一步的优化。特别是，编译器现在可以更高效地处理模板展开，从而减少实例化模板所需的时间。此外，递归模板实例化——可变参数模板最先进的用途之一——在 C++23 中已变得更加高效。这使得可变参数模板在性能关键型应用中更加可行，在这些应用中，即使模板处理速度的微小提升也可能产生重大影响。

#### 递归模板实例化

可变参数模板最先进且最强大的应用之一在于递归模板实例化。这种技术允许你通过递归展开参数包来单独处理参数包中的每个参数。本质上，这涉及将参数包分解为更小的子包，直到所有元素都被处理。递归模板实例化提供了一种以干净且系统的方式处理潜在无限数量参数的方法。

为了更好地理解这一概念，想象一个可变参数模板函数，它需要处理列表中的每个参数。该函数可以处理参数包中的第一个参数，然后递归调用自身来处理其余参数。这种递归会持续进行，直到没有参数剩余，此时递归结束。虽然这在概念上可能听起来复杂，但实际上由于可变参数模板的设计方式，它相当简单。

例如，在打印参数包中每个参数的函数模板的情况下，递归实例化将涉及打印第一个参数，然后递归调用模板来打印剩余参数。随着每次递归调用，参数包的大小减少一，直到所有参数都被处理。以这种方式处理递归的能力正是使可变参数模板如此强大和灵活的原因。

递归模板实例化还提供了一种对参数包执行编译时操作的方法。这对于元编程特别有用，在元编程中，对类型的操作通常在编译时而非运行时执行。通过递归模板实例化，可以创建能够对任意数量的类型进行操作的编译时算法，在类型处理方面提供了巨大的灵活性和效率。

### 利用参数包

参数包是特殊的模板参数，代表任意数量的模板参数，并且可以在需要时展开。本质上，参数包允许你将多个参数“收集”到单个模板参数中，然后在需要时“解包”它们。这使得编写高度泛型的函数成为可能，这些函数可以处理任意数量的参数，而无需事先指定确切的参数数量。

在 C++23 中，参数包在模板元编程中变得更加重要，因为它们支持诸如折叠表达式（将在下一主题中讨论）和改进的类型推导处理等高级特性。当函数或类模板使用参数包时，它可以以多种方式处理参数，包括前面提到的递归展开，或者对参数包中的每个元素应用转换。

参数包的一个常见用途是创建可变参数函数，这些函数可以接受任意数量的参数并对它们应用某些操作。例如，可以使用参数包编写一个对任意数量的整数求和的函数。通过展开参数包，函数可以对参数包中的每个整数应用求和操作，而无需事先知道有多少个整数。这种动态适应不同参数数量的能力正是参数包如此强大的原因。




参数包也可用于创建更复杂的类型，例如可变参数类或结构体。例如，一个可以容纳任意数量不同类型元素的元组类可以使用参数包来实现。元组中的每个元素都可以表示为参数包中的一个类型，并且可以在需要时展开包以访问每个元素。这允许创建高度灵活且类型安全的数据结构，能够适应广泛的用例。

参数包的另一种高级用途是与其他模板特性集成，例如完美转发。完美转发允许以一种方式将参数传递给函数，从而保留其类型和值类别（无论是左值还是右值）。当与参数包结合使用时，完美转发可用于将多个参数转发到另一个函数或构造函数，而不会丢失任何类型信息。这在工厂函数中尤其有用，因为参数的确切类型可能事先未知。

在 C++23 中，参数包已针对性能进行了进一步优化。编译器现在能更高效地处理包展开，减少与模板实例化相关的开销。这意味着即使涉及大型参数包，对编译时间的影响也微乎其微。此外，类型推导的改进意味着参数包现在可以在更复杂的场景中使用，而无需显式模板特化。

### 适用性和用例

可变参数模板可应用于广泛的高级用例，特别是在灵活性和抽象性至关重要的库和框架中。一种常见的用例是类型安全可变参数函数的实现，其中函数签名根据提供的参数数量和类型进行调整。这消除了对重载的需求，并确保函数可以处理任何参数类型组合而不会产生歧义。

另一种高级用例是创建在类型上操作的编译时算法。例如，可变参数模板可用于创建类型特征，以检查参数包中的所有类型是否满足某些条件。这允许在编译时强制执行高度灵活的类型约束，从而减少运行时错误的可能性。

在数据结构方面，可变参数模板能够创建高度灵活且类型安全的容器。例如，元组类可以使用可变参数模板来实现，以容纳任意数量的元素，每个元素的类型都不同。这允许创建能够适应广泛用例的复杂数据结构，例如异构集合或多值返回类型。

可变参数模板也常用于函数式编程库中，它们能够创建接受任意数量参数的高阶函数。这使得可以实现 map、fold 和 reduce 等函数，这些函数可以应用于任意数量的输入。这些函数可以以既通用又类型安全的方式编写，确保它们可以与任何类型组合一起使用。

### 使用折叠表达式塑造动态函数

C++17 的一项重要新特性是折叠表达式，它使得使用可变参数模板变得容易得多，尤其是在处理包含多个元素的参数包时。折叠表达式允许将参数包“折叠”为单一的统一操作，而不是手动展开和递归处理参数。此功能对于执行求值、应用逻辑检查或任何类型的聚合等操作特别有用，因为它显著简化和精简了代码。

在深入探讨折叠表达式之前，我们将首先通过构建一个利用可变参数模板的示例程序来奠定基础。我们将创建一个处理任意数量参数的简单程序。随着我们引入折叠表达式来简化逻辑，该程序将不断演进。

### 使用可变参数模板的初始程序

请考虑以下程序，我们的目标是打印传递给函数的所有参数：

```
#include <iostream>

// Variadic template function to print arguments
template<typename T>
void print(T arg) {
    std::cout << arg << std::endl;
}

template<typename T, typename... Args>
void print(T firstArg, Args... args) {
    std::cout << firstArg << std::endl;
    print(args...); // Recursive call with the remaining arguments
}

int main() {
    print(1, 2.5, "Hello", 42, 'A');
    return 0;
}
```

在上面的示例脚本中，print 函数使用可变参数模板来处理任意数量的参数。基准情况是只剩下一个参数时，此时模板递归停止。否则，它会递归打印第一个参数，并使用剩余参数调用自身。这是使用递归实例化处理可变参数模板的典型示例。

虽然这可行，但并不是最高效或最优雅的解决方案。递归可能会引入性能开销，管理递归调用也会很快变得难以应付。折叠表达式正是为此而生——它们允许我们将这些递归调用折叠为更简洁、更易读的形式，而无需显式递归。

### 使用折叠表达式简化

折叠表达式通过减少对递归的需求来简化上述可变参数函数。C++17 引入了折叠表达式，在 C++23 中，它们已成为简化可变参数模板不可或缺的一部分。折叠表达式允许我们在一行中对参数包的所有元素应用操作。

我们将修改 print 函数以使用折叠表达式而不是递归：

```
#include <iostream>

// Variadic template function using fold expressions to print arguments
template<typename Args>
void print(Args... args) {
    (std::cout << ... << args) << std::endl;
}
int main() {
    print(1, 2.5, "Hello", 42, 'A');
    return 0;
}
```

这里，(std::cout << ... << args) 是一个折叠表达式。... 在参数包的每个元素之间应用。此表达式告诉编译器通过在每个元素之间插入 << 运算符来“折叠”参数，从而有效地将它们链接在一起并在单行中全部打印出来。折叠表达式的妙处在于它们完全消除了对递归的需求，简化了实现和执行。

### 为聚合折叠参数列表

折叠表达式不仅可用于打印值。在需要执行聚合或归约操作（例如对数字列表求和或对所有元素应用逻辑 AND/OR）的情况下，它们特别有用。

我们将增强示例，以展示如何使用折叠表达式对数字列表求和：

```
#include <iostream>

// Variadic template function to sum arguments using a fold expression
template<typename Args>
auto sum(Args... args) {
    return (args + ...); // Fold expression to sum all arguments
}

int main() {
    std::cout << sum(1, 2, 3, 4, 5) << std::endl; // Outputs 15
    std::cout << sum(10, 20, 30) << std::endl; // Outputs 60
    return 0;
}
```

在此示例中，(args + ...) 是一个折叠表达式，用于求和参数包的所有元素。+ 运算符在每个元素之间应用，将参数列表折叠为单个聚合值。在需要处理或归约一系列值的场景中，这非常有用，因为它消除了对手动循环或递归的需求。

折叠表达式还支持其他二元运算符，允许你对参数包应用几乎任何类型的操作。例如，你可以对所有参数使用逻辑 AND 或 OR 操作：

```
#include <iostream>

// Variadic template function to check if all arguments are true
template<typename Args>
bool all_true(Args... args) {
    return (args && ...); // Fold expression to apply logical AND
}
```



int main() {
    std::cout << std::boolalpha << all_true(true, true, true) << std::endl; // Outputs true

    std::cout << std::boolalpha << all_true(true, false, true) << std::endl; // Outputs false

    return 0;
}

在这种情况下，(args && ...) 对参数包中的所有元素应用逻辑与操作。如果所有参数都是，结果将会是；否则，它将会是。此模式在对可变大小数据集执行逻辑归约时很有用。

### 消除样板代码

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

### 精通 ‘std::tuple’ 和 ‘std::variant’

异构数据是指需要一起处理的不同类型的数据元素。例如，在实际应用中，你可能有一组整数、浮点数、字符串和自定义对象的组合，这些必须以类型安全且高效的方式处理。C++23 中的两种多功能工具，即 std::tuple 和 std::variant，为管理这种异构数据提供了一种优雅的方式。虽然 std::tuple 允许你将不同类型的元素分组到单个容器中，但 std::variant 提供了使用类型安全联合体的能力，可以存储几种不同类型中的一种。

### 使用 std::tuple 管理异构数据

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

### 操作和解包元组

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

### 用于类型安全联合体的 'std::variant'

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

### 转换和访问 'std::variant' 值

虽然 std::get 允许你检索 variant 中存储的值，但当你需要以统一方式处理不同类型时，它并不总是实用。





相反，你可以使用 std::visit 将函数应用于 variant 的活动值，无论其类型如何。

以下是使用 std::visit 处理不同类型的示例程序，用于在 a

```
#include
#include
#include

// Visitor function that handles different types

struct Visitor {

    void operator()(int i) const { std::cout << "Integer: " << i << std::endl; }

    void operator()(double d) const { std::cout << "Double: " << d << std::endl; }

    void operator()(const std::string& s) const { std::cout << "String: " << s << std::endl; }

};

int main() {
std::variant<double, std::string> value;

value = 42;

std::visit(Visitor{}, value); // Outputs: Integer: 42

value = 3.14;

std::visit(Visitor{}, value); // Outputs: Double: 3.14

value = "Hello";

std::visit(Visitor{}, value); // Outputs: String: Hello

return 0;
}
```

在上述示例脚本中，std::visit 允许我们将 Visitor 结构体应用于 variant 的活动值。根据活动值的类型，会调用 Visitor 的相应重载。这种技术使得处理 std::variant 中的不同类型变得容易，而无需手动检查哪个类型是活动的。

### 结合 ‘std::tuple’ 和 ‘std::variant’

在许多应用程序中，你可能会发现自己正在处理结合了 std::tuple 和 std::variant 优势的复杂数据结构。例如，你可能有一个元组，其中一个元素是 variant，这使你能够存储和管理复杂的异构数据。

以下是结合 std::tuple 和 std::variant 的示例：

```
#include
#include
#include
#include

int main() {

    // A tuple where one element is a variant

    std::tuple<int, std::variant<std::string>> data(42, "Hello");

    // Accessing the tuple elements

    std::cout << std::get<0>(data) << std::endl; // Outputs 42

    std::variant<std::string>& var = std::get<1>(data);

    // Applying a visitor to the variant
    std::visit([](auto& arg) {
        std::cout << arg << std::endl; // Outputs "Hello"
    }, var);
    return 0;
}
```

在上述示例脚本中，我们将 std::variant 作为 std::tuple 的一部分来存储，以管理那些某些元素可以采用多种类型的复杂数据。std::tuple 和 std::variant 的结合在处理异构数据时提供了巨大的灵活性，同时在保持高性能的同时确保了类型安全。

### 掌握参数包以实现灵活的函数签名

参数包允许函数或类接受可变数量的参数。这些参数可以是不同类型，被收集到一个参数包中，在定义函数签名时提供了灵活性。参数包使你能够编写可以处理多个参数的函数，而无需预先指定确切的数量或类型。这使你的代码更具适应性和可重用性，尤其是在泛型编程中，处理不同类型和数量的数据的能力至关重要。

参数包在函数需要处理一系列异构参数的场景中特别有用。与传统函数不同，传统函数必须显式指定参数的数量和类型，参数包允许你创建能够动态适应传递给它们的参数类型和数量的函数。

### 将参数包付诸实践

我们将从修改之前示例中的现有 print 函数开始，以演示如何使用参数包来处理可变数量的参数。为此，我们可以创建一个函数，用于打印任意数量的参数，无论其类型如何：

```
#include

// Variadic template function using parameter packs

template<typename... Args>

void print_all(Args... args) {
    (std::cout << ... << args) << std::endl; // Fold expression to print all arguments
}

int main() {
    print_all(1, 2.5, "Hello", 42, 'A'); // Outputs: 1 2.5 Hello 42 A

    return 0;
}
```

在这里，Args... 是参数包。它表示任意数量和类型的参数集合。print_all 函数使用参数包 args... 来接受多个参数。然后我们使用折叠表达式来打印包中的所有元素。折叠表达式 (std::cout << ... << args) 遍历参数包中的每个元素，并应用 << 运算符来打印它们。这种灵活性可以扩展到更复杂的函数中，在其中我们对参数包的元素执行操作。例如，你可以创建一个以更高级方式处理参数的函数，例如计算它们的和、应用转换，或动态地将它们传递给其他函数。

### 完美转发和通用引用

仅靠参数包就允许你接受多个参数，但为了最大限度地发挥其潜力，尤其是在性能和灵活性方面，我们需要将它们与另外两种关键技术结合起来：完美转发和通用引用。

#### 完美转发

完美转发是一种技术，允许你以一种方式将参数传递给另一个函数，从而保留原始类型和值类别（无论是左值还是右值）。在参数包的上下文中，完美转发确保每个参数都按其接收时的原样转发到下一个函数，无论它是左值、右值、const 还是 volatile。这消除了不必要的副本，并确保了最佳性能。

完美转发通过 std::forward 实现，它是一个实用函数，将参数强制转换为其原始类型。通过将参数包与完美转发相结合，我们可以创建将参数转发给其他函数而不丢失任何类型信息的函数。

#### 通用引用

通用引用是一种特定类型的引用，可以绑定到左值和右值。它们允许你编写足够通用的函数来处理任何类型的参数（左值或右值），而无需为每种情况重载函数。与参数包结合使用时，通用引用使我们能够传递各种类型的多个参数，同时保留它们的值类别。

通用引用在模板类型推导的上下文中使用 T&& 声明。它们可以绑定到任何类型的参数——左值、右值、const 或非 const——并且是使完美转发工作的关键。

现在，我们将看到如何在实践中使用这些技术。

### 与参数包一起使用完美转发

现在，让我们考虑一个场景，创建一个将其参数转发给另一个函数的函数，确保保留原始类型。以下是参数包中完美转发的实际工作方式：

```
#include
#include // For std::forward
// Function that prints a single argument
void print_single(int value) {
std::cout << "Integer: " << value << std::endl;
}

// Function template with perfect forwarding using parameter packs

template <typename... Args>
void forward_to_print(Args&&... args) {
    // Forward arguments to another function

    (print_single(std::forward(args)), ...);
}

int main() {
    int x = 10;

    forward_to_print(x, 20, 30); // Passes lvalue and rvalues

    return 0;
}
```

在这个程序中，forward_to_print 接受一个参数包 Args&&...。在这里，Args&& 是一个通用引用，可以绑定到左值和右值。std::forward(args) 调用确保每个参数都按其传递时的原样转发，保留其类型和值类别。无论我们传递左值还是右值，函数都会正确地将它们转发到 print_single，这是一个接受整数的简单函数。完美转发的真正好处在于参数是复杂类型（例如对象或容器）时。完美转发确保这些参数不会被不必要地复制，这对于保持性能至关重要，尤其是在高性能或实时系统中。

### 与参数包结合多种类型

我们将进一步扩展之前的演示，使用参数包对不同类型的数据执行操作，结合类型推导与参数包展开。

以下是一个示例程序，我们计算作为参数传递的数值之和，同时跳过像字符串这样的非数值类型：

```
#include
#include
```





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

### 摘要

总之，本章让你深入了解了可变参数模板的强大功能和实际用途。本章从可变参数模板简介开始，重点介绍了其灵活的参数处理方式。演示了递归模板实例化如何简化针对多样且动态数据的代码，突显了其强大之处。接下来，你学习了折叠表达式如何减少样板代码，并在折叠参数列表时使手动递归成为不必要。

接下来，本章介绍了 `std::tuple` 和 `std::variant` 作为管理异构数据的多功能类型。通过示例，你了解到 `std::tuple` 如何将不同类型的数据分组，从而实现轻松的访问、操作和转换，而 `std::variant` 则提供了类型安全的联合体，用于一次管理多种可能类型中的一种。最后讨论了参数包，并演示了其允许灵活函数签名的能力。还展示了如何使用通用引用和完美转发，以便你理解如何在保持原始类型和值类别完整的同时组合和转发多种类型。总的来说，本章教你了解高效处理多样且变化数据所需的关于高级 C++23 概念的所有内容。

## 第 2 章：可变参数函数和 Lambda

### 概览

本章的主要重点是 C++23 函数和 Lambda 的变形与适应，以应对不同类型的动态情况。首先，我们将探讨参数包如何通过使函数能够处理无限数量的参数来增强代码的灵活性和可重用性。之后，我们将介绍 Lambda 及其在 C++23 中如何动态处理作为变量传递的参数。接下来是对变形 Lambda 的解释，它将教你如何动态修改 Lambda 以处理各种数据类型和数量。

之后，我们将深入探讨更高级的函数重载方法，向你展示如何通过创建能够处理不同参数和场景的重载函数来对你的代码进行巧妙修改。最后，我们将深入探讨 `std::function` 和可调用对象，它们允许你动态存储、管理和调用函数。到本章结束时，你将知道如何编写能够处理多种参数类型的动态、可适应函数，使你的代码更加强大。

### 使用参数包变形函数

当函数被“变形”时，它在运行时会变得更加动态和可适应，能够处理各种类型和数量的输入。这一理念与之前提到的参数包提供的灵活性密切相关，参数包使函数能够接受任意数量的参数。借助 C++23，得益于模板元编程、完美转发和参数包的进步，函数变形变得更加强大和流畅。这些工具使我们能够构建高度可重用和灵活的 API，能够响应动态输入，而无需为同一函数编写多个重载版本。

### 使用参数包动态变形函数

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

### 创建可重用且灵活的 API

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

### 使用参数包的完美转发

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



```
int x = 10;

auto sum = process_args(x, 2.5, "Hello", 42, 'A');

std::cout << "Sum of numeric values: " << sum << std::endl; // Outputs: Sum of numeric values: 54.5

return 0;
}
```

在此更新版本中，process_arg 函数接受类型为 T&& 的参数，这是一个通用引用。这使我们能够绑定到左值和右值。然后我们使用 std::forward 确保参数按原样转发，保留其原始类型和值类别。

process_args 函数现在对所有传递给它的参数使用完美转发。这确保了，无论参数是左值（例如本示例中的 x）还是右值（如字面量），都能高效地转发到 process_arg，而无需不必要的复制。

### 使用模板元编程构建灵活的 API

模板元编程与参数包和完美转发相结合，使我们能够构建高度灵活且可重用的 API。在此，我们将构建一个简单的 API，用于处理异构数据列表，并根据参数类型应用不同的操作。例如，我们可能希望以不同于字符串的方式处理数值：

```
#include <iostream>
#include <type_traits>
#include <string>
#include <utility>

// Process numeric arguments

template<typename T>
std::enable_if_t<std::is_arithmetic_v<T>, void>
process(T&& arg) {
    std::cout << "Numeric value: " << arg << std::endl;
}
```

```
// Process string arguments
template<typename T>
std::enable_if_t<std::is_same_v<T, std::string>, void>
process(T& arg) {
    std::cout << "String value: " << arg << std::endl;
}
```

```
// Variadic template function with perfect forwarding
template<typename... Args>
void process_all(Args&&... args) {
    (process(std::forward<Args>(args)), ...); // Forward each argument to the appropriate overload
}

int main() {
    process_all(42, 3.14, "Hello", 99); // Outputs: Numeric value: 42, Numeric value: 3.14, String value: Hello, Numeric value: 99

    return 0;
}
```

在上述程序中，我们使用 std::enable_if 和 std::is_arithmetic 来有选择地启用 process 函数的不同重载。第一个重载处理数值，第二个处理字符串。process_all 函数使用完美转发，确保每个参数都传递给 process 函数的相应重载。该函数非常灵活，因为它可以处理任何数值和字符串的组合，并为每种类型应用正确的逻辑。

### 使用泛型 Lambda 处理可变参数

#### Lambda 简介

Lambda 是匿名函数，允许开发者编写更简洁、更灵活的代码。Lambda 常被用作临时函数，可以传递或即时执行，而无需正式的函数定义。随着 C++23 的推出（Lambda 最初引入于 C++11），它们变得更加动态和强大，提供了一种机制来处理可变参数，其灵活性与参数包为常规函数带来的灵活性相同。

Lambda 通常使用以下语法定义：

```
auto lambda = [](int a, int b) {
    return a + b;
};
```

这个 Lambda 函数接受两个参数 a 和 b，并返回它们的和。Lambda 很有用，因为它们允许你就地定义小型函数，使代码更易读且更灵活。然而，传统 Lambda 的一个关键限制是，它们要求你预先指定参数的数量和类型。为了克服这一限制，变形 Lambda 允许 Lambda 处理可变参数，就像我们在常规函数中看到的参数包一样。

变形 Lambda 是指能够动态处理多种参数类型和数量的 Lambda。借助 C++23，我们可以在 Lambda 中使用参数包和折叠表达式，使其能够处理任意数量的参数，从而像可变参数模板函数一样灵活。这种能力使 Lambda 能够根据接收到的输入动态调整其行为，使其在复杂和动态的操作中极其有用。

#### 使用泛型 Lambda

我们将首先将 Lambda 集成到现有示例程序中。为此，我们将创建一个能够动态处理任意数量参数的简单 Lambda。这与我们在函数中使用参数包的方式类似，但现在我们将相同的功能封装在 Lambda 中。

以下是一个示例程序，我们在其中使用变形 Lambda 来打印任意数量的参数：

```
#include <iostream>
#include <utility> // For std::forward

int main() {
    // Lambda function to print multiple arguments using a fold expression
    auto print_args = [](auto&... args) {
        (std::cout << ... << std::forward<decltype(args)>(args)) << std::endl;
    };

    // Calling the lambda with different argument types
    print_args(1, 2.5, "Hello", 42, 'A'); // Outputs: 1 2.5 Hello 42 A

    return 0;
}
```

在上述程序中，我们定义了一个名为 print_args 的 Lambda 函数，它使用参数包 auto&... args。这使 Lambda 能够接受任意数量的任意类型的参数。然后我们使用折叠表达式打印每个参数，就像我们在之前的函数示例中所做的那样。std::forward(args) 确保参数按原样转发（保留其类型和值类别）。

这个 Lambda 的灵活性在于其在运行时处理不同类型和数量参数的能力。无论我们传递整数、浮点数、字符串还是字符，Lambda 都会动态调整以全部打印出来。这就是我们所说的变形：Lambda 根据其接收到的参数改变其形状。

#### 作为灵活且动态可调用对象的 Lambda

由于 Lambda 本质上是可调用对象，因此它们本身就很灵活。它们可以传递给其他函数，存储在变量中，并稍后调用。通过将参数包融入 Lambda，我们可以进一步增强其灵活性，使其成为动态参数处理的强大工具。

我们将通过根据参数类型以不同方式处理参数来增强我们的 Lambda。例如，我们可能希望以不同于字符串的方式打印数值。我们可以使用 std::is_arithmetic 来检查值是否为数值类型，然后在 Lambda 内部相应地应用不同的逻辑。

以下是我们可以修改 Lambda 以处理此问题的方法：

```
#include <iostream>
#include <type_traits>
#include <string>
#include <utility> // For std::forward

int main() {

    // Lambda function to process multiple arguments dynamically
    auto process_args = [](auto&&... args) {

        // Fold expression to process each argument based on its type
        ((std::is_arithmetic_v<decltype(args)> ?

            std::cout << "Numeric: " << args << std::endl :

            std::cout << "Non-numeric: " << args << std::endl, ...);

    };

    // Calling the lambda with mixed argument types
    process_args(1, 2.5, "Hello", 42, 'A'); // Outputs: Numeric: 1, Numeric: 2.5, Non-numeric: Hello, Numeric: 42, Non-numeric: A

    return 0;
}
```

在此版本中，Lambda process_args 使用折叠表达式遍历参数。它使用 std::is_arithmetic_v 检查每个参数的类型，这是一个类型特征，用于检查参数是否为数值类型。如果参数是数值，Lambda 打印 "Numeric: " 后跟值。否则，它打印 "Non-numeric: " 后跟值。

此示例展示了 Lambda 如何变形：它们根据输入动态调整其内部逻辑，似乎是处理混合数据类型的最佳解决方案。

#### 与其他可调用对象结合的泛型 Lambda

Lambda 并非 C++ 中唯一的动态可调用对象。其他可调用对象，如函数指针和函数对象（重载 operator() 的对象），也可以与 Lambda 结合，以创建更加灵活和动态的系统。

例如，我们将把 Lambda 与 std::function 结合，后者允许我们存储任何可调用对象（包括 Lambda）并稍后调用它。以下是我们如何将 std::function 与变形 Lambda 结合的方法：

```
#include <iostream>
#include <functional>
#include <utility>
```





```cpp
#include

int main() {

// Lambda function to process arguments dynamically

std::function process_args = [](auto&&... args) {

((std::is_arithmetic_v ?

std::cout << "Numeric: " << args << std::endl :

std::cout << "Non-numeric: " << args << std::endl), ...);

};

// Calling the lambda stored in std::function

process_args(1, 2.5, "Hello", 42, 'A'); // Outputs: Numeric: 1, Numeric: 2.5, Non-numeric: Hello, Numeric: 42, Non-numeric: A

return 0;

}
```

在上述程序中，我们将 lambda process_args 存储在 std::function 中。这使我们能够在程序的后续阶段动态地存储、传递和调用该 lambda。std::function 通过允许将 lambda 视为一等对象（可在运行时存储、移动或重新赋值），使其更加灵活。

总体而言，变形 lambda 可应用于众多实际场景，例如事件处理（不同事件可能传递不同数量和类型的数据）。它们在函数式编程范式中也很有用，因为在该范式中，函数常作为参数传递或作为结果返回，且动态行为是核心要求。

### 通过函数重载进行黑客编程

函数重载允许定义名称相同但参数类型或参数数量不同的多个函数。这使我们能够构建类型安全且更灵活的动态解决方案，以适应不同的输入场景。在本节中，我们将通过将函数重载与可变参数模板和完美转发相结合，将其推向极限，创建功能强大且可适应的代码。我们还将解决消歧和重载解析等更复杂的问题，确保重载函数在各种场景下都能正确运行。

在开始之前，我们先回顾函数重载的基础知识，然后再进入更高级的应用。

#### 基本函数重载

以下是函数重载基本形式的简单示例：

```cpp
#include

// Overloaded functions for different types

void print(int x) {
    std::cout << "Integer: " << x << std::endl;
}

void print(double x) {
    std::cout << "Double: " << x << std::endl;
}

void print(const std::string& x) {
    std::cout << "String: " << x << std::endl;
}

int main() {
    print(42); // Calls the int overload

    print(3.14); // Calls the double overload

    print("Hello"); // Calls the string overload

    return 0;
}
```

在上述脚本中，我们有三个分别处理整数、双精度浮点数和字符串的 print 函数。编译器根据传递的参数类型解析应调用哪个版本。这就是函数重载的基本概念：允许名称相同但参数类型或数量不同的多个函数。然而，当需要处理多种类型或复杂的参数集时，这种基本形式的函数重载会迅速变得繁琐。这时，可变参数模板、完美转发和高级函数重载就派上用场了。

#### 结合可变参数模板和函数重载

我们将创建一个更动态的函数，使用可变参数模板和函数重载来处理多种参数类型。在此示例中，我们将通过创建一个能够处理不同类型的多个参数并将其适当转发给正确重载的函数，进一步推进函数重载。

以下示例演示了如何使用可变参数模板和完美转发动态重载函数：

```cpp
#include

#include

#include // For std::forward

// Function overloads for different types

void process(int x) {
    std::cout << "Processing integer: " << x << std::endl;
}

void process(double x) {
    std::cout << "Processing double: " << x << std::endl;
}

void process(const std::string& x) {
    std::cout << "Processing string: " << x << std::endl;
}

// Variadic template function with perfect forwarding to handle multiple arguments

template<typename... Args>

void process_all(Args&&... args) {
    (process(std::forward(args)), ...); // Forward each argument to the correct overload
}

int main() {
    process_all(42, 3.14, "Hello"); // Calls appropriate overload for each argument

    return 0;
}
```

在上述示例脚本中，process_all 函数使用可变参数模板和完美转发来处理不同类型的多个参数。折叠表达式 (process(std::forward(args)), ...) 确保每个参数根据其类型被转发到相应的 process 重载。这使我们能够动态处理不同的参数类型，而无需手动编写多个重载函数。

#### 处理复杂的重载情况

虽然简单的重载很有用，但实际应用中常涉及更复杂的情况，即多个重载看似同样有效，从而导致歧义。在这种情况下，消歧和重载解析对于确保调用正确的函数至关重要。

我们将首先探讨可能出现歧义的情况以及如何解决它。

![](img/e0588debbc6effe659bb1966efec1114_84_0.png)

```cpp
#include

#include

// Overloaded functions for different types

void process(int x) {
    std::cout << "Processing integer: " << x << std::endl;
}

void process(float x) {
    std::cout << "Processing float: " << x << std::endl;
}

void process(double x) {
    std::cout << "Processing double: " << x << std::endl;
}

int main() {
    process(3.14); // Ambiguity: Which overload should be called?
    return 0;
}
```

在上述示例脚本中，当我们将值 3.14 传递给 process 时，float 和 double 重载之间存在歧义。两者理论上都可以处理该参数，但编译器不确定应选择哪一个，从而导致歧义错误。

现在，为解决此歧义，我们可以使用显式转换或引入额外的重载，以确保调用正确的函数。以下是通过为字面量添加更具体的重载来解决此问题的一种方法：

```cpp
#include

#include

// Overloaded functions for different types

void process(float x) {
    std::cout << "Processing float: " << x << std::endl;
}

void process(double x) {
    std::cout << "Processing double: " << x << std::endl;
}

// Special overload for literal values (treated as double by default)

void process(long double x) {
    std::cout << "Processing long double: " << x << std::endl;
}

int main() {
    process(3.14); // Calls the double overload (as 3.14 is a double literal)

    process(3.14f); // Calls the float overload (3.14f is explicitly a float)

    return 0;
}
```

通过添加 long double 重载，我们确保像 3.14 这样的字面量能够正确解析为 double 重载。显式转换值（如 3.14f 的情况）也有助于通过指定应调用哪个重载来解决歧义。

#### 使用模板元编程进行重载解析

在更复杂的情况下，尤其是涉及模板时，重载解析可能变得更加微妙。例如，您可能希望根据某些类型特征优先选择一个重载而非另一个。在这种情况下，模板元编程可以指导并实现重载解析过程。

我们将扩展示例，使用 std::enable_if 和类型特征来处理重载解析。这将允许我们根据传递的参数类型有选择地启用某些重载。

```cpp
#include

#include

#include

// Overload for integral types

template<typename T>
std::enable_if_t, void>
process(T x) {
    std::cout << "Processing integral: " << x << std::endl;
}

// Overload for floating-point types

template<typename T>
std::enable_if_t, void>
process(T x) {
    std::cout << "Processing floating-point: " << x << std::endl;
}

// Overload for strings

void process(const std::string& x) {
```





### 使用完美转发构建类型安全的解决方案

```cpp
std::cout << "Processing string: " << x << std::endl;

}

int main() {

process(42); // Calls the integral overload

process(3.14); // Calls the floating-point overload

process("Hello"); // Calls the string overload

return 0;

}
```

在上述程序中，我们使用 std::enable_if 和类型特征来指导重载解析。std::is_integral_v 和 std::is_floating_point_v 检查确保根据参数是整型（如 int 或浮点型（如 float 或选择正确的重载。这种技术在编写需要处理多种类型但根据输入类型采用不同行为的泛型代码时特别有用。

为了进一步增强重载函数的灵活性，我们可以引入完美转发。完美转发确保参数被转发到相应的重载，而不会丢失其原始类型或值类别。

下面，我们将看到如何将完美转发与函数重载相结合，以创建类型安全且高效的解决方案：

```cpp
#include
#include
#include
#include

// Overload for integers

template<typename T>

std::enable_if_t, void>

process(T&& x) {

std::cout << "Processing integral: " << std::forward<T>(x) << std::endl;

}

// Overload for floating-point numbers

template<typename T>

std::enable_if_t, void>

process(T&& x) {

    std::cout << "Processing floating-point: " << std::forward<T>(x) <<
    std::endl;

}

// Overload for strings

void process(const std::string& x) {

    std::cout << "Processing string: " << x << std::endl;

}

int main() {

    int x = 42;

    process(x);  // Calls the integral overload, lvalue

process(3.14); // Calls the floating-point overload, rvalue

process("Hello"); // Calls the string overload, rvalue

return 0;
}
```

在这个版本中，我们使用完美转发来确保参数被转发到正确的重载，而无需不必要的复制。std::enable_if 检查确保根据参数的类型选择正确的重载，而完美转发保留值类别（无论是左值还是右值）。

在复杂系统中，特别是当涉及多层模板和类型特征时，重载解析可能变得棘手。在这种情况下，设计足够健壮的函数以处理潜在的歧义，同时保持类型安全和灵活性非常重要。

### 使用 ‘std::function’ 和可调用对象的动态函数

可调用对象涵盖任何可以像函数一样被“调用”的内容——这包括常规函数、函数指针、lambda 表达式和函子（重载了 operator() 的对象）。std::function 类模板提供了一个灵活的包装器，可以容纳任何可调用对象，允许函数被传递、存储和动态调用。这种灵活性在你希望设计能在运行时适应的代码时特别有用，因为它允许你创建动态且高度可复用的函数。

在本节中，我们将探讨如何使用 std::function 和可调用对象来构建动态函数，这些函数可以作为参数传递、存储在容器中，并在各种场景下调用。

#### ‘std::function’ 简介

std::function 是一个多态函数包装器，这意味着它可以存储与特定函数签名匹配的任何可调用实体。这使得它在动态编程中非常通用，你可能希望根据上下文存储和调用不同的函数。

要看它的实际运作，我们将从一个简单示例开始，演示如何使用 std::function 来存储和调用 lambda 函数：

```cpp
#include <iostream>
#include <functional> // For std::function

int main() {
    // Define a lambda function

    auto lambda = [](int x, int y) -> int {
        return x + y;
    };

    // Store the lambda in a std::function

    std::function<int(int, int)> add = lambda;

    // Call the std::function

    std::cout << "Result: " << add(3, 4) << std::endl; // Outputs: Result: 7

    return 0;
}
```

在上述示例脚本中，我们定义了一个简单的 lambda 函数，它接受两个整数并返回它们的和。然后我们将此 lambda 存储在一个名为 add 的 std::function 对象中，该对象定义为与 lambda 的签名匹配：int(int, int)。一旦 lambda 被存储在其中，它就可以像常规函数一样被调用。

std::function 的主要优势在于其能够容纳任何可调用实体，而不仅仅是 lambda。这包括常规函数、函数指针和函子。

#### 存储和传递动态函数

std::function 的灵活性允许你在运行时动态切换不同的函数。我们将通过引入常规函数来扩展示例，演示如何将函数和 lambda 都存储在同一个 std::function 中并动态传递。

```cpp
#include
#include

// A regular function

int multiply(int x, int y) {

return x * y;
}

int main() {
// Lambda function
auto add = [](int x, int y) -> int {
    return x + y;
};

// std::function can store both a regular function and a lambda
std::function<int(int, int)> operation = add;
std::cout << "Addition: " << operation(3, 4) << std::endl; // Outputs: Addition: 7

// Switch to the regular function
operation = multiply;
std::cout << "Multiplication: " << operation(3, 4) << std::endl; // Outputs: Multiplication: 12

return 0;
}
```

在上述示例脚本中，我们将两种不同类型的可调用对象（一个 lambda 和一个常规函数）存储在同一个 std::function 中。程序首先将 lambda add 存储在 std::function 中并调用它来执行加法。然后，我们将存储的函数切换为常规 multiply 函数并调用它来执行乘法。

#### 带有 ‘std::function’ 的函子

函子，也称为函数对象，是可以像函数一样被调用的对象。它们通过在类或结构体中重载 operator() 来实现这一点。std::function 也可以存储函子，提供另一层灵活性。

以下是如何将函子与 std::function 一起使用的示例：

```cpp
#include
#include

// A functor (function object) that performs subtraction

struct Subtract {
    int operator()(int x, int y) const {
        return x - y;
    }
};

int main() {
    // Define a functor object
    Subtract subtract;

    // Store the functor in a std::function
    std::function<int(int, int)> operation = subtract;

    std::cout << "Subtraction: " << operation(10, 4) << std::endl; // Outputs: Subtraction: 6

    return 0;
}
```

在上述示例脚本中，我们定义了一个重载 operator() 以执行减法的函子 Subtract。然后我们将此函子存储在 std::function 中，并像调用任何其他函数一样调用它。这展示了 std::function 的灵活性，因为它可以无缝处理函子，以及 lambda 和常规函数。

#### 将函数作为参数传递

std::function 最常见的用途之一是将函数作为参数传递给其他函数，从而允许将动态行为注入到程序的不同部分。我们将创建一个示例，将函数作为参数传递给另一个函数：

```cpp
#include
#include

// A higher-order function that accepts a callable object

void execute_operation(const std::function<int(int, int)>& func, int a, int b) {
    std::cout << "Result: " << func(a, b) << std::endl;
}

int main() {
// Lambda function to perform division
auto divide = [](int x, int y) -> int {
    return y != 0 ? x / y : 0; // Simple division with a check for division by zero
};

// Call the higher-order function with a lambda
execute_operation(divide, 20, 4); // Outputs: Result: 5

return 0;
}
```

在上述程序中，execute_operation 函数接受一个 std::function<int(int, int)> 作为参数，允许传递任何具有该签名的可调用对象。我们将一个执行除法的 lambda 传递给 execute_operation，该 lambda 在函数内部被动态调用。这种方法使代码更加灵活和可复用，因为你可以将不同的函数传递给 execute_operation 而无需更改其内部实现。

#### 在容器中存储函数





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

#### 带有成员函数的 'std::function'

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

### 总结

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




使用文件描述符的最显著优势之一是能够控制文件的访问方式，通过向 open() 系统调用传递不同的标志，你可以规定文件在 I/O 操作期间的行为。例如，你可以以只读、只写或读写模式打开文件。

另一个概念是非阻塞 I/O，这意味着当你尝试从文件（或套接字）读取或写入时，如果数据无法立即获取，该操作不会导致程序等待。相反，系统会立即返回，允许程序继续执行其他任务。文件描述符允许你执行非阻塞 I/O 操作，适用于对性能敏感的应用程序，例如网络服务器或需要实时响应的应用程序。

为了更好地理解，我们将修改之前的示例，演示如何以非阻塞模式打开文件：

```
#include

#include

#include

int main() {

// Open the file in read-only and non-blocking mode
int fd = open("example.txt", O_RDONLY | O_NONBLOCK);

// Check if the file descriptor is valid
if (fd == -1) {
    std::cerr << "Failed to open file in non-blocking mode" << std::endl;
    return 1;
}

std::cout << "File opened in non-blocking mode with file descriptor: " << fd << std::endl;

// Perform non-blocking operations with the file descriptor (e.g., read, write)

// Close the file descriptor
if (close(fd) == -1) {
    std::cerr << "Failed to close file descriptor" << std::endl;
    return 1;
}

std::cout << "File descriptor closed successfully" << std::endl;

return 0;

}
```

在这里，O_NONBLOCK 标志被传递给 open() 函数。该标志指示系统以非阻塞模式打开文件，这意味着如果数据不可用，后续的读/写操作不会阻塞程序。在处理大文件、管道或套接字时，此技术非常有用，因为 I/O 延迟可能会引入延迟。

### 使用文件描述符进行读写

打开文件描述符后，你可以使用 read() 和 write() 系统调用直接对文件执行 I/O 操作。这些系统调用提供对文件系统的低级访问，允许你以高效的方式读写原始数据。我们将探讨如何使用文件描述符从文件读取和向文件写入。

下面是一个使用文件描述符从文件读取数据的示例程序：

```
#include

#include

int main() {
    // Open the file in read-only mode
    int fd = open("example.txt", O_RDONLY);

    if (fd == -1) {
        std::cerr << "Failed to open file" << std::endl;

        return 1;
    }

    // Buffer to store the data read from the file
    char buffer[128];

    // Read up to 128 bytes from the file descriptor
    ssize_t bytesRead = read(fd, buffer, sizeof(buffer) - 1);

    if (bytesRead == -1) {
        std::cerr << "Failed to read from file" << std::endl;

        close(fd);

        return 1;
    }

    // Null-terminate the buffer and print the contents

    buffer[bytesRead] = '\0';

    std::cout << "Read " << bytesRead << " bytes: " << buffer << std::endl;

    // Close the file descriptor

    close(fd);

    return 0;
}
```

在上面的程序中，我们打开一个文件并使用 read() 系统调用将最多 128 字节的数据读入缓冲区。read() 函数返回成功读取的字节数，然后打印缓冲区以显示文件内容。

同样，使用文件描述符向文件写入数据也非常简单。以下是一个演示如何向文件写入数据的示例程序：

```
#include
#include
#include

int main() {
    // Open the file in write-only mode (create the file if it doesn't exist)
    int fd = open("output.txt", O_WRONLY | O_CREAT, 0644);

    if (fd == -1) {
        std::cerr << "Failed to open file for writing" << std::endl;
        return 1;
    }

    // Data to write to the file
    const char* data = "Hello, File Descriptors!";

    // Write the data to the file
    ssize_t bytesWritten = write(fd, data, strlen(data));

    if (bytesWritten == -1) {
        std::cerr << "Failed to write to file" << std::endl;
        close(fd);
        return 1;
    }

    std::cout << "Wrote " << bytesWritten << " bytes to file" << std::endl;

    // Close the file descriptor
    close(fd);
    return 0;
}
```

在上面的程序中，open() 函数以写入模式打开文件 output.txt。如果文件不存在，它将以所有者的读写权限以及组和其他用户的读权限创建。write() 函数将字符串 "Hello, File Descriptors!" 写入文件，我们打印写入的字节数。

### 精确处理文件系统资源

文件描述符不仅限于文件访问——它们还可以表示套接字、管道和设备等其他资源，在服务器应用程序或具有多个 I/O 流的实时系统中，精确管理这些资源至关重要。处理文件描述符的高级技术之一是使用 select() 或 poll() 监控多个文件描述符的事件，例如数据可供读取或可以在不阻塞的情况下写入。

以下是使用 select() 监控多个文件描述符的简要演示：

```
#include

#include

#include

#include

int main() {

// Open two files for monitoring

int fd1 = open("file1.txt", O_RDONLY | O_NONBLOCK);

int fd2 = open("file2.txt", O_RDONLY | O_NONBLOCK);

if (fd1 == -1 || fd2 == -1) {

std::cerr << "Failed to open files" << std::endl;

return 1;

}

// Set up the file descriptor set

fd_set readfds;

FD_ZERO(&readfds);

FD_SET(fd1, &readfds);

FD_SET(fd2, &readfds);

// Monitor both file descriptors for readability

int max_fd = std::max(fd1, fd2);

int result = select(max_fd + 1, &readfds, nullptr, nullptr, nullptr);

if (result == -1) {

std::cerr << "Error with select()" << std::endl;

close(fd1);

close(fd2);

return 1;

}

if (FD_ISSET(fd1, &readfds)) {

std::cout << "Data available in file1.txt" << std::endl;

}

if (FD_ISSET(fd2, &readfds)) {

std::cout << "Data available in file2.txt" << std::endl;
}

// Close the file descriptors
close(fd1);
close(fd2);
return 0;
}
```

在这里，select() 函数用于监控两个文件描述符，程序会等待直到其中某个文件准备好进行读取。总之，通过精确控制文件访问模式、非阻塞操作以及直接的系统级调用，你可以在需要高效 I/O 处理的环境中优化性能。

### 通过直接文件操作突破边界

在字节级别进行直接文件操作，允许精确控制程序与存储设备的交互方式。当你需要微调 I/O 性能、高效处理原始数据，或在不依赖高级抽象的情况下访问文件的特定部分时，这种控制级别变得很重要。在本节中，我们将重点介绍如何通过使用原始文件描述符、管理缓冲区以及对文件操作进行细粒度控制来直接操作文件。

直接文件操作在对性能要求严苛的应用程序中特别有用，或者在处理非标准文件格式、二进制数据或低级设备接口时也很有用。你可以绕过高级 I/O 抽象（例如流）的开销，直接与底层文件系统交互，因此非常适合需要完全控制数据读写方式的场景。

### 在原始级别读写字节

直接文件操作的核心在于能够处理原始字节。我们不使用高级文件 I/O 机制，而是依赖 read() 和 write() 等系统调用在字节级别执行操作。这样一来，我们可以从特定偏移量开始，读取或写入确切的字节数，而无需依赖 std::ifstream 或 std::ofstream 等高级抽象所使用的自动缓冲。




现在，我们将从编写一个小程序开始，该程序直接在字节级别读取和写入文件：

```cpp
#include
#include
#include
#include // For memset()
int main() {
// Open a file for reading and writing
int fd = open("data.bin", O_RDWR | O_CREAT, 0644);
if (fd == -1) {
std::cerr << "Failed to open file" << std::endl;
return 1;
}

// Buffer to hold the data

char buffer[10];

// Fill the buffer with the value 0xAA (just for demonstration purposes)

memset(buffer, 0xAA, sizeof(buffer));

// Write the buffer to the file

ssize_t bytesWritten = write(fd, buffer, sizeof(buffer));

if (bytesWritten == -1) {

    std::cerr << "Failed to write to file" << std::endl;

    close(fd);

    return 1;

}

std::cout << "Wrote " << bytesWritten << " bytes to the file." << std::endl;

// Set the file offset to the beginning of the file

lseek(fd, 0, SEEK_SET);

// Clear the buffer for reading
memset(buffer, 0, sizeof(buffer));

// Read data from the file

ssize_t bytesRead = read(fd, buffer, sizeof(buffer));

if (bytesRead == -1) {
    std::cerr << "Failed to read from file" << std::endl;
    close(fd);
    return 1;
}

std::cout << "Read " << bytesRead << " bytes from the file." << std::endl;

// Print the read data in hexadecimal format

for (ssize_t i = 0; i < bytesRead; ++i) {
    std::cout << "0x" << std::hex << (int)(unsigned char)buffer[i] << " ";
}

std::cout << std::endl;

// Close the file descriptor

close(fd);

return 0;

}
```

在上面的示例中，我们打开一个名为 data.bin 的二进制文件用于读取和写入。我们创建一个 10 字节的缓冲区，并使用 memset() 函数将其填充为值 0xAA（仅用于说明目的的模式）。然后使用 write() 系统调用将缓冲区的内容直接写入文件，绕过任何高级抽象。写入后，我们使用 lseek() 重置文件偏移量，将文件指针移回开头，并使用 read() 将数据读回缓冲区。

你得到的输出展示了原始字节级操作，以十六进制格式显示写入和读取文件的精确内容。

### 管理直接文件操作的缓冲区

缓冲区本质上是一个内存空间，数据在写入文件之前或从文件读取之后暂时存储于此。缓冲区的大小和处理方式会显著影响性能。例如，较小的缓冲区大小可能导致更频繁的系统调用，增加开销，而较大的缓冲区可以减少调用次数但需要更多内存。与由系统为你处理缓冲的高级 I/O 不同，直接文件操作要求你自行管理缓冲区。

我们将通过允许动态缓冲区管理来增强我们的程序，即根据文件大小分配缓冲区：

```cpp
#include

#include

#include

#include // For file size

int main() {

// Open the file for reading

int fd = open("data.bin", O_RDONLY);

if (fd == -1) {
std::cerr << "Failed to open file" << std::endl;

return 1;
}

// Get the file size using fstat()

struct stat fileInfo;

if (fstat(fd, &fileInfo) == -1) {

std::cerr << "Failed to get file size" << std::endl;

close(fd);

return 1;
}

off_t fileSize = fileInfo.st_size;

std::cout << "File size: " << fileSize << " bytes" << std::endl;

// Dynamically allocate buffer based on file size

char* buffer = new char[fileSize];

// Read the entire file into the buffer
ssize_t bytesRead = read(fd, buffer, fileSize);

if (bytesRead == -1) {
    std::cerr << "Failed to read from file" << std::endl;
    delete[] buffer;
    close(fd);
    return 1;
}

std::cout << "Read " << bytesRead << " bytes from the file." << std::endl;

// Print the read data in hexadecimal format
for (ssize_t i = 0; i < bytesRead; ++i) {
    std::cout << "0x" << std::hex << (int)(unsigned char)buffer[i] << " ";
}

std::cout << std::endl;

// Clean up
delete[] buffer;
close(fd);

return 0;
}
```

在这里，我们使用 fstat() 来确定文件的大小，然后动态分配一个足够大的缓冲区来容纳文件的全部内容。这种方法让你控制缓冲区大小和内存使用，确保你可以根据文件大小和内存限制优化性能。

### 查找和操作文件偏移量

直接文件操作的另一个重要方面是控制文件偏移量。这种功能对于随机访问文件操作至关重要，例如在大型数据库文件中操作特定记录或更新二进制文件的部分内容。

以下是一个示例程序，演示如何将文件指针移动到不同位置并操作特定字节：

```cpp
#include
#include
#include

int main() {
    // Open the file for reading and writing
    int fd = open("data.bin", O_RDWR);

    if (fd == -1) {
        std::cerr << "Failed to open file" << std::endl;
        return 1;
    }

    // Seek to the 5th byte in the file
    if (lseek(fd, 5, SEEK_SET) == -1) {

        std::cerr << "Failed to seek to position" << std::endl;

        close(fd);

        return 1;
    }

// Read 1 byte from the 5th byte position

char byte;


if (read(fd, &byte, 1) == -1) {

    std::cerr << "Failed to read byte" << std::endl;

    close(fd);

    return 1;
}


std::cout << "Byte at position 5: 0x" << std::hex << (int)(unsigned char)byte << std::endl;

// Modify the byte and write it back

byte = 0xFF; // Change the value to 0xFF

lseek(fd, 5, SEEK_SET); // Move back to the 5th byte

if (write(fd, &byte, 1) == -1) {

    std::cerr << "Failed to write byte" << std::endl;

    close(fd);

    return 1;

}

std::cout << "Modified byte at position 5." << std::endl;

// Close the file descriptor

close(fd);

return 0;

}
```

在上面的示例中，我们使用 lseek() 将文件指针移动到文件中的第 5 个字节。然后我们读取该位置的字节，对其进行修改并将新值写回文件。这种技术通常用于低级设备交互或处理需要在文件中进行精确定位的自定义文件格式时。

### 与存储设备的直接交互

除了处理常规文件外，直接文件操作技术还可以应用于与原始存储设备交互。例如，在类 UNIX 系统中，硬盘等存储设备被视为文件，你可以使用文件描述符打开它们并执行字节级 I/O 操作。在构建磁盘分区、文件系统检查器或低级设备驱动程序等实用程序时，这非常有用。

以下是一个快速示例，说明如何打开和读取原始存储设备：

```cpp
#include
#include
#include

int main() {
    // Open the raw device (replace with the actual device path, e.g.,
    // /dev/sda)

    int fd = open("/dev/sda", O_RDONLY);

    if (fd == -1) {

        std::cerr << "Failed to open the device" << std::endl;

        return 1;

    }

    // Read the first 512 bytes (typically the size of a sector)

    char buffer[512];

    if (read(fd, buffer, sizeof(buffer)) == -1) {

        std::cerr << "Failed to read from device" << std::endl;

        close(fd);

        return 1;

    }

    std::cout << "Read 512 bytes from the device." << std::endl;

    // Print the first 16 bytes in hexadecimal format

    for (int i = 0; i < 16; ++i) {

        std::cout << "0x" << std::hex << (int)(unsigned char)buffer[i] << " ";

    }

    std::cout << std::endl;

    // Close the device

    close(fd);

    return 0;

}
```

在上面的示例中，我们打开原始设备 /dev/ 并读取前 512 字节，这通常对应一个扇区。这是一个在存储设备上执行直接字节级 I/O 的简单示例，让你完全控制如何与硬件交互。

### 简化低级 I/O 流

#### 低级 I/O 流概述

低级 I/O 流是指与文件、套接字和其他系统资源进行直接且无缓冲的交互，通常使用文件描述符或其他系统特定的标识符。C++ 提供了 std::ifstream 和 std::ofstream 等高级 I/O 抽象，用于文件输入/输出操作。这些通常用于文本或二进制数据，提供自动缓冲、类型安全和易用性。另一方面，低级 I/O 操作（例如使用文件描述符的操作）提供了更多的性能控制，但缺乏高级 I/O 的便利性。

使用低级 I/O 流时，我们通常处理原始数据，未格式化且无缓冲。这让我们对数据的处理方式有更多控制，但也需要更多手动管理缓冲区、文件描述符和错误处理。但是，当我们需要与要求 C++ 流式 API（如 std::ostream）的库或应用程序部分交互时，可以通过将低级操作与 C++ 流相结合来简化交互。

要实现这一点，我们需要了解 C++ 流的内部工作原理。在以下示例程序中，我们创建一个自定义流缓冲区类，用于从文件描述符读取和写入。这使我们能够使用 C++ 流进行文件 I/O，同时保留文件描述符提供的低级控制。




### 示例程序：将文件描述符封装在流缓冲区中

下面是实现此功能的方法：

```cpp
#include

#include

#include

#include

// Custom stream buffer that works with file descriptors

class FdStreamBuffer : public std::streambuf {

public:

FdStreamBuffer(int fd) : fd_(fd) {

setg(in_buffer_, in_buffer_, in_buffer_);

setp(out_buffer_, out_buffer_ + buffer_size_);

}

protected:

// Override underflow() to handle reading from the file descriptor

int underflow() override {

    if (gptr() == egptr()) { // Check if the buffer is empty

        ssize_t bytesRead = read(fd_, in_buffer_, buffer_size_);

        if (bytesRead <= 0) {

            return traits_type::eof(); // Return EOF if no more data is available

        }

        setg(in_buffer_, in_buffer_, in_buffer_ + bytesRead);

    }

    return traits_type::to_int_type(*gptr());

}

// Override overflow() to handle writing to the file descriptor

int overflow(int ch) override {

    if (ch != traits_type::eof()) {

        *pptr() = ch;

        pbump(1);

    }

    return sync() == 0 ? ch : traits_type::eof();

}

// Override sync() to flush the buffer to the file descriptor

int sync() override {

    ssize_t bytesWritten = write(fd_, pbase(), pptr() - pbase());

    if (bytesWritten < 0) {

        return -1; // Return -1 on error

    }

    setp(out_buffer_, out_buffer_ + buffer_size_);

    return 0;

}

private:

static constexpr std::size_t buffer_size_ = 1024;

int fd_;

char in_buffer_[buffer_size_];

char out_buffer_[buffer_size_];

};

// Helper function to create an input stream for a file descriptor

std::istream createInputStream(int fd) {

static FdStreamBuffer buffer(fd);

return std::istream(&buffer);

}

// Helper function to create an output stream for a file descriptor

std::ostream createOutputStream(int fd) {

static FdStreamBuffer buffer(fd);

return std::ostream(&buffer);

}

int main() {

// Open a file using file descriptors

int fd = open("example.txt", O_RDWR | O_CREAT, 0644);

if (fd == -1) {

std::cerr << "Failed to open file" << std::endl;

return 1;

}

// Create C++ input and output streams using the custom buffer

std::istream in = createInputStream(fd);

std::ostream out = createOutputStream(fd);

// Write data to the file using the output stream

out << "Writing data using std::ostream with file descriptor integration!" << std::endl;

out.flush(); // Ensure data is written to the file

// Reset the file pointer to the beginning

lseek(fd, 0, SEEK_SET);

// Read data from the file using the input stream

std::string line;

std::getline(in, line);

std::cout << "Read from file: " << line << std::endl;

// Close the file descriptor

close(fd);

return 0;

}
```

在上述程序中，我们创建了一个自定义流缓冲区类 FdStreamBuffer，用于处理底层文件描述符操作。该类重写了 std::streambuf 的关键函数，以管理从文件描述符读取和写入数据，详情如上所述：

#### 使用 ‘underflow()’ 进行读取

当输入缓冲区为空时，会调用此方法。它将数据从文件描述符读入内部缓冲区，并将此数据提供给输入流。如果没有更多数据可读（EOF），它将返回 traits_type::eof() 以指示输入结束。

#### 使用 ‘overflow()’ 进行写入

此方法用于将单个字符写入输出缓冲区。如果缓冲区已满，它会将内容刷新到文件描述符并重置缓冲区。

#### 使用 ‘sync()’ 进行刷新

当输出缓冲区已满或流被显式刷新时，sync() 使用 write() 系统调用将缓冲的数据写入文件描述符。

这种底层控制与高级易用性的整合兼得了两者的优点。你既可以访问原始文件描述符操作，又能享受 C++ 流抽象的灵活性和易用性。这对于既需要性能又需要高级 I/O 处理便利性的应用程序特别有用，例如日志系统、网络服务器和数据处理管道。

### 高级流缓冲区和 IOStream 自定义

我们现在将重点转向掌握流缓冲区管理，特别是在高 I/O 环境中，性能优化至关重要。C++ 流的核心由 std::streambuf 类支持，该类处理实际的输入和输出操作。在高 I/O 环境中（例如文件服务器、网络应用程序或大型数据处理系统），高效的缓冲区管理可以显著影响吞吐量和性能。

在本主题中，我们将首先探讨掌握流缓冲区管理如何优化性能，然后学习如何为特定的 I/O 需求或要求自定义 std::streambuf。

#### 面向性能的流缓冲区管理

在高 I/O 环境中，管理不善的缓冲区会导致频繁且不必要的 I/O 操作，从而降低性能。相反，管理良好的缓冲区将最大限度地减少这些操作，使你能够一次读取或写入更大的数据块，从而降低开销并提高吞吐量。

为了演示这一点，我们将重新审视前一主题中的自定义 FdStreamBuffer 类，并对其进行修改，以便在高 I/O 场景中获得更好的性能。

```cpp
#include

#include

#include

#include

class HighPerformanceStreamBuffer : public std::streambuf {

public:

HighPerformanceStreamBuffer(int fd, std::size_t bufferSize = 8192)

: fd_(fd), buffer_size_(bufferSize), buffer_(new char[bufferSize]) {

setg(buffer_.get(), buffer_.get(), buffer_.get());

setp(buffer_.get(), buffer_.get() + buffer_size_);

}

~HighPerformanceStreamBuffer() {

sync(); // Ensure any pending output is flushed

}

protected:

// Handle reading from the file descriptor into the buffer

int underflow() override {

    if (gptr() == egptr()) { // Check if the get area is empty

        ssize_t bytesRead = read(fd_, buffer_.get(), buffer_size_);

        if (bytesRead <= 0) {

            return traits_type::eof(); // End of file or error

        }

        setg(buffer_.get(), buffer_.get(), buffer_.get() + bytesRead);

    }

    return traits_type::to_int_type(*gptr());

}

// Handle writing from the buffer to the file descriptor

int overflow(int ch) override {

    if (ch != traits_type::eof()) {

        *pptr() = ch;

        pbump(1);

    }

    return sync() == 0 ? ch : traits_type::eof();

}

// Flush the buffer to the file descriptor

int sync() override {

    ssize_t bytesWritten = write(fd_, pbase(), pptr() - pbase());

    if (bytesWritten < 0) {

        return -1; // Error during write

    }

    setp(buffer_.get(), buffer_.get() + buffer_size_);

    return 0;

}

private:

int fd_;

std::size_t buffer_size_;

std::unique_ptr<char[]> buffer_;

};

// Helper functions to create input and output streams

std::istream createHighPerformanceInputStream(int fd, std::size_t bufferSize = 8192) {

static HighPerformanceStreamBuffer buffer(fd, bufferSize);

return std::istream(&buffer);

}

std::ostream createHighPerformanceOutputStream(int fd, std::size_t bufferSize = 8192) {

static HighPerformanceStreamBuffer buffer(fd, bufferSize);

return std::ostream(&buffer);

}

int main() {

// Open a file with file descriptors

int fd = open("largefile.txt", O_RDWR | O_CREAT, 0644);

if (fd == -1) {

std::cerr << "Failed to open file" << std::endl;

return 1;

}

// Create high-performance streams with a large buffer size

std::istream in = createHighPerformanceInputStream(fd, 16384); // 16KB buffer for input

std::ostream out = createHighPerformanceOutputStream(fd, 16384); // 16KB buffer for output

// Writing data to the file

out << "This is a large file. Writing efficiently with a custom stream buffer!" << std::endl;

out.flush(); // Ensure data is written

// Reset file pointer to the beginning

lseek(fd, 0, SEEK_SET);

// Reading data from the file

std::string line;

std::getline(in, line);

std::cout << "Read from file: " << line << std::endl;

// Close the file descriptor

close(fd);

return 0;

}
```




在上面的程序中，我们增强了 FdStreamBuffer 以处理更大的缓冲区大小，这在高I/O环境中非常重要，因为在这些环境中读取或写入小数据块可能会导致性能瓶颈。缓冲区根据 bufferSize 参数动态分配。在 main() 函数中，我们为读取和写入创建了缓冲区大小为 16KB 的高性能输入和输出流。这在处理大文件或高吞吐量环境时显著提高了性能，因为I/O操作被批处理为更大的块。

### 为复杂 I/O 自定义 ‘std::streambuf’

除了为性能管理缓冲区之外，自定义 std::streambuf 还允许您处理标准流类可能无法容纳的独特 I/O 场景。例如，您可能需要：

- 从文件、套接字或内存缓冲区的组合中读取。
- 创建一个从一个源读取并写入另一个源的流缓冲区，例如从文件读取并写入套接字的网络流。
- 在读取或写入数据时操作或过滤数据，例如在将数据写入文件之前对其进行压缩。

为此，我们将创建一个自定义 std::streambuf，它从多个输入源（例如两个不同的文件）读取，并将它们的数据交织到一个流中。

```
#include

#include

#include

#include

// Custom stream buffer to read from two different file descriptors

class InterleavedStreamBuffer : public std::streambuf {

public:

InterleavedStreamBuffer(int fd1, int fd2)

: fd1_(fd1), fd2_(fd2), current_fd_(fd1_) {

setg(buffer_, buffer_, buffer_);

}

protected:

// Read data from the two files in an interleaved manner

int underflow() override {

    if (gptr() == egptr()) { // Buffer is empty

        ssize_t bytesRead = read(current_fd_, buffer_, buffer_size_);

        if (bytesRead <= 0) {

            return traits_type::eof(); // EOF or error

        }

        setg(buffer_, buffer_, buffer_ + bytesRead);

    }

    // Switch between the two file descriptors for interleaved reading

    current_fd_ = (current_fd_ == fd1_) ? fd2_ : fd1_;

    return traits_type::to_int_type(*gptr());

}

private:

static constexpr std::size_t buffer_size_ = 1024;

int fd1_, fd2_;

int current_fd_;

char buffer_[buffer_size_];

};
```

```
// Helper function to create an input stream for interleaved reading

std::istream createInterleavedInputStream(int fd1, int fd2) {

static InterleavedStreamBuffer buffer(fd1, fd2);

return std::istream(&buffer);

}
```

```
int main() {

// Open two files for reading

int fd1 = open("file1.txt", O_RDONLY);

int fd2 = open("file2.txt", O_RDONLY);

if (fd1 == -1 || fd2 == -1) {

    std::cerr << "Failed to open files" << std::endl;

    return 1;
}

// Create an input stream that interleaves data from both files

std::istream in = createInterleavedInputStream(fd1, fd2);

// Read data from the interleaved stream

std::string line;

while (std::getline(in, line)) {

    std::cout << "Interleaved line: " << line << std::endl;
}

// Close file descriptors

close(fd1);

close(fd2);

return 0;

}
```

在上面的程序中，我们创建了一个自定义 InterleavedStreamBuffer，它从两个文件描述符读取，并以交替或交织的方式读取。每次缓冲区为空时，它从一个文件读取数据，然后切换到另一个文件进行下一次读取。这使您可以将多个来源的数据交织到一个输入流中。

无论您是在高I/O环境中优化性能、交织来自多个来源的数据，还是实时转换数据，自定义 std::streambuf 都能让您完全控制应用程序中输入和输出的处理方式。这使您能够构建先进、高效的系统，即使在苛刻条件下也能表现出色。

### 总结

最终，本章深入探讨了 C++ 低级 I/O 操作的内部工作原理，以及如何利用它们对文件处理实现精确控制。主要思想是了解文件描述符以及它们如何允许您直接在字节级别编辑文件。通过动手示例，证明了文件描述符提供了一种更全面的系统级文件操作方式，能够实现高效的读写、对文件偏移量的精确控制以及非阻塞操作。

本章还讨论了高性能 I/O 的缓冲区管理。我们学习了如何使用自定义 std::streambuf 实现将低级文件描述符与更高级别的 C++ 流相结合。本章还介绍了针对特定输入和输出场景自定义 std::streambuf，例如交织来自多个来源的数据以及管理对性能至关重要的流。总体而言，本章提供了关于掌握流缓冲区、优化 I/O 密集型应用程序中的性能以及为特定复杂场景自定义 C++ 流处理的广泛建议。

## 第 4 章：掌握缓冲和异步 IO

### 概述

改进现代应用程序中的数据处理和性能需要扎实掌握本章所涵盖的异步 I/O（输入/输出）操作和缓冲等高级主题。我们首先探讨深度缓冲的机制，它解释了缓冲区如何管理内存和存储设备等各种系统组件之间的数据流。您将更好地理解有效的缓冲策略如何在提高吞吐量的同时降低延迟，确保您的程序高效处理大量数据。

本章随后深入探讨异步（或 async）I/O 操作。在这里，您将学习如何执行非阻塞 I/O，这允许您的程序在数据传输完成时处理其他任务。我们还将通过直接 I/O 推动数据传输的边界。最后，本章展示了如何使用异步流实现 I/O 性能，这将异步操作的优势与基于流的应用程序中的高效数据处理相结合。

### 深入了解深度缓冲机制

在许多应用程序中，I/O 操作是一个重大瓶颈，因为磁盘和网络等设备比 CPU 和内存慢得多。适当的缓冲区管理允许系统以更大的数据块传输数据，减少系统调用的数量，从而提高性能。在本节中，我们将深入探讨缓冲的工作原理，重点介绍如何调整缓冲区大小并应用不同策略，以优化各种 I/O 操作的性能。

### 缓冲技术

根据 I/O 操作的类型和系统的性能要求，可以使用多种缓冲策略。这些包括：

#### 全缓冲

在全缓冲中，数据存储在缓冲区中，直到缓冲区满，然后在单个操作中写入或读取 I/O 设备。这通过一次性传输更大的数据块来最小化 I/O 操作的数量，减少与频繁系统调用相关的开销。

#### 行缓冲

此技术主要用于基于文本的 I/O，其中缓冲区在处理每行后被刷新。这通常用于交互式应用程序，在这些应用程序中，每行输入后都需要即时反馈（例如在命令行程序中）。

#### 无缓冲

在无缓冲（或不带缓冲）I/O 中，数据在应用程序和 I/O 设备之间直接传输。虽然这提供了对 I/O 操作的最直接控制，但代价是频繁的较小数据传输，这可能会对性能产生负面影响。

缓冲区大小在缓冲效率中起着关键作用。如果缓冲区太小，程序将频繁暂停以在缓冲区和 I/O 设备之间传输数据，导致更高的开销。另一方面，如果缓冲区太大，内存使用量可能会不必要地增加，刷新数据前的延迟可能会变得过大。

### 示例程序：调整缓冲区大小以优化 I/O

在这里，我们将创建一个读取和写入文件数据的程序，调整缓冲区大小以查看其对性能的影响。我们将使用 std::setvbuf() 函数，该函数允许您控制 C++ 中 FILE 流的缓冲模式和大小。

```
#include
```





```cpp
#include <cstdio> // For FILE and setvbuf()

#include <cstdlib> // For malloc()

#include <chrono> // For measuring performance
#include <iostream> // For std::cerr, std::cout
#include <cstring> // For std::strlen

void write_data(FILE* file, const char* data, size_t data_size) {
    size_t written = fwrite(data, sizeof(char), data_size, file);

    if (written != data_size) {
        std::cerr << "Failed to write all data!" << std::endl;
    }
}

int main() {
    const char* file_name = "buffer_test.txt";

    const char* data = "This is some data being written to the file.";

    size_t data_size = std::strlen(data);

// Open the file for writing
FILE* file = fopen(file_name, "w");

if (!file) {

    std::cerr << "Failed to open file!" << std::endl;

    return 1;

}

// Set the buffer size to 4KB

size_t buffer_size = 4096;

char* buffer = static_cast<char*>(std::malloc(buffer_size));

// Measure the time taken for full buffering with a custom buffer size

auto start = std::chrono::high_resolution_clock::now();

if (setvbuf(file, buffer, _IOFBF, buffer_size) != 0) { // Full buffering mode
    std::cerr << "Failed to set buffer!" << std::endl;

    return 1;
}

write_data(file, data, data_size);

fflush(file); // Ensure data is written to disk

auto end = std::chrono::high_resolution_clock::now();

std::chrono::duration<double> full_buffer_duration = end - start;

std::cout << "Full buffering (4KB) time: " <<
full_buffer_duration.count() << " seconds" << std::endl;

// Reset file for next test

fclose(file);

file = fopen(file_name, "w");

// Line buffering test

start = std::chrono::high_resolution_clock::now();

if (setvbuf(file, buffer, _IOLBF, buffer_size) != 0) { // Line buffering mode
    std::cerr << "Failed to set buffer!" << std::endl;

    return 1;
}

write_data(file, data, data_size);

fflush(file); // Ensure data is written to disk

end = std::chrono::high_resolution_clock::now();

std::chrono::duration<double> line_buffer_duration = end - start;

std::cout << "Line buffering (4KB) time: " <<
line_buffer_duration.count() << " seconds" << std::endl;

// Reset file for next test

fclose(file);

file = fopen(file_name, "w");

// No buffering test

start = std::chrono::high_resolution_clock::now();

if (setvbuf(file, nullptr, _IONBF, 0) != 0) { // No buffering mode
    std::cerr << "Failed to set buffer!" << std::endl;

    return 1;
}

write_data(file, data, data_size);

fflush(file); // Ensure data is written to disk

end = std::chrono::high_resolution_clock::now();

std::chrono::duration<double> no_buffer_duration = end - start;

std::cout << "No buffering time: " << no_buffer_duration.count() << " seconds" << std::endl;

// Clean up

fclose(file);

std::free(buffer);

return 0;
}
```

在上述代码中，

程序使用 setvbuf() 来更改 FILE 流的缓冲模式。共有三种缓冲模式：

_IOFBF 用于全缓冲（仅当缓冲区满时才刷新缓冲区），_IOLBF 用于行缓冲（每输出一行后刷新缓冲区），_IONBF 用于无缓冲（数据直接写入 I/O 设备）。

我们使用 std::malloc() 手动分配一个 4KB（4096 字节）的缓冲区，并在全缓冲和行缓冲模式下将其传递给 setvbuf()。这样我们可以控制缓冲区大小并评估其对性能的影响。

程序使用 std::chrono 记录每次操作的持续时间，来测量每种缓冲模式所需的时间。这有助于说明缓冲区大小和模式如何影响 I/O 操作期间的性能。程序在每种缓冲模式下都会向文件写入一个小字符串。写入后，它会调用 fflush() 以确保任何缓冲的数据都被刷新到磁盘。

运行此程序时，您应根据缓冲模式观察到不同的性能特征：

- 全缓冲 (4KB)：全缓冲通过在缓冲区中累积数据直到其满，来最大限度地减少写入磁盘的次数。这通常是大型 I/O 操作中最高效的模式，因为它减少了频繁系统调用的开销。

- 行缓冲 (4KB)：行缓冲在每个换行符后强制刷新，这在交互式应用中很有用，但由于写入更频繁，可能会降低大型 I/O 操作的性能。

- 无缓冲：在无缓冲模式下，每个写入操作都会立即传输到磁盘，没有任何中间缓冲。这会导致许多小写入操作，可能会严重降低性能，尤其是在 I/O 为瓶颈的系统中。

### 异步 I/O 示例

### 异步 I/O 概述

异步 I/O（也称为 async I/O）允许程序在不阻塞主线程的情况下并发处理多个 I/O 任务。这在高性能和实时应用中非常有用，在这些应用中，I/O 操作（例如从文件或网络套接字读取或写入）可能会因等待外部系统或资源而变慢。现在，掌握异步 I/O 的关键是理解非阻塞 I/O 的工作原理，我们在上一章中已经学习过。在这里，我们将使用 select() 和 epoll() 等系统调用来实现非阻塞 I/O，以构建一个简单的异步 I/O 系统。

在深入实现之前，我们将简要概述异步 I/O 背后的基本概念：

I/O 多路复用 为了并发处理多个 I/O 流，我们使用 select() 和 epoll() 等多路复用机制。这些系统调用允许我们同时监控多个文件描述符（代表文件、套接字等），并在其中一个准备好进行读取或写入时做出反应。

事件驱动编程：异步 I/O 通常遵循事件驱动模型，程序会等待事件（例如数据准备好可读）并相应做出反应，而不是持续轮询或在 I/O 操作上阻塞。

### 示例程序：使用 select() 的非阻塞 I/O

我们将首先使用 select() 系统调用实现一个简单的非阻塞 I/O 系统。select() 允许我们监控多个文件描述符（例如套接字或文件），并等待其中一个或多个准备好进行 I/O 操作。一旦文件描述符准备就绪（例如，有数据可读），我们就可以在不阻塞整个程序的情况下处理 I/O。

在上述示例脚本中，我们将使用非阻塞 I/O 同时从多个文件描述符读取数据，模拟程序并发处理多个 I/O 流的场景。我们将使用 O_NONBLOCK 标志将文件描述符设置为非阻塞模式。

```cpp
#include <iostream> // For std::cerr, std::cout

#include <fcntl.h> // For open() and O_NONBLOCK

#include <unistd.h> // For read(), write(), and close()

#include <sys/select.h> // For select()

#include <cstring> // For memset()
#include <algorithm> // For std::max

int main() {

// Open two files for reading (use non-blocking mode)

int fd1 = open("file1.txt", O_RDONLY | O_NONBLOCK);

int fd2 = open("file2.txt", O_RDONLY | O_NONBLOCK);

if (fd1 == -1 || fd2 == -1) {

    std::cerr << "Failed to open files in non-blocking mode" << std::endl;

    return 1;

}

// Set up the file descriptor set for select()

fd_set readfds;

int max_fd = std::max(fd1, fd2); // We need the highest file descriptor value for select()

char buffer[256]; // Buffer to store the data read from the files

bool fd1_done = false, fd2_done = false; // Flags to track if files are done

// Main loop to monitor both files for reading

while (!fd1_done || !fd2_done) {

FD_ZERO(&readfds); // Clear the set

if (!fd1_done) FD_SET(fd1, &readfds); // Add fd1 to the set if not done

if (!fd2_done) FD_SET(fd2, &readfds); // Add fd2 to the set if not done

// Use select() to wait until one of the file descriptors is ready to read

int activity = select(max_fd + 1, &readfds, nullptr, nullptr, nullptr);

if (activity == -1) {

    std::cerr << "Error with select()" << std::endl;

    break;

}

// Check if fd1 is ready to read

if (FD_ISSET(fd1, &readfds)) {

    ssize_t bytesRead = read(fd1, buffer, sizeof(buffer) - 1);

    if (bytesRead > 0) {

        buffer[bytesRead] = '\0'; // Null-terminate the buffer

        std::cout << "Read from file1.txt: " << buffer << std::endl;

    } else if (bytesRead == 0) {

        fd1_done = true; // End of file

        std::cout << "file1.txt is done." << std::endl;

    } else {

        std::cerr << "Error reading from file1.txt" << std::endl;

    }

}

// Check if fd2 is ready to read

if (FD_ISSET(fd2, &readfds)) {

    ssize_t bytesRead = read(fd2, buffer, sizeof(buffer) - 1);

    if (bytesRead > 0) {
```


buffer[bytesRead] = '\0';

std::cout << "Read from file2.txt: " << buffer << std::endl;

} else if (bytesRead == 0) {

    fd2_done = true; // End of file

    std::cout << "file2.txt is done." << std::endl;

} else {

    std::cerr << "Error reading from file2.txt" << std::endl;

}

}

// Clean up

close(fd1);

close(fd2);

return 0;
}
```

在上述代码片段中，

我们使用 `O_NONBLOCK` 标志以非阻塞模式打开两个文件。这样程序可以在不等待 `read()` 系统调用完成的情况下继续运行。如果没有可用数据，`read()` 会立即返回而不会阻塞。

然后我们使用 `select()` 系统调用来监控两个文件描述符，`select()` 允许我们检查任何文件描述符是否准备好进行读取、写入或是否遇到了错误。程序在 `select()` 上阻塞，直到其中一个文件描述符准备就绪。

接下来，在循环内部，我们使用 `FD_SET()` 将文件描述符添加到 `select()` 监控可读性的 `readfds` 集合中。当 `select()` 返回时，我们使用 `FD_ISSET` 检查哪个文件描述符准备就绪。如果 `fd1` 或 `fd2` 准备就绪，我们从中读取并处理数据。

最后，`read()` 系统调用尝试在不阻塞的情况下从文件读取数据。如果有数据可用，它将读取到缓冲区并打印结果。如果文件已读完（即没有更多数据可读），我们设置一个标志以停止监控该文件。

这种方法演示了如何在单线程中使用非阻塞 I/O 并发处理多个 I/O 任务，而在等待数据可用时不阻塞程序。这在服务器应用程序中特别有用，因为多个客户端可能同时连接，或者在对响应性要求严格的实时系统中。

### 示例程序：带网络套接字的非阻塞 I/O

前一个示例涉及文件，但非阻塞 I/O 在网络编程中特别有用，因为与客户端和服务器的通信可能涉及不可预测的延迟。在这里，我们将演示如何将非阻塞 I/O 与套接字一起使用，使服务器能够同时处理多个客户端。

```
#include
#include
#include
#include
#include
#include
#include
int main() {
  // Create a TCP socket
  int server_fd = socket(AF_INET, SOCK_STREAM, 0);

  if (server_fd == -1) {
      std::cerr << "Failed to create socket" << std::endl;
      return 1;
  }

  // Bind the socket to a port
  sockaddr_in server_addr{};

  server_addr.sin_family = AF_INET;
  server_addr.sin_port = htons(8080);
  server_addr.sin_addr.s_addr = INADDR_ANY;

  if (bind(server_fd, (struct sockaddr*)&server_addr, sizeof(server_addr))
  == -1) {
      std::cerr << "Failed to bind socket" << std::endl;
      close(server_fd);
      return 1;
  }

  // Listen for incoming connections

  if (listen(server_fd, 5) == -1) {

  std::cerr << "Failed to listen on socket" << std::endl;

  close(server_fd);

  return 1;

  }

  // Set the server socket to non-blocking mode

  fcntl(server_fd, F_SETFL, O_NONBLOCK);

  fd_set readfds;

  int max_fd = server_fd;

  sockaddr_in client_addr{};

  socklen_t client_len = sizeof(client_addr);

  std::cout << "Server is listening on port 8080..." << std::endl;

  // Main loop to handle incoming connections and data

  while (true) {
      FD_ZERO(&readfds);

      FD_SET(server_fd, &readfds);

      // Monitor the server socket for new connections

      int activity = select(max_fd + 1, &readfds, nullptr, nullptr, nullptr);

      if (activity == -1) {
          std::cerr << "Error with select()" << std::endl;

          break;
      }

      // Check if the server socket is ready to accept a new connection

      if (FD_ISSET(server_fd, &readfds)) {

      int client_fd = accept(server_fd, (struct sockaddr*)&client_addr,
      &client_len);

      if (client_fd == -1) {
          std::cerr << "Failed to accept connection" << std::endl;
      } else {
          // Set the client socket to non-blocking mode

          fcntl(client_fd, F_SETFL, O_NONBLOCK);

          std::cout << "New client connected" << std::endl;

          // Handle the client connection

          close(client_fd);

      }
      }
  }

  // Close the server socket

  close(server_fd);

  return 0;
}
```

在上述脚本中，

我们创建一个 TCP 服务器套接字，并使用带有 `O_NONBLOCK` 标志的 `fcntl()` 将其设置为非阻塞模式。这样服务器可以在不阻塞的情况下继续处理。类似于文件示例，我们使用 `select()` 监控服务器套接字的新连接。当客户端尝试连接时，`select()` 返回，我们调用 `accept()` 来建立连接。在非阻塞模式下，`accept()` 会立即返回，即使没有客户端在等待。一旦客户端连接，我们也可以将客户端的套接字设置为非阻塞模式，使服务器能够处理多个客户端，而不会在任何一个客户端的 I/O 上阻塞。

这种方法适用于可扩展的高性能服务器，能够并发处理多个客户端。使用非阻塞 I/O 和 `select()` 有助于管理多个连接，而无需为每个客户端专门分配一个线程或进程。

通过此，我们学会了设计能够并发处理多个 I/O 任务的系统，尤其是在高性能或实时环境中。这些技术构成了可扩展服务器、网络应用程序以及任何需要高效 I/O 管理的系统的基础。

### 使用 Direct IO 推动数据传输极限

#### 什么是 Direct I/O？

在学习如何管理异步 I/O 之后，现在我们转向 Direct I/O 以及内存映射 I/O（MMIO）和零拷贝机制等高级技术，这些技术提供了更高效的数据传输方法。

在典型的 I/O 操作中，数据会经过操作系统的缓冲区缓存，在写入磁盘或从磁盘读取之前暂时存储在那里。虽然这对大多数通用应用程序很高效，但在某些情况下，绕过这些缓冲区并直接访问磁盘或设备可以显著提高性能。

Direct I/O 允许我们绕过操作系统的缓存机制，直接从磁盘写入或读取数据。这可以减少内存使用（因为不需要在内核缓冲区中额外复制数据），并提高性能，特别是在应用程序已经自行处理缓冲的情况下。

在 Linux 系统中，可以通过使用 `O_DIRECT` 标志打开文件来实现直接 I/O。但是，使用 `O_DIRECT` 有特定要求，例如确保缓冲区大小和对齐方式与设备的块大小匹配。

### 示例程序：在文件操作中使用 Direct I/O

我们将首先修改程序中的 I/O 操作以使用直接 I/O，绕过内核缓存。

```
#include

#include // For open() and O_DIRECT

#include // For read(), write(), close()

#include // For memset()

#include // For posix_memalign()

int main() {

const char* filename = "direct_io.test.bin";

// Open the file using O_DIRECT to enable Direct I/O

int fd = open(filename, O_RDWR | O_CREAT | O_DIRECT, 0644);

if (fd == -1) {

std::cerr << "Failed to open file with O_DIRECT" << std::endl;
return 1;
}

// Buffer size must be aligned to the file system's block size for
O_DIRECT
size_t block_size = 4096; // Assuming a 4KB block size
char* buffer;

// Allocate memory aligned to the block size
if (posix_memalign(reinterpret_cast<void**>(&buffer), block_size, block_size)
!= 0) {
std::cerr << "Failed to allocate aligned buffer" << std::endl;
close(fd);
return 1;
}

// Fill the buffer with some data

memset(buffer, 0xAB, block_size);

// Write data to the file using Direct I/O

ssize_t bytes_written = write(fd, buffer, block_size);

if (bytes_written == -1) {

std::cerr << "Failed to write using Direct I/O" << std::endl;

free(buffer);

close(fd);

return 1;

}

std::cout << "Wrote " << bytes_written << " bytes using Direct I/O" <<
std::endl;

// Reset file pointer

lseek(fd, 0, SEEK_SET);

// Read data from the file using Direct I/O
```




```cpp
ssize_t bytes_read = read(fd, buffer, block_size);

if (bytes_read == -1) {

std::cerr << "Failed to read using Direct I/O" << std::endl;

free(buffer);

close(fd);

return 1;

}

std::cout << "Read " << bytes_read << " bytes using Direct I/O" << std::endl;

// Clean up

free(buffer);

close(fd);

return 0;

}
```

Here, in this example,

The file is opened with the O_DIRECT flag, which enables direct I/O.
This bypasses the operating system's buffer cache and writes or reads data
directly to/from disk.

We use posix_memalign() to ensure the buffer is aligned. The buffer is
then filled with some data (in this case, 0xAB) to demonstrate writing
with direct I/O.

Because we are bypassing the kernel cache, data is written directly to and
read directly from disk. The program demonstrates how to allocate aligned
memory, perform the operations, and clean up afterward.

This approach avoids the overhead associated with the buffer cache and is
particularly useful for high-performance applications like databases,
where the application already manages its own cache or buffering.

### 使用内存映射 I/O

Memory-mapped I/O (MMIO) is another advanced technique used for
efficient data transfer. MMIO maps the contents of a file or a portion of a
file directly into the process's memory space. This allows you to access
file data as if it were part of memory, bypassing the need for explicit read
or write system calls.

MMIO is particularly useful for working with large files or datasets, as it
avoids the need to load the entire file into memory and instead loads pages
on demand. It also reduces the overhead of multiple system calls, as you
access the file through regular memory access.

```cpp
#include
#include
#include // For mmap() and munmap()
#include // For close()
#include // For fstat()
int main() {
const char* filename = "mmap_test.bin";
// Open the file for reading and writing
int fd = open(filename, O_RDWR | O_CREAT, 0644);
if (fd == -1) {
std::cerr << "Failed to open file" << std::endl;
return 1;
}

// Set the file size (we will use 4KB for this example)

size_t file_size = 4096;

if (ftruncate(fd, file_size) == -1) {

std::cerr << "Failed to set file size" << std::endl;

close(fd);

return 1;

}

// Memory-map the file

void* mapped_memory = mmap(nullptr, file_size, PROT_READ |
PROT_WRITE, MAP_SHARED, fd, 0);

if (mapped_memory == MAP_FAILED) {

std::cerr << "Failed to memory-map the file" << std::endl;
close(fd);
return 1;
}

// Write data to the memory-mapped region

std::memset(mapped_memory, 0xAA, file_size);

std::cout << "Wrote to memory-mapped file using memset" <<
std::endl;

// Synchronize changes to the file

if (msync(mapped_memory, file_size, MS_SYNC) == -1) {

std::cerr << "Failed to sync changes to file" << std::endl;
}

// Read back the data

char* data = reinterpret_cast<char*>(mapped_memory);

std::cout << "First byte of mapped file: 0x" << std::hex << (int)
(unsigned char)data[0] << std::endl;

// Unmap the memory

if (munmap(mapped_memory, file_size) == -1) {

    std::cerr << "Failed to unmap memory" << std::endl;

}

// Clean up

close(fd);

return 0;

}
```

In this program,

We use mmap() to map the file into memory. This allows us to access the file as if it were part of the process's address space. The file is opened with read and write permissions, and we specify the MAP_SHARED flag, meaning that changes to the memory-mapped region are reflected in the file.

Using memset, we write data directly to the memory-mapped region. This avoids the need for explicit write() system calls, as changes to the memory region

are automatically propagated to the file.
After writing to the memory-mapped region, we use msync() to ensure
that changes are written to disk. Without it, the changes may remain in
memory until the system decides to flush them.
And, to read data from the file, we simply access the mapped memory as
we would any other memory block. This allows for fast, efficient access to
the file's contents without the overhead of I/O system calls.

Finally, we use munmap() to unmap the file and release the memory. By
mapping a file into memory, you reduce the overhead of multiple read and
write system calls and take advantage of the system's memory
management mechanisms for efficient data access.

### 零拷贝机制

Zero-copy mechanisms aim to eliminate this overhead by minimizing the
number of times data is copied between the application and the kernel.
With zero-copy, data is transferred directly between the I/O device and the
application's memory, reducing CPU usage and improving performance.
One common use case for zero-copy is in network socket programming,
where data needs to be transferred from a file to a network socket without
copying it into the application's memory.

On Linux, the sendfile() system call is an example of a zero-copy
mechanism. It allows you to transfer data from a file descriptor directly to
a socket, bypassing the user-space memory and reducing the number of
copies.

```cpp
#include

#include

#include // For sendfile()

#include // For open(), close()

int main() {

const char* filename = "file_to_send.bin";

// Open the file to read

int input_fd = open(filename, O_RDONLY);

if (input_fd== -1) {

std::cerr << "Failed to open file" << std::endl;

return 1;

}

// Create a dummy output file (simulating a socket)

int output_fd = open("output_file.bin", O_WRONLY | O_CREAT,
0644);

if (output_fd == -1) {

std::cerr << "Failed to open output file" << std::endl;

close(input_fd);

return 1;
}

// Get the size of the input file

off_t file_size = lseek(input_fd, 0, SEEK_END);

lseek(input_fd, 0, SEEK_SET); // Reset file pointer to the beginning

// Transfer the data from the input file to the output file using sendfile()

ssize_t bytes_sent = sendfile(output_fd, input_fd, nullptr, file_size);

if (bytes_sent == -1) {
std::cerr << "Failed to send file using sendfile()" << std::endl;

close(input_fd);

close(output_fd);

return 1;
}

std::cout << "Sent " << bytes_sent << " bytes using zero-copy
sendfile()" << std::endl;

// Clean up

close(input_fd);

close(output_fd);

return 0;
}
```

In the above program, we use the sendfile() system call to transfer data
from the input file directly to the output file (or network socket). This

avoids copying the data into the application’s memory, resulting in faster,
more efficient data transfers.

All these advanced mechanisms like Direct I/O, memory-mapped I/O, and
zero-copy allow you to bypass traditional I/O layers, minimize overhead,
and achieve fast, low-latency data transfers.

### I/O Performance with Asynchronous Streams

Coroutines are introduced in C++20 and offer a more streamlined approach to asynchronous programming by allowing functions to be paused and resumed without blocking the main execution thread. These coroutines provide an elegant solution for handling asynchronous operations, such as non-blocking I/O, without the complexity of threads or callbacks. When combined with asynchronous I/O, coroutines enable us to handle I/O efficiently without halting the rest of the application.

Here in this section, we will start with the basics of coroutines and then move on to a practical demonstration of how to use them for asynchronous I/O operations.

### Coroutines Overview

At the heart of coroutines is the ability to suspend a function’s execution and later resume it. This is particularly useful in I/O operations where waiting for data to be available (whether from a file or network socket) can be time-consuming. Coroutines allow the program to continue executing other tasks while waiting for the I/O operation to complete.

In C++, a coroutine function is declared using the co_await or co_return keywords. These keywords mark points in the function where execution can be suspended and resumed. They are:



这将挂起协程，直到被等待的操作完成，然后恢复执行。

这将挂起协程并向调用者返回一个值，该值可用于生成一系列值。

这将终止协程，并可选地返回一个最终值。

协程需要一个“承诺类型”，这是一种返回类型，定义了协程在挂起和恢复时的行为。在许多情况下，可以根据用例创建更专业的类型。

### 示例程序：使用协程进行异步 I/O

我们将深入一个实际示例，其中使用协程执行异步文件读取。该程序将异步读取文件而不阻塞主线程，从而在等待 I/O 完成时允许其他任务继续进行。

```
#include
#include
#include
#include
#include

#include

#include

// A custom coroutine return type

struct AsyncRead {

struct promise_type;

using handle_type = std::coroutine_handle;

handle_type coro_handle;

AsyncRead(handle_type h) : coro_handle(h) {}

~AsyncRead() {

if (coro_handle) coro_handle.destroy();

}

std::string get() {

return coro_handle.promise().result;

}

struct promise_type {

std::string result;

auto get_return_object() {

    return AsyncRead{handle_type::from_promise(*this)};

}

std::suspend_always initial_suspend() { return {}; }

std::suspend_always final_suspend() noexcept { return {}; }

void return_value(std::string value) {

    result = std::move(value);

}

void unhandled_exception() {

    std::exit(1);

}

}

};

// Simulates an asynchronous file read operation using a coroutine

AsyncRead async_read_file(const std::string& filename) {
    std::ifstream file(filename);

    if (!file.is_open()) {
        co_return "Error: Could not open file";
    }

    std::string content((std::istreambuf_iterator<char>(file)),
                         std::istreambuf_iterator<char>());

    co_return content;
}

// Coroutine-aware function that waits for asynchronous I/O without blocking

std::future perform_async_io(const std::string& filename) {

    std::cout << "Starting asynchronous file read..." << std::endl;

    AsyncRead read_result = co_await std::async(std::launch::async,
        async_read_file, filename);

    // Simulate doing other work while file reading is happening

    std::cout << "Doing other tasks while waiting for file read..." <<
        std::endl;

    std::this_thread::sleep_for(std::chrono::seconds(2));

    std::cout << "File content read asynchronously: \n" << read_result.get()
        << std::endl;

}

int main() {

    // Start the asynchronous I/O task

    std::future io_task = perform_async_io("test_file.txt");

    // Simulate doing other work in the main thread

    for (int i = 0; i < 5; ++i) {

    std::cout << "Main thread doing work: " << i << std::endl;
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    }

    // Wait for the async task to complete

    io_task.get();

    return 0;

}
```

在上述示例中，当 async_read_file 协程遇到 co_await 时，它将挂起执行，直到文件内容完全读取完毕。程序的其余部分继续运行，当读取操作完成时，协程恢复并返回结果。perform_async_io() 函数使用 co_await 异步等待文件读取完成。与此同时，主线程可以自由执行其他工作而无需阻塞。

### 总结

总之，本章介绍了中级和高级输入/输出（I/O）技术，重点介绍了缓冲、异步操作和直接数据传输。本章首先深入探讨了缓冲机制，展示了如何针对 I/O 操作优化不同的缓冲策略。实际示例表明，缓冲区大小以及完全缓冲、行缓冲和无缓冲等方法如何影响数据处理效率。

接着介绍了异步 I/O 操作，演示了如何使用非阻塞 I/O 在不阻塞主执行线程的同时处理多个 I/O 任务。本章展示了如何使用 select() 和非阻塞文件描述符等机制的异步 I/O，可以显著提高应用程序的响应能力，尤其是在实时和高性能环境中。

此外，本章还讨论了使用直接 I/O 绕过传统 I/O 层，从而实现更快、更高效的数据传输。最后，本章介绍了如何使用协程执行异步 I/O，而不会导致主线程崩溃。这些方法为开发能够处理复杂 I/O 工作负载的高度响应、高效系统提供了见解。

## 第 5 章：深入内存管理

### 概述

本章转向高级内存管理技术，以及用于优化现代应用程序中内存分配、管理和访问方式的工具。目标是通过深入探讨关键的内存优化策略，并了解 C++ 中用于有效管理内存的强大功能，帮助你超越典型的内存处理方法。我们将首先探讨如何操纵内存布局，以便更好地控制数据存储，提高速度和内存使用效率。这涉及理解数据对齐、填充以及以减少开销并提高性能的方式安排数据结构。

接下来，我们将探索 std::string 的功能，并重点介绍它们在内存使用和效率方面的差异。本节将指导你在不同场景下何时使用每种类型，以提高应用程序的性能。最后，我们将深入探讨智能指针及其如何帮助自动管理内存、防止内存泄漏，并实现内存资源的安全共享。

### 操纵内存布局

在 C++ 中，数据在内存中的布局不仅影响内存使用，还影响性能，尤其是在处理 CPU 缓存时。优化内存布局涉及在内存中对齐数据结构，以消除填充、提高访问速度，并确保数据被高效存储和检索。此过程对于优化处理大量数据或需要快速计算的程序（如游戏引擎、高性能计算或实时系统）至关重要。

另外，内存布局优化主要关注三个概念：填充和缓存行优化。这些技术可以帮助减少内存访问时间、消除浪费的内存，并更好地利用 CPU 缓存，从而实现更快的执行和更高效的内存使用。

### 内存对齐

内存对齐是指确保数据结构存储在内存地址为其大小倍数的位置的过程。这一点很重要，因为大多数现代处理器以块（通常一次 4、8 或 16 字节）从内存获取数据，未对齐的内存访问可能会导致额外开销，因为处理器必须执行多次内存获取才能访问未对齐的数据。

例如，在 64 位系统上，64 位整数理想情况下应对齐到 8 字节的倍数地址。如果该整数未对齐，处理器可能需要执行两次内存访问，一次访问整数的每个未对齐部分，这会降低性能。

### 消除填充

当数据结构未正确对齐时，编译器通常会在成员之间插入填充字节以确保正确对齐。填充确保每个成员都放置在满足其对齐要求的地址上，但也会导致内存浪费。消除填充涉及以一种方式安排结构的成员，使所需的填充最少，从而减少内存使用。

例如，如果你有一个结构体，其中 char（1 字节）后跟 int（4 字节），编译器可能会在 char 和 int 之间插入 3 个填充字节，以确保 int 对齐到 4 字节边界。通过重新排序成员，使 int 在 char 之前，可以消除填充。

### 缓存行优化

现代处理器使用缓存来加速内存访问。数据以称为缓存行的块加载到 CPU 缓存中，缓存行通常为 64 字节大小。缓存行优化涉及在内存中组织数据，使频繁访问的数据存储在同一缓存行中。这减少了缓存未命中并提高了整体性能，因为 CPU 可以更高效地从缓存获取数据。

如果经常一起访问的数据分布在多个缓存行中，处理器将需要执行额外的内存获取，这会增加延迟。通过将相关数据保留在同一缓存



行，你可以最大限度地减少缓存未命中数并提高内存访问速度。

### 示例程序：优化内存布局

我们将考虑内存访问速度至关重要的情况。
假设我们正在处理一个模拟程序，该程序处理大量
Particle 对象数组，每个 Particle 都有位置、速度和
标识符。访问和更新这些粒子的速度对于保持模拟的高性能至关重要。

下面是一个未进行内存优化的基本 Particle 结构：

```cpp
#include <iostream>

struct Particle {
    char id;     // 1 byte

    double x, y, z; // 8 bytes each for position

    double vx, vy, vz; // 8 bytes each for velocity
};

int main() {
    std::cout << "Size of Particle: " << sizeof(Particle) << " bytes" << std::endl;

    return 0;
}
```

在此结构中，char 成员后面跟着三个用于位置的 double 成员和三个用于速度的 double 成员。由于 double 需要 8 字节对齐，编译器可能会在 char 后插入填充，以确保 double 成员正确对齐。

我们将检查此结构的大小，并通过消除填充、高效对齐成员和改善缓存使用来对其进行优化。

### 检查大小和对齐

当你运行上述代码时，你会发现由于填充，Particle 结构的大小大于预期：

Particle 的大小：56 字节

虽然我们预期结构大小为 49 字节，但编译器在 char id 后添加了 7 字节的填充，以对齐 double 成员。

### 优化内存布局

我们可以通过重新排序成员来改善内存布局。由于 double 成员需要 8 字节对齐，将所有 double 成员放在一起并将 char id 移到结构末尾将减少填充。我们将更新结构：

```cpp
#include <iostream>

struct Particle {
    double x, y, z; // 8 bytes each for position

    double vx, vy, vz; // 8 bytes each for velocity

    char id; // 1 byte (moved to the end)
};

int main() {
    std::cout << "Size of Optimized Particle: " << sizeof(Particle) << " bytes" << std::endl;
    return 0;
}
```

现在，结构的大小应已优化：

优化后的 Particle 大小：49 字节

### 缓存行优化

接下来，我们将考虑缓存行优化。由于缓存行通常为 64 字节大小，我们需要确保相关数据在此限度内。我们可以将位置和速度成员分组到单独的结构中，这些结构可以放入一个缓存行：

```cpp
#include <iostream>

struct Position {
    double x, y, z; // 24 bytes total
};

struct Velocity {
    double vx, vy, vz; // 24 bytes total
};

struct Particle {
    Position pos; // 24 bytes for position
    Velocity vel; // 24 bytes for velocity
    char id; // 1 byte
};

int main() {
    std::cout << "Size of Cache-Optimized Particle: " << sizeof(Particle)
              << " bytes" << std::endl;
    return 0;
}
```

在上述代码中，位置和速度数据都被分组到单独的结构中，这些结构可以整齐地放入一个缓存行。这确保当程序访问 pos 和 vel 数据时，CPU 很可能在一次内存访问中获取整个结构，从而减少缓存未命中并提高性能。

### 对齐和编译器特定优化

我们还可以使用编译器特定的属性或指令来显式控制对齐。例如，在 GCC 或 Clang 上，我们可以使用 alignas 说明符来确保我们的结构按特定边界对齐，从而确保更好的内存访问：

```cpp
#include <iostream>

struct alignas(64) Particle {
    double x, y, z; // 24 bytes for position
    double vx, vy, vz; // 24 bytes for velocity
    char id;  // 1 byte
};

int main() {
    std::cout << "Size of Aligned Particle: " << sizeof(Particle) << " bytes" << std::endl;
    return 0;
}
```

在此示例中，alignas(64) 指令确保每个 Particle 按 64 字节边界对齐，这非常适合缓存行优化。通过对齐、消除填充和缓存行优化来操纵内存布局，我们可以显著提高依赖高效内存访问的应用程序的性能。

### 深入 ‘std::string’ 和 ‘std::string_view’

标准库提供了两个用于处理字符串的强大工具：std::string 和 std::string_view。虽然 std::string 是一个完全动态的字符串容器，管理自己的内存，但 std::string_view 是一个轻量级的非拥有式字符串视图，在处理现有字符串数据时允许更快的操作。

在这里，我们将演示如何在这两种类型在不同场景中的应用，以优化内存使用和性能。

### ‘std::string’ 与 ‘std::string_view’

在深入代码之前，了解 std::string 和 std::string_view 之间的核心差异很重要：

std::string：这是一个完全动态的字符串类，拥有自己的内存。它自动处理内存分配、释放和调整大小。然而，由于这种内存管理，复制或连接 std::string 对象等操作可能代价高昂，尤其是在对性能敏感的应用程序中。

std::string_view：C++17 引入的 std::string_view 提供了一个轻量级的非拥有式字符串视图。它不管理内存或修改字符串数据，这使得在不需要修改字符串的场景中，它更快、更高效。由于它不拥有字符串的内存，因此需要确保底层字符串在 string_view 对象的生命周期内保持有效。

### 示例程序：集成 ‘std::string’ 和 ‘std::string_view’

现在，我们将在需要字符串所有权的情况下使用 std::string（例如，存储或修改 ID），并在需要快速访问字符串而无需复制或修改它的场景中使用 std::string_view。

下面是我们如何扩展 Particle 结构以处理字符串 ID：

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <string_view>

struct Position {
    double x, y, z; // Position in 3D space
};

struct Velocity {
    double vx, vy, vz; // Velocity in 3D space
};

struct Particle {
    Position pos;
    Velocity vel;
    std::string id; // Use std::string for ownership

    Particle(const std::string& id_value, double x, double y, double z,
             double vx, double vy, double vz)
        : id(id_value), pos{x, y, z}, vel{vx, vy, vz} {}

    // Function to print particle details using std::string_view
    void print(std::string_view view_id) const {
        std::cout << "Particle ID: " << view_id << "\n";
        std::cout << "Position: (" << pos.x << ", " << pos.y << ", " << pos.z << ")\n";
        std::cout << "Velocity: (" << vel.vx << ", " << vel.vy << ", " << vel.vz << ")\n";
    }
};

int main() {
    // Create a list of particles
    std::vector<Particle> particles;
    particles.emplace_back("P1", 1.0, 2.0, 3.0, 0.1, 0.2, 0.3);
    particles.emplace_back("P2", 4.0, 5.0, 6.0, 0.4, 0.5, 0.6);
    // Use std::string_view for efficient access without copying the strings
    for (const auto& particle : particles) {
        particle.print(particle.id); // Pass std::string_view instead of copying
    }
    return 0;
}
```

在此示例中，在 Particle 结构中，我们使用 std::string 来存储 ID。这样做很合理，因为每个 Particle 都拥有自己的 ID，并且在程序执行期间可能需要修改 ID。由于 std::string 管理自己的内存，它确保在创建或销毁 Particle 对象时，ID 数据被正确分配和释放。

在 print() 函数中，我们使用 std::string_view 来打印 ID。这使我们能够高效地将字符串数据传递给函数而无需复制它，因为 std::string_view 只是持有对原始字符串的引用。这减少了开销，尤其是在处理大字符串或大量粒子时。由于 std::string_view 不复制或拥有字符串，它非常适合对性能至关重要的只读操作。

在遍历粒子列表时，我们将 id 作为 std::string_view 传递给 print() 函数。这避免了不必要的字符串复制，从而实现了更高效的内存和 CPU 使用，尤其是在处理大量粒子时。

### 示例程序：使用 ‘std::string_view’ 进行高效字符串解析

std::string_view 最常见的用例之一是在解析大字符串或文件时。与其复制子字符串（这涉及分配新内存），不如使用 std::string_view 来创建字符串部分的轻量级视图，这可以显著提高性能。




我们将扩展粒子程序，以演示如何使用 std::string_view 进行高效解析。假设我们有一个文件或长字符串，其中包含粒子数据，我们需要从中提取单个 ID 和位置。

```cpp
#include
#include
#include
#include
#include

// Function to parse particle data from a long string using string_view
void parse_particle_data(std::string_view data, std::vector<Particle>& particles) {
    size_t pos = 0;

    while (pos < data.size()) {
        // Find the position of the next newline
        size_t end = data.find('\n', pos);

        if (end == std::string_view::npos) {
            end = data.size();
        }

        // Extract the current line (e.g., "P3 7.0 8.0 9.0 0.7 0.8 0.9")
        std::string_view line = data.substr(pos, end - pos);

        // Parse the line into a particle (using string_view to avoid string copying)
        std::istringstream iss(std::string(line));
        std::string id;
        double x, y, z, vx, vy, vz;
        iss >> id >> x >> y >> z >> vx >> vy >> vz;

        // Add the particle to the list
        particles.emplace_back(id, x, y, z, vx, vy, vz);

        // Move to the next line
        pos = end + 1;
    }
}

int main() {

    // Example data (normally read from a file or input stream)

    std::string particle_data = "P3 7.0 8.0 9.0 0.7 0.8 0.9\nP4 10.0 11.0 12.0 1.0 1.1 1.2\n";

    // List of particles

    std::vector<Particle> particles;

    // Parse the data into particles using std::string_view

    parse_particle_data(particle_data, particles);

    // Print out the parsed particles

    for (const auto& particle : particles) {
        particle.print(particle.id);
    }
    return 0;
}
```

在这里，parse_particle_data() 函数使用 std::string_view 从长字符串中解析粒子数据。与复制子字符串不同，std::string_view 提供了每行的轻量级视图，然后将其解析为单个粒子组件（ID、位置和速度）。

提取每行后，我们将其转换为 std::string 以进行解析。这种转换是必要的，因为 std::istringstream 需要 std::string 输入，但使用 std::string_view 可以最大限度地减少解析过程中的复制次数。

通过使用 std::string_view 解析字符串，我们避免了为子字符串反复分配和释放内存的开销。在处理大文件或包含数千个粒子的字符串时，这可以带来显著的性能提升。

### 何时使用？

- 使用 std::string 时：
  - 你需要拥有并修改字符串。
  - 字符串可能会更改，并且你希望有灵活性来调整大小或重新分配字符串。
- 使用 std::string_view 时：
  - 你只需要读取字符串，并且希望避免复制。
  - 字符串保证在 string_view 的生命周期内保持有效。性能至关重要，并且你希望有一种轻量级、高效的方式来访问字符串的部分内容。

通过为每个场景选择适当的类型，我们可以优化内存使用和性能，尤其是在处理大量字符串数据时。

### 利用独占、共享和弱指针

C++ 中的智能指针帮助开发者避免常见的内存管理陷阱，例如内存泄漏、悬空指针和重复删除。在存在复杂所有权层次结构的场景中，智能指针通过控制所有权并确保资源仅在适当的时候释放，从而简化内存管理。

在本节中，我们将看到如何使用 std::unique_ptr 进行独占所有权，使用 std::shared_ptr 进行共享所有权，以及使用 std::weak_ptr 来避免循环引用并防止内存泄漏。

在这里，我们假设每个 Particle 属于一个，而 ParticleSystem 由一个中央管理。每个粒子可能与其他粒子有复杂关系，例如多个对象共享所有权的父子关系。我们需要高效管理这个层次结构，同时确保在不再需要时正确释放内存。

为了按原样执行，我们将构建以下结构：

- 管理多个 ParticleSystem 对象。
- 管理多个 Particle 对象并与其他系统交互。
- 表示具有共享关系或复杂交互的单个粒子。

### 使用智能指针定义 Particle 和 ParticleSystem

我们将首先定义 Particle 和 ParticleSystem 结构，使用 std::shared_ptr 和 std::weak_ptr 来管理所有权。

```cpp
#include
#include
#include
#include

// Forward declaration of ParticleSystem

struct ParticleSystem;

// Particle structure managed by shared pointers

struct Particle {

    std::string id;

    std::shared_ptr<ParticleSystem> parentSystem; // Shared ownership of the ParticleSystem

    double x, y, z; // Position

    Particle(const std::string& particle_id, double x, double y, double z)
        : id(particle_id), x(x), y(y), z(z) {

        std::cout << "Particle " << id << " created.\n";

    }

    ~Particle() {

        std::cout << "Particle " << id << " destroyed.\n";

    }

    void interact() {

        if (auto ps = parentSystem.lock()) { // Use weak_ptr to safely access the ParticleSystem

            std::cout << "Particle " << id << " interacting with its parent system.\n";

        }
    }
};

// ParticleSystem managed by a unique pointer in the SimulationManager
struct ParticleSystem {
    std::string system_id;
    std::vector<std::shared_ptr<Particle>> particles; // Each particle shares ownership with the system

    ParticleSystem(const std::string& system_id) : system_id(system_id) {
        std::cout << "ParticleSystem " << system_id << " created.\n";
    }

    ~ParticleSystem() {
        std::cout << "ParticleSystem " << system_id << " destroyed.\n";
    }

    void add_particle(const std::shared_ptr<Particle>& particle) {

        particles.push_back(particle);

        particle->parentSystem = shared_from_this(); // Set parent system using weak_ptr

        std::cout << "Particle " << particle->id << " added to ParticleSystem " << system_id << "\n";
    }

    void interact_particles() {

        for (const auto& particle : particles) {

            particle->interact();

        }
    }
};

// SimulationManager manages all particle systems

struct SimulationManager {
    std::vector<std::unique_ptr<ParticleSystem>> systems;

    void add_system(std::unique_ptr<ParticleSystem> system) {

        systems.push_back(std::move(system));

    }

    void simulate() {

        for (const auto& system : systems) {

            system->interact_particles();

        }

    }

};

int main() {

    // Create a simulation manager

    SimulationManager manager;

    // Create a ParticleSystem

    auto particleSystem = std::make_unique<ParticleSystem>("System1");

    // Create Particles with shared ownership

    auto particle1 = std::make_shared<Particle>("P1", 1.0, 2.0, 3.0);
    auto particle2 = std::make_shared<Particle>("P2", 4.0, 5.0, 6.0);

    // Add particles to the ParticleSystem

    particleSystem->add_particle(particle1);
    particleSystem->add_particle(particle2);

    // Add the system to the manager

    manager.add_system(std::move(particleSystem));

    // Run the simulation

    manager.simulate();

    // At the end of main(), all resources will be cleaned up automatically

    return 0;

}
```

在上面的示例脚本中，

SimulationManager 管理多个 ParticleSystem 对象，每个对象都表示为 std::unique_ptr。这确保每个 ParticleSystem 由管理器独占所有权，其他组件无法直接访问或管理它。

当使用 std::move 将系统添加到管理器时，所有权通过 std::unique_ptr 转移到管理器。一旦系统不再需要，std::unique_ptr 确保在管理器销毁时自动销毁它。

模拟中的每个 Particle 都由 std::shared_ptr 管理，允许它被 ParticleSystem 和任何需要访问它的其他组件共享。

如果需要，多个系统可以共享同一个粒子，并且粒子的内存仅在最后一个引用它的 std::shared_ptr 销毁时才会释放。

这种共享所有权确保即使多个系统或其他对象与它们交互，粒子也能得到安全管理。

Particle 结构包含指向其父 ParticleSystem 的 std::weak_ptr。这防止了 ParticleSystem 和 Particle 之间的循环引用。如果不使用 std::weak_ptr，可能会发生循环引用，因为系统和粒子都会持有彼此的 std::shared_ptr 引用，从而导致内存泄漏。

通过使用 std::weak_ptr，我们避免直接拥有 ParticleSystem，但仍可在需要时通过 lock() 将 std::weak_ptr 转换回 std::shared_ptr 来访问它。这确保我们仅在系统仍然存活时才访问它，从而防止悬空指针。

### 模拟复杂交互



### 模拟与资源管理

接下来，我们将拆解在 ParticleSystem 和 Particle 交互中管理复杂所有权的过程：

粒子通过 std::shared_ptr<Particle> 的 vector 进行管理。这使得系统可以保留对粒子的所有权，但粒子也可以在程序的其他位置被访问。当系统不再需要某个粒子时，一旦最后一个 std::shared_ptr 引用消失，该粒子将被自动销毁。

每个粒子持有指向其父系统的 std::weak_ptr，确保在需要时可以与系统交互，但不会创建循环所有权问题。如果在粒子与系统交互之前系统被销毁，std::weak_ptr 将防止粒子访问无效引用。

当模拟运行时，会发生以下情况：

SimulationManager 使用 std::unique_ptr<ParticleSystem> 创建并管理 ParticleSystem。每个 ParticleSystem 包含多个 Particle 对象，这些对象使用 std::shared_ptr 创建，以允许系统与其他组件之间的共享所有权。

当调用 interact_particles() 函数时，每个粒子使用 std::weak_ptr<ParticleSystem> 与其父系统进行交互。如果系统仍然存在，粒子可以安全地与其交互。

一旦模拟结束且 SimulationManager 超出作用域，ParticleSystem 将因 std::unique_ptr<ParticleSystem> 而被自动销毁。因此，由 std::shared_ptr 管理的粒子在其最后一个引用被移除时也会被销毁。

总而言之，我们为复杂的粒子模拟创建了一个健壮的内存管理系统。std::unique_ptr 确保系统的独占所有权，std::shared_ptr 允许粒子的共享所有权且不会有提前删除的风险，std::weak_ptr 防止循环引用，确保资源被正确释放。这些智能指针共同简化了复杂所有权层次结构中的内存管理。

### 总结

本章我们探讨了一些高级 C++ 内存管理技术，特别关注性能优化和资源控制效率。我们了解了内存布局操作、填充消除和缓存行优化如何影响内存访问速度，尤其是在对性能要求严苛的应用中。接着，我们深入研究了字符串处理，重点介绍了 std::string 和 std::string_view 的使用。我们了解到 std::string 提供对动态字符串的完全所有权，适用于需要内存管理和修改的场景。相比之下，std::string_view 因其轻量级、非拥有的特性而受到强调，允许在不进行不必要复制的情况下高效访问字符串数据。

最后，本章介绍了智能指针，并演示了它们如何简化复杂的所有权层次结构。通过使用这些智能指针，我们管理了独占和共享所有权，同时避免了内存泄漏和循环引用等常见问题。std::unique_ptr 为资源提供了独占所有权，确保自动清理，而 std::shared_ptr 允许同一资源有多个所有者，std::weak_ptr 则是防止循环依赖的关键。

## 第 6 章：工程化内存性能

### 概述

本章专注于优化性能和精细调整内存管理的方法，深入探讨了在 C++ 中控制系统资源和内存分配的方方面面。我们首先学习如何创建自定义内存分配器，它允许你精确控制内存何时以及如何分配和释放。接下来，我们将探讨缓存感知编程，它关注数据在内存中的组织方式，以充分利用现代 CPU 缓存架构。通过将数据访问模式与缓存行对齐，我们可以提升程序性能并减少缓存未命中。

最后，我们将探讨 placement new 和 aligned allocations 等强大概念。这些技术提供了对内存分配位置和方式的显式控制，从而在高性能环境中实现更精确的内存管理。在整个章节中，我们将查看这些方法的实际示例和应用，帮助你理解 C++ 中的内存优化。

### 工程化自定义分配器

在 C++ 中，内存分配通常由默认分配器处理，这是一种针对大多数情况优化的通用分配器。然而，当高性能应用需要对内存管理进行细粒度控制时，默认分配器可能不够用。这时自定义分配器就派上用场了。你可以通过构建自定义分配器来针对特定用例最大化速度，这使你能够直接控制内存分配、释放和管理。

自定义分配器在性能瓶颈由频繁分配和释放、内存碎片引起，或者专门的内存管理策略可以降低开销的情况下尤其有益。例如，游戏引擎、实时系统和大规模数据处理应用通常需要自定义内存分配器，以确保可预测且高效的内存处理。

### 自定义分配器的过程

从本质上讲，自定义分配器是一个提供分配和释放内存方法的类。C++ 标准库允许你将自定义分配器传递给 std::vector 等标准容器，使它们能够使用你的分配器而非默认分配器。要创建自定义分配器，你需要通过以下关键函数定义内存管理方式：

- allocate(size_t n)：为给定类型的 n 个对象分配内存。
- deallocate(pointer p, size_t n)：释放由 p 指向的 n 个对象的内存。

construct() 和 destroy()。这些函数是可选的，但可以定义用于在已分配内存中构造和销毁对象。

此外，自定义分配器可以包含诸如为特定对象大小池化内存、为特定硬件要求对齐内存，或通过智能分配策略减少内存碎片等优化。

### 何时使用自定义分配器？

自定义分配器在以下情况下很有用：

- 在对可预测性能至关重要的实时应用中（例如视频游戏、机器人技术或音频处理），自定义分配器确保内存分配和释放快速且确定性。
- 在性能至上的应用中（例如大规模模拟、科学计算或金融系统），自定义分配器有助于减少动态内存管理的开销并优化内存使用。
- 在内存有限的系统中（例如嵌入式设备或 IoT 应用），自定义分配器允许你仔细管理和优化内存使用，减少浪费并提高效率。

### 示例程序：一个简单的自定义分配器

我们将首先构建一个简单的自定义分配器，它以大块（或称为“池”）分配内存，以减少频繁内存分配的开销。这个分配器对于那些频繁分配和释放相同大小对象的应用尤其有用，例如我们正在开发的程序中的粒子系统。

我们将构建一个基本的内存池分配器，它预先分配一大块内存，然后根据需要分配较小的部分。当所有已分配内存都用完时，分配器将请求另一块内存。

```
#include

#include

#include

// A simple custom allocator using memory pooling

template <typename T>

class PoolAllocator {
public:

using value_type = T;

// Constructor to initialize the memory pool

PoolAllocator(size_t poolSize = 1024) : poolSize(poolSize) {

allocatePool();

}

// Destructor to free the memory pool

~PoolAllocator() {

for (auto block : memoryPool) {

::operator delete(block);

}

}

// Allocate memory for n objects

T* allocate(size_t n) {

if (n > poolSize) {
    throw std::bad_alloc();
}
if (freeList.empty()) {
    allocatePool();
}
T* ptr = freeList.back();
freeList.pop_back();
return ptr;
}
```

```
// Deallocate memory
void deallocate(T* p, size_t n) {
    freeList.push_back(p);
}
```


```cpp
// Construct an object in allocated memory

template <typename... Args>

void construct(T* p, Args&... args) {
    new (p) T(std::forward<Args>(args)...);
}

// Destroy an object in allocated memory

void destroy(T* p) {
    p->~T();
}

private:

size_t poolSize;

std::vector<T*> freeList;

std::vector<void*> memoryPool;

// Allocates a new memory pool

void allocatePool() {

void* block = ::operator new(poolSize * sizeof(T));

memoryPool.push_back(block);

// Populate the free list with pointers to the newly allocated memory

for (size_t i = 0; i < poolSize; ++i) {

freeList.push_back(static_cast<T*>(block) + i);

}

}

};
```

```cpp
// A Particle class using the custom allocator

struct Particle {

double x, y, z; // Position

double vx, vy, vz; // Velocity

Particle(double x, double y, double z, double vx, double vy, double vz)
: x(x), y(y), z(z), vx(vx), vy(vy), vz(vz) {

std::cout << "Particle created at (" << x << ", " << y << ", " << z << ")\n";
}

~Particle() {

std::cout << "Particle destroyed\n";
};

int main() {

// Use the custom PoolAllocator for Particle objects

std::vector<Particle, PoolAllocator<Particle>> particles(PoolAllocator<Particle>(1024));

// Create particles using the custom allocator

particles.emplace_back(1.0, 2.0, 3.0, 0.1, 0.2, 0.3);

particles.emplace_back(4.0, 5.0, 6.0, 0.4, 0.5, 0.6);

// Particle objects will automatically be destroyed when the program exits

return 0;
}
```

Here in the above program,
The PoolAllocator class manages a memory pool, which pre-allocates a large block of memory for future use. Instead of allocating memory from the system each time a new object is created, the allocator hands out pointers to blocks of pre-allocated memory from the pool. This greatly reduces the overhead of frequent allocations.

The allocate() function retrieves a pointer from the free list, which stores memory blocks that are not currently in use. If the free list is empty, a new memory block is allocated, and the free list is repopulated with new memory chunks. And, the deallocate() function adds memory blocks back to the free list, ensuring that the memory can be reused for future allocations.

The construct() and destroy() methods handle the construction and destruction of objects in the allocated memory. This allows us to safely create and destroy objects without worrying about memory leaks or uninitialized memory.

And then, we pass the PoolAllocator as a template argument to std::vector which allows the vector to use the custom allocator for managing its memory. Here, the std::vector allocates memory for Particle objects using the custom memory pool, reducing the overhead associated with dynamic memory allocation.

In short, we can significantly reduce the overhead associated with dynamic memory allocation and optimize memory usage for situations like real-time systems or high-performance computing, where performance and resource control are critical.

### 使用缓存感知编程释放性能

在现代系统中，缓存性能在决定程序访问数据的速度方面起着重要作用。缓存未命中会导致 CPU 需要从较慢的主内存中获取数据，这可能会造成显著的性能延迟。缓存感知编程专注于优化数据的访问和存储方式，以充分利用现代 CPU 缓存架构。CPU 缓存是位于 CPU 和主系统内存（RAM）之间的一小块快速内存空间，用于存储频繁访问的数据。通过优化程序以使其与缓存行为保持一致，你可以减少缓存未命中（即所需数据未在缓存中找到的情况）并提高整体性能。

### CPU 缓存如何工作？

CPU 缓存被组织成通常为 64 字节大小的缓存行。当 CPU 访问一个内存地址时，整个缓存行会被加载到缓存中。如果后续的内存访问落在同一个缓存行内，CPU 可以快速从缓存中检索数据，从而避免访问较慢的主内存。

缓存感知编程采用以下原则：

- 空间局部性：确保一起访问的数据元素在内存中存储得彼此靠近。
- 时间局部性：频繁访问的数据应在缓存中保留所需的时间，以减少其被逐出的可能性。

你可以通过以同时利用空间局部性和时间局部性的方式组织数据，来提升程序性能并大幅减少缓存未命中。

### 示例程序：应用缓存感知编程

我们将考虑一个粒子模拟场景，其中优化内存访问至关重要。我们将演示如何通过高效组织粒子数据和访问模式，应用缓存感知编程技术来减少缓存未命中并提高性能。

在我们的示例中，Particle 结构包含位置和速度数据。我们将探索不同的方式来组织和访问这些数据，以优化缓存性能。

### 为缓存效率构建数据

以下是 Particle 结构的示例程序：

```cpp
struct Particle {

double x, y, z; // Position

double vx, vy, vz; // Velocity

};
```

如果 Particle 对象存储在连续数组中，CPU 可以一次将多个粒子加载到缓存中。但是，内存中数据的布局可能对缓存性能并非最优。因此，我们将首先模拟一个简单的情况，即将粒子存储在 std::vector 中，并在循环中更新它们的位置和速度。

```cpp
#include <iostream>
#include <vector>

struct Particle {

double x, y, z; // Position

double vx, vy, vz; // Velocity

Particle(double px, double py, double pz, double pvx, double pvy,
double pvz)

: x(px), y(py), z(pz), vx(pvx), vy(pvy), vz(pvz) {}

};
```

```cpp
void update_particles(std::vector<Particle>& particles) {
    for (auto& particle : particles) {
        // Update position based on velocity
        particle.x += particle.vx;
        particle.y += particle.vy;
        particle.z += particle.vz;
    }
}
```

```cpp
int main() {
    // Create a large number of particles
    std::vector<Particle> particles;

    for (int i = 0; i < 1000000; ++i) {
        particles.emplace_back(i * 0.1, i * 0.2, i * 0.3, 0.01, 0.01, 0.01);
    }

    // Run the simulation loop
    for (int iteration = 0; iteration < 100; ++iteration) {
        update_particles(particles);
    }
    return 0;
}
```

这里，粒子在内存中是连续存储的，但位置和速度数据是交错的。当 CPU 将粒子加载到缓存时，位置和速度数据都会被获取，尽管只有位置数据经常被更新。这可能导致缓存使用效率低下。

### 优化缓存效率

现在，为了提高缓存性能，我们可以将位置和速度数据分离到不同的数组中。这样，当我们更新位置时，CPU 只会将位置数据加载到缓存中。这种技术被称为结构数组（Structure of Arrays），与之前的方法（称为结构的数组，Array of Structures）形成对比。

以下是我们可以实现结构数组方法的方式：

```cpp
#include <iostream>
#include <vector>

struct Position {
    double x, y, z;
};

struct Velocity {
    double vx, vy, vz;
};

void update_positions(std::vector<Position>& positions, const std::vector<Velocity>& velocities) {
    for (size_t i = 0; i < positions.size(); ++i) {
        // Update position based on velocity
        positions[i].x += velocities[i].vx;
        positions[i].y += velocities[i].vy;
        positions[i].z += velocities[i].vz;
    }
}

int main() {
    // Create separate arrays for positions and velocities
    std::vector<Position> positions;
    std::vector<Velocity> velocities;

    for (int i = 0; i < 1000000; ++i) {
        positions.push_back({i * 0.1, i * 0.2, i * 0.3});
        velocities.push_back({0.01, 0.01, 0.01});
    }

    // Run the simulation loop
    for (int iteration = 0; iteration < 100; ++iteration) {
        update_positions(positions, velocities);
    }
    return 0;
}
```

在初始版本（AoS）中，每个 Particle 对象都包含位置和速度数据，这些数据在内存中是交错的。这导致缓存使用效率较低，因为即使只修改位置数据，位置和速度数据都会被加载到缓存中。相比之下，SoA 方法将位置和速度分离到不同的数组中。当我们更新位置时，只有位置数据被加载到缓存中，从而减少缓存未命中。使用 SoA 方法时，与当前操作（更新位置）相关的更多数据可以放入每个缓存行。由于缓存行通常容纳 64 字节，而 Position 结构包含 24 字节，每个缓存行可以容纳两个 Position 对象。这增加了每次内存访问中获取到缓存的有用数据点数量，提高了缓存利用率并减少了缓存未命中。

### 缓存感知的数据遍历





缓存感知编程的另一个重要方面是数据遍历方式。以可预测、线性的方式访问数据可以改善缓存性能，因为 CPU 可以将数据预取到缓存中。另一方面，随机或跨步内存访问模式可能导致缓存抖动，其中有用数据会不断被从缓存中驱逐，从而导致更高的缓存未命中数。

以下是内存访问模式不佳的示例程序，其中粒子以非连续顺序访问：

```
void update_positions_random(std::vector& positions, const std::vector&
velocities, const std::vector& random_indices) {

for (size_t i = 0; i < positions.size(); ++i) {

    size_t index = random_indices[i]; // Access particles in a random order

    positions[index].x += velocities[index].vx;

    positions[index].y += velocities[index].vy;

    positions[index].z += velocities[index].vz;

}
```

在此版本中，我们以随机顺序访问粒子，这可能导致缓存性能不佳，因为 CPU 无法有效预取下一个数据元素。因此，缓存未命中数增加，程序的整体性能下降。

总而言之，我们展示了与交错数据方法（AoS）相比，分离位置和速度数据（SoA）并以线性、可预测的方式访问数据如何改善了缓存性能。这在处理大型数据集或运行数百万次迭代的模拟等场景中尤其重要。

### 使用定位 new 和对齐分配优化内存

内存分配通常通过使用 new 进行动态内存管理，或通过使用内部处理分配的容器（如容器）来完成。对于性能关键型应用程序或需要显式控制如何以及在哪里分配内存的场景，C++ 提供了两种高级技术：定位 new 和对齐内存分配。

#### 定位 new 简介

定位 new 运算符允许您在特定内存位置构造对象，而不是从堆中动态分配新内存。此技术在内存已预先分配的场景中很有用，例如在内存池或预分配缓冲区中，并且您希望精确控制对象构造的位置。

定位 new 的语法如下：

```
void* buffer = ::operator new(sizeof(SomeClass)); // Allocate raw memory
SomeClass* obj = new (buffer) SomeClass(); // Construct object in the allocated memory
```

在此处，对象在 buffer 指向的内存中构造，而不是动态分配新内存。构造对象后，在使用完毕时，必须显式调用析构函数并释放内存：

```
obj->~SomeClass(); // Manually call the destructor
```

```
::operator delete(buffer); // Deallocate the raw memory
```

#### 对齐分配简介

现代处理器通常要求数据按特定内存边界（例如 16、32 或 64 字节）对齐，以实现最佳性能。内存对齐确保对象存储在所需对齐大小的倍数地址上，从而最大限度地减少检索数据所需的内存访问次数并改善缓存性能。

在 C++ 中，aligned_alloc() 用于分配按特定边界对齐的内存：

```
void* aligned_memory = std::aligned_alloc(alignof(SomeClass), sizeof(SomeClass));
```

```
SomeClass* obj = new (aligned_memory) SomeClass(); // Construct in aligned memory
```

或者，您可以在 C++11 及更高版本中使用 alignas 说明符来强制对象采用特定对齐方式：

```
struct alignas(64) AlignedStruct {

double x, y, z;

};
```

在此示例中，AlignedStruct 始终按 64 字节边界对齐，这在缓存行大小为 64 字节的系统中可能会提高性能。

#### 示例程序：定位 new 和对齐分配

我们将考虑一个粒子模拟，其中某些操作对性能敏感，并要求 Particle 对象按 32 字节边界对齐。我们将使用定位 new 和对齐分配，以确保 Particle 对象被放置在适当的内存位置并满足对齐约束。

#### 定义带对齐的 Particle 结构

我们首先指定 Particle 结构应按 32 字节边界对齐。这确保每个 Particle 在内存中以优化缓存性能并最大限度地减少内存访问开销的方式对齐。

```
#include

#include // For placement new

#include // For aligned_alloc and free

#include // For unique_ptr

#include

struct alignas(32) Particle {

double x, y, z; // Position

double vx, vy, vz; // Velocity

Particle(double px, double py, double pz, double pvx, double pvy,
double pvz)

: x(px), y(py), z(pz), vx(pvx), vy(pvy), vz(pvz) {

std::cout << "Particle created at address: " << this << "\n";

}

~Particle() {

std::cout << "Particle destroyed at address: " << this << "\n";

};

};
```

在此处，我们使用 alignas(32) 说明符来确保每个 Particle 对象按 32 字节边界对齐。这种对齐确保数据对缓存友好，并可以高效地加载到缓存行中。

#### 分配对齐内存

现在，我们将分配按 32 字节边界对齐的内存，并使用定位 new 在此内存中构造 Particle 对象。

```
void* allocate_aligned_memory(size_t size, size_t alignment) {

return std::aligned_alloc(alignment, size);
}

void free_aligned_memory(void* ptr) {

std::free(ptr); // Use free to deallocate aligned memory
}

int main() {

// Number of particles we want to create
const size_t num_particles = 3;
// Allocate aligned memory for num_particles Particle objects
void* aligned_memory = allocate_aligned_memory(num_particles *
sizeof(Particle), alignof(Particle));
if (!aligned_memory) {
    std::cerr << "Failed to allocate aligned memory!\n";
    return 1;
}

// Construct particles in the aligned memory using placement new

Particle* particles = static_cast<Particle*>(aligned_memory);

for (size_t i = 0; i < num_particles; ++i) {
    new (&particles[i]) Particle(i * 1.0, i * 2.0, i * 3.0, 0.1, 0.2, 0.3);
}

// Simulate particle interactions (e.g., print particle details)

for (size_t i = 0; i < num_particles; ++i) {
    std::cout << "Particle " << i << " at address: " << &particles[i] << "\n";
}

// Destroy the particles manually since we used placement new

for (size_t i = 0; i < num_particles; ++i) {
    particles[i].~Particle();
}

// Free the aligned memory
free_aligned_memory(aligned_memory);
return 0;
}
```

在此处，allocate_aligned_memory() 函数接受要分配的内存大小和对齐要求（在此示例中为 32 字节）。分配内存后，我们使用定位 new 语法；(&particles[i]) 允许我们在预分配的内存块中初始化每个粒子。

由于我们使用定位 new 构造了粒子，因此必须为每个粒子手动调用析构函数。销毁粒子后，我们使用 free_aligned_memory() 释放对齐内存。此步骤确保已分配的内存被正确释放。

#### 验证对齐

我们可以通过打印内存地址来验证 Particle 对象是否正确对齐。输出应显示每个粒子的内存地址是 32 字节的倍数，表明它们已正确对齐。

```
Particle created at address: 0x7ffe2000010
Particle created at address: 0x7ffe2000030
Particle created at address: 0x7ffe2000050
Particle 0 at address: 0x7ffe2000010
Particle 1 at address: 0x7ffe2000030
Particle 2 at address: 0x7ffe2000050
```

在此输出中，粒子的内存地址是 32 字节的倍数（例如，0x7ffe2000010），确认已满足对齐约束。

因此，使用定位 new 允许在预分配的内存缓冲区中构造对象，使您能够完全控制对象在内存中的放置位置和方式。这些技术对于需要严格控制内存使用的应用程序至关重要，例如高性能模拟、实时系统和内存受限环境。





### 摘要

总而言之，我们探讨了最先进的内存性能技术，以使 C++ 应用程序的内存管理更加高效。首先，我们致力于开发自定义分配器来管理内存分配和释放过程。这种技术实现了更可预测的性能，尤其是在需要快速内存操作的实时应用程序中。接下来，我们讨论了缓存感知编程，我们改善了空间局部性，并增加了获取到缓存中的有用数据量。这种重构改善了数据与缓存行边界的对齐方式，从而显著减少了内存访问时间并提升了整体性能。

最后，我们掌握了定位 new（placement new）和对齐内存分配的技巧，用于在构建期间管理对象在内存中的位置。这些技术对于优化具有严格对齐要求的系统中的内存访问特别有用，例如高性能模拟或硬件特定环境中发现的系统。这些最先进的内存管理技术的组合提高了缓存利用率，让用户对内存分配有更多控制权，并提升了需要快速、低延迟内存操作的程序的性能。

## 第 7 章：面向专家的高级多线程

### 概述

在本章中，我们将探讨 C++ 中多线程的高级方面，高效管理多个线程可以带来显著的性能提升。我们将首先学习如何轻松地生成和管理线程，使您能够以结构化且高效的方式完全控制线程的创建、管理和终止。然后，我们将探讨如何通过使用互斥量和锁来最大化并行性，防止竞态条件，并确保线程安全地访问共享资源，而不会导致数据损坏或不可预测的行为。

下一部分将重点介绍使用条件变量来控制线程通信。最后，我们将探讨线程池如何帮助平衡工作负载分布，并通过管理一组可重用的线程来更好地利用系统资源，这些线程可以同时处理多个任务。通过掌握这些概念，您将有能力应对多线程问题。

### 轻松生成和控制线程

多线程允许程序通过将工作分配到多个线程来同时执行多个任务。每个线程独立运行，共享相同的进程资源（如内存），但与其他线程并发执行。这可以显著提高可并行化任务的应用程序的性能，例如数据处理、模拟和实时系统。在这里，我们将探讨如何使用标准库的 std::thread 来创建、管理和同步线程，以进行高效的多线程编程。

### 基本线程创建和管理

std::thread 类是创建和管理线程的关键组件。下面是一个示例程序，演示如何生成一个基本线程，该线程与主线程并行执行任务：

```cpp
#include <iostream>
#include <thread>

void task() {
    std::cout << "Thread ID: " << std::this_thread::get_id() << " is running the task.\n";
}

int main() {
  // Spawn a new thread to run the task
  std::thread t1(task);
  // Print from the main thread
  std::cout << "Main thread ID: " << std::this_thread::get_id() << " is executing.\n";
  // Wait for the thread to finish
  t1.join();
  return 0;
}
```

在这里，函数 task() 是一个简单的任务，用于打印线程 ID。我们使用 std::thread 创建一个新线程，该线程与主线程并发运行此任务。join() 函数用于确保主线程在继续之前等待 t1 完成。如果没有 join()，主线程可能会在 t1 仍在运行时终止，可能会留下未完成的任务。std::this_thread::get_id() 返回当前执行线程的 ID，以区分主线程和生成的线程。

### 高级线程管理和同步

在处理多个线程时，尤其是在对性能至关重要的应用程序中，您需要仔细管理线程交互。现在，为了演示高级线程管理，我们将改进之前的示例，生成多个线程，每个线程执行较大任务的一部分。

### 示例程序：生成多个线程

假设我们想要并行执行计算，将工作分配给多个线程。为此，我们将使用多个线程对数组元素求和，每个线程负责对数组的一部分求和。

```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <numeric> // For std::accumulate

// Function for each thread to sum a portion of the array
void partial_sum(const std::vector<int>& data, size_t start, size_t end, int& result) {
    result = std::accumulate(data.begin() + start, data.begin() + end, 0);
}

int main() {
    const size_t num_elements = 1000;
    const size_t num_threads = 4;

    // Generate an array of numbers
    std::vector<int> data(num_elements);
    for (size_t i = 0; i < num_elements; ++i) {
        data[i] = i + 1; // Fill with numbers 1 to 1000
    }

    // Create threads and partial sum results
    std::vector<std::thread> threads;
    std::vector<int> results(num_threads, 0); // Each thread stores its partial result here

    size_t block_size = num_elements / num_threads;

    // Spawn threads to calculate partial sums
    for (size_t i = 0; i < num_threads; ++i) {
        size_t start = i * block_size;
        size_t end = (i == num_threads - 1) ? num_elements : (i + 1) * block_size;
        threads.emplace_back(partial_sum, std::ref(data), start, end, std::ref(results[i]));
    }

    // Wait for all threads to complete
    for (auto& t : threads) {
        t.join();
    }

    // Sum the partial results
    int total_sum = std::accumulate(results.begin(), results.end(), 0);
    std::cout << "Total sum: " << total_sum << "\n";

    return 0;
}
```

在这里，我们将数组 data 分成 num_threads 个部分，这种分工有助于将工作负载均匀地分布到多个 CPU 核心上，从而提高大型数据集的性能。

此外，我们使用 std::ref 来传递向量数据和结果的引用。这确保每个线程可以修改其各自的结果，而无需创建数据的不必要副本。一旦所有线程都生成，主线程就会使用 join() 等待每个线程完成。这确保了部分结果的最终求和仅在所有线程完成工作后才发生。所有线程完成后，我们使用 std::accumulate() 来对每个线程的结果求和，从而得到数组的总和。

整个过程演示了如何通过生成和同步线程来提高可分解为较小、独立工作单元的任务的性能。

### 线程安全和数据竞争

当多个线程访问共享资源（例如共享数据或内存）时，我们必须确保它们的访问是协调的，以防止数据竞争，即两个或多个线程同时访问共享数据，导致不可预测的行为。例如，如果两个线程同时尝试写入同一内存位置，数据的最终值可能取决于执行顺序，在多线程程序中这通常是非确定性的。

在上面的示例中，每个线程处理数组的不同部分，并有自己的结果存储，因此没有共享内存冲突。但是，在线程必须更新共享数据的场景中，需要互斥量和锁等机制来确保线程安全。

### 为高性能应用生成线程

在高性能并行应用程序中，可以应用以下技术来进一步改进复杂程序中的线程管理：

### 线程池

与不断创建和销毁线程（这可能代价高昂）不同，线程池允许您维护固定数量的线程，这些线程可以重复用于多个任务。这减少了线程创建和销毁的开销，尤其是在任务小且频繁的应用程序中。

### 基于任务的并行性




与直接管理线程不同，现代 C++ 提供了更高级别的抽象，如 std::async 和 std::future 来处理异步任务。这些抽象允许运行时高效地管理线程执行，而无需显式线程管理。

### 负载均衡

如果某个线程比其他线程早结束很多，一些 CPU 核心可能会保持空闲，从而降低程序的整体效率。动态调度或自适应分区等技术可以帮助动态平衡工作负载。

### 示例程序：使用 std::async 进行动态线程生成

我们也可以使用 std::async 在不手动创建和管理线程的情况下异步处理任务。以下示例演示了使用相同的并行求和任务

```cpp
#include <iostream>
#include <vector>
#include <numeric>
#include <future> // For std::async and std::future

// Function for each thread to sum a portion of the array
int partial_sum(const std::vector<int>& data, size_t start, size_t end) {
    return std::accumulate(data.begin() + start, data.begin() + end, 0);
}

int main() {
    const size_t num_elements = 1000;
    const size_t num_threads = 4;

    // Generate an array of numbers
    std::vector<int> data(num_elements);

    for (size_t i = 0; i < num_elements; ++i) {
        data[i] = i + 1; // Fill with numbers 1 to 1000
    }

    // Create futures to handle the partial sums
    std::vector<std::future<int>> futures;

    size_t block_size = num_elements / num_threads;

    // Spawn tasks asynchronously to calculate partial sums

    for (size_t i = 0; i < num_threads; ++i) {
        size_t start = i * block_size;
        size_t end = (i == num_threads - 1) ? num_elements : (i + 1) * block_size;
        futures.push_back(std::async(std::launch::async, partial_sum,
                                     std::cref(data), start, end));
    }

    // Sum the results from each future

    int total_sum = 0;

    for (auto& future : futures) {
        total_sum += future.get(); // Wait for each task to complete
    }

    std::cout << "Total sum: " << total_sum << "\n";

    return 0;
}
```

在本节中，我们演示了如何创建、管理和同步线程以实现并行执行，显著提高了数据并行任务的性能。此外，我们还探讨了高级线程管理技术，例如使用 std::async 的基于任务的并行和动态线程生成，这些技术允许更灵活、更高效的多线程编程。

### 使用互斥量和锁实现并行

在多线程编程中，关键挑战之一是确保多个线程可以安全地访问共享资源。当多个线程尝试同时修改或读取共享数据时，可能会导致竞态条件或数据损坏，从而引起不可预测和错误的行为。虽然互斥量和锁是确保线程安全的强大工具，但不当使用可能导致死锁等问题，其中两个或多个线程相互等待对方释放资源，导致程序无限期挂起。在本节中，我们将探讨如何有效地使用互斥量和锁，并演示避免常见陷阱（如死锁和竞态条件）的实用技术。

#### 什么是互斥量和锁？

互斥量是一种同步原语，用于防止多个线程同时访问共享资源。当线程锁定互斥量时，它将获得对共享资源的独占访问权，在互斥量被释放之前，没有其他线程可以获取相同的锁。

锁是一个更通用的概念，表示对互斥量的所有权。C++ 提供了几种类型的锁，例如：

- 创建时自动获取互斥量，并在超出作用域时释放它。
- 比允许手动锁定和解锁互斥量更灵活。

这些同步机制可以确保同一时间只有一个线程访问共享数据，从而防止竞态条件。

#### 示例程序：使用互斥量保护共享数据

我们将从一个简单示例开始，演示互斥量的使用。假设我们有两个线程递增一个共享计数器。如果没有适当的同步，两个线程可能会同时尝试修改计数器，导致结果不正确。

```cpp
#include <iostream>
#include <thread>
#include <mutex>

int counter = 0; // Shared resource

std::mutex mtx; // Mutex to protect the shared resource

void increment() {
    for (int i = 0; i < 1000000; ++i) {
        std::lock_guard<std::mutex> lock(mtx); // Lock the mutex to prevent race conditions
        ++counter;
    }
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);

    t1.join();
    t2.join();

    std::cout << "Final counter value: " << counter << "\n";

    return 0;
}
```

counter 变量在两个线程之间共享，mtx 是一个用于控制对计数器访问的互斥量。

在 increment() 函数内部，我们在修改计数器之前使用 std::lock_guard 获取互斥量。这确保了同一时间只有一个线程可以递增计数器。当 lock_guard 超出作用域时，锁会自动释放，这发生在每次循环迭代结束时。

join() 调用确保程序退出前两个线程都完成执行。在上面的示例脚本中，使用互斥量可以防止竞态条件，确保计数器的最终值正确。

#### 示例程序：使用多个互斥量避免死锁

在更复杂的程序中，线程可能需要获取多个锁以访问不同的共享资源。如果两个线程尝试以不同顺序锁定资源，可能会导致死锁，即两个线程都在等待对方释放资源，而无法继续执行。

为此，我们将考虑一个示例，其中两个共享资源由两个互斥量保护。请查看下面演示潜在死锁情况的示例程序：

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::mutex mtx1;
std::mutex mtx2;

void task1() {
    std::lock_guard<std::mutex> lock1(mtx1); // Lock mtx1 first
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    std::lock_guard<std::mutex> lock2(mtx2); // Lock mtx2 next
    std::cout << "Task 1 acquired both locks.\n";
}

void task2() {
    std::lock_guard<std::mutex> lock2(mtx2); // Lock mtx2 first
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    std::lock_guard<std::mutex> lock1(mtx1); // Lock mtx1 next
    std::cout << "Task 2 acquired both locks.\n";
}

int main() {
    std::thread t1(task1);
    std::thread t2(task2);

    t1.join();
    t2.join();

    return 0;
}
```

在上面的程序中，我们在 task1() 中先锁定 mtx1，然后锁定 mtx2。而在 task2() 中，我们正好相反：先锁定 mtx2，然后锁定 mtx1。如果 task1() 锁定了 mtx1，同时 task2() 锁定了 mtx2，两个线程都将等待对方释放第二个锁，从而导致死锁。

std::this_thread::sleep_for() 的调用模拟了获取第一个锁和第二个锁之间的延迟，使死锁场景更有可能发生。现在，为了防止死锁，我们必须确保所有线程以相同的顺序获取锁。

#### 使用 std::lock() 避免死锁

C++ 提供了 std::lock() 以死锁安全的方式安全地锁定多个互斥量。它尝试同时锁定所有给定的互斥量，确保没有线程会卡在等待另一个线程持有的资源。

下面是如何使用 std::lock() 修改前面的示例以避免死锁：

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx1;
std::mutex mtx2;

void task1() {
    // Lock both mutexes in a deadlock-free manner
    std::lock(mtx1, mtx2);

    // Use std::lock_guard to manage both locks
    std::lock_guard<std::mutex> lock1(mtx1, std::adopt_lock);
    std::lock_guard<std::mutex> lock2(mtx2, std::adopt_lock);

    std::cout << "Task 1 acquired both locks.\n";
}

void task2() {
    // Lock both mutexes in a deadlock-free manner
    std::lock(mtx1, mtx2);

    // Use std::lock_guard to manage both locks
    std::lock_guard<std::mutex> lock1(mtx1, std::adopt_lock);
    std::lock_guard<std::mutex> lock2(mtx2, std::adopt_lock);

    std::cout << "Task 2 acquired both locks.\n";
}
```




```cpp
}
int main() {

std::thread t1(task1);

std::thread t2(task2);

t1.join();

t2.join();

return 0;
}
```

这里，对 `std::lock(mtx1, mtx2)` 的调用会同时锁定 `mtx1` 和 `mtx2`。它在内部处理锁的顺序，因此不会有任何线程无限期地等待。在使用 `std::lock` 锁定两个互斥量后，我们使用带有 `std::adopt_lock` 标记的 `std::lock_guard`。这告诉 `lock_guard` 互斥量已经被锁定，因此它不需要再次锁定它们。这确保了当 `lock_guard` 对象超出作用域时，互斥量会自动释放。

#### 示例程序：使用 ‘std::unique_lock’ 避免竞态条件

多线程程序中另一个常见问题是竞态条件，即两个或多个线程尝试同时修改共享数据。我们可以使用 `std::unique_lock` 来避免竞态条件，它比 `std::lock_guard` 更灵活，因为它允许手动锁定和解锁互斥量。

为此，我们将修改之前的计数器示例，改用 `std::unique_lock` 而不是

```cpp
#include <iostream>
#include <thread>
#include <mutex>
int counter = 0;
std::mutex mtx;
void increment() {
    for (int i = 0; i < 1000000; ++i) {
        std::unique_lock lock(mtx); // Lock the mutex
        ++counter;
    }
    // The lock can be explicitly unlocked or will unlock when going out of scope
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    t1.join();
    t2.join();
    std::cout << "Final counter value: " << counter << "\n";
    return 0;
}
```

在上面的示例脚本中，`std::unique_lock` 对锁定和解锁互斥量提供了更多控制，这使得它在需要在同一作用域内多次锁定和解锁互斥量的情况下非常有用。然而，不当使用互斥量可能导致死锁，即两个或多个线程无限期地等待对方释放资源。

### 使用条件变量驾驭线程通信

在使用多个线程时，经常会出现线程需要相互通信，或在继续之前等待某些条件满足的情况。管理这种情况最有效的方法之一是通过条件变量。条件变量允许一个线程休眠并等待特定条件变为真。当条件满足时，另一个线程可以向等待线程发送信号，使其恢复执行。这种机制对于生产者-消费者模型等场景至关重要，其中一个线程生产数据，另一个线程消费数据。

在本节中，我们将探讨条件变量的工作原理，演示如何有效地使用它们，并构建一个实际的多线程示例，该示例利用条件变量来设计线程间高效的等待机制和信号传递。

#### 条件变量如何工作？

条件变量与互斥量配合工作，以控制对共享资源的访问。一般过程如下：

- 一个线程锁定互斥量并检查特定条件是否为真。如果条件为假，线程会在条件变量上调用 `wait()`，这会释放互斥量并使线程休眠。
- 另一个线程修改共享数据，并在条件变量上调用 `notify_one()` 或 `notify_all()` 来向等待线程发送信号。
- 等待线程醒来，重新获取互斥量，并检查条件是否现在为真。如果是，线程继续执行；如果不是，它会再次等待。

条件变量的关键优势在于，它们允许线程在等待条件变化时休眠，而不是主动轮询并消耗CPU资源。

#### 示例程序：使用条件变量

为了实际理解，我们将创建一个简单的生产者-消费者场景，其中生产者线程生成数据，消费者线程在数据生成后才消费它。

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <queue>
#include <condition_variable>
#include <chrono>
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;

bool done = false;

void producer() {
    for (int i = 0; i < 10; ++i) {
        std::unique_lock lock(mtx);

        data_queue.push(i); // Produce data

        std::cout << "Produced: " << i << "\n";

        lock.unlock();

        cv.notify_one(); // Notify the consumer

        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
    }

    // Signal that production is done

    std::unique_lock lock(mtx);
    done = true;
    lock.unlock();
    cv.notify_one(); // Notify the consumer that production is finished
}

void consumer() {
    while (true) {
        std::unique_lock lock(mtx);
        cv.wait(lock, [] { return !data_queue.empty() || done; }); // Wait for data or done signal

        while (!data_queue.empty()) {
            int data = data_queue.front();
            data_queue.pop();
            std::cout << "Consumed: " << data << "\n";
        }

        if (done) break;
    }
}

int main() {
    std::thread prod(producer);
    std::thread cons(consumer);
    prod.join();
    cons.join();
    return 0;
}
```

在这个程序中，我们使用 `std::queue` 作为生产数据的共享数据结构。`std::mutex` 用于同步生产者和消费者。当有新数据可用时，生产者通过调用 `notify_one()` 通知消费者，而消费者使用 `wait()` 在条件变量上等待。

`producer()` 函数生成数字并将其推入队列。添加数据后，它解锁互斥量并使用 `notify_one()` 通知消费者。生产10个项目后，它将 `done` 标志设置为 true，并最后一次通知消费者，以表明生产已完成。

`consumer()` 函数使用 `wait()` 等待数据。`wait()` 函数释放互斥量并使线程休眠，直到条件变量收到通知。一旦有数据可用，消费者就会处理它。当 `done` 标志设置为 true 时，消费者停止等待并结束。

通过此示例，说明了条件变量如何帮助线程在不忙等或消耗CPU资源的情况下等待特定条件。在多个线程需要协调其操作的复杂系统中，这些条件变量会更加强大。我们将把生产者-消费者示例扩展到更高级的场景，其中多个生产者和消费者并行工作，但我们希望确保消费者不会在数据完全生成之前消费数据。

在这种情况下，我们可以使用条件变量来高效管理线程间的通信流并防止竞态条件。

#### 示例程序：使用条件变量的多个生产者和消费者

在上面的程序中，我们将有两个生产者线程生成数据和两个消费者线程消费数据。条件变量确保消费者在数据可用之前等待，并在数据准备好时生产者通知消费者。

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <queue>
#include <condition_variable>
#include <chrono>
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;

bool done = false;

int production_count = 0; // Track the number of produced items

// Producer function: Generates data and pushes it to the queue

void producer(int producer_id, int num_items) {
    for (int i = 0; i < num_items; ++i) {
        std::unique_lock lock(mtx);

        data_queue.push(i + (producer_id * 100)); // Distinguish producer data
        std::cout << "Producer " << producer_id << " produced: " << i + (producer_id * 100) << "\n";

        ++production_count;
        lock.unlock();

        cv.notify_one(); // Notify a consumer

        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
    }

    // Signal that this producer is done producing

    std::unique_lock lock(mtx);
    done = true;
    cv.notify_all(); // Notify all consumers that production is finished
}

// Consumer function: Consumes data from the queue

void consumer(int consumer_id) {
    while (true) {
        std::unique_lock lock(mtx);
        cv.wait(lock, [] { return !data_queue.empty() || done; }); // Wait for data or done signal

        while (!data_queue.empty()) {
            int data = data_queue.front();
            data_queue.pop();
            std::cout << "Consumer " << consumer_id << " consumed: " << data << "\n";
        }

        if (done && data_queue.empty()) break; // Exit if done and no more data
    }
}
```





```cpp
}
}
int main() {
    const int num_producers = 2;
    const int num_consumers = 2;
    const int items_per_producer = 5;
    // Create producer threads
    std::vector<std::thread> producers;
    for (int i = 0; i < num_producers; ++i) {
        producers.emplace_back(producer, i, items_per_producer);
    }
    // Create consumer threads
    std::vector<std::thread> consumers;
    for (int i = 0; i < num_consumers; ++i) {
        consumers.emplace_back(consumer, i);
    }

    // Wait for producers to finish
    for (auto& prod : producers) {
        prod.join();
    }

    // Wait for consumers to finish
    for (auto& cons : consumers) {
        cons.join();
    }

    std::cout << "All producers and consumers have finished.\n";
    return 0;
}
```

在此示例中，有两个生产者，每个生成五个项目。producer() 函数将数据推送到队列，并使用条件变量通知消费者。每个生产者生成的数据彼此不同，以模拟不同的数据来源。

有两个消费者使用条件变量等待数据可用。每个消费者检查条件变量，并在收到通知时消费数据。

消费者使用条件变量高效地等待，这确保了它们在等待数据生成时不会消耗 CPU 资源。它们仅在数据可用或所有生产者都已完成时才会唤醒。

通过同时使用互斥锁和条件变量，我们确保对共享 data_queue 的访问是线程安全的。cv.wait() 函数在线程等待时会自动释放互斥锁，并在线程收到通知时重新获取它。

producer() 函数在向队列添加数据后调用 cv.notify_one()，以唤醒等待的消费者线程之一。一旦所有数据都已生成，生产者使用 cv.notify_all() 发出完成信号，唤醒所有剩余的消费者以完成工作。

通过使线程在等待条件变化时能够休眠，实现了忙等待的消除和 CPU 使用率的降低。在此，我们展示了如何通过使用条件变量同步多个线程，来避免竞争问题并在生产者-消费者场景中高效管理共享资源。

### 使用线程池平衡负载

#### 背景

在多线程应用程序中，管理线程的创建和销毁可能会引入显著的开销，尤其是在任务较小或频繁时。每次创建新线程时，都会分配资源，一旦线程完成其任务，这些资源就会被释放。在对性能敏感的应用程序中，这种开销可能会抵消多线程的优势。为了解决这个问题，线程池提供了一种高效的方式来重用固定数量的线程，从而减少不断创建和销毁线程所带来的成本。

线程池维护一组准备执行任务的线程。与为每个任务创建新线程不同，任务被提交到队列中，池中可用的线程会获取并执行它们。这种模型允许更好地控制资源利用率，确保 CPU 核心得到充分利用，并有助于在多个线程之间平衡工作负载，从而实现优化的性能。

#### 线程池的工作原理

线程池通常由以下组件组成：

- 线程池：初始化线程池时会创建固定数量的线程。这些线程等待任务分配给它们。
- 任务：任务（工作单元）被提交到池中并放入队列。当线程可用时，它会从队列中获取一个任务并执行。
- 任务通知：使用条件变量或其他同步机制来通知线程队列中有新任务可用。
- 负载平衡：线程池确保任务在各线程之间均匀分布，最大限度地减少空闲时间并最大化 CPU 利用率。

#### 示例程序：设计线程池

我们将为多线程应用程序设计一个线程池。线程池将由工作线程组成，这些线程会从共享任务队列中不断获取并执行任务。一旦所有任务都被处理，线程池将优雅地关闭。

以下是简单线程池的代码：

```cpp
#include
#include
#include

class ThreadPool {
public:
    ThreadPool(size_t num_threads);
    ~ThreadPool();

    // Add a new task to the thread pool
    void enqueue_task(std::function<void()> task);

    // Shutdown the thread pool
    void shutdown();

private:
    std::vector<std::thread> workers; // Pool of worker threads
    std::queue<std::function<void()>> task_queue; // Queue of tasks

    std::mutex queue_mutex;         // Mutex to protect access to the task queue
    std::condition_variable cv;     // Condition variable to notify workers of new tasks
    std::atomic<bool> stop;         // Flag to indicate shutdown

    // Worker thread function
    void worker_thread();
};

// ThreadPool constructor: initializes worker threads
ThreadPool::ThreadPool(size_t num_threads) : stop(false) {
    for (size_t i = 0; i < num_threads; ++i) {
        workers.emplace_back(&ThreadPool::worker_thread, this);
    }
}

// ThreadPool destructor: shuts down the pool and joins all threads
ThreadPool::~ThreadPool() {
    shutdown();
}

// Add a task to the task queue
void ThreadPool::enqueue_task(std::function<void()> task) {
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        task_queue.push(std::move(task)); // Add the task to the queue
    }

    cv.notify_one(); // Notify one worker thread
}

// Worker thread function: continuously fetch and execute tasks
void ThreadPool::worker_thread() {
    while (true) {
        std::function<void()> task;

        // Fetch the next task from the queue
        {
            std::unique_lock<std::mutex> lock(queue_mutex);

            cv.wait(lock, [this] { return stop || !task_queue.empty(); });

            if (stop && task_queue.empty()) return; // Exit if pool is stopped and no tasks are left

            task = std::move(task_queue.front());
            task_queue.pop();
        }

        // Execute the task
        task();
    }
}

// Shutdown the thread pool
void ThreadPool::shutdown() {
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        stop = true; // Set the stop flag to true
    }
    cv.notify_all(); // Notify all worker threads to finish
    for (std::thread &worker : workers) {
        if (worker.joinable()) {
            worker.join(); // Join each worker thread
        }
    }
}
```

在上述程序中，ThreadPool 构造函数使用指定数量的线程初始化池。每个工作线程运行 worker_thread() 函数，该函数会从任务队列中不断获取任务。

enqueue_task() 函数允许外部代码向池中提交任务。然后将任务推入队列，并通知一个工作线程唤醒并处理该任务。

每个工作线程会从队列中不断获取任务并执行。如果没有可用任务且池未停止，线程会等待直到有任务可用。一旦设置了停止标志，工作线程将停止获取任务并优雅退出。

shutdown() 函数将停止标志设置为 true，并通知所有工作线程完成其任务。一旦所有线程完成当前任务，线程池即关闭。

#### 示例程序：为线程池实现任务

现在，让我们将生产者-消费者场景扩展为使用线程池。在此，我们将有多个模拟生产者和消费者的任务，线程池将在多个线程之间平衡负载。

```cpp
#include
#include
#include
#include
#include
#include

// Global data structures
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;
bool done = false;

// Task for producer: Generates data
void producer_task(int producer_id) {
    for (int i = 0; i < 5; ++i) {
        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
        {
            std::unique_lock<std::mutex> lock(mtx);

            data_queue.push(i + producer_id * 100); // Produce data

            std::cout << "Producer " << producer_id << " produced: " << i + producer_id * 100 << "\n";
        }
        cv.notify_one(); // Notify one consumer
    }
}

{
    std::unique_lock<std::mutex> lock(mtx);

    done = true; // Signal that production is done
}
```






```cpp
cv.notify_all();
}
```

```cpp
// Task for consumer: Consumes data
```

```cpp
void consumer_task(int consumer_id) {
    while (true) {
        std::unique_lock lock(mtx);
        cv.wait(lock, [] { return !data_queue.empty() || done; });
        while (!data_queue.empty()) {
            int data = data_queue.front();
            data_queue.pop();
            std::cout << "Consumer " << consumer_id << " consumed: " << data << "\n";
        }
        if (done) break;
    }
}
```

```cpp
}
int main() {
```

```cpp
// Create a thread pool with 4 threads
ThreadPool pool(4);
```

```cpp
// Enqueue producer tasks
pool.enqueue_task(std::bind(producer_task, 1));
pool.enqueue_task(std::bind(producer_task, 2));
```

```cpp
// Enqueue consumer tasks
pool.enqueue_task(std::bind(consumer_task, 1));
pool.enqueue_task(std::bind(consumer_task, 2));
```

```cpp
// Allow the tasks to complete
std::this_thread::sleep_for(std::chrono::seconds(3));
```

```cpp
// Shutdown the thread pool
```

```cpp
pool.shutdown();

std::cout << "All tasks completed.\n";

return 0;

}
```

在上述脚本中，我们创建了一个包含四个工作线程的线程池。然后我们将任务入队到池中。生产者任务生成数据并将其推入队列，而消费者任务等待数据并对其进行处理。池中的工作线程从队列中获取任务并并发执行它们。线程池确保任务分布在可用线程之间，平衡负载，并确保没有线程长时间处于空闲状态。

与之前的示例一样，生产者使用条件变量在有新数据可用时通知消费者。消费者等待任务被生成，并在任务可用时立即处理它们。所有任务入队后，main() 线程等待几秒钟以允许任务完成，然后调用 pool.shutdown() 来停止线程池并连接所有工作线程。shutdown() 函数设置停止标志以通知所有工作线程，并在退出前等待它们完成当前任务。这确保了线程池的优雅关闭，即在程序终止前处理完所有任务。

同样，线程池将任务分布在多个工作线程之间，确保工作负载平衡。同样，消费者任务并行执行，减少空闲时间并最大化 CPU 利用率。这种平衡使程序运行更高效，特别是在多个线程竞争系统资源时。

在实际应用中，可以根据系统能力调整线程池中的线程数量来进一步优化线程池。例如，常见的方法是将线程数设置为 CPU 核心数，确保每个核心都有一个线程来执行，从而防止超额订阅并最小化上下文切换开销。

```cpp
size_t num_threads = std::thread::hardware_concurrency();
```

```cpp
ThreadPool pool(num_threads);
```

std::thread::hardware_concurrency() 函数返回系统支持的硬件线程数量，这有助于确定线程池的最佳线程数量。这样，你可以动态调整线程池的大小以匹配系统能力并最大化性能。

整个实现演示了如何在多线程应用程序中使用线程池来平衡负载，从而实现更好的可扩展性、减少开销并改进资源管理。如果你能掌握线程池和负载平衡，就可以设计健壮的多线程应用程序，充分利用系统资源，同时保持最佳性能。

### 摘要

简言之，本章首先介绍了如何使用 std::thread 类轻松创建和管理线程，演示如何生成和同步多个线程以执行并行任务。强调了使用互斥锁和锁的重要性，这有助于避免多个线程访问共享数据时出现竞态条件。通过使用 std::lock_guard 等工具，在确保线程安全的同时最大限度地减少性能瓶颈。

本章进一步解释了如何通过控制线程获取多个锁的方式来避免死锁，使用 std::lock() 来安全地管理多个资源的锁定。此外，还介绍了条件变量作为管理线程间通信的一种方式。这些变量允许线程在恢复任务前高效地等待信号。它还包含了实际示例，演示了如何实现高级等待机制，并在满足特定条件时向线程发送信号，例如在生产者-消费者模型中。

最后，探讨了线程池的概念，作为平衡工作负载并减少频繁创建和销毁线程开销的一种有效方法。线程池允许多个任务由固定数量的线程排队并执行，确保在保持高性能的同时最优地使用系统资源。通过这种方法，多线程应用程序可以实现更好的可扩展性和负载平衡，从而更高效地处理并发任务。

## 第 8 章：线程同步与原子操作精通

### 概述

本章探讨了高级线程同步和原子操作概念，重点介绍能够实现更高效、更可靠多线程的方法。我们将从简化线程同步技术开始，重点放在死锁预防和安全线程协作上。接下来，我们将探讨原子操作，它使线程能够在不使用锁的情况下以“全或无”的方式执行某些操作。

我们还将探讨如何使用 future、promise 和 task 来编排线程，它们为管理异步任务和线程间通信提供了更高级别的抽象。最后，我们将讨论无锁数据结构，它允许多个线程在不需要锁的情况下访问和修改共享数据，从而提高性能和可扩展性，尤其是在高并发系统中。总体而言，你将在本章中学习高级同步技术，帮助你创建既高效又功能丰富的多线程应用程序。

### 线程同步与死锁

在当今的多线程应用程序中，死锁可能出现在各种场景中，从操作系统到大规模分布式系统、数据库事务以及游戏引擎等实时应用程序。这些程序通常依赖多个线程或进程来并发处理任务，因此正确的同步至关重要。当线程无限期地等待资源被释放时，整个程序可能会变得无响应，导致崩溃或严重的性能下降。

### 死锁的根本原因

死锁发生必须同时存在四个条件，称为 Coffman 条件：

- 互斥 至少有一个资源以非共享模式持有，这意味着同一时间只有一个线程可以访问该资源。如果另一个线程尝试访问它，则必须等待。
- 占用并等待 一个线程正在持有至少一个资源，同时等待获取当前由其他线程持有的其他资源。
- 非抢占 资源不能被强行从线程中夺走；线程必须在完成任务后自愿释放资源。
- 循环等待 存在一个线程的循环链，其中每个线程持有一个资源，并等待链中下一个线程持有的另一个资源。

死锁发生必须同时满足这四个条件。在大多数情况下，循环等待条件是关键因素，因为它创建了一个没有任何线程可以继续的循环。在程序中识别这些条件的存在是解决死锁可能性的第一步。

### 死锁用例

#### 数据库死锁

在数据库管理系统中，当多个事务同时尝试锁定不同的行或表时，死锁经常发生。例如，如果一个事务锁定行 A 并等待行 B，而另一个事务锁定行 B 并等待行 A，则会出现循环等待条件，两个事务都会发生死锁。

#### 操作系统

在操作系统中，当多个进程需要独占访问内存、文件或设备等共享资源时，可能会发生死锁。例如，两个进程可能各自持有一个不同的锁，并等待对方释放其锁，从而导致死锁。

#### 多线程应用程序

死锁经常发生在多线程程序中，其中线程需要获取多个锁来执行某些操作。如果线程以不同的顺序获取锁，或者在等待其他锁时持有锁，则可能发生死锁。





### 死锁避免技术

死锁可以通过打破一个或多个 Coffman 条件来避免。在本节中，我们将探讨现代系统用于防止死锁和设计无死锁系统的几种高级技术。

### 资源排序

避免死锁最有效的技术之一是资源排序。在这种方法中，所有线程必须按照预定义的全局顺序获取资源。通过确保所有线程以相同的顺序锁定资源，循环等待条件被消除，因为没有线程会等待由链中更后面的线程持有的资源。

例如，如果线程需要锁定资源 A、B 和 C，可以建立一个全局排序规则，要求所有线程必须按 A -> B -> C 的顺序获取锁。这确保不会出现循环依赖，因为线程在持有高序资源后不能请求低序资源。

```
std::mutex mtxA, mtxB, mtxC;

// Thread 1 must lock in order A -> B -> C

void thread1() {
    std::lock_guard lockA(mtxA);
    std::lock_guard lockB(mtxB);
    std::lock_guard lockC(mtxC);
    // Perform operations
}

// Thread 2 must also lock in order A -> B -> C
void thread2() {
    std::lock_guard lockA(mtxA);
    std::lock_guard lockB(mtxB);
    std::lock_guard lockC(mtxC);
    // Perform operations
}
```

通过强制执行获取锁的严格顺序，我们防止循环等待条件，并确保死锁不会发生。

### 锁层次结构与分层锁定

另一种方法是使用锁层次结构。这种技术涉及为每个锁分配数值或层次值，并要求线程只能按升序获取锁。与资源排序类似，锁层次结构通过确保线程不能按无序方式锁定资源来防止循环等待。

锁层次结构在具有复杂资源依赖关系的系统中特别有用。例如，在某些锁被认为比其他锁更关键的系统中，更关键的锁会被分配较低的层次值。只要线程在锁定低值资源后只锁定高值资源，就可以获取多个锁。

### 带定时锁的死锁检测

死锁检测涉及允许死锁发生，但在发生时检测到它们，并通过强制终止参与死锁的线程之一来解决它们。虽然在所有场景下都不是理想的选择，但死锁检测在数据库管理系统等系统中很有用，因为事务可以安全地回滚。

死锁检测的一种更微妙的形式是定时锁。在 C++ 中，std::timed_mutex 允许线程在指定时间段内尝试获取锁。如果线程在分配的时间内无法获取锁，它会放弃并继续，可能稍后再次尝试。这防止线程无限期阻塞，并降低死锁发生的可能性。

```
#include

#include

#include

#include

std::timed_mutex timed_mtx;

void task(int id) {

if (timed_mtx.try_lock_for(std::chrono::milliseconds(100))) {

std::cout << "Thread " << id << " acquired the lock.\n";

std::this_thread::sleep_for(std::chrono::milliseconds(200));

timed_mtx.unlock();

} else {

std::cout << "Thread " << id << " could not acquire the lock in time.\n";

}
}

int main() {
std::thread t1(task, 1);
std::thread t2(task, 2);
t1.join();
t2.join();
return 0;
}
```

在上面的示例脚本中，每个线程都尝试获取定时锁。如果线程在 100 毫秒内无法获取锁，它会继续而不无限期阻塞。这种技术可以防止线程永远等待，从而降低死锁发生的机会。

### 线程优先级反转与优先级继承

死锁也可能由线程优先级反转引起，其中高优先级线程被持有所需资源的低优先级线程阻塞。在高度依赖线程优先级的系统中，例如实时系统，优先级反转可能导致性能瓶颈并引起死锁。

为应对这一问题，现代系统实现优先级继承，其中持有资源的低优先级线程的优先级会暂时提高以匹配被阻塞的高优先级线程的优先级。这确保低优先级线程更快完成任务并释放资源，从而允许高优先级线程继续。

```
// Simulating priority inversion scenario
```

```
// Priority inheritance would boost the priority of the low-priority thread holding the lock.
```

虽然 C++ 不直接提供对优先级继承的支持，但许多操作系统和实时调度库都实现了这种技术，以避免基于优先级的调度系统中的死锁。

此外，优先级继承和无锁数据结构等技术提供了更多高效管理线程同步的方式，确保多线程系统保持响应性、可扩展性和高性能。

### 精确执行原子操作

原子操作是作为单个不可分割步骤执行的操作。在 C++ 中，原子操作由 std::atomic 类模板提供，它确保对变量的读-改-写操作以原子方式执行。这意味着没有其他线程可以中断或干扰该操作，在不需要传统锁定机制的情况下确保线程安全。

在这里，我们将在示例程序中使用原子操作设计高效的并发算法，展示原子操作如何在保持线程安全和提高性能的同时，帮助避免传统锁的开销。

#### 原子操作概述

原子操作的关键优势在于它们提供无锁同步。这允许线程在不需要获取和释放锁的情况下修改共享数据，减少线程间的竞争并提高整体系统性能。

C++ 提供多种原子类型和操作，包括：

- 一种支持原子递增、递减和其他操作的原子整数类型。
- fetch_add() 和 fetch_sub() 原子地向变量添加或减去一个值。
- compare_exchange_weak() 和 compare_exchange_strong() 根据特定条件原子地比较和交换值。
- memory_order 使用 relaxed、acquire 和 release 语义控制内存排序。

现在，我们将这些原子操作应用于一个实际场景，其中需要在多线程程序中高效管理共享资源。

#### 示例程序：在计数器中使用原子操作

我们将以多个线程并发递增的共享计数器为例。传统上，我们可能会使用互斥锁来保护对计数器的访问，确保一次只有一个线程可以修改计数器。但是，使用互斥锁会引入锁定开销，尤其是当许多线程竞争访问时。但是，通过切换到原子操作，我们可以消除对锁的需求，同时确保多个线程可以安全地递增计数器。

下面是我们如何使用原子操作实现原子计数器：

```
#include
#include
#include
#include

std::atomic<int> atomic_counter(0); // Atomic counter variable

void increment_counter(int num_iterations) {

    for (int i = 0; i < num_iterations; ++i) {

        atomic_counter.fetch_add(1); // Atomically increment the counter

    }
}

int main() {

    const int num_threads = 4;

    const int iterations_per_thread = 1000000;

    // Create threads to increment the atomic counter

    std::vector<std::thread> threads;

    for (int i = 0; i < num_threads; ++i) {

        threads.emplace_back(increment_counter, iterations_per_thread);
    }
}
// Join all threads
for (auto& thread : threads) {
    thread.join();
}

std::cout << "Final counter value: " << atomic_counter.load() << "\n";

return 0;
}
```

在上面的程序中，

std::atomic 类型确保计数器可以由多个线程以原子方式递增。这消除了对锁的需求，因为原子操作保证即使多个线程同时访问，计数器也会被安全地修改。

fetch_add() 函数用于原子地将计数器递增 1。该函数确保没有其他线程可以干扰该操作，



这意味着计数器始终会被正确更新，无论有多少个线程在对其递增。

我们创建四个线程，每个线程将计数器递增一百万次。通过使用原子操作，我们避免了锁定和解锁互斥量的开销，否则程序会因线程互相等待释放锁而变慢。

所有线程完成工作后，将打印计数器的最终值。使用原子操作确保最终计数器值正确，即使多个线程正在并发修改计数器。

### 使用比较并交换的高级原子操作

除了基本的原子操作外，原子操作还可用于实现更复杂的同步机制。最强大的原子操作之一是比较并交换（CAS），它允许线程根据共享变量的当前值有条件地更新该变量。此操作在设计无锁数据结构和算法时特别有用。

compare_exchange_weak() 和 compare_exchange_strong() 函数实现了 CAS。它们将原子变量的当前值与预期值进行比较，如果匹配，则更新变量。否则，操作失败，线程可以重试。

以下是使用 CAS 实现简单无锁算法的示例程序：

```cpp
#include <iostream>
#include <thread>
#include <atomic>

std::atomic<int> shared_value(0);

void compare_and_swap_task() {
    int expected_value = 0;

    int new_value = 100;

    if (shared_value.compare_exchange_strong(expected_value,
    new_value)) {
        std::cout << "Thread successfully updated shared value to " <<
        shared_value.load() << "\n";
    } else {
        std::cout << "Thread failed to update shared value. Current value: "
        << shared_value.load() << "\n";
    }
}

int main() {

std::thread t1(compare_and_swap_task);

std::thread t2(compare_and_swap_task);

t1.join();

t2.join();

return 0;

}
```

在这里，compare_exchange_strong() 函数会原子地将 shared_value 的当前值与预期值进行比较。如果值匹配，shared_value 将被更新为新值。如果另一个线程已经更新了该值，操作将失败，线程可以重试或采取其他操作。

通过使用原子操作，我们演示了原子计数器如何允许多个线程并发递增共享变量，而无需互斥量。我们还探讨了比较并交换等更高级的原子操作，这些操作使无锁算法和数据结构的设计成为可能。

### 使用 Futures、Promises 和 Tasks 调度线程

#### Futures、Promises 和 Tasks

Futures、Promises 和 Tasks 提供高级抽象，使线程能够有效通信，从而实现异步操作的清晰同步。这些构造提供了一种灵活的方式来处理异步计算，使协调和检索不同线程的结果变得更加容易。Futures 和 Promises 以互补的方式协同工作。Promise 用于设置由线程或其他任务计算的值。然后由相应的 Future 访问该值，Future 会等待结果可用。一旦计算完成，Future 将检索结果，从而允许不同线程或任务进行同步。

在异步编程中，Future 表示将在未来某个时间点可用的值。它提供了一种访问异步操作结果的方法。另一方面，Promise 是其对应物，在异步操作完成后设置 Future 的值。当线程或函数完成其任务时，它会完成 Promise，从而使结果对 Future 可用。

C++ 标准库提供了以下关键构造：

- std::future: 异步操作完成后检索其结果。
- std::promise: 允许线程设置一个结果，该结果将由 future 检索。
- std::async: 异步启动任务并返回一个 future，以便稍后访问结果。
- std::packaged_task: 包装一个函数或可调用对象，允许其异步运行，并通过 future 访问其结果。

我们将在示例程序中应用这些概念，通过调度线程来执行异步任务。我们将演示 futures 和 promises 如何帮助同步不同线程，同时确保在需要时结果可用，而不会阻塞或引入不必要的延迟。

#### 示例程序：使用 Futures 和 Promises 进行异步计算

考虑一个场景，其中多个线程执行计算的部分，并且需要在最后收集和同步这些计算的结果。我们可以使用 futures 和 promises 来干净利落地实现这一点，如下所示：

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <vector>
#include <chrono>

// A function that performs a computation and returns the result via a
// promise

void compute_value(std::promise<int>& promise, int value) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    promise.set_value(value * value); // Compute the square and set the result
}

int main() {
    const int num_threads = 4;

    std::vector<std::future<int>> futures;

    std::vector<std::promise<int>> promises(num_threads);

    // Spawn threads to perform computations asynchronously
    for (int i = 0; i < num_threads; ++i) {
        // Move the promise into the thread and get the corresponding future
        futures.push_back(promises[i].get_future());

        std::thread(compute_value, std::move(promises[i]), i + 1).detach();
    }

    // Wait for all futures to be ready and print the results

    for (auto& future : futures) {

        std::cout << "Computed value: " << future.get() << "\n"; // Wait for the result

    }

    return 0;
}
```

在这里，
每个线程都与一个 std::promise 和相应的 future 关联。Promise 用于设置计算的结果，Future 用于在计算完成后检索结果。在这里，我们创建四个 promises，每个 promise 都被移动到一个单独的线程中。compute_value() 函数模拟一些工作（通过休眠 100 毫秒），然后将计算结果设置在 promise 中。结果是输入值的平方。

主线程使用 future.get() 等待所有 futures 就绪。此调用会阻塞，直到相应的 promise 设置一个值，确保在继续之前结果可用。一旦结果就绪，它将打印到控制台。

这个简单的示例说明了如何使用 futures 和 promises 来同步多个线程，并检索异步计算的结果，而无需不必要的阻塞。

#### 使用 std::async 进行高级线程调度

除了 promises 和 futures 之外，C++ 还提供了 std::async 函数，它简化了启动异步任务的过程。与 promises 不同，std::async 直接返回与异步任务结果关联的 future。

我们将修改前面的示例，使用 std::async 而不是手动管理 promises 和线程，如下所示：

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <vector>
#include <chrono>

int compute_value(int value) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    return value * value; // Compute the square and return the result
}

int main() {
    const int num_threads = 4;
    std::vector<std::future<int>> futures;
    // Launch tasks asynchronously using std::async
    for (int i = 0; i < num_threads; ++i) {
        futures.push_back(std::async(std::launch::async, compute_value, i + 1));
    }
    // Wait for all futures to be ready and print the results

    for (auto& future : futures) {
        std::cout << "Computed value: " << future.get() << "\n"; // Wait for the result
    }
    return 0;
}
```

在上述程序中，std::async 函数异步启动 compute_value() 函数并返回与结果关联的 future。通过传递 std::launch::async，我们明确请求异步执行（与延迟执行相反，如果使用默认启动策略，可能会发生延迟执行）。

#### 组合 Futures、Promises 和 Tasks

在更复杂的场景中，futures、promises 和 tasks 可以组合起来构建复杂的工作流，其中多个异步任务相互依赖。例如，一个异步任务的结果可能用作另一个任务的输入，以此类推。这可以通过链式 futures 或使用 promises 协调多个任务来实现。

我们将扩展示例程序，演示一个场景：一个任务的结果用于触发另一个任务的执行：



```
#include
#include
#include
#include
```

```
// A function that performs the first computation asynchronously

int compute_initial(int value) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work

    return value * value;
}
```

```
// A function that depends on the result of the first computation

int compute_final(int initial_result) {
    std::this_thread::sleep_for(std::chrono::milliseconds(50)); // Simulate additional work
```

```
return initial_result + 10;
}
```

```
int main() {
  // Launch the first task using std::async
  std::future<int> initial_future = std::async(std::launch::async,
  compute_initial, 5);
  // Wait for the first task to complete and use its result for the second task
  int final_result = compute_final(initial_future.get());
  // Output the final result
  std::cout << "Final computed value: " << final_result << "\n";
  return 0;
}
```

这里，第一个任务使用 std::async 异步执行初始计算。该任务的结果通过 future 获取，future 会等待结果就绪。

然后，第一个任务的结果被传递给 `compute_final()` 函数，该函数基于结果执行额外工作。这说明了如何将异步任务链接在一起，一个任务的结果作为下一个任务的输入。

Futures、promises 和 tasks 为多线程应用中的异步操作编排提供了强大的工具。通过使用这些构造，我们演示了如何使用 futures 和 promises 来管理异步计算，以及 `std::async` 如何简化异步启动任务的过程。

### 构建无锁数据结构以实现极致性能

#### 什么使数据结构无锁？

无锁数据结构为传统线程同步机制提供了一种强大的替代方案。无锁数据结构完全消除了对锁的需求，通过确保多个线程可以并发修改共享数据结构而不会导致数据损坏，从而减少竞争并提高性能。这些结构依赖于原子操作，原子操作允许线程以全或无的方式执行更新，而不会相互阻塞。

如果多个线程可以在不使用锁的情况下并发操作数据结构，并且在任何时候至少有一个线程在取得进展，则该数据结构被认为是无锁的。换句话说，无锁结构保证系统进展不会被任何单个线程阻碍。这使得它们特别适用于预期高并发的系统，例如实时系统、数据库和网络应用程序。

#### 示例程序：构建无锁栈

在本节中，我们将构建一个简单的无锁数据结构，并演示它如何消除与传统锁定机制相关的开销。具体来说，我们将使用原子操作实现一个无锁栈，允许多个线程并发地压入和弹出元素。

我们将首先使用 std::atomic 和比较并交换（CAS）操作构建一个简单的无锁栈。栈是一种常见的数据结构，基于后进先出（LIFO）原则运行，元素被压入栈并按逆序弹出。在多线程环境中，多个线程可能会并发地压入和弹出元素，如果没有正确同步，这可能导致数据竞争。使用 CAS，我们可以确保压入和弹出操作以原子方式执行，允许多个线程在不加锁的情况下并发修改栈。

以下是 C++ 中无锁栈的示例实现：

```
#include
#include
#include
#include

template <typename T>

class LockFreeStack {

private:

struct Node {

    T data;

    Node* next;

    Node(T value) : data(value), next(nullptr) {}

};

std::atomic<Node*> head; // Atomic pointer to the head of the stack

public:

LockFreeStack() : head(nullptr) {}

// Push a new value onto the stack

void push(T value) {

    Node* new_node = new Node(value);

    new_node->next = head.load(); // Set the new node's next pointer to the current head

    // Atomically update the head to point to the new node

    while (!head.compare_exchange_weak(new_node->next, new_node))
    {
        // If the head changed, retry with the updated head value
    }
}

// Pop a value from the stack

bool pop(T& result) {

    Node* old_head = head.load();

    // Try to atomically update the head to the next node

    while (old_head && !head.compare_exchange_weak(old_head, old_head->next)) {

        // Retry if the head was modified by another thread

    }

    if (old_head) {

        result = old_head->data; // Retrieve the data from the old head

        delete old_head; // Free the memory for the old head

        return true;

    }

    return false; // Stack was empty

}

// Check if the stack is empty

bool empty() const {

    return head.load() == nullptr;

}

};
```

在上述实现中，

要将值压入栈，我们首先创建一个新节点。新节点的 next 指针被设置为指向栈的当前头。然后，使用 compare_exchange_weak，我们尝试原子地更新头指针以指向新节点。如果在此期间另一个线程修改了头（即另一个压入或弹出操作），则使用更新后的 head 值重试该操作。

要从栈中弹出值，我们首先加载 head 的当前值。然后，我们尝试使用 compare_exchange_weak 将 head 更新为指向栈中的下一个节点。如果在此期间另一个线程修改了头，则重试该操作。如果栈不为空，则返回栈顶的值，并删除该节点。如果栈为空，则该操作返回 false。

然后，通过使用原子操作和 CAS，我们确保压入和弹出操作都是无锁的，这意味着线程可以并发地操作栈而不会相互阻塞。比较并交换操作确保没有线程能够使栈处于不一致状态，即使存在并发更新也是如此。

无锁数据结构提供显著的性能优势，包括减少竞争、提高可扩展性和降低延迟，这使得它们非常适合对性能至关重要的高并发系统。通过掌握无锁编程技术，可以构建更高效、可扩展和高性能的应用程序。

### 总结

总而言之，本章带我们了解了用于设计高效、高性能多线程系统的高级线程同步技术和原子操作。本章首先探讨了死锁，解释了其根本原因，并提供了资源排序、锁层次和定时锁等解决方案，以防止线程相互等待而陷入僵局。演示了 std::lock() 的作用，以安全地处理多个锁，确保在使用共享资源时不会发生死锁。

接下来，原子操作被引入作为实现无锁同步的方法。通过利用原子变量和 compare_exchange_strong() 和 compare_exchange_weak() 等函数，我们演示了并发算法如何避免传统锁的开销。本章还深入探讨了使用 futures、promises 和 tasks 来编排异步操作。std::async 构造被引入作为以最小努力管理异步任务的高级方式，实现了简单而强大的线程协调。最后，通过实现无锁栈，探讨了无锁数据结构的构建。这演示了原子操作如何允许多个线程在不使用锁的情况下并发地压入和弹出数据，消除了锁定开销，并提高了高并发系统中的性能。

## 第 9 章：提升浮点数和整数性能

### 概述

在本章中，我们将探讨处理浮点数和整数操作的高级技术，重点关注精度、性能和控制。我们将首先了解任意精度，它允许我们执行超出内置类型限制的精度计算。这对于密码学或高精度模拟等应用至关重要。然后，我们将探讨优化算术的方法，通过利用高级 CPU 特性和现代编译器优化来提高性能。

接下来，我们将重点转向定点数，这是一种在避免浮点数不准确性的陷阱的同时，对小数精度提供更大控制的方法。最后，我们将探讨数学常数和舍入，学习如何使用 π 和 e 等常数，以及如何精确管理舍入策略以满足各种数学应用的要求。通过掌握这些技术，我们将能够以精确和高效的方式处理数值计算。





### 任意精度算术

#### 概念及其用途

任意精度算术是指一种计算技术，允许对超过标准数据类型（如 float 和 double）精度限制的数字进行运算。在传统的浮点运算中，精度由分配给数字的位数固定，在处理非常大或非常小的数字时，可能会导致舍入错误、溢出或下溢。任意精度消除了这些限制，允许根据手头任务所需的精度来表示和操作数字。

这种方法在科学计算、密码学和高精度金融计算等领域特别有用，在这些领域中，float 和 double 等内置类型的局限性不足以维持问题所需的精度。任意精度通常通过专门的库实现，例如 GNU 多精度算术库（GNU Multiple Precision Arithmetic Library，GMP），该库允许程序员表示数千甚至数百万位的数字。

#### 任意精度算术的优势

在我们的行星轨道模拟中使用任意精度算术，可以克服标准浮点类型的精度限制，确保模拟在长时间内保持准确。这在科学计算中至关重要，因为微小的错误会随时间累积，导致结果出现重大偏差。

主要优势包括：

- 避免舍入
  使用标准浮点类型时，舍入错误会随时间累积，尤其是在涉及多次迭代或数值非常小变化的模拟中。任意精度通过为计算提供所需的精度来消除此问题。

- 提高
  通过使用任意精度，我们可以模拟需要极高精度的场景，例如天体轨道的精确计算或量子力学系统。

- 灵活
  任意精度算术的主要优势之一是能够根据问题要求调整精度。在某些情况下，我们可能只需要几位额外的精度，而在其他情况下，我们可能需要数千位。

我们将考虑一个任意精度算术至关重要的科学计算场景：在长时间内计算行星轨道。

#### 示例程序：行星轨道模拟

想象我们正在开发一个模拟，用于预测数千甚至数百万年内行星的轨道。行星与其他天体之间的引力相互作用对位置和速度的微小变化极其敏感。使用标准双精度进行这些计算可能导致累积舍入错误，在长时间内会导致预测轨道出现显著不准确。

在这种情况下，需要任意精度算术来确保即使是位置或速度的最小差异也能被准确捕捉，防止错误累积并扭曲结果。我们将演示如何使用任意精度算术来处理此场景。

在此示例中，我们将使用 GMP 库，该库支持任意精度整数、有理数和浮点数。要使用 GMP，您需要安装它并将其与 C++ 项目链接。在我们的演示中，我们将重点介绍任意精度浮点数。

以下是如何在 C++ 程序中设置 GMP 以执行高精度计算：

```
#include
#include // Include the GMP C++ interface
int main() {
// Initialize arbitrary precision floating-point numbers
mpf_class planet_position(0.0, 256); // 256 bits of precision
mpf_class planet_velocity(0.0, 256); // 256 bits of precision

// Set initial conditions for the simulation

planet_position = "1.496e11"; // Initial position of 1.496 x 10^11 meters (approx distance from Earth to Sun)

planet_velocity = "30000"; // Initial velocity of 30,000 meters per second

// Perform some calculations using arbitrary precision arithmetic

mpf_class time_step("1e5", 256); // Time step of 100,000 seconds

mpf_class gravitational_constant("6.67430e-11", 256); // Gravitational constant in m^3 kg^-1 s^-2

mpf_class mass_of_sun("1.989e30", 256); // Mass of the sun in kilograms

// Calculate the gravitational force and update the planet's position

mpf_class force = (gravitational_constant * mass_of_sun) / (planet_position * planet_position);

planet_velocity += force * time_step;

planet_position += planet_velocity * time_step;

// Output the updated position and velocity with high precision

std::cout << "Updated position: " << planet_position.get_str(10) << " meters\n";
std::cout << "Updated velocity: " << planet_velocity.get_str(10) << " meters/second\n";

return 0;
}
```

在这里，我们使用 GMP 提供的 mpf_class 类型声明两个变量 planet_position 和 planet_velocity。这些变量使用 256 位精度初始化，远远超过了一个

初始位置设置为大约地球到太阳的距离（约 1.496e11 米），初始速度设置为每秒 30,000 米。这些是行星轨道模拟的典型值。

引力是根据牛顿万有引力定律计算的，其中两个质量之间的力与它们之间距离的平方成反比。模拟的时间步长设置为 100,000 秒，以模拟行星随时间的运动。

更新后的位置和速度以高精度打印，使用 get_str() 以完全准确的方式输出值。

#### 示例程序：金融计算中的任意精度

虽然后面的示例侧重于科学计算，但任意精度算术在对准确性要求至关重要的金融应用中也是必不可少的。例如，在高频交易系统或大规模金融模拟中，即使是微小的舍入错误也可能导致重大财务损失。以下是一个示例，其中任意精度算术用于以极高精度计算长期复利：

```
#include

#include

int main() {
    // Initialize arbitrary precision floating-point numbers for financial calculations

mpf_class principal("10000.0", 256); // Initial principal of $10,000

mpf_class rate("0.05", 256); // Annual interest rate of 5%

mpf_class years("50", 256); // Investment period of 50 years

// Calculate compound interest: A = P * (1 + r)^t

mpf_class multiplier = 1.0 + rate;

mpf_class final_amount = principal * pow(multiplier, years.get_d());

// Output the final amount after 50 years with high precision

std::cout << "Final amount after 50 years: $" << final_amount.get_str(10) << "\n";

return 0;

}
```

在这里，本金设置为 10,000 美元，年利率为 5%，投资期限为 50 年。这些值使用 GMP 库存储为任意精度浮点数。使用复利公式计算 50 年后的最终金额。由于计算涉及求幂，额外的精度确保了即使在长期投资期限内结果也是准确的。

最终金额以高精度打印，确保即使是最小的分数金额也能被准确表示。总之，使用 GMP 库消除了标准浮点类型的精度限制，确保我们的计算即使在高风险模拟中也保持准确。

### 将算术运算提速

这些情况下的数学运算标准实现可能并非始终针对所需的性能和速度进行优化。通过设计和使用高效算法，我们可以在保持准确性的同时以高速处理复杂的数学运算。本节将重点介绍实现可以高效处理这些运算的算法，以将这些运算提速。

想象我们正在开发一个实时物理模拟，用于计算 3D 空间中物体的轨迹。该模拟涉及求解牛顿运动方程，这需要频繁的三角函数计算（如正弦、余弦和正切）以及用于转换物体位置和方向的向量和矩阵运算。这些运算必须快速执行，因为模拟是实时运行的，这意味着计算中的任何延迟都可能导致可见的滞后或错误的模拟结果。

为了满足实时要求，我们需要确保模拟中使用的数学运算在不牺牲准确性的前提下针对速度进行优化。

#### 数学运算的高效算法

优化数学运算的关键在于利用高效算法来减少不必要的计算，并充分利用现代 CPU 的功能，例如并行处理和向量化。在



在本节中，我们将演示如何实现一些常见数学运算的高效版本，包括矩阵乘法和三角函数计算。

### 优化矩阵乘法

矩阵乘法是物理模拟中的常见操作，尤其是在处理3D空间中的变换和旋转时。矩阵乘法的朴素实现可能相当缓慢，尤其是对于大型矩阵。然而，通过优化算法并利用高效计算技术，我们可以显著加快该操作。

我们将首先实现标准矩阵乘法算法，然后对其进行优化。

```cpp
#include <iostream>
#include <vector>

// Function to perform matrix multiplication

void matrix_multiply(const std::vector<std::vector<double>>& A, const std::vector<std::vector<double>>& B,
                     std::vector<std::vector<double>>& C) {

    int n = A.size();

    for (int i = 0; i < n; ++i) {

        for (int j = 0; j < n; ++j) {

            C[i][j] = 0;

            for (int k = 0; k < n; ++k) {

                C[i][j] += A[i][k] * B[k][j];

            }

        }

    }

}

int main() {

    // Initialize two 3x3 matrices

    std::vector<std::vector<double>> A = {

        {1.0, 2.0, 3.0},
        {4.0, 5.0, 6.0},
        {7.0, 8.0, 9.0}
    };
    std::vector<std::vector<double>> B = {

        {9.0, 8.0, 7.0},
        {6.0, 5.0, 4.0},
        {3.0, 2.0, 1.0}
    };
    std::vector<std::vector<double>> C(3, std::vector<double>(3));

    // Perform matrix multiplication

    matrix_multiply(A, B, C);

    // Output the result

    std::cout << "Resulting matrix:\n";

    for (const auto& row : C) {

        for (double val : row) {

            std::cout << val << " ";

        }

        std::cout << "\n";

    }

    return 0;

}
```

在上述示例中，我们实现了朴素矩阵乘法算法。矩阵乘法操作使用三个嵌套循环执行：

- 外层循环遍历矩阵 A 的行。
- 第二个循环遍历矩阵 B 的列。
- 最内层循环乘并求和矩阵 A 和 B 的对应元素。

此基本算法可行，但未针对性能进行优化，尤其是在处理较大矩阵时。该算法的时间复杂度为 O(n^3)，对于大型矩阵可能慢得无法接受。

#### 优化矩阵乘法算法

为加快矩阵乘法，我们可以应用多种优化技术，例如循环展开、阻塞（也称为分块）以及利用现代处理器中可用的 SIMD（单指令流多数据流）指令。

阻塞。与一次处理一个元素不同，我们将矩阵分成较小的块并分块处理。这种技术通过确保数据在被缓存驱逐前被重复使用来改善缓存使用，从而减少内存访问时间。

SIMD。现代 CPU 支持 SIMD 指令，允许单条指令同时对多个数据点进行操作。通过利用 SIMD，我们可以并行执行多个算术运算，显著加快矩阵乘法。

我们将使用阻塞技术实现更优化的矩阵乘法算法版本：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

// Function to perform matrix multiplication with blocking optimization

void matrix_multiply_blocked(const std::vector<std::vector<double>>& A, const std::vector<std::vector<double>>& B, std::vector<std::vector<double>>& C, int block_size) {

    int n = A.size();

    for (int i = 0; i < n; i += block_size) {

        for (int j = 0; j < n; j += block_size) {

            for (int k = 0; k < n; k += block_size) {

                // Perform matrix multiplication for the current block

                for (int ii = i; ii < std::min(i + block_size, n); ++ii) {

                    for (int jj = j; jj < std::min(j + block_size, n); ++jj) {

                        for (int kk = k; kk < std::min(k + block_size, n); ++kk) {

                            C[ii][jj] += A[ii][kk] * B[kk][jj];

                        }

                    }

                }

            }

        }

    }

}

int main() {

    // Initialize two 3x3 matrices

    std::vector<std::vector<double>> A = {

        {1.0, 2.0, 3.0},
        {4.0, 5.0, 6.0},
        {7.0, 8.0, 9.0}
    };

    std::vector<std::vector<double>> B = {

        {9.0, 8.0, 7.0},
        {6.0, 5.0, 4.0},
        {3.0, 2.0, 1.0}
    };

    std::vector<std::vector<double>> C(3, std::vector<double>(3));

    int block_size = 2; // Set block size for blocking optimization

    // Perform matrix multiplication with blocking

    matrix_multiply_blocked(A, B, C, block_size);

    // Output the result

    std::cout << "Resulting matrix with blocking optimization\n";

    for (const auto& row : C) {

        for (double val : row) {

            std::cout << val << " ";

        }

        std::cout << "\n";

    }

    return 0;

}
```

在上述内容中，与逐个处理每个元素不同，矩阵被分成大小为 block_size 的较小块。通过处理块，我们改善了 CPU 缓存的使用，因为块被加载到缓存中并在被驱逐前被重复使用。较小的块适合 CPU 缓存，减少了缓存未命中次数并提高了内存访问速度。阻塞实现使用三个外层循环遍历矩阵的块，并使用三个内层循环对每个块执行实际的矩阵乘法。

通过使用此优化，我们可以获得更好的性能，尤其是对于大型矩阵。确切的性能提升取决于矩阵的大小和所选的块大小，但一般来说，阻塞会带来缓存利用率和处理速度的显著改善。

### 优化三角函数运算

在实时物理模拟中，正弦、余弦和正切等三角函数常用于旋转和变换计算。尽管这些函数的标准库实现是准确的，但对于每秒需要进行数千或数百万次此类计算的实时应用程序来说，它们可能不够快。

加速三角函数计算的一种方法是使用预计算的查找表。通过预先计算一系列角度的正弦和余弦值，我们可以减少运行时执行这些计算所需的时间。以下是如何为正弦和余弦实现查找表：

```cpp
#include <iostream>
#include <vector>
#include <cmath>

// Function to generate lookup tables for sine and cosine

void generate_trig_tables(std::vector<double>& sin_table, std::vector<double>& cos_table, int num_angles) {

    for (int i = 0; i < num_angles; ++i) {

        double angle = (i * 2 * M_PI) / num_angles; // Convert index to angle in radians

        sin_table[i] = std::sin(angle);
        cos_table[i] = std::cos(angle);

    }

}

// Function to use the precomputed lookup table for sine

double fast_sin(const std::vector<double>& sin_table, int index) {

    return sin_table[index];

}

// Function to use the precomputed lookup table for cosine

double fast_cos(const std::vector<double>& cos_table, int index) {

    return cos_table[index];

}

int main() {

    int num_angles = 360; // Number of angles to precompute (1-degree resolution)

    std::vector<double> sin_table(num_angles);

    std::vector<double> cos_table(num_angles);

    // Generate the sine and cosine lookup tables

    generate_trig_tables(sin_table, cos_table, num_angles);

    // Use the precomputed values for fast sine and cosine calculations

    int angle_index = 90; // Example: 90 degrees (index 90)

    std::cout << "Fast sine of 90 degrees: " << fast_sin(sin_table, angle_index) << "\n";

    std::cout << "Fast cosine of 90 degrees: " << fast_cos(cos_table, angle_index) << "\n";

    return 0;

}
```

在此，我们预先计算一系列角度（在此例中为 0 到 360 度）的正弦和余弦值，并将其存储在查找表中。这使我们能够在运行时即时检索值，消除了重复计算正弦和余弦函数的需要。而且，在模拟期间不再调用 std::sin() 和 std::cos()，我们只需在表中查找预计算的值，从而显著加快计算速度。

通过使用阻塞和查找表等技术，我们可以显著加快这些操作，从而在计算要求高的应用程序中实现实时性能。这些优化确保我们的数学运算既快速又准确，满足高性能计算任务的需求。





### 使用定点算术掌控局面

#### 定点算术基础

定点算术为浮点算术提供了一种强大的替代方案，尤其在需要对数字表示进行精确控制的性能关键型应用中。与浮点数不同，浮点数提供动态范围但可能引入舍入误差，而定点数在小数点前后都使用固定位数来表示数值。这使得在硬件或性能限制导致浮点运算过慢或不精确的系统中，能够获得更高的精度和可预测性。

定点算术在嵌入式实时和数字信号处理中尤其有价值，因为在这些领域，确定性行为和降低计算开销至关重要。在这些系统中，精度要求事先已知，且许多嵌入式处理器缺乏浮点单元（FPU），这使得浮点运算在时间和能耗方面都非常昂贵。

定点数使用固定位数分配给整数部分和小数部分来表示。例如，一个16位的定点数可能分配8位给整数部分，8位给小数部分，这使我们能够表示–128.0到127.99609375范围内的数值，精度为1/256。这种固定分配简化了加法、减法和乘法等算术运算，因为这些运算可以使用整数算术执行，其速度比浮点算术更快，可预测性也更强。

#### 定点算术的性能优势

定点算术相对于浮点算术具有多项优势，尤其在嵌入式系统和实时控制系统等性能关键型应用中：

- 定点算术通常比浮点算术更快，尤其在没有浮点单元（FPU）的硬件上。许多嵌入式处理器缺乏FPU，这意味着浮点运算必须在软件中模拟，其速度远慢于整数算术。
- 在实时系统中，可预测的执行时间至关重要。定点算术具有确定性性能，意味着执行操作所需的时间是恒定的，而浮点算术的性能则可能取决于正在处理的数值。
- 内存：定点数使用比浮点数更少的位数来表示相同范围的数值。这在内存有限的系统（如微控制器）中尤为重要。
- 精度：使用定点算术，我们可以通过调整分配给小数部分的位数来显式控制精度。这使我们能够根据应用需求，在精度和范围之间进行精细的权衡。

#### 实现定点算术

我们将创建一个简单的类来表示定点数，并演示如何使用它们进行算术运算。在我们的示例中，将使用16位来表示数值，其中8位用于整数部分，8位用于小数部分。

```cpp
#include <cstdint>
#include <iostream>

class FixedPoint {
public:
    FixedPoint(int32_t value = 0) : raw_value(value) {}

    // Conversion from double to fixed-point
    FixedPoint(double value) {
        raw_value = static_cast<int32_t>(value * scaling_factor);
    }

    // Conversion to double for output
    double to_double() const {
        return static_cast<double>(raw_value) / scaling_factor;
    }

    // Addition
    FixedPoint operator+(const FixedPoint& other) const {
        return FixedPoint(raw_value + other.raw_value);
    }

    // Subtraction
    FixedPoint operator-(const FixedPoint& other) const {
        return FixedPoint(raw_value - other.raw_value);
    }

    // Multiplication
    FixedPoint operator*(const FixedPoint& other) const {
        // Multiplying two fixed-point numbers requires scaling adjustment
        return FixedPoint((raw_value * other.raw_value) / scaling_factor);
    }

    // Division
    FixedPoint operator/(const FixedPoint& other) const {
        // Division requires scaling adjustment to maintain precision
        return FixedPoint((raw_value * scaling_factor) / other.raw_value);
    }

    // Output the value
    void print() const {
        std::cout << to_double() << std::endl;
    }

private:
    int32_t raw_value; // Stores the fixed-point value as an integer

    static constexpr int32_t scaling_factor = 256; // 8 fractional bits (2^8 = 256)
};

int main() {
    // Initialize fixed-point numbers representing temperatures
    FixedPoint temp1(22.75); // 22.75 degrees Celsius
    FixedPoint temp2(18.5); // 18.5 degrees Celsius

    // Perform arithmetic operations
    FixedPoint sum = temp1 + temp2;
    FixedPoint diff = temp1 - temp2;

    FixedPoint product = temp1 * FixedPoint(2.0); // Multiply by 2
    // (scaling adjustment handled automatically)

    FixedPoint quotient = temp1 / FixedPoint(1.5); // Divide by 1.5

    // Output the results
    std::cout << "Sum: "; sum.print();
    std::cout << "Difference: "; diff.print();
    std::cout << "Product: "; product.print();
    std::cout << "Quotient: "; quotient.print();

    return 0;
}
```

在此，FixedPoint 类将数值存储为一个整数，该整数同时表示整数部分和小数部分。使用了256的缩放因子，对应8位小数位。这使我们能够以1/256的精度表示小数。构造函数允许我们从 double 初始化定点数。该值乘以缩放因子，然后强制转换为整数，以定点数形式存储。

在 main() 函数中，我们使用定点算术表示两个温度读数和18.5摄氏度。我们执行基本算术运算（加法、减法、乘法和除法），并输出结果。

#### 示例程序：用于温度控制的定点算术

我们将扩展之前的温度控制系统，以模拟一个实时反馈回路，其中系统根据当前温度与所需设定点之间的差异来调整加热元件。这种模拟需要快速且精确的计算，因此定点算术是理想的选择。

```cpp
#include <cstdint>
#include <iostream>

class FixedPoint {
public:
    FixedPoint(int32_t value = 0) : raw_value(value) {}

    FixedPoint(double value) {
        raw_value = static_cast<int32_t>(value * scaling_factor);
    }

    double to_double() const {
        return static_cast<double>(raw_value) / scaling_factor;
    }

    FixedPoint operator+(const FixedPoint& other) const {
        return FixedPoint(raw_value + other.raw_value);
    }

    FixedPoint operator-(const FixedPoint& other) const {
        return FixedPoint(raw_value - other.raw_value);
    }

    void print() const {
        std::cout << to_double() << std::endl;
    }

private:
    int32_t raw_value;

    static constexpr int32_t scaling_factor = 256;
};

void control_temperature(const FixedPoint& current_temp, const FixedPoint& target_temp) {
    FixedPoint error = target_temp - current_temp;
    FixedPoint adjustment = error * FixedPoint(0.1); // Adjust temperature based on error
    std::cout << "Adjustment needed: "; adjustment.print();
}

int main() {
    FixedPoint current_temp(21.5); // Current temperature in degrees Celsius
    FixedPoint target_temp(23.0); // Target temperature in degrees Celsius
    control_temperature(current_temp, target_temp);
    return 0;
}
```

在上述示例脚本中，我们模拟了一个简单的反馈回路，其中使用定点算术计算当前温度与目标温度之间的差异，并相应调整加热元件。使用定点算术确保计算既快速又精确，使其非常适合嵌入式设备中的实时控制系统。

### 掌握数学常数与舍入

在 C++23 中，对数学常数和舍入操作的处理得到了显著改进，使开发人员能够编写更准确、更高效的代码。π（圆周率）、e（欧拉数）等数学常数已作为标准库的一部分引入，简化了对这些常用值的访问，无需依赖自定义定义或外部库。此外，舍入技术的改进使开发人员能够更精细地控制数值的舍入方式，确保在性能关键型应用中保持数值精度。

在本节中，我们将重新审视之前演示过的一个程序——使用定点算术的温度控制系统，并展示 C++23 中引入的新数学常数和舍入技术如何增强数值计算。

#### 数学常数

在 C++23 之前，开发人员必须手动定义常用的数学常数，或依赖外部库。现在，C++23 引入了标准化常数，可以直接从 std::numbers 命名空间使用，确保不同编译器和平台之间的精度一致。

引入的一些重要常数包括：



- π 表示数学常数 pi，约等于 3.141592653589793。
- e 表示欧拉数，约等于 2.718281828459045。
- 黄金比例 表示黄金比例，约等于 1.618033988749895。

这些常数可直接用于计算，无需手动定义，确保常数提供的精度保持一致，并针对平台进行了优化。

### 在温度控制系统中应用数学常数

我们将考虑温度控制系统，其中当前温度和目标温度基于反馈回路进行调整。在实际系统中，您可能需要对温度值应用一些变换，例如将调整量按 π 因子进行缩放，以反映系统的几何特性（例如，调整圆形加热系统中的温度）。

这里，我们将演示如何将这些数学常数集成到系统中。

```cpp
#include <iostream>
#include <numbers>

class FixedPoint {
public:
    FixedPoint(int32_t value = 0) : raw_value(value) {}

    FixedPoint(double value) {
        raw_value = static_cast<int32_t>(value * scaling_factor);
    }

    double to_double() const {
        return static_cast<double>(raw_value) / scaling_factor;
    }

    FixedPoint operator+(const FixedPoint& other) const {
        return FixedPoint(raw_value + other.raw_value);
    }

    FixedPoint operator-(const FixedPoint& other) const {
        return FixedPoint(raw_value - other.raw_value);
    }

    FixedPoint operator*(const FixedPoint& other) const {
        return FixedPoint((raw_value * other.raw_value) / scaling_factor);
    }

    void print() const {
        std::cout << to_double() << std::endl;
    }

private:
    int32_t raw_value;

    static constexpr int32_t scaling_factor = 256; // Scaling factor for fixed-point representation
};
```

// Function to control the temperature, applying a constant factor (e.g., pi) for scaling
void control_temperature_with_pi(const FixedPoint& current_temp, const FixedPoint& target_temp) {
    FixedPoint error = target_temp - current_temp;

    // Scale the adjustment by pi (for example, to reflect the circular nature of the system)
    FixedPoint pi_factor(std::numbers::pi);

    FixedPoint adjustment = error * pi_factor;

    std::cout << "Adjustment needed (scaled by pi) ";
    adjustment.print();
}

int main() {
    FixedPoint current_temp(21.5); // Current temperature in degrees Celsius
    FixedPoint target_temp(23.0); // Target temperature in degrees Celsius

    control_temperature_with_pi(current_temp, target_temp);

    return 0;
}
```

这里，我们使用数学常数 π 来缩放温度控制系统所需的调整量。这演示了如何将 `std::numbers` 命名空间中的常数无缝集成到现有程序中。这样做可以避免手动定义常数可能带来的潜在问题，并确保最大精度。

在 `control_temperature_with_pi()` 函数中，温度调整量按 π 的值进行缩放。这可能代表一个实际场景，例如调整圆形加热元件周围的温度，其中系统的几何特性要求调整量按与 π 相关的因子进行缩放。

通过使用预定义的数学常数，我们确保计算过程中精度始终保持。`std::numbers` 常数针对性能和精度进行了优化，确保舍入误差和截断被最小化。

### 改进的舍入技术

在 C++23 中，引入了多种新的舍入模式，使开发者能够更精细地控制舍入处理方式。这些舍入模式在金融系统、科学计算和嵌入式系统等应用中至关重要，因为即使是微小的舍入误差，长期累积也可能导致显著偏差。

C++23 中引入的一些新舍入技术包括：

- 计算两个数的精确中点，防止溢出。
- 在两个值之间执行线性插值，将结果舍入到最近的可表示值。
- 这些函数已得到改进，能够更有效地处理边缘情况，并提供更可预测的舍入行为。

我们将演示如何将这些改进的舍入技术应用于优化温度控制系统中的数值计算。

### 应用改进的舍入技术

在我们的温度控制系统中，假设我们希望确保温度调整始终舍入到最近的 0.1 度，以供显示使用。这需要对值的舍入方式进行精确控制，确保显示的值既准确又易于读取。

我们将使用 `std::round()` 将温度值舍入到最近的 0.1 度，并演示如何优化舍入以兼顾性能和精度。

```cpp
#include <iostream>
#include <cmath>

class FixedPoint {
public:
    FixedPoint(int32_t value = 0) : raw_value(value) {}

    FixedPoint(double value) {
        raw_value = static_cast<int32_t>(value * scaling_factor);
    }

    double to_double() const {
        return static_cast<double>(raw_value) / scaling_factor;
    }

    FixedPoint operator+(const FixedPoint& other) const {
        return FixedPoint(raw_value + other.raw_value);
    }

    FixedPoint operator-(const FixedPoint& other) const {
        return FixedPoint(raw_value - other.raw_value);
    }

    void print() const {
        std::cout << std::round(to_double() * 10) / 10 << std::endl; // Rounding to nearest 0.1 degree
    }

private:
    int32_t raw_value;

    static constexpr int32_t scaling_factor = 256; // Scaling factor for fixed-point representation
};

int main() {
    FixedPoint current_temp(21.57); // Current temperature in degrees Celsius
    FixedPoint target_temp(23.06); // Target temperature in degrees Celsius

    std::cout << "Current temperature (rounded to nearest 0.1): ";
    current_temp.print();
    std::cout << "Target temperature (rounded to nearest 0.1): ";
    target_temp.print();
    return 0;
}
```

在 `print()` 函数中，我们使用 `std::round()` 将温度值舍入到最近的 0.1 度。具体做法是将值乘以 10，舍入到最近的整数，然后除以 10 得到最终结果。

通过将温度值舍入到最近的 0.1 度，我们确保系统显示用户友好的值，同时保持控制系统计算所需的精度。这在小舍入误差可能导致系统不稳定或结果错误的系统中尤为重要。

通过结合新的数学常数和改进的舍入技术，我们可以优化嵌入式系统、实时模拟和科学计算等对性能敏感的应用中的数值计算。使用标准化常数可确保跨平台精度一致，而新的舍入模式则让开发者能更精细地控制值的截断或舍入方式，降低累积误差的风险。

### 总结

归根结底，目标是通过探索更精确、更高效地管理整数和浮点运算的方法来增强数值计算。本章从任意精度算术开始，利用 GMP 等库克服了标准浮点类型的局限性。随后，我们专注于使用高效算法优化算术运算。我们探讨了矩阵乘法和三角运算，演示了阻塞和查找表等技术如何显著提升性能。

重点随后转移到定点算术，它在对性能敏感的应用（尤其是嵌入式和实时系统）中证明非常有用。本章以介绍新的数学常数和改进的舍入方法结束。我们通过使用标准库常数（如 π 和欧拉数）简化了复杂计算，并确保了精度一致性。此外，先进的舍入技术实现了更精确的截断和舍入，减少了数值计算中的错误。这些改进为优化现代 C++ 脚本中的数值操作提供了一整套工具。





## 感谢

## 尾声

我很高兴地说，当本书接近尾声时，我们已经涵盖了 C++23 高级主题中的大部分内容。当我着手撰写《Modern C++23 QuickStart Pro》时，我的目标是确保开发者能够充分利用语言的最新功能。我的目标是绝不让你感到压力过大。我希望你能以全新的眼光看待 C++——一种复杂性不再是负担，而是你可以精准使用的工具的眼光。尤其是在面对不断扩展的功能和可能性时，现代 C++ 可能会让人感到不知所措，这一点我从个人经历中深有体会。但你可以克服它。可变参数模板和无锁数据结构的复杂性可能会让人感到不知所措。

凭借你在这些章节中获得的知识，你将能够优化低级 I/O，构建可扩展的多线程系统，并掌握高级函数签名。到现在，你应该能够管理内存、创建自定义分配器，并像专业人士一样理解缓存行为。我们已经成为数值运算方面的专家，在最关键的时候保证准确性，并且在不牺牲速度的情况下进行线程同步。拥有这些能力不会让你感到无助；相反，它们将为你提供现实世界的工具，可以减轻很多压力。你已经攻克了以前难以理解的概念，现在你对这门语言有了更好的理解和掌控。

这是一段漫长的旅程，但值得一走。你现在已准备好充分利用 C++23 的巨大潜力。无论你是优化高性能应用程序、开发健壮的多线程系统，还是挑战数值精度的极限，你都已准备好迎接任何挑战。你现在立足稳固，准备好自信地面对 C++23 复杂而激动人心的世界。虽然总有更多需要发现，但我希望本书为你提供了所需的工具和灵感，让你继续前进。然而，目前，请花点时间回顾一下你已经走得多远。

做得好！你已成功学完本书。

## 致谢

我要向 GitforGits 表示由衷的感谢，感谢他们在整本书写作过程中始终如一的热情和明智的建议。他们的知识和仔细编辑帮助确保本书对所有阅读水平和理解能力的人都有用。此外，我还要感谢参与出版过程的每个人，感谢他们为使本书成为现实所付出的努力。从校对到广告推广，他们的努力使项目成为了今天的样子。

最后，我要感谢一生中一直给予我无条件的爱与鼓励的每一个人。他们的支持对本书的完成至关重要。感谢你对这项事业的帮助，以及对我的职业生涯持续的关注。

