

```
return a(std::forward<R>(r));
}
```

我们知道第一个参数必须是一个范围。我们甚至让编译器推导了第二个模板类型，然后用它来实例化 custom_take_range_adaptor_closure。与其在这里使用这种显式类型，不如使用 std::invocable 概念来确保第二个模板参数是一个可调用对象。这样，我们就不需要显式命名类型，同时仍然保留要求。

这不算什么，但它为你节省了为每种类型实现 operator| 的工作。

### 速查笔记

- 代码重复更少：使用 `std::ranges::sort(v);` 而非 `std::sort(v.begin(), v.end());`
- 使用 `std::ranges::begin` 而非 `std::begin` 时，我们始终会获得约束检查，即使此调用最终归结为用户提供的 `begin`。
- 范围阻止我们在临时对象最终成为悬空引用时传递它们。
- 需要注意的是，使用范围时，向算法传递临时对象成为可能。看起来方便的事情未必真方便。
- 如果从自定义范围适配器返回 lambda，请务必按值捕获。

## 第 4 章

## 模块：更优的包含方式

模块是 C++ 中备受期待的特性之一。在某些平台上，我们可以使用预编译头文件，但它们从未被标准化。C++20 通过标准化模块的定义，最终改变了这一状况。本章我将向你介绍模块的工作原理，并展示如何在旧系统中引入模块。在开始之前，我先解释一下没有模块的世界，这自然引出了为何你想要使用模块。

### 4.1 关于模块需求的背景

根据我的经验，在讨论模块时，编译速度提升是一个经常被提及的点。虽然这可能成立，但其他方面也使得模块非常受欢迎。

#### 4.1.1 包含地狱

让我们先考虑以下头文件 <StrCat.h>，它完全没有使用模块：

```
#ifndef STRCAT_H
#define STRCAT_H

#include <string>
#include <type_traits>

namespace details {
inline std::string ConvertToBoolString(bool b)
{
    return b ? std::string("true") : std::string("false");
}
} // namespace details

template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bools first, we like their string representation.
    if constexpr(std::is_same_v<std::remove_cvref_t<T>, bool>) {
        return details::ConvertToBoolString(arg);
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}

#endif /* STRCAT_H */
```

此外，假设还有另一个头文件 <String> 包含了 <StrCat.h>。

该示例至少会引发两个问题。我们经常会有包含依赖，例如 <string> 或 <type_traits>。然后，使用 <String> 时，<StrCat.h> 的所有头文件会被再次包含。观察 STL，它通常需要包含 <cstdint> 等头文件来获取 std::size_t 和其他基本类型。例如，std::vector 需要 std::size_t，也需要 std::string。

这些重复包含引发的问题是它们会损害编译时间。每次包含头文件时，该头文件都必须在编译器的包含路径列表中查找。然后，文件必须从文件系统读取。接下来，开始解析。虽然我们使用包含保护（include-guards）来防止重复符号和其他问题，但编译器必须完全解析头文件，即使有包含保护也是如此。如果头文件存储在网络位置，访问时间可能会进一步降低编译时间。重复这样做会进一步损害编译时间。因此，为了获得更好的编译时间，首先要避免的，当然是加快这部分。

### 4.1.2 我喜欢保留秘密

还有更多。看看 Normalize。这里，我们看到了一个经常出现的典型案例。其意图是提供一个在内部执行某些操作的函数。在此例中，Normalize 做了两件内部的事情。首先，Normalize 使用类型特征来查询类型的一些属性；其次，ConvertToBoolString 托管在 details 命名空间中。因为 Normalize 是一个模板，我们无法将这部分私有代码移到实现文件中。我们可以对非模板函数这样做，我们经常正因如此而这样做：为了隐藏实现细节。

遗憾的是，根据给定的代码，我们别无选择，只能用 <type_traits> 头文件污染头文件 <String> 以及所有其他头文件，包括 <StrCat.h>。对于 <string>，情况略有不同，因为这里的目的是将一切转换为字符串。但我们可以提出一个问题：是应该由 <StrCat.h> 负责为包含文件提供 <string>，还是 <String.h> 是更好的选择。

这使我们面临之前讨论过的潜在性能惩罚以及一个设计问题。隐藏细节及其所有内容是不可能的。这会导致编译器需要解析更多代码，从而可能损害编译时间。

让我们看看模块能为我们做什么。我们首先来看不同类型的模块以及创建它们的语法。

### 4.2 创建模块

总的来说，我认为创建模块很简单。你只需要学习两个新关键字，其中一个是上下文相关关键字：

- module 声明一个模块或说明文件是模块的一部分。这是上下文相关的。
- import 一个模块或头单元。

第三个关键字你已经知道，就是 export。正如其名称所暗示的，export 允许我们控制从模块中导出哪些符号。

在创建模块时，我们可以先稍微“作弊”一下，通过创建所谓的头单元来获得快速、廉价的解决方案。头单元是一个通过 import 导入的旧式头文件。它与 #include 的区别在于，import 语句开头没有井号字符，并且以分号结尾。编译器可以自动将头文件转换为模块，并将其内容作为模块编译。这为你提供了模块的即时速度，以及其他好处，例如隐藏宏定义。

另一个、好得多的选择是创建一个命名模块。这种命名模块就是我们所说的模块。命名模块使用新语法和所有模块特性。请将头单元视为过渡工具。

#### 4.2.1 头单元

头文件可以转换为头单元，但它不会拥有模块的所有好处。例如，使用头单元时，我们无法控制导出哪些符号。对头单元的直观看法是，它们就是预编译头文件。回到第 132 页清单 4.1 中的示例，要将 <StrCat.h> 制作为头单元，我们使用 import 而不是 #include：

```
import "StrCat.h";
```

"" 或 <> 的表示法与包含文件相同。第一种语法在本地文件夹中查找，而第二种语法期望文件位于编译器的系统包含路径中。

开始使用头单元时，有趣的部分是构建系统。正如我所说，它们基本上是预编译头文件。这意味着我们需要一个步骤来预编译这样的头文件，其次，结果需要存储在已知位置。我在此处跳过详细信息，因为它们在很大程度上取决于你的编译器和工具链。此外，在撰写本文时，一些主要编译器尚未完全支持模块。

#### 4.2.2 命名模块

处理模块并获得模块全部功能的更好方法是创建一个命名模块。

让我们来看看模块的骨架，或者更准确地说，模块接口。

```
module; // Starts the module, only required, if we have legacy includes
// Global module fragment, legacy #includes go here
[export] module AwesomeModule; // Export if it is an interface
// Module Purview, imports go here
import x; // Import something only visible in the module
export import y; // Import something and export it
export
{
// Export everything in here
}
export void Fun(); // Export individual symbol
void Bun(); // This symbol stays in the module
```

命名模块从 A 处的全局模块片段开始。这部分是可选的。当我们需要包含旧式头文件时，需要全局模块片段。

接下来，B 处启动了名为 AwesomeModule 的命名模块的模块接口。没有 export，我们处理的是模块实现。这是一个可选步骤。与头文件一样，我们可以决定拆分接口和实现。但是，由于模块允许我们保持模块内部内容，拆分接口和实现可能更多地成为组织代码的问题。在启动命名模块后，所谓的 Purview 开始。我们在此处所做的一切默认都是私有的。所有应在模块外可见的符号都需要在前面加上 export。

