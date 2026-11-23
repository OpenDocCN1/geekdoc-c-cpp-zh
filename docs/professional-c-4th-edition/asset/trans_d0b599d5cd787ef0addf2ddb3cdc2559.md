

```
throw std::out_of_range("");
}
mCells[x][y] = cell;
}
```

```
SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
    }
    return mCells[x][y];
}
```

请注意，这两个方法都使用名为 inRange() 的辅助方法来检查 x 和 y 是否表示电子表格中的有效坐标。尝试访问超出范围的索引处的数组元素会导致程序故障。本示例使用异常，异常在第 1 章中提及，并在第 14 章中详细描述。

如果你查看 setCellAt() 和 getCellAt() 方法，就会发现存在明显的代码重复。第 6 章解释说，应不惜一切代价避免代码重复。因此，让我们遵循该准则。与其定义一个名为 inRange() 的辅助方法，不如为类定义以下 verifyCoordinate() 方法：

```
void verifyCoordinate(size_t x, size_t y) const;
```

实现会检查给定的坐标，如果坐标无效，则抛出异常：

```
void Spreadsheet::verifyCoordinate(size_t x, size_t y) const
{
    if (x >= mWidth || y >= mHeight) {
        throw std::out_of_range("");
    }
}
```

现在可以简化 setCellAt() 和 getCellAt() 方法了：

```
void Spreadsheet::setCellAt(size_t x, size_t y, const SpreadsheetCell& cell)
{
    verifyCoordinate(x, y);
    mCells[x][y] = cell;
}
```

```
SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    verifyCoordinate(x, y);
    return mCells[x][y];
}
```

## 使用析构函数释放内存

每当你使用完动态分配的内存后，都应该释放它。如果在对象中动态分配内存，释放该内存的位置就在析构函数中。编译器保证在对象销毁时会调用析构函数。以下是带有析构函数的 Spreadsheet 类定义：

```
class Spreadsheet
{
    public:
    Spreadsheet(size_t width, size_t height);
    ~Spreadsheet();    // Code omitted for brevity
};
```

析构函数的名称与类名（以及构造函数名）相同，前面加上波浪号（~）。析构函数不接受任何参数，且只能有一个。析构函数被隐式标记为 noexcept，因为它们不应抛出任何异常。

注意：函数可以使用 noexcept 关键字标记，以指定它不会抛出任何异常。例如：
`void myNonThrowingFunction() noexcept { /* ... */ }`
析构函数被隐式标记为 noexcept，因此无需为它们添加该关键字。如果 noexcept 函数确实抛出异常，程序将终止。有关 noexcept 的更多详细信息，以及析构函数不抛出异常的重要性，将在第 14 章“处理错误”中讨论。

以下是 Spreadsheet 类析构函数的实现：

```
Spreadsheet::~Spreadsheet()
{
    for (size_t i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}
```

此析构函数释放在构造函数中分配的内存。然而，没有任何规则要求你在析构函数中释放内存。你可以在析构函数中编写任何想要的代码，但最好仅将其用于释放内存或处置其他资源。

## 处理复制和赋值

回顾第 8 章的内容：如果你不自己编写拷贝构造函数和赋值运算符，C++ 会为你生成它们。这些编译器生成的方法会递归地在对象数据成员上调用拷贝构造函数或赋值运算符。然而，对于 int、double 和指针等原始类型，它们提供浅拷贝或按位拷贝/赋值：它们只是直接将源对象的数据成员复制或赋值给目标对象。当你在对象中动态分配内存时，这会带来问题。例如，以下代码在将 s1 传递给 printSpreadsheet() 函数时，会复制电子表格 s1 来初始化 s：

```
#include "Spreadsheet.h"

void printSpreadsheet(Spreadsheet s)
{
    // Code omitted for brevity.
}

int main()
{
    Spreadsheet s1(4, 3);
    printSpreadsheet(s1);
    return 0;
}
```

Spreadsheet 包含一个指针变量：mCells。对电子表格进行浅拷贝会将 mCells 指针的副本给目标对象，但不会复制底层数据。因此，s 和 s1 都会拥有指向相同数据的指针，如图 9-2 所示。

![](img/824a9160aaa61f71870f6e44ff1591b0_274_0.png)

### 图 9-2

如果 s 更改了 mCells 指向的内容，该更改也会反映在 s1 中。更糟糕的是，当 printSpreadsheet() 函数退出时，会调用 s 的析构函数，释放 mCells 指向的内存。这会导致图 9-3 所示的情况。

![](img/824a9160aaa61f71870f6e44ff1591b0_275_0.png)

### 图 9-3

现在 s1 拥有一个不再指向有效内存的指针。这称为*悬空指针*。难以置信的是，赋值操作的问题更加严重。假设你有以下代码：

```
Spreadsheet s1( 2, 2 ), s2( 4, 3 );
s1 = s2;
```

第一行执行后，当两个对象都构造完成时，内存布局如图 9-4 所示。

![](img/824a9160aaa61f71870f6e44ff1591b0_275_1.png)

### 图 9-4

赋值语句执行后，内存布局如图 9-5 所示。

现在，不仅 `s1` 和 `s2` 中的 `mCells` 指针指向相同的内存，而且你还*孤立*了 `s1` 中 `mCells` 先前指向的内存。这称为*内存泄漏*。这就是为什么在赋值运算符中必须执行深拷贝的原因。

由此可见，依赖 C++ 的默认拷贝构造函数和默认赋值运算符并不总是个好主意。

![](img/824a9160aaa61f71870f6e44ff1591b0_276_0.png)

警告：只要类中包含动态分配的内存，就应该编写自己的拷贝构造函数和赋值运算符，以提供内存的深拷贝。

## Spreadsheet 拷贝构造函数

以下是 Spreadsheet 类中拷贝构造函数的声明：

```
class Spreadsheet
{
public:
    Spreadsheet(const Spreadsheet& src);
    // Code omitted for brevity
};
```

定义如下：

```
Spreadsheet::Spreadsheet(const Spreadsheet& src)
    : Spreadsheet(src.mWidth, src.mHeight)
{
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            mCells[i][j] = src.mCells[i][j];
        }
    }
}
```

请注意使用了委托构造函数。此拷贝构造函数的 ctor-initializer 首先委托给非拷贝构造函数来分配适当数量的内存。然后，拷贝构造函数的函数体会复制实际值。这两者共同实现了对 mCells 动态分配的二维数组的深拷贝。

无需删除现有的 mCells，因为这是拷贝构造函数，因此该对象中尚不存在现有的 mCells。

## Spreadsheet 赋值运算符

以下是带有赋值运算符的 Spreadsheet 类定义：

```
class Spreadsheet
{
public:
    Spreadsheet& operator=(const Spreadsheet& rhs);
    // Code omitted for brevity
};
```

一种天真的实现可能如下所示：

```
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }

    // Free the old memory
    for (size_t i = 0; i < mWidth; i++) {
        delete[] mCells[i];
    }
    delete[] mCells;
    mCells = nullptr;

    // Allocate new memory
    mWidth = rhs.mWidth;
    mHeight = rhs.mHeight;

    mCells = new SpreadsheetCell*[mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new SpreadsheetCell[mHeight];
    }

    // Copy the data
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            mCells[i][j] = rhs.mCells[i][j];
        }
    }

    return *this;
}
```

代码首先检查自赋值，然后释放 this 对象的当前内存，接着分配新内存，最后复制各个元素。此方法中有很多操作，且可能出很多问题！this 对象可能会进入无效状态。

