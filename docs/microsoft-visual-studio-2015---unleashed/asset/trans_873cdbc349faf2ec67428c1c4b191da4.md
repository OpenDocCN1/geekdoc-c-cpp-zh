

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_353_0.png)

### 图 8.3 向项目添加新单元测试（测试类）

## 测试菜单

测试菜单和测试工具栏用于访问常用测试功能，包括运行测试、管理测试设置以及访问测试资源管理器窗口。图 8.4 显示了 IDE 中打开的测试菜单。我们稍后将详细介绍所有这些操作。但首先，让我们探讨如何创建测试。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_353_1.png)

### 图 8.4 使用测试菜单访问开发者测试功能

## 编写单元测试

请回顾，单元测试只是你编写用于调用应用程序代码的测试代码。此测试代码会断言各种条件是否为真或假，作为调用应用程序代码的结果。测试根据这些断言的结果通过或失败。例如，如果你预期结果为真，但结果却为假，那么该测试就是失败的测试。

大致来说，创建典型单元测试有三个步骤：

- 1. 将 TestMethod 特性应用于你希望被视为测试的方法。
- 2. 在测试方法中编写代码以执行你想要测试的代码，如果有参数，则传入已知值。
- 3. 在测试代码中编写断言以评估测试结果。

让我们通过一个实际示例来更详细地了解。

考虑一个 `Invoice` 类，它实现了我们通常与发票关联的所有属性。它公开一个 `InvoiceLineItem` 对象作为发票行项目的集合（由 `List<InvoiceLineItem>` 表示）。它具有用于获取发票总额和计算发票上项目总数的属性和私有方法。图 8.5 显示了此示例代码。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_354_0.png)

### 图 8.5 表示发票和发票行项目的基本类

> **注意**
> 本章代码可从此书关联网站下载：[本书关联网站](informit.com/title/9780672337369)。

让我们深入了解 `ComputeTotal` 方法。该方法会遍历发票上的行项目，并计算发票的总价格（当然，不包括运费和税费）。

[单击此处查看代码图片](#)

```csharp
private double ComputeTotal()
{
    double total = 0;
    foreach (InvoiceLineItem item in LineItems)
    {
        total += item.Price * item.Quantity;
    }
    return total;
}
```

现在让我们看看如何添加一个单元测试，以验证访问发票总额属性时是否返回正确。为此，我们创建一个新的单元测试项目，如前面所述。然后，我们添加对包含 `Invoice` 对象的项目的引用。（右键单击单元测试项目下的“引用”文件夹，选择“添加引用”，然后从项目列表中选择包含发票类的项目；在此示例中，项目程序集名称为 `BusinessDomain`。）

> **注意**
> 编写单元测试不需要访问目标对象的项目或源代码。你可以改为添加对实现要测试代码的程序集的引用。

在设置好初始结构后，现在我们可以实际编写单元测试。组织单元测试的一种方法是使用安排-动作-断言（AAA）模式。该模式主张一种代码结构：初始化必要的对象和字段（安排），调用要测试的方法（动作），最后验证一切是否按预期工作（断言）。清单 8.1 显示了使用 AAA 模式组织的测试方法。

### 清单 8.1 使用单元测试测试 Invoice.Total

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_355_0.png)

```csharp
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using BusinessDomain;

namespace BusinessDomainUnitTests
{
    [TestClass]
    public class InvoiceTests
    {
        [TestMethod]
        public void ComputeTotalTest()
        {
            //arrange----------------
            Invoice invoice = new Invoice();
            //note: could store prices and quantities as variables in our code
            //and then calculate the total here to make tests safer
            double expectedTotal = 12;
            //act----------------
            invoice.LineItems.Add(new InvoiceLineItem(
            "Prod 1", 1.75, "First item description", 1));
            invoice.LineItems.Add(new InvoiceLineItem(
            "Prod 2", 5.25, "Second item description", 1));
            invoice.LineItems.Add(new InvoiceLineItem(
            "Prod 3", 2.50, "Third item description", 2));
            //assert----------------
            Assert.AreEqual(expectedTotal,
            invoice.Total,
            "Total invoice not computed correctly." );
        }
    }
}
```

请注意，此代码没有什么特别之处。它看起来就像你用 C# 编写的任何其他方法。这是因为 Visual Studio 中的单元测试是由特性驱动的。区分你的单元测试代码并向 Visual Studio 发出信号表明这是实际单元测试的，是添加在类和方法级别的特性（TestClass 和 TestMethod）。创建单元测试项目时，这些特性会自动为你添加，但这并不妨碍你从头开始编写单元测试类并手动添加特性。

如你将在下一节中看到，按原样编写的测试应该会通过。不过，我们将查看开发人员可能编写的其他测试，以确保其代码通过其他条件，例如当发票列表不包含项目或为 null 时。

## 运行测试

如你在图 8.4 中所见，测试菜单用于运行单元测试。这里有许多选项。你可以选择运行单个测试，也可以全部运行。你还可以选择仅运行失败的测试、通过的测试、尚未运行的测试，或仅重新运行上次运行的测试。

测试菜单上的“调试”选项将在激活调试器的情况下运行测试。这样，如果测试失败，你可以中断进入调试器；如果你正在通过测试主动排查代码，这非常有用。

> **注意**
> 运行测试项目时，任何引用的项目都会随你的测试项目一起重新编译。

## 查看测试结果

运行测试时，结果将显示在测试资源管理器窗口中。测试结果窗口提供了哪些测试通过、哪些测试失败的概览。图 8.6 显示了运行我们对 Invoice.Total 的单元测试的结果：它通过了！

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_357_0.png)

### 图 8.6 显示测试已通过的测试资源管理器窗口

请注意，测试资源管理器窗口不仅是探索测试结果的工具，也是在 Visual Studio 中对测试进行分类/组织的主要方式。它还可以直接运行测试（与使用测试菜单相比，这或许是执行测试的更简单方式）。例如，你可以使用“按条件分组”按钮（工具栏上从左数第二个，位于右上角）按类、结果、项目等显示测试。

要查看给定测试的结果，只需在测试资源管理器左侧单击它即可。如果你需要管理大量测试结果，这非常有用。你可以看到有关测试名称、是否通过或失败、测试持续时间以及开始和结束时间的信息。结果窗格还会显示任何失败的单元测试代码的堆栈跟踪，并包含指向单元测试源代码文件的链接。

## 处理失败的测试

之前的测试成功了。不过，优秀的开发人员会编写多个测试来验证其代码是否满足其他条件，例如传入 null 值、大值、负值等时会发生什么情况。例如，考虑添加到 InvoiceTests 类的以下测试。

单击此处查看代码图片

```csharp
[TestMethod]
public void ComputeTotalForNegativeQuantity()
{
    Invoice invoice = new Invoice();

    invoice.LineItems.Add(new InvoiceLineItem(
        "Prod 1", 1.75, "First item description",
        -1));

    Assert.AreEqual(0, invoice.Total,
        "Total invoice not computed correctly.");
}
```

此测试为发票行项目传入负数数量。如果你的代码工作正常，假设行项目应根据我们的

