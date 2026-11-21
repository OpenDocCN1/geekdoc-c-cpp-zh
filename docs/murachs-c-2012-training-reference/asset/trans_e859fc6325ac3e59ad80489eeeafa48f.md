

## 如何使用命名空间

如您所知，命名空间是一个用于对相关类进行分组的容器。例如，所有用于创建 Windows 窗体的 .NET Framework 类都分组在 System.Windows.Forms 命名空间中，而所有用于处理集合的类都分组在 System.Collections 命名空间中。

每个 C# 类也必须属于一个命名空间。该命名空间由出现在 C# 源文件开头附近的命名空间语句标识。图 16-3 中的三个示例都对此进行了说明。

创建 C# 应用程序时，Visual Studio 会创建一个与项目同名的命名空间。然后，它将为该项目创建的所有类都存储在该命名空间中。例如，产品维护应用程序的默认窗体存储在名为 ProductMaintenance 的命名空间中，如本图中的第一个示例所示。此外，作为该项目一部分创建的任何其他类都存储在同一个命名空间中。

您还可以嵌套命名空间。事实上，大多数 .NET Framework 命名空间都是嵌套的。例如，System.Collections 实际上是一个名为 Collections 的命名空间，它嵌套在名为 System 的命名空间中。如本图所示，您可以使用两种技术之一来创建嵌套命名空间。首先，您可以像第二个示例所示，在另一个命名空间内编写命名空间语句。该示例创建一个名为 Murach.Validation 的命名空间。然而，更常见的技术是像第三个示例所示，在单个命名空间语句中简单地命名所有嵌套命名空间。

虽然项目中的所有类通常都存储在同一个命名空间中，但这些类会使用存储在其他命名空间中的类。例如，所有 C# 应用程序都使用由 .NET Framework 定义的类。要使用另一个命名空间中的类，您通常会在类开头处包含该命名空间的 using 语句。或者，您可以使用命名空间的名称来限定对该类的任何引用。

对于简单的 C# 项目，您不需要担心命名空间，因为 Visual Studio 会为您处理它们。但是，在两种情况下，命名空间可能会成为问题。第一种情况是当您将一个类从一个项目复制到另一个项目时。这样做时，您可能需要将类文件中的命名空间名称更改为您将类复制到的项目的命名空间名称。

第二种情况是当您希望通过创建类库在多个项目之间共享一个类时。在这种情况下，您应该为库中的类创建一个单独的命名空间。您将在本章后面学习如何执行此操作。

## 声明命名空间的代码

```csharp
namespace ProductMaintenance
{
    public partial class Form1 : Form
    {
        // Body of Form1 class
    }
}
```

## 声明嵌套命名空间的代码

```csharp
namespace Murach
{
    namespace Validation
    {
        // Body of Validation namespace
    }
}
```

## 嵌套命名空间的另一种方式

```csharp
namespace Murach.Validation
{
    // Body of Validation namespace
}
```

## 指定命名空间的 using 语句

```csharp
using Murach.Validation;
```

## 说明

- 命名空间是一个可用于对相关类进行分组的容器。在大多数情况下，构成 C# 项目的所有类都属于同一个命名空间。
- 出现在源文件开头附近的命名空间语句标识了该文件中定义的类所属的命名空间。默认情况下，当您将类添加到项目时，它会被添加到与项目同名的命名空间中。
- 命名空间可以嵌套。嵌套命名空间的一种方法是在另一个命名空间的主体中包含一个命名空间语句。另一种方法是在命名空间语句中编写嵌套命名空间的完全限定名称。
- 要使用当前命名空间以外命名空间中的类，您必须提供一个命名其他命名空间的 using 语句，或者必须使用命名空间的名称来限定该类。

## 如何为类编写文档

在本主题中，您将学习如何为类添加文档。这可以使其他程序员更轻松地使用您的类。

### 如何向类添加 XML 文档

如您已知，您可以使用以一对斜杠开头的注释语句向任何 C# 程序添加常规注释。您还可以使用一种称为 XML 文档的文档功能，为您创建的类和类成员创建文档。XML 文档可以通过提供有关类及其成员功能的信息，使其他程序员更轻松地使用您的类。然后，当您在 Visual Studio 中使用该类时，此信息会出现在屏幕提示中。

图 16-4 显示了如何向类添加 XML 文档。虽然 XML 文档基于 XML 语法，但您不需要了解太多 XML 知识即可使用它。如您所见，XML 文档行以三个斜杠开头，并立即出现在它们所记录的类或成员之前。

类或成员的文档可以包含一个或多个文档元素。每个元素以开始标签（如 <summary>）开头，以结束标签（如 </summary>）结尾。元素的内容出现在开始标签和结束标签之间。本图所示的表格列出了最常用的 XML 文档元素。

创建 XML 文档的最简单方法是在紧接在类或类成员之前的行上键入三个斜杠。然后，Visual Studio 会自动为您生成骨架 XML 文档。这包括您正在记录的类或成员所需的任何标签。例如，如果您在包含参数列表并具有返回类型的方法之前的行上键入三个斜杠，Visual Studio 将为该方法生成一个 summary 标签，为每个参数生成一个 param 标签，并为方法的返回值生成一个 returns 标签。然后，您可以在这些标签之间键入描述性信息以完成类的文档。

## 包含 XML 文档的 Validator 类的一部分

```csharp
/// <summary>
/// Provides static methods for validating data.
/// </summary>
public class Validator
{
    public Validator()
    {
    }

    /// <summary>
    /// The title that will appear in dialog boxes.
    /// </summary>
    public static string Title = "Entry Error";

    /// <summary>
    /// Checks whether the user entered data into a text box.
    /// </summary>
    /// <param name="textBox">The text box control to be validated.</param>
    /// <returns>True if the user has entered data.</returns>
    public static bool IsPresent(TextBox textBox)
    {
        if (textBox.Text == "")
        {
            MessageBox.Show(textBox.Tag + " is a required field.", Title);
            textBox.Focus();
            return false;
        }
        return true;
    }
}
```

## 可用于类文档的 XML 元素

| 元素 | 说明 |
| :--- | :--- |
| `<summary>` | 提供类、属性、方法或其他元素的一般描述。 |
| `<value>` | 描述属性的值。 |
| `<returns>` | 描述方法的返回值。 |
| `<param name="name">` | 描述方法的参数。 |

## 说明

- 您可以在 C# 源代码中使用特殊的 XML 标签来提供类文档。
- XML 文档行以三个斜杠开头。每个文档元素以开始标签（如 `<summary>`）开头，以结束标签（如 `</summary>`）结尾。您在这些标签之间编写元素的描述。
- 如果您在紧接在类或成员声明之前的行上键入三个斜杠，Visual Studio 会自动为您生成空元素。然后，您只需为每个元素填写适当的文本即可。

