

## 了解命名空间层次结构

命名空间层次结构可方便地组织大量类。

大型软件应用程序可能包含大量类。为了便于理解和引用，通常有助于按功能区域的层次顺序组织类。例如，CompanyA 可以将处理应付账款功能的类作为 CompanyA.Accounting.Payable 命名空间的一部分来组织。这是一个由点分隔的三级层次结构。您可以在这些级别的每个级别上拥有类：CompanyA、Accounting 和 Payable。在根级别，您通常会有更通用的类，随着您在层次结构中越深入，类会变得更加专业化。您可以在命名空间层次结构中拥有组织类所需的任意多个级别。

.NET Framework 广泛使用命名空间来组织其所有类。例如，System 命名空间对所有基本类进行分组。System.Data 命名空间组织用于数据访问的类。System.Web 命名空间用于 Web 相关类，等等。

使用命名空间后，您可能会得到非常长的完全限定类名，这可能导致程序非常冗长且需要大量输入。C# 通过 using 指令解决了这个不便。您可以在类文件顶部这样使用 using 指令：

```
using System.Text;
```

一旦您为命名空间包含了 using 指令，就不需要在代码中完全限定来自该命名空间的类。例如，您可以这样写：

## 使用命名空间

准备就绪。要在程序中使用命名空间，请执行以下步骤：

- 1. 基于 Visual C# 控制台应用程序模板添加新项目。将项目命名为 UsingNamespaces

- 2. 使用以下代码替换 Program.cs 文件中的代码：

```
using System;
using System.Text;
namespace CompanyA
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb =
                new StringBuilder("Sample");
            Console.WriteLine(sb.ToString());
        }
    }
}
```

- 3. 选择“调试” > “启动但不调试”。控制台窗口将显示以下输出：

Sample

- 4. 保存您的项目。

暂停。保持项目打开，以便在下一个练习中使用。

在此代码示例中，Program 类本身是 CompanyA 命名空间的一部分。Program 类的完全限定名称是 CompanyA.Program。Program 类正在使用两个类，StringBuilder 类属于 System.Text 命名空间，Console 类属于 System 命名空间。如果您不在代码顶部编写 using 指令，则每次使用类时都需要使用类的完全限定名称，如下所示：

```
System.Text.StringBuilder sb =
    new System.Text.StringBuilder("Sample");
```

这可能会使您的代码非常冗长。但是，当您编写 using 指令时，您只需编写类名，编译器会为您完全限定类名。

如前所述，在某些情况下，同名的类可能存在于两个不同的命名空间中（例如 CompanyA.Widget 和 CompanyB.Widget）。在这种情况下，当您编写如下代码时，会发生冲突：

```
using CompanyA;
using CompanyB;
namespace CompanyA
{
    class Program
    {
        static void Main(string[] args)
        {
            Widget w = new Widget();
        }
    }
}
```

在这种情况下，编译器无法自动解析 Widget 类的正确引用（您将看到编译错误），因为 CompanyA 和 CompanyB 命名空间中都有 Widget。您可以通过将 using 指令更改为以下内容来消除这种歧义：

```
using CompanyA;
using CompanyBWidget = CompanyB.Widget;
```

在这里，using 指令为 CompanyB.Widget 类定义了一个新的非歧义别名 CompanyBWidget。现在，当您在代码中仅使用 Widget 时，该类将始终解析为 CompanyA.Widget。要引用 CompanyB.Widget，您将使用新别名 CompanyBWidget。

> **请注意**
>
> 为避免引用中可能出现的歧义，请勿将命名空间与该命名空间内的类使用相同的名称。

## 使用常见的 .NET Framework 命名空间

.NET Framework 使用命名空间来组织其所有类，并提供大量您可以在代码中使用并从中受益于预定义功能的类集合。

为了便于理解和引用，这些类根据其提供的功能被组织到命名空间中。表 1-2 列出了一些常用命名空间及其提供的功能类型。

## 表 1-2

.NET Framework 中常用命名空间示例

