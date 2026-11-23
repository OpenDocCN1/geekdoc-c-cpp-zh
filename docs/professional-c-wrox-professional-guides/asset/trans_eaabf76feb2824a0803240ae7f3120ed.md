
C++ 提供了一种声明内联方法的替代语法，根本不使用 `inline` 关键字。相反，你将方法定义直接放在类定义中。下面是使用此语法的 `SpreadsheetCell` 类定义：

```cpp
class SpreadsheetCell
{
public:
    // Omitted for brevity
    double getValue() const { mNumAccesses++; return mValue; }
    string getString() const { mNumAccesses++; return mString; }
    // Omitted for brevity
};
```

代码片段来自 SpreadsheetCellMethods&SpreadsheetCell.h

> 如果在调试器中对内联函数调用进行单步调试，一些高级 C++ 调试器会跳转到头文件中内联函数的实际源代码，让你产生函数调用的错觉，但实际上代码是内联的。

许多 C++ 程序员发现了内联方法语法并使用它，却不了解将方法设为内联的后果。首先，哪些方法可以内联有很多限制。编译器只会内联最简单的方法和函数。如果你定义了编译器不想内联的内联方法，它可能会静默忽略该指令。其次，大型内联方法可能导致代码膨胀。方法体会在每个调用处复制，从而增加程序可执行文件的大小。

像 Microsoft Visual C++ 这样的现代编译器在决定是否内联方法之前，会考虑代码膨胀等指标，并且不会内联任何不划算的内容。

## 嵌套类

类定义不仅可以包含方法和成员，还可以编写嵌套类和结构体，声明 typedef，或创建枚举类型。在类内部声明的任何内容都位于该类的作用域内。如果它是 public 的，你可以在类外部通过使用 `ClassName::` 作用域解析语法来限定它来访问它。

你可以在另一个类定义中提供一个类定义。例如，你可能会决定 `SpreadsheetCell` 类实际上是 `Spreadsheet` 类的一部分。你可以这样定义它们：

```cpp
class Spreadsheet
{
public:
    class SpreadsheetCell
    {
    public:
        SpreadsheetCell();
        SpreadsheetCell(double initialValue);
        // Omitted for brevity
        protected:
            double mValue;
            string mString;
            mutable int mNumAccesses;
        });
        Spreadsheet::SpreadsheetApplication& theApp,
            int inWidth = kMaxWidth, int inHeight = kMaxHeight);
        Spreadsheet::Spreadsheet& src);
        ~Spreadsheet();
        // Remainder of Spreadsheet declarations omitted for brevity
    };
};
```

现在，SpreadsheetCell 类定义在 Spreadsheet 类内部，因此在 Spreadsheet 类外部任何地方引用 SpreadsheetCell 时，都必须使用 Spreadsheet:: 作用域来限定名称。这也适用于方法定义。例如，默认构造函数现在如下所示：

```cpp
Spreadsheet::SpreadsheetCell::SpreadsheetCell() : mValue(0), mNumAccesses(0) {
}
```

这种语法很快就会变得笨拙。例如，SpreadsheetCell 赋值运算符的定义现在如下所示：

```cpp
Spreadsheet::SpreadsheetCell& Spreadsheet::SpreadsheetCell::operator=(
    const SpreadsheetCell& rhs)
{
    if (this == &rhs) {
        return *this;
    }
    mValue = rhs.mValue;
    mString = rhs.mString;
    mNumAccesses = rhs.mNumAccesses;
    return *this;
}
```

事实上，你甚至必须在 Spreadsheet 类本身的方法返回类型（但不是参数）中使用此语法：

```cpp
Spreadsheet::SpreadsheetCell Spreadsheet::getCellAt(int x, int y)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
} return mCells[x][y];
}
```

代码片段来自 NestedClasses\Spreadsheet.cpp

你可以通过使用 typedef 将 Spreadsheet::SpreadsheetCell 重命名为更易管理的名称（如 SCell）来避免这种笨拙的语法：

```cpp
typedef Spreadsheet::SpreadsheetCell SCell;
```

代码片段来自 NestedClasses\Spreadsheet.h

此 typedef 应放在 Spreadsheet 类定义之外，否则你将不得不使用 Spreadsheet:: 来限定 typedef 名称本身，以获得 Spreadsheet::SCell。那对你帮助不大！

现在你可以这样编写构造函数：

```cpp
SCell::SpreadsheetCell() : mValue(0), mNumAccesses(0)
{ }
```

