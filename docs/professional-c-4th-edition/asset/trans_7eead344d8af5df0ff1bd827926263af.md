
```
// Code omitted for brevity.
private:
    // Code omitted for brevity.
    // SpreadsheetApplication& mTheApp;
};
```

此定义将 SpreadsheetApplication 引用作为数据成员添加。在此情况下，建议使用引用而不是指针，因为 Spreadsheet 应始终引用一个 SpreadsheetApplication。使用指针无法保证这一点。

请注意，仅为了演示将引用用作数据成员，才存储对应用程序的引用。不建议以这种方式将 Spreadsheet 和 SpreadsheetApplication 类耦合在一起，而应使用 MVC（模型-视图-控制器）等范式，如第 4 章所述。

应用程序引用在每个 Spreadsheet 的构造函数中给出。引用不能不引用某个对象而存在，因此 mTheApp 必须在构造函数的 ctor-initializer 中赋值：

```
Spreadsheet::Spreadsheet(size_t width, size_t height,
                                 SpreadsheetApplication& theApp)
    : mId(sCounter++)
    , mWidth(std::min(width, kMaxWidth))
    , mHeight(std::min(height, kMaxHeight))
    , mTheApp(theApp)
{
    // Code omitted for brevity.
}
```

还必须在拷贝构造函数中初始化引用成员。这是自动处理的，因为 Spreadsheet 拷贝构造函数委托给非拷贝构造函数，后者初始化引用成员。

请记住，初始化引用后，无法更改其所引用的对象。在赋值运算符中无法对引用进行赋值。根据您的用例，这可能意味着带有引用数据成员的类无法提供赋值运算符。如果是这种情况，赋值运算符通常标记为 deleted。

## const 引用数据成员

您的引用成员可以引用 const 对象，就像普通引用可以引用 const 对象一样。例如，您可能决定 Spreadsheet 应仅持有对应用程序对象的 const 引用。您可以简单地更改类定义，将 mTheApp 声明为 const 引用：

```
class Spreadsheet
{
public:
    Spreadsheet(size_t width, size_t height,
                const SpreadsheetApplication& theApp);
```

```
// Code omitted for brevity.
private:
// Code omitted for brevity.
// SpreadsheetApplication& theApp,
};
```

使用 const 引用与非 const 引用存在重要区别。const 引用的 SpreadsheetApplication 数据成员只能用于在 SpreadsheetApplication 对象上调用 const 方法。如果您尝试通过 const 引用调用非 const 方法，将会得到编译错误。

也可以拥有 static 引用成员或 static const 引用成员，但您很少需要这样的东西。

## 嵌套类

类定义可以包含的不仅仅是成员函数和数据成员。您还可以编写嵌套类和结构体，声明类型别名，或创建枚举类型。在类内部声明的任何内容都位于该类的作用域内。如果它是 public 的，您可以在类外部通过使用 ClassName:: 作用域解析语法来访问它。

您可以在另一个类定义中提供类定义。例如，您可能决定 SpreadsheetCell 类实际上是 Spreadsheet 类的一部分。既然它成为 Spreadsheet 类的一部分，不妨将其重命名为 Cell。您可以像这样定义两者：

```
class Spreadsheet
{
public:
    class Cell
    {
    public:
        Cell() = default;
        Cell(double initialValue);
        // Omitted for brevity
    };
    Spreadsheet(size_t width, size_t height,
                const SpreadsheetApplication& theApp);
}; // Remainder of Spreadsheet declarations omitted for brevity
```

现在，Cell 类在 Spreadsheet 类内部定义，因此在 Spreadsheet 类外部引用 Cell 时，必须使用 Spreadsheet:: 作用域来限定名称。这也适用于方法定义。例如，Cell 的双参数构造函数现在如下所示：

```
Spreadsheet::Cell::Cell(double initialValue)
: mValue(initialValue)
{
}
```

您甚至必须在 Spreadsheet 类本身的方法返回类型（但不是参数）中使用此语法：

```
Spreadsheet::Cell Spreadsheet::getCellAt(size_t x, size_t y)
{
    verifyCoordinate(x, y);
    return mCells[x][y];
}
```

直接在 Spreadsheet 类内部完全定义嵌套 Cell 类会使 Spreadsheet 类的定义有些臃肿。您可以通过仅在 Spreadsheet 类中包含 Cell 的前置声明，然后单独定义 Cell 类来缓解此问题，如下所示：

```
class Spreadsheet
{
public:
    class Cell;

    Spreadsheet(size_t width, size_t height,
                const SpreadsheetApplication& theApp);
    // Remainder of Spreadsheet declarations omitted for brevity
};

class Spreadsheet::Cell
{
public:
    Cell() = default;
    Cell(double initialValue);
    // Omitted for brevity
};
```

