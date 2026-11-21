

## FormBorderStyle 枚举中的一些常量

| Constant | Description |
|---|---|
| FormBorderStyle.FixedDialog | 通常用于对话框的固定粗边框。 |
| FormBorderStyle.FixedSingle | 不可调整大小的单行边框。 |
| FormBorderStyle.Sizable | 可调整大小的边框 |

## 使用 FormBorderStyle 枚举的语句

```
this.FormBorderStyle = FormBorderStyle.FixedSingle;
```

## 声明枚举的语法

```
enum EnumerationName [: type]
{
    ConstantName1 [= value][,
    ConstantName2 [= value]]...
}
```

## 将常量值设置为 0、1 和 2 的枚举

```
enum Terms
{
    Net30Days,
    Net60Days,
    Net90Days
}
```

## 将常量值设置为 30、60 和 90 的枚举

```
enum TermValues : short
{
    Net30Days = 30,
    Net60Days = 60,
    Net90Days = 90
}
```

## 使用这些枚举中常量的语句

```
Terms t = Terms.Net30Days;
int i = (int) Terms.Net30Days;    // i is 0
int i = (int) TermValues.Net60Days; // i is 60
string s = Terms.Net30Days.ToString(); // s is "Net30Days"
```

## 描述

- 枚举定义一组相关常量。每个常量称为枚举的成员。
- 默认情况下，枚举使用 int 类型，并将第一个常量设置为 0，第二个设置为 1，以此类推。
- 要使用其他整数数据类型之一，可以在枚举名称后加冒号，再跟数据类型。
- 要为常量指定其他值，可以在常量名称后加等号，再跟整数值。

## 如何使用可空类型和空合并运算器

默认情况下，值类型（如 int、decimal 和 bool 类型）不能存储 null 值。相比之下，引用类型（如 string 类型）可以存储 null 值。大多数时候，您不需要使用值类型来存储 null 值。但是，C# 中名为 *可空类型* 的功能允许您在值类型中存储 null 值，而图 4-15 展示了此功能的工作原理。

要声明可空类型，请在值类型的声明中紧跟类型后输入问号 (?)。除问号外，这与任何其他值类型变量的工作方式相同。例如，在本图中，第一条语句将 int 变量声明为可空类型。然后，第二条语句使用 null 关键字向该类型赋予 null 值。

通常，您使用 null 值来指示变量的值未知。例如，如果用户未输入数量，您可能希望向 quantity 变量赋予 null 值，以指示用户未输入值。但是，使用值类型时，更常见的做法是赋予零等默认值，以指示用户未输入值。因此，除非您正在使用返回 null 值的数据库，否则您可能不需要使用可空类型。

请注意，仅在使用值类型时，才能使用问号声明可空类型。例如，本图展示了如何为 int、decimal 和 bool 类型声明可空类型。此外，本图还显示，您可以将图 4-14 中所示的 Terms 枚举声明为可空类型，这与预期一致，因为枚举定义的是值类型。但是，您不能将 string 类型声明为可空类型，因为 string 类型是引用类型，默认情况下可以存储 null 值。

一旦将值类型声明为可空类型，您可以使用 HasValue 属性来检查该类型是否存储值或是否包含 null 值。然后，如果它存储值，您可以使用 Value 属性获取该值。在下一章中，您将学习如何使用 if 语句来测试可空类型的 HasValue 属性的值，以确定该类型是否为 null。然后，您可以根据结果执行不同的语句集。

测试可空类型值的另一种方法是使用 *空合并运算器*。如果左操作数（在此例中为可空类型）不是 null，则该运算符返回左操作数的值。否则，它返回右操作数的值。如果可空类型包含 null，此运算符可轻松地向变量赋予默认值。例如，在本图中的语句中，如果名为 quantity 的可空类型为 null，则值 -1 将赋给名为 qty 的变量。请注意，您可以将空合并运算器与引用类型和可空类型一起使用。这很合理，因为引用类型也可以为 null。

您还可以在算术表达式中使用可空类型。在这种情况下，如果可空类型的值为 null，则算术表达式的结果始终为 null。本图中的最后一个示例对此进行了说明。

## 如何声明可以包含 null 值的值类型

```
int? quantity;
quantity = null;
quantity = 0;
quantity = 20;

decimal? salesTotal = null;

bool? isValid = null;

Terms? paymentTerm = null;

// string? message = null;    // not necessary or allowed
```

## 用于处理可空类型的两个属性

| Property | Description |
| :--- | :--- |
| HasValue | 如果可空类型包含值，则返回 true；如果可空类型为 null，则返回 false。 |
| Value | 返回可空类型的值。 |

## 如何检查可空值类型是否包含值

```
bool hasValue = quantity.HasValue;
```

## 如何获取可空类型的值

```
int qty = quantity.Value;
```

## 如何使用空合并运算器赋予默认值

```
int qty = quantity ?? -1;
```

## 如何在算术表达式中使用可空类型

```
decimal? sales1 = 3267.58m;
decimal? sales2 = null;
decimal? salesTotal = sales1 + sales2;    // result = null
```

## 描述

- 可空类型是可以存储 null 值的值类型。null 值通常用于指示变量的值未知。
- 要声明可空类型，请在值类型关键字后紧跟问号 (?)。
- 空合并运算器 (??) 如果左操作数不是 null，则返回左操作数的值；如果是 null，则返回右操作数的值。
- 如果在算术表达式中使用可空类型的变量且该变量的值为 null，则算术表达式的结果始终为 null。
- 您只能将值类型声明为可空类型。但是，由于引用类型（如字符串）默认可以存储 null 值，因此无需将引用类型声明为可空类型，如果尝试这样做，代码将无法编译。

## Invoice Total 应用程序的两个版本

为了让您更好地了解如何使用数据、算术、数据转换和作用域，本章最后将展示两个示例应用程序。

## 基本的 Invoice Total 应用程序

图 4-16 展示了 Invoice Total 应用程序的一个简单版本，与第 3 章中展示的版本类似。既然您已经学习了如何处理数据，应该能够理解本应用程序中的所有代码。

首先，本图展示了本应用程序的用户界面，与上一章中的相同。然后，本图列出了代码引用的六个控件，以便您了解代码与这些控件的关系。

本图还展示了 Invoice Total 应用程序两个事件处理程序的代码。如果您研究计算按钮的 Click 事件代码，会发现它首先将用户输入的字符串值转换为 decimal 值。然后，它将折扣百分比设置为 .25，即 25%。然后使用此百分比计算发票的折扣，并从小计中减去折扣以得到发票总额。最后，将计算出的值格式化并在窗体上显示。

如果在显示值时需要四舍五入，本应用程序中的格式化语句将执行四舍五入。但是，请注意，存储在 discountAmount 和 invoiceTotal 中的值未四舍五入。要对这些值进行四舍五入，需要使用 Math 类的 Round 方法。在处理将存储在文件或数据库中的值时，您通常需要这样做。

您还应意识到，只有当用户在小计文本框中输入数值时，本应用程序才能正常工作。如果用户输入任何非数字字符，当应用程序尝试将该值转换为 decimal 值时，将发生异常。防止此类错误的一种方法是使用本章前面学到的 TryParse 方法。然后，您可以使用下一章中介绍的技术来测试用户输入的值是否有效，并可以使用第 7 章中介绍的技术在输入无效时向用户显示错误消息。第 7 章还介绍了一些可用于防止异常的其他技术。