代码片段来自 NestedClasses\Spreadsheet.cpp

常规访问控制适用于嵌套类定义。如果你声明了私有或受保护的嵌套类，则只能在外部类内部使用它。

通常，你应该只为简单的类使用嵌套类定义。对于像 SpreadsheetCell 这样的类，这确实太笨拙了。

## 类内的枚举类型

如果你想在类内部定义多个常量，应该使用枚举类型，而不是一堆 #define。例如，你可以按如下方式为 SpreadsheetCell 类添加单元格着色支持：

```cpp
class SpreadsheetCell
{
public:
    // Omitted for brevity
    typedef enum {Red, Green, Blue, Yellow} Colors;
    void setColor(Colors color);
protected:
    // Omitted for brevity
    Colors mColor = Red;
};
```

代码片段来自 SpreadsheetCellColors\SpreadsheetCell.h

`setColor()` 方法的实现很简单：

![](img/54b594caaf7430c479dc1b5dd490a4e6_226_0.png)

```cpp
void SpreadsheetCell::setColor(Colors color)
{
    mColor = color;
}
```

代码片段来自 SpreadsheetCellColors\SpreadsheetCell.cpp

新方法可以按如下方式使用：

![](img/54b594caaf7430c479dc1b5dd490a4e6_226_1.png)

```cpp
SpreadsheetCell myCell(5);
myCell.setColor(SpreadsheetCell::Blue);
```

代码片段来自 SpreadsheetCellColors\SpreadsheetCellTest.cpp

使用枚举类型是首选方案，而不是像下面这样使用 #define：

```cpp
#define SPREADSHEETCELL_RED 1
#define SPREADSHEETCELL_GREEN 2
#define SPREADSHEETCELL_BLUE 3
#define SPREADSHEETCELL_YELLOW 4
class SpreadsheetCell
{
public:
    // Omitted for brevity
    void setColor(int color);
protected:
    // Omitted for brevity
    int mColor;
};
```

当你使用 #define 时，必须为 `setColor()` 函数使用整数参数，而不是像 Colors 枚举类型这样的清晰类型。

## 友元

C++ 允许类声明其他类、其他类的成员函数或非成员函数为 *友元*，并可以访问 *受保护* 和 *私有* 数据成员和方法。例如，`SpreadsheetCell` 类可以按如下方式指定 `Spreadsheet` 类是它的“友元”：

```cpp
class SpreadsheetCell
{
public:
    friend class Spreadsheet;
    // Remainder of the class omitted for brevity
};
```

现在，Spreadsheet 类的所有方法都可以访问 SpreadsheetCell 类的私有和受保护数据成员和方法。

如果你只想将 Spreadsheet 类的特定成员函数设为友元，可以按如下方式操作：

![](img/54b594caaf7430c479dc1b5dd490a4e6_227_0.png)

```cpp
class SpreadsheetCell
{
public:
    friend void Spreadsheet::setCellAt(int x, int y,
                                       const SpreadsheetCell& cell);
    // Remainder of the class omitted for brevity
};
```

代码片段来自 Friends/FriendMethod/SpreadsheetCell.h

请注意，一个类需要知道哪些其他类、方法或函数希望成为它的友元；一个类、方法或函数不能声明自己是另一个类的友元并访问该类的非公开名称。

例如，你可能想要编写一个函数来验证 SpreadsheetCell 对象的字符串不为空。你可能希望此验证例程位于 SpreadsheetCell 类之外，以模拟外部审计，但该函数应能够访问对象的内部数据成员，以便正确检查它。下面是带有友元 checkSpreadsheetCell() 函数的 SpreadsheetCell 类定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_227_1.png)

```cpp
class SpreadsheetCell
{
public:
    friend bool checkSpreadsheetCell(const SpreadsheetCell& cell);
};
// Omitted for brevity
```

代码片段来自 Friends/SpreadsheetCell.h

类中的友元声明在其他地方充当函数的原型（尽管这样做无害）。无需编写 the

这里是函数定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_227_2.png)

```cpp
bool checkSpreadsheetCell(const SpreadsheetCell& cell)
{
    return !(cell.mString.empty());
}
```

代码片段来自 Friends/SpreadsheetCell.cpp

编写此函数就像编写任何其他函数一样，只不过你可以直接访问 SpreadsheetCell 类的私有和受保护数据成员。你不需要在函数定义中重复 friend 关键字。
