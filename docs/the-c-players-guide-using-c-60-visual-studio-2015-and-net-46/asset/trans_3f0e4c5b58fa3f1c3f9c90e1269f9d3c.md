

OpenGL 库（一种非常常见的 3D 图形库）通常都会有一个，每个 UI 框架（如 Windows Forms 和 WPF）也都有一个。列表还在继续。

你可能会想，为什么它们不能都使用同一个类呢？复用代码，还有所有那些良好的软件工程行话。

这是个好主意。理论上是这样。但这些不同的库各自需要从它们的 **Point** 类中获得不同的东西。有些希望它是 2D 的，有些希望它是 3D 的。有些想使用 **floats**，而有些想使用 **doubles**。而且它们各自希望自己的 **Point** 类能够做不同的事情。它们从根本上是不同的类型，只是碰巧有相同的名字。

命名空间就派上用场了。

A **namespace** is simply a grouping of names.

通常，人们会将相关代码放在同一个命名空间中，因此你也可以把命名空间看作是相关代码的模块或包。命名空间有点像姓氏。它们将某个名称的一种类型与其他同名类型区分开来。

## 完全限定名

回顾一下那个 **Point** 类，Windows Forms 的 **Point** 类位于 **System.Drawing** 命名空间中。WPF 版本位于 **System.Windows** 命名空间中。命名空间让你能够区分你指的是哪一个。

当组合在一起时，命名空间名和类名被称为 _完全限定名_。**System.Drawing.Point** 是一个完全限定名，**System.Windows.Point** 也是。你指的是哪一个，不会有任何歧义。

到目前为止，我们一直没有使用完全限定名。但我们本可以使用。例如，我们使用 **Math** 类的每个地方，都可以使用完全限定名 **System.Math**。我们本可以说 **System.Math.PI** 和 **System.Math.Sin(1.2)**。

## using 指令

你始终可以使用完全限定名，但在大多数情况下，这需要输入太多内容，而且往往会让你的代码可读性降低。

在任何特定文件中，我们都有能力指出一个命名空间并说：“我正在使用该命名空间中的内容，所以如果我不使用完全限定名，你就去那里找。” 这是通过插入一个 **using 指令** 来完成的，我们从一开始就在这样做。

在文件顶部，我们可以列出将要频繁使用的所有命名空间名称。有了针对 **System** 的 **using 指令**（**using System;**），我们就可以使用 **System** 命名空间中任何内容的名称，而不需要使用完全限定名。（当我们在 Visual Studio 中创建新文件时，这个特定的 **using 指令** 连同其他几个指令会被添加到我们的文件中。）

这就是为什么我们一直可以直接说 **Math.PI**，而不必说 **System.Math.PI**。我们的程序文件顶部已经有一个 **using System;** 语句。

## 错误“找不到类型或命名空间 X”

如果你尝试使用类型的非限定名，省略命名空间，并且没有适当的 using 指令，你会遇到以下错误：

> 找不到类型或命名空间 'X'（是否缺少 using 指令或程序集引用？）

这列出了问题的两个可能原因：缺少 using 指令或缺少程序集引用。通常发生的是前者。（缺少程序集引用在第 42 章中介绍。）这可以通过简单地添加适当的 using 指令来轻松解决。（或者改用完全限定名。）

你可以用两种方式添加缺失的 using 指令。首先，你可以滚动到文件顶部，手动输入正确命名空间的 using 指令。这可行，但有几个小问题。如果你不知道实际需要哪个命名空间，就得在互联网上到处查找才能弄清楚，即使你知道正确的命名空间，你也得放下手头的工作，等做完再找回来。

有一个更简单的快捷方式。

为了演示，我进入我的程序并删除了其中的 using System; 语句，因此 C# 不再知道如何处理 Math。

一旦你输入类似这样的内容：

```
double pi = Math.PI;
```

你会看到 Visual Studio 会将 Math 标红，因为它不知道如何处理它：