正常的访问控制适用于嵌套类定义。如果您声明 private 或 protected 嵌套类，则只能在外部类内部使用它。嵌套类可以访问外部类的所有 protected 和 private 成员。另一方面，外部类只能访问嵌套类的 public 成员。

## 类内部的枚举类型

如果要在类内部定义多个常量，应使用枚举类型，而不是一堆 #define。例如，您可以像这样为 SpreadsheetCell 类添加单元格着色支持：

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    enum class Color { Red = 1, Green, Blue, Yellow };
    void setColor(Color color);
    Color getColor() const;

private:
    // Omitted for brevity
    Color mColor = Color::Red;
};
```

setColor() 和 getColor() 方法的实现很简单：

```
void SpreadsheetCell::setColor(Color color) { mColor = color; }
```

```
SpreadsheetCell::Color SpreadsheetCell::getColor() const { return mColor; }
```

新方法可以这样使用：

```
SpreadsheetCell myCell(5);
myCell.setColor(SpreadsheetCell::Color::Blue);
auto color = myCell.getColor();
```

## 运算符重载

您通常希望对对象执行操作，例如相加、比较，或将其流式传输到文件或从文件中流式传输。例如，电子表格只有在可以对其执行算术操作（例如对整行单元格求和）时才真正有用。

### 示例：为 SpreadsheetCells 实现加法

按照真正的面向对象方式，SpreadsheetCell 对象应该能够将自身添加到其他 SpreadsheetCell 对象。将一个单元格添加到另一个单元格会产生一个带有结果的第三个单元格。它不会更改任何一个原始单元格。SpreadsheetCells 的加法含义是单元格值的相加。

### 第一次尝试：add 方法

您可以为 SpreadsheetCell 类声明和定义一个 add() 方法，如下所示：

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    SpreadsheetCell add(const SpreadsheetCell& cell) const;
    // Omitted for brevity
};
```

此方法将两个单元格相加，返回一个新的第三个单元格，其值是前两个单元格的和。它被声明为 const 并接受对 const SpreadsheetCell 的引用，因为 add() 不会更改任何一个源单元格。实现如下：

```
SpreadsheetCell SpreadsheetCell::add(const SpreadsheetCell& cell) const
{
    return SpreadsheetCell(getValue() + cell.getValue());
}
```

您可以这样使用 add() 方法：

```
SpreadsheetCell myCell(4), anotherCell(5);
SpreadsheetCell aThirdCell = myCell.add(anotherCell);
```

这可行，但有点笨拙。您可以做得更好。

### 第二次尝试：作为方法的重载 operator+

能够像相加两个 int 或两个 double 那样用加号相加两个单元格将很方便——例如：

```
SpreadsheetCell myCell(4), anotherCell(5);
SpreadsheetCell aThirdCell = myCell + anotherCell;
```

C++ 允许您编写自己的加号版本，称为加法运算符，以便与您的类正确协同工作。为此，您需要编写一个名为 operator+ 的方法，如下所示：

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    SpreadsheetCell operator+(const SpreadsheetCell& cell) const;
    // Omitted for brevity
};
```

> 注意：您可以在 operator 和加号之间写空格。例如，而不是写 operator+，您可以写 operator + 。这对所有运算符都适用。本书采用不带空格的风格。

该方法的定义与 add() 方法的实现相同：

```
SpreadsheetCell SpreadsheetCell::operator+(const SpreadsheetCell& cell) const
{
    return SpreadsheetCell(getValue() + cell.getValue());
}
```

现在您可以像之前所示那样使用加号将两个单元格相加。

这种语法需要一点时间来适应。不要过于担心奇怪的方法名 operator+——它只是一个像 foo 或 add 这样的名称。为了理解其余语法，有必要了解实际发生了什么。当您的 C++ 编译器解析程序并遇到运算符（例如 +、- 或 <）时，它会尝试查找名为 operator+、operator-、operator+ 或 operator<（分别）的函数或方法，这些函数或方法接受适当的参数。例如，当编译器看到以下行时，它会尝试查找 SpreadsheetCell 类中名为 operator+ 且接受另一个 SpreadsheetCell 对象的方法，或者名为 operator+ 且接受两个 SpreadsheetCell 对象的全局函数：

```
SpreadsheetCell aThirdCell = myCell + anotherCell;
```

如果 SpreadsheetCell 类包含 operator+ 方法，则上一行将被翻译为：

```
SpreadsheetCell aThirdCell = myCell.operator+(anotherCell);
```

请注意，operator+ 没有要求将参数作为与其编写所在类相同类型的对象。您可以为 SpreadsheetCells 编写一个接受