| 命名空间 | 描述 |
| :--- | :--- |
| System | 包含定义大多数常见功能的基本类和基类 |
| System.Data | 包含用于访问和管理数据的类 |
| System.IO | 包含提供输入和输出功能的类 |
| System.ServiceModel | 包含帮助您构建 Windows Communication Foundation (WCF) 应用程序的类 |
| System.Web | 包含帮助您构建 Web 应用程序的类 |
| System.Windows | 包含帮助您构建 Windows 应用程序的类 |
| System.Xml | 包含用于处理 XML 的类 |
| System.Text | 包含用于文本编码和字符串操作的类 |
| Microsoft.CSharp | 包含支持 C# 编程语言编译和代码生成的类 |

这只是一个精选的命名空间列表，用于让您大致了解。您可以在 msdn.microsoft.com 上找到所有命名空间及其类的完整列表。

## 了解和创建类库

类库是以类、接口和其他类型定义的功能集合，可用于创建应用程序、组件和控件，并可重复使用。

认证准备：
类库是如何创建的，类库背后的逻辑是什么？
2.4

假设您正在开发一个订单录入应用程序。该应用程序包含多个表单，用户需要在其中输入数据。其中许多表单都需要验证用户输入的项目编号。一种编程方法是在每个页面上编写此验证功能。但这不是理想的解决方案，因为这会要求您一遍又一遍地编写相同的代码。如前一章所述，更好的解决方案是在一个类中一次性编写该功能，然后在每个页面上重用该类。

当您开发复杂的业务应用程序时，您会发现可以打包成可重用类的多个功能领域。这些类的集合就成为一个类库。但是，当您使用“库”这个词时，隐含的意思是有一些组织方式，使用户能够轻松找到并使用他们想要的内容。就像图书馆不会将书籍堆在一个大堆里一样，软件开发人员也不会将大量不相关的类打包在一个文件中。

您可以使用一些工具来创建良好的类库，其中两个最重要的工具是：

- * 命名空间

- * 程序集

您在上一节中了解了命名空间。在生成程序集时，您可以指定代码的打包方式。例如，当您生成 Visual Studio 项目时，在大多数情况下，您得到的是一个程序集，通常以 DLL 或 EXE 文件的形式存在。

可以这样理解程序集：如果将所有代码打包在一个文件中，用户将无法灵活地包含他们需要的部分；他们被迫要么接受整体，要么完全放弃。因此，在打包代码时，您应仔细规划，将相关功能打包在一起，将不相关功能打包在单独的程序集中。例如，如果您正在开发 Web 应用程序，在大多数情况下，您不需要 System.Windows.dll 程序集（用于创建客户端应用程序）中包含的功能。

**请注意**
程序集在第 4 课“代码编译和部署”中有更深入的讨论。

理解命名空间和程序集之间的区别很重要。命名空间使您能够将类组织成逻辑分组。一个命名空间可以跨越一个或多个程序集。另一方面，程序集更具体；它指定哪些代码进入磁盘上的哪个文件。虽然通常将特定命名空间中的所有类作为单个程序集的一部分，但这并非必要。

## 创建类库

使用 Visual Studio 中的类库项目模板创建类库。

以下练习演示了如何将类打包到类库中。您将创建一个名为 OrderValidation 的类，它是 CompanyA.Orders 命名空间的一部分。OrderValidation 类提供一个名为 IsProductValid 的方法，用于验证给定的产品 ID 是否有效。

通常，类库会有多个类和类成员，但这个简单的练习说明了该过程。

## 创建类库

准备就绪。要将类打包到类库中，请执行以下步骤。

- 1. 基于类库模板创建新项目。将项目命名为 Orders。

- 2. 将文件 Class1.cs 重命名为 OrderValidation.cs。

- 3. 使用以下代码替换 OrderValidation.cs（包括命名空间定义）中的代码：

```
namespace CompanyA.Orders
{
    public static class OrderValidation
    {
        public bool IsProductIdValid(string id)
        {
            if (id.Length == 6
                && id.StartsWith("Z"))
                return true;
            else
                return false;
        }
    }
}
```

- 4. 生成项目。Order.dll 文件将在项目的输出文件夹中创建（通常是 bin\debug 或 bin\release）。

- 5. 保存您的项目。