```
class Program
{
    static void Main(string[] args)
    {
        double pi = Math.PI;
    }
}
```

发生这种情况时，用鼠标悬停在带下划线的单词上，会弹出两个额外的 UI 元素：一个灯泡图标和一条描述错误的消息，其中带有显示可能修复方法的链接。

```
class Program
{
    static void Main(string[] args)
    {
        double pi = Math.PI;
    }
}
The name 'Math' does not exist in the current context
Show potential fixes (Ctrl+.)
```

无论是点击灯泡还是点击显示可能修复方法的链接，你都会得到一份解决这个（或任何其他）问题的方法列表。

double pi = Math.PI;

- using System;
- 将 'Math' 改为 'System.Math'。
- 生成属性 'Program.Math'
- 在 'Program' 中生成字段 'Math'
- 生成只读字段 'Program.Math'
- 生成局部变量 'Math'
- 为 'CreatingClasses' 中的 'Math' 生成类（在新文件中）
- 为 'CreatingClasses' 中的 'Math' 生成类
- 为 'Program' 中的 'Math' 生成类
- 生成新类型...

点击 using System; 会自动为你添加 using 指令。（点击那里的第二个选项会自动将你的代码更改为使用完全限定名。）

这样你就不需要记忆或到处查找事物所在的命名空间，因为 Visual Studio 会为你找出来。你甚至不需要离开正在处理的工作来做这件事。

我还应该指出，有一个键盘快捷键可以弹出这个菜单：Ctrl + .（句号键）。

如果你使用的类型名称存在于多个命名空间中，那个小下拉框可能会有多个选项。如果是这样，你需要确保选择正确的那个。选择错误的那个通常是浪费一个小时和头疼的快捷方式。

## 名称冲突

在少数罕见的情况下，你会为两个命名空间添加 using 指令，而这两个命名空间都包含同名的类型。这被称为名称冲突，因为非限定名是歧义的。在这种情况下，即使你为非限定名添加了 using 指令，它仍然无法弄清楚。

解决这个问题的一个方法就是回到使用完全限定名。这往往是我偏好的解决方案。它能保持事物清晰且无歧义。但处理名称冲突还有另一种方法：别名。

## 使用别名解决名称冲突

你也可以使用别名来解决名称冲突的问题。别名是为现有类型名称创建新名称的一种方法。你可以把它看作是一个昵称。

为了演示，假设你有以下代码，它无法编译，因为 C 是一个名称冲突：

```
using N1;
using N2;

namespace N1
{
    public class C { }
}

namespace N2
{
    public class C { }
}
```

```
}
namespace NamespaceExample
{
    class Program
    {
        static void Main(string[] args)
        {
            C c = new C(); // 编译器无法判断你使用的是 N1.C 还是 N2.C。
        }
    }
}
```

你可以使用 **using** 关键字来定义别名（是的，**using** 关键字有很多用途）：

```
using CFromN1 = N1.C;
```

这一行会放在你想要使用它的命名空间内部（本例中是 **NamespaceExample**）。现在你可以使用 **CFromN1** 作为类名，而不只是 **C**。完整的代码可能如下所示：

```
using N1;
using N2;

namespace N1
{
    public class C { }
}

namespace N2
{
    public class C { }
}
```

```
namespace NamespaceExample
{
    using CFromN1 = N1.C; // 这里的名称是任意的。你甚至可以使用 'C'。

    class Program
    {
        static void Main(string[] args)
        {
            CFromN1 c = new CFromN1();
        }
    }
}
```

当然，这种方法的缺点是你现在有一个额外的名称在四处飘荡，但实际上它并不存在于任何地方。它是一个别名。

如果可以完全避免名称冲突，那就这么做。为你自己的类选择不与常见类型名称冲突的名称。但有时，你别无选择，需要在完全限定名和别名之间做出选择，两者都有优缺点。

## 静态 using 指令

在谈论 **using** 指令的同时，还应该讨论 C# 6.0 的另一个新功能：**using static** 指令。

