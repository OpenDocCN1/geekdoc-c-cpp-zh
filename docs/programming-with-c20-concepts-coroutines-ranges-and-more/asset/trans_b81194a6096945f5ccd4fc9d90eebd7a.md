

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

此外，假设还有另一个头文件 <String> 包含 <StrCat.h>。

该示例至少会引发两个问题。我们通常会有包含依赖项，例如 <string> 或 <type_traits>。然后，使用 <String> 时，<StrCat.h> 的所有头文件都会被再次包含。观察 STL，它通常需要包含 <stdint> 等头文件才能获取 std::size_t 和其他基本类型。例如，std::vector 需要 std::size_t 以及 std::string。

这些重复包含引发的问题是它们会损害编译时间。每次包含头文件时，该头文件都必须在编译器的包含路径列表中查找。然后，文件必须从文件系统读取。接下来，开始解析。尽管我们使用包含保护（include-guards）来防止重复符号和其他问题，但编译器仍需完全解析该头文件，即使有包含保护。如果头文件存储在网络位置，访问时间可能会进一步增加编译时间。反复这样做会进一步损害编译时间。因此，为了获得更好的编译时间，首先要避免的，当然是加快这部分。

## 4.1.2 我喜欢保留秘密

还有更多。请看 Normalize。这里我们看到一个经常出现的典型案例。其意图是提供一个在内部执行某些操作的函数。在此例中，Normalize 做了两件内部的事情。首先，Normalize 使用类型萃取（type-traits）来查询类型的一些属性；其次，ConvertToBoolString 位于 details 命名空间中。由于 Normalize 是一个模板，我们无法将这部分私有内容移至实现文件。对于非模板函数，我们可以这样做，并且我们常常正因如此而这样做，即为了隐藏实现细节。

遗憾的是，使用给定代码时，我们别无选择，只能用 <type_traits> 头文件污染头文件 <string> 以及所有其他头文件（包括 <StrCat.h>）。对于 <string>，情况略有不同，因为这里的目的是将所有内容转换为字符串。但我们可以提出一个问题：<StrCat.h> 是否应该负责为包含它的文件提供 <string>，还是 <String.h> 是更好的选择。

这使我们不仅面临之前提到的潜在性能损失，还面临一个设计问题。隐藏细节及其所有内容是不可能的。这会导致编译器需要解析更多代码，从而再次损害编译时间。

让我们看看模块能为我们做什么。我们开始探讨不同类型的模块以及创建它们的语法。

## 4.2 创建模块

总的来说，我认为创建模块很简单。你只需要学习两个新关键字，其中一个是上下文相关关键字：

- `module` 声明一个模块或说明文件是模块的一部分。这是上下文相关的。
- `import` 一个模块或头文件单元。

第三个关键字你已经知道：`export`。正如其名称所暗示的那样，`export` 允许我们控制从模块导出哪些符号。

创建模块时，我们可以先稍微“作弊”一下，通过创建所谓的头文件单元（header unit）来获得快速、廉价的解决方案。头文件单元是通过 `import` 导入的旧式头文件。它与 `#include` 的区别在于，`import` 语句开头没有井号字符，并且以分号结尾。编译器可以自动将头文件转换为模块，并将其内容作为模块编译。这让你立即获得模块的速度，以及其他好处，例如隐藏宏定义。

另一个、好得多的选择是创建一个命名模块。这种命名模块就是我们所说的模块。命名模块使用新语法并使用模块的所有功能。请将头文件单元视为过渡工具。

### 4.2.1 头文件单元

头文件可以转换为头文件单元，但这不会拥有模块的所有好处。例如，使用头文件单元时，我们无法控制导出哪些符号。对头文件单元的一个非常简单的看法是，它们就是预编译头文件。

回到第 132 页清单 4.1 中的示例，要将 <StrCat.h> 变成头文件单元，我们使用 `import` 而不是 `#include`：

```
import "StrCat.h";
```

![](img/bbaff37bce544830ce49dff9e08d5e59_134_0.png)

引号或尖括号的表示法与包含文件相同。第一种语法在本地文件夹中查找，而第二种语法期望文件位于编译器的系统包含路径中。

开始使用头文件单元时，有趣的部分是构建系统。正如我所说，它们基本上是预编译头文件。这意味着我们需要一个步骤来预编译这样的头文件，其次，结果需要存储在已知位置。我在此处跳过详细信息，因为它们在很大程度上取决于你的编译器和工具链。此外，在撰写本文时，一些主要编译器尚未完全支持模块。

### 4.2.2 命名模块

处理模块并获得模块全部功能的更好方法是创建一个命名模块。

让我们看看模块的骨架，或者更准确地说，模块接口。

```cpp
module;  ① Starts the module, only required, if we have legacy
includes / Global module fragment, legacy #includes go here

[export] module AwesomeModule;  ② Export if it is an
interface / Module Purview, imports go here

import x;  ③ Import something only visible in the module
export import y;  ④ Import something and export it

export
{
  ⑤ Export everything in here
}

export void Fun();  ⑥ Export individual symbol
void Bun();  ⑦ This symbol stays in the module
```

命名模块在 ① 处以全局模块片段开始。这部分是可选的。当我们需要包含旧式头文件时，需要全局模块片段。

接下来，④ 启动名为 AwesomeModule 的命名模块的模块接口。没有 export，我们处理的是模块实现。这是一个可选步骤。与以前的头文件一样，我们可以决定拆分接口和实现，这可能更多是代码组织问题。在启动命名模块后，所谓的 Purview 开始。我们在此处所做的一切默认都是私有的。所有需要在模块外可见的符号都需要在前面加上 export。

### 模块有新的后缀名吗？

一旦你开始编写模块，可能会问自己命名模块的正确文件扩展名是什么？

人们希望为模块接口文件设置专用的文件扩展名。原因之一是能够快速知道项目是否包含模块，或者编写快速搜索命令以仅在模块接口文件中查找符号。

两大编译器 Clang 和 MSVC 支持不同的模块接口文件扩展名

- Clang: .cppm or .cxxm
- MSVC: .ixx

GCC 似乎可以在没有扩展名提示的情况下检测文件是否为模块接口。

然而，对于可选的模块实现文件，没有编译器提供新的后缀。原因是这些文件或多或少就像常规 C++ 文件，因此你可以为这些文件使用常用的文件扩展名。

我们可以在 ⑤ 中看到，可以创建一个完整的导出作用域。替代方案是在符号前加上 export，如 ② 所示。没有该 export 且在导出作用域之外，符号仅在模块内可见，如 ⑦ 所示。

命名模块与头文件单元之间有一个非常关键的区别：后者保留宏，而模块不保留。

### 模块名称中的点号

与你可能了解的其他语言不同，在其他语言中名称中的点号暗示某种包结构，但 C++ 模块名称中的点号纯粹是出于美观考虑。它们对编译器的结果没有任何影响，只影响我们人类的可读性。

太好了！有了这些新知识，我们可以将第 132 页的清单 4.1 打磨成一个闪闪发光的命名模块，并获得模块的所有好处。

