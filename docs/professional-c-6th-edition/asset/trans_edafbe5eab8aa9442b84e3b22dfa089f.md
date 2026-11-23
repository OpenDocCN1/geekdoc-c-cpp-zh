

```
export module string_spreadsheet_cell;

export import spreadsheet_cell;

import std;

export class StringSpreadsheetCell : public SpreadsheetCell
{
public:
    void set(std::string_view value) override;
    std::string getString() const override;

private:
    std::optional<std::string> m_value;
};
```

## StringSpreadsheetCell 实现

set() 成员函数非常直接，因为内部表示已经是字符串。getString() 成员函数需要考虑到 m_value 是 optional 类型，并且可能没有值。当 m_value 没有值时，getString() 应该返回一个默认字符串，在此示例中为空字符串。optional 的 value_or() 成员函数使此变得容易。通过使用 m_value.value_or("")，如果 m_value 包含实际值，则返回实际值；否则，返回空字符串。

```
void set(std::string_view value) override { m_value = value; }
std::string getString() const override { return m_value.value_or(""); }
```

## DoubleSpreadsheetCell 类定义与实现

double 版本遵循类似的模式，但逻辑不同。除了基类中接受 string_view 的 set() 成员函数外，它还提供了一个新的 set() 成员函数，允许客户端使用 double 参数设置值。此外，它还提供了一个新的 getValue() 成员函数以 double 形式检索值。两个新的私有静态成员函数用于在字符串和 double 之间进行双向转换。与 StringSpreadsheetCell 类似，它有一个名为 m_value 的数据成员，这次类型为 optional<double>。

```
export module double_spreadsheet_cell;

export import spreadsheet_cell;

import std;

export class DoubleSpreadsheetCell : public SpreadsheetCell
{
public:
    virtual void set(double value);
    virtual double getValue() const;

    void set(std::string_view value) override;
    std::string getString() const override;

private:
    static std::string doubleToString(double value);
    static double stringToDouble(std::string_view value);

    std::optional<double> m_value;
};
```

接受 double 的 set() 成员函数非常直接，getValue() 的实现也是如此。string_view 重载使用私有静态成员函数 stringToDouble()。getString() 成员函数将存储的 double 值作为字符串返回，如果未存储任何值，则返回空字符串。它使用 std::optional 的 has_value() 成员函数来查询 optional 是否有值。如果有值，则使用 value() 成员函数检索它。

```
virtual void set(double value) { m_value = value; }
virtual double getValue() const { return m_value.value_or(0); }

void set(std::string_view value) override { m_value = stringToDouble(value); }
std::string getString() const override
{
    return (m_value.has_value()) ? doubleToString(m_value.value()) : "";
}
```

你可能已经看到，以层次结构实现电子表格单元格的一个主要优点——代码要简单得多。每个类都可以专注于自身，只处理自己的功能。

请注意，doubleToString() 和 stringToDouble() 的实现被省略了，因为它们与第 8 章中的相同。

## 利用多态性

既然 SpreadsheetCell 层次结构是多态的，客户端代码就可以利用多态性提供的诸多好处。以下测试程序探索了其中的许多特性。

为了演示多态性，测试程序声明了一个包含三个 SpreadsheetCell 指针的 vector。请记住，由于 SpreadsheetCell 是抽象类，你无法创建该类型的对象。然而，你仍然可以拥有指向 SpreadsheetCell 的指针或引用，因为它实际上会指向其中一个派生类。这个 vector，因为它是父类型 SpreadsheetCell 的 vector，允许你存储两个派生类的异构混合体。这意味着 vector 的元素可以是 StringSpreadsheetCell 或 DoubleSpreadsheetCell。

```
vector<unique_ptr<SpreadsheetCell>> cellArray;
```

vector 的前两个元素被设置为指向新的 StringSpreadsheetCell，而第三个是新的 DoubleSpreadsheetCell。

```
cellArray.push_back(make_unique<StringSpreadsheetCell>());
cellArray.push_back(make_unique<StringSpreadsheetCell>());
cellArray.push_back(make_unique<DoubleSpreadsheetCell>());
```

既然 vector 包含多类型数据，基类声明的任何成员函数都可以应用到 vector 中的对象上。代码仅使用 SpreadsheetCell 指针——编译器在编译时不知道对象的实际类型是什么。然而，由于对象继承自 SpreadsheetCell，它们必须支持 SpreadsheetCell 的成员函数。

```
cellArray[0]->set("10");
cellArray[1]->set("10.0");
cellArray[2]->set("18");
```

当调用 getString() 成员函数时，每个对象都会正确返回其值的字符串表示。需要认识到的重要且有些惊人的一点是，不同的对象以不同的方式做到这一点。SpreadsheetCell 返回其存储的值；或者返回空字符串。DoubleSpreadsheetCell 如果包含值，则先执行转换；否则，返回空字符串。作为程序员，你不需要知道对象是如何做到的——你只需要知道，因为对象是 SpreadsheetCell，它就可以执行此行为。

