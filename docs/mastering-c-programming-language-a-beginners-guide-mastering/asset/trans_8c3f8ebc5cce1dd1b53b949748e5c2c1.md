

- 针对单段代码的多个属性：在 C++ 中，现在可以将多个属性应用于单段代码。在这种情况下，编译器会按编写顺序逐一评估每个属性。这使程序员能够创建可以包含多个限制的代码。

### 示例

```
#include <iostream>
// Compilers do not yet support this
// feature, but it will be added in the future.
[[nodiscard]] int g(int h) [[expects:h > 0]]
{
    std::cout << " Always greater than 0"
            << " and return val "
            << "always utilized";
}
```

## C++ 与 C# 特性的区别

C# 与 C++ 属性之间存在显著差异。在 C# 中，派生自 System 允许程序员指定其他特性。与 C++ 不同，在 C++ 中，元信息由编译器固定，不能用于定义新的用户自定义特性；而在 C# 中，元信息不是由编译器固定的，可以用于定义新的用户自定义属性。此限制旨在防止语言发展成一种新形式，否则会使其更加困难。

## 元数据中的属性

元数据特性描述内容的凭据。这些限定符可用于更改内容的处理方式。

元数据属性通常用于根据其值过滤内容。另一种常见用途是根据值标记内容，例如在输出中突出显示受影响的单词。过滤通常使用 audience、platform、product 和 otherprops 进行，而标记则使用相同的特性加上 rev。例如，将作业中的阶段指定为可选或强制，状态和重要性用于特定于工具或特定于转换的行为。

一般来说，元数据属性提供一个或多个由空格分隔的资格值列表。例如，audience 属性 administrator programmer 将内容分类为与管理员和程序员相关。

主题的 audience、platform 和 product 元数据可以使用 topic 元素上的属性或主题序言中的组件来表示。虽然元数据组件更具描述性，但值具有相同的含义，可以一起使用。

- audience：当受众元数据元素的枚举属性中的值用于内容元素的 audience 属性时，它们具有相同的含义。例如，“user”值无论出现在主题 audience 元素的 type 属性中还是内容元素的 audience 属性中，都具有相同的含义。此理念适用于 audience 元素的 type、job 和 experience level 属性。

audience 属性的值也可用于指向 audience 元素中受众的更详细描述。在 audience 属性中引用同一受众时，请使用 audience 元素中的受众名称。audience 属性接受由空格分隔的值列表，这些值可能与任何 audience 组件的 name 值匹配，也可能不匹配。

- platform：操作系统、硬件或其他环境均可视为平台。此属性是主题元数据中 platform 元素的对应项。

platform 属性接受由空格分隔的值列表，这些值可能与序言中 platform 元素的内容对应，也可能不对应。

- product：产品或组件的名称、版本、品牌或内部代码/编号。此属性是主题元数据中 prodinfo 元素的对应项。

product 属性接受由空格分隔的值列表，这些值可能与 prodname 元素的值匹配，也可能不匹配。

- importance：内容的重要性按其优先级衡量。此属性接受单个枚举值。

- rev：修订级别的唯一标识符。

- status：内容的当前状态，此属性接受单个枚举值。

## 使用属性向编译器提供元数据

在涉及能够对类型或数据进行反射或内省的功能，以及定义语言扩展的标准程序时，C++ 此前严重不足。因此，编译器专门为此目的创建了自己的扩展。VC++ 的 __declspec() 说明符和 GCC 的 __attribute__(...) 说明符就是两个示例。另一方面，C++11 引入了属性的概念，允许编译器以标准方式纳入扩展甚至嵌入式领域特定语言。新的 C++ 标准确立了所有编译器都必须支持的一系列特性。

### 操作方法

使用标准属性向编译器提供关于各种设计目标的提示：

- 要确保函数的返回值不会被忽略，请使用 [[nodiscard]] 属性声明函数：

```
[[nodiscard]] int get_value()
{
    return 30;
}
get_value();
```

- 或者，我们可以使用 [[nodiscard]] 属性将枚举和类指定为函数的返回类型；在这种情况下，任何返回此类类型的函数的结果都不能被忽略：

```
enum class [[nodiscard]] ReturnCodes {
    OK, NoData, Error };
ReturnCodes get_value4()
{
    return ReturnCode::OK;
}
```

```
struct [[nodiscard]] Item { };

Item get_value5()
{
    return Item { };
}
```

```
get_value4()
get_value5()
```

- 使用 [[deprecated]] 属性声明被视为已弃用的函数或类型，以确保编译器在使用它们时发出警告：

```
[[deprecated("Use function2()")]]
void function()
{
}
```

```
class [[deprecated]] foo
{
};
```

- 使用 [[maybe_unused]] 属性防止编译器对未使用的变量发出警告：

```
double run([[maybe_unused]] int f,
           double g)
{
    return 2 * g;
}
[[maybe_unused]] auto c = get_value();
```

- 使用 [[fallthrough]] 属性防止编译器对 switch 语句中故意贯穿的 case 标签发出警告：

```
void option2() { }
void option3() { }
int alternative = get_value();
switch (alternative)
{
case 2:
    option2();
    [[fallthrough]];
case 3:
    option3();
}
```

### 工作原理

属性是 C++ 中非常通用的元素；它们几乎可以在任何地方使用，但其实际用法由每个属性决定。类型、函数、变量、名称、代码块和整个翻译单元均可从中受益。

属性使用双方括号给出（例如 [[attr]]），一个声明可以有多个属性（例如 [[attr, attr2, attr3]]）。

属性可以带有参数，例如 [[mode (greedy)]]，也可以是完全限定的，例如 [[sys: hidden]] 或 [[using sys: visibility (hidden), debug]]。

```
int b [[attr1]], c [[attr2]];
int [[attr1]] b, c;
int [[attr1]] b, [[attr2]], c;
```

属性不能存在于命名空间声明中；但是它们可以作为单行声明出现在命名空间中的任何位置。在此示例中，属性是应用于下一个声明、命名空间还是翻译单元，取决于每个属性：

```
namespace test [[debug]];
```

当前的 C++ 编程书籍和教程中，属性经常被忽略或仅被简要提及，这很可能是因为开发人员实际上无法使用它们。

当前的 C++ 编程书籍和教程中，属性经常被忽略或仅被简要提及，这很可能是因为开发人员无法创建属性，因为此语言功能旨在用于编译器实现。在某些编译器中，可能可以定义用户提供的特性；其中一个编译器是 GCC，它提供可带来更多

