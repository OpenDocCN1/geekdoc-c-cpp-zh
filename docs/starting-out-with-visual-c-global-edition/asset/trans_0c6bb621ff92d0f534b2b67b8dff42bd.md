

## 13. 随机数文件写入器

创建一个将一系列随机数写入文件的应用程序。每个随机数应在 1 到 100 的范围内。应用程序应允许用户指定文件将包含多少个随机数，并应使用 SaveFileDialog 控件让用户指定文件的名称和位置。

## 14. 随机数文件读取器

本练习假设你已完成编程问题 13，随机数文件写入器。创建另一个应用程序，使用 OpenFileDialog 控件让用户选择由你为问题 13 编写的应用程序创建的文件。该应用程序应从文件中读取数字，在 ListBox 控件中显示这些数字，然后显示以下数据：

- 数字的总和
- 从文件中读取的随机数的数量

| 6.1 方法简介 | 6.4 按引用传递参数 |
|---|---|
| 6.2 void 方法 | 6.5 返回值的方法 |
| 6.3 向方法传递参数 | 6.6 调试方法 |

## 6.1 方法简介

**概念：** 方法可用于将复杂程序分解为小而易于管理的片段。`void` 方法只是执行一组语句然后终止。返回值的方法将一个值返回到调用它的语句。

从一般意义上说，方法是执行特定任务的语句集合。到目前为止，你以以下两种方式体验过方法：

- 你已创建事件处理程序。事件处理程序是响应事件的特殊类型方法。
- 你已执行 .NET Framework 中的预定义方法，例如 `MessageBox.Show` 和 `TryParse` 方法。

在本章中，你将学习如何创建自己的方法，这些方法的执行方式与执行 .NET Framework 方法相同。

方法通常用于将问题分解为小而易于管理的片段。与其编写一个包含解决问题所需所有语句的长方法，不如编写几个小方法，每个方法解决问题的特定部分。然后按所需顺序执行这些小方法来解决问题。这种方法有时称为 **分治法**，因为大问题被分解为几个易于解决的小问题。图 6-1 和 6-2 通过比较两个程序来说明这一想法：一个使用包含解决问题所需所有语句的长而复杂的事件处理程序，另一个将问题分解为较小的问题，每个问题由单独的方法处理。

### Figure 6-1 Using one long sequence of statements to perform a task

```
namespace Example
{
    public partial class Form1 : Form
    {
        private void myButton_Click(object sender, EventArgs e)
        {
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            statement;
            ... and so on.
        }
    }
}
```

### Figure 6-2 Using methods to divide and conquer a problem

### 图 6-2 使用方法分治问题

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_362_0.png)

从一般术语来说，将程序分解为较小的代码单元（例如方法）的程序称为模块化程序。模块化倾向于简化代码。如果程序中多个位置执行特定任务，可以编写一次方法来执行该任务，然后在需要时随时执行。使用方法的这种好处称为代码复用，因为你编写一次执行任务的代码，然后在每次需要执行该任务时重复使用它。

## void 方法和返回值的方法

在本章中，你将学习编写两种类型的方法：void 方法和返回值的方法。当你调用 void 方法时，它只是执行其包含的语句然后终止。当你调用返回值的方法时，它执行其包含的语句，然后将一个值返回到调用它的语句。Parse 方法是返回值方法的良好示例。你将学习编写的第一种方法类型是 void 方法。

## 6.2 void 方法

**概念：** void 方法执行任务然后终止。它不会将值返回到调用它的语句。

要创建方法，需编写其定义。方法定义包含两部分：标头和主体。方法标头出现在方法定义的开头，列出了关于方法的几个重要事项，包括方法名称。方法主体是在执行方法时执行的语句集合。这些语句括在一组花括号内。以下是方法定义的示例：

```
private void DisplayMessage()
{
    MessageBox.Show("This is the DisplayMessage method.");
}
```

### 方法标头

使用先前显示的方法定义，图 6-3 指出了方法标头（即第一行）的不同部分。

### Figure 6-3 Parts of the method header

### 图 6-3 方法标头的各个部分

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_363_0.png)

让我们仔细看看图中标识的各个部分：

- 访问修饰符—关键字 private 是访问修饰符。当方法声明为 private 时，只能由与方法位于同一类中的代码调用。或者，声明为 public 的方法可以由类外部的代码调用。这一点很重要，因为某些应用程序有多个类，除非你特别打算让方法可供类外部的代码使用，否则应将其声明为 private。
- 返回类型—回顾我们之前关于 void 方法和返回值方法的讨论。当关键字 void 出现在这里时，意味着该方法是 void 方法，不返回值。如你在本章后面将看到的，返回值的方法在此处列出数据类型。

- 方法名称—你应为每个方法指定描述性名称。一般来说，适用于变量名称的规则也适用于方法名称。本示例中的方法名为 `DisplayMessage`，因此我们可以轻松猜测该方法的作用：它显示一条消息。

在本书中，我们对方法名称使用 Pascal 命名法。Pascal 命名法类似于 camelCase（我们一直用于变量名称的约定，只是在 Pascal 命名法中首字母始终大写）。C# 程序员中使用 Pascal 命名法为方法命名是标准约定，因为它将方法名称与变量和字段名称区分开来。

- 括号—在标头中，方法名称后面始终跟着一组括号。如你在本章后面将看到的，你有时会在括号内编写声明，但目前，括号将为空。

注意：方法标头永远不会以分号结尾。

### 方法主体

从方法标头后的行开始，一条或多条语句出现在一组花括号 ({ }) 内。这些语句是方法的主体，并在执行模块时执行。

编写方法定义时，Visual Studio 会自动缩进方法主体中的语句。缩进不是必需的，但它使代码更易于阅读和调试。通过缩进方法主体中的语句，你可以在视觉上将其与周围代码区分开来。这样你可以一目了然地看出程序的哪部分属于该方法。

### 在类中声明方法

方法通常属于某个类，因此必须将方法定义编写在其所属的类中。在本章中，你将编写的所有方法都将属于应用程序的 `Form1` 类。编写方法定义时，将其编写在 `Form1` 类中，如图 6-4 所示。

### Figure 6-4 Write method definitions inside the `Form1` class

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Example
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
    }
}
```

你的方法定义将出现在此处，即 Form1 类中。