```
println!("Vector: {{},{},{}}", cellArray[0]->getString(), cellArray[1]->getString(), cellArray[2]->getString());
```

## 未来考虑

SpreadsheetCell 层次结构的新实现从面向对象设计的角度来看当然是一种改进。然而，出于多种原因，它可能不足以作为现实世界电子表格程序的实际类层次结构。

首先，尽管设计有所改进，但仍缺少一个功能：在单元格类型之间转换的能力。通过将它们分为两个类，单元格对象变得更加松散地集成。要提供从 DoubleSpreadsheetCell 转换为 StringSpreadsheetCell 的能力，你可以添加一个转换构造函数，也称为类型化构造函数。它与复制构造函数外观相似，但不是接受同一类对象的引用，而是接受兄弟类对象的引用。还要注意，你现在必须声明一个默认构造函数，可以显式默认，因为一旦你自己声明任何构造函数，编译器就会停止生成默认构造函数。

```
export class StringSpreadsheetCell : public SpreadsheetCell {
public:
StringSpreadsheetCell() = default;
StringSpreadsheetCell(const DoubleSpreadsheetCell& cell)
: m_value{ cell.getString() }
{ }
// Remainder omitted for brevity.
};
```

有了转换构造函数，你可以轻松地根据 DoubleSpreadsheetCell 创建 StringSpreadsheetCell。然而，不要将其与指针或引用的强制转换混淆。将一个兄弟指针或引用强制转换为另一个是行不通的，除非你如第 13 章“重载 C++ 运算符”中所述重载强制转换运算符。

> 警告 你始终可以向上转换层次结构，有时可以向下转换层次结构。跨层次结构转换是可能的，通过更改强制转换运算符的行为或使用 reinterpret_cast() 来实现，但这两种方法都不推荐。

其次，如何为单元格实现重载运算符是一个有趣的问题，并且有几种可能的方法。

一种方法是为每种单元格组合实现每个运算符的一个版本。只有两个派生类时，这是可行的。会有一个 `operator+` 函数来添加两个 `double` 单元格、添加两个 `string` 单元格，以及将一个 `double` 单元格添加到一个 `string` 单元格。对于每种组合，你决定结果是什么。例如，添加两个 `double` 单元格的结果可能是将两个值在数学上相加。添加两个 `string` 单元格的结果可能是一个表示两个字符串连接的 `string`，以此类推。

另一种方法是决定一种通用表示。早先的实现已经将 `string` 标准化为一种通用表示。单个 `operator+` 可以通过利用这种通用表示来覆盖所有情况。

还有一种混合方法。可以提供一个 `operator+`，它将两个 `DoubleSpreadsheetCell` 相加，结果为 `DoubleSpreadsheetCell`。该运算符可以在 `double_spreadsheet_cell` 模块中按如下方式实现：

```
export DoubleSpreadsheetCell operator+(const DoubleSpreadsheetCell& lhs,
                                       const DoubleSpreadsheetCell& rhs)
{
    DoubleSpreadsheetCell newCell;
    newCell.set(lhs.getValue() + rhs.getValue());
    return newCell;
}
```

该运算符可以按如下方式测试：

```
DoubleSpreadsheetCell doubleCell1;
DoubleSpreadsheetCell doubleCell2;
doubleCell1.set(8.4);
DoubleSpreadsheetCell result { doubleCell1 + doubleCell2 };
println!("{}", result.getString()); // Prints 16.800000
```

当两个操作数中至少有一个是 `String` 电子表格单元格时，可以提供第二个 `operator+`。你可以决定该运算符的结果应始终是一个 `string` 单元格。这样的运算符可以添加到 `string_spreadsheet_cell` 模块中，并按如下方式实现：

```
export StringSpreadsheetCell operator+(const StringSpreadsheetCell& lhs,
                                       const StringSpreadsheetCell& rhs)
{
    StringSpreadsheetCell newCell;
    newCell.set(lhs.getString() + rhs.getString());
    return newCell;
}
```

只要编译器有方法将特定单元格转换为 `StringSpreadsheetCell`，运算符就会工作。鉴于前面的示例，即有一个接受 `DoubleSpreadsheetCell` 作为参数的 `StringSpreadsheetCell` 构造函数，如果这是使 `operator+` 工作的唯一方式，编译器会自动执行转换。这意味着下面将 `double` 单元格添加到 `string` 单元格的代码可以工作，尽管只提供了两个 `operator+` 实现：一个添加两个 `double` 单元格，另一个添加两个 `string` 单元格。

```
DoubleSpreadsheetCell doubleCell1;
StringSpreadsheetCell stringCell;
doubleCell1.set(8.4);
stringCell.set("Hello ");
StringSpreadsheetCell result { stringCell + doubleCell1 };
println!("{}", result.getString()); // Prints Hello 8.400000
```

