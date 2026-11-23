

for (int i = 0; i < mWidth; i++) {
    mCells[i] = new SpreadsheetCell[mHeight];
}
}

栈上名为 s1 的 Spreadsheet 的结果内存（宽度为四，高度为三）如图 7-1 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_202_0.png)

## 图 7-1 Spreadsheet s1

设置和检索方法的实现非常直接：

```
void Spreadsheet::setCellAt(int x, int y, const SpreadsheetCell& cell)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
    }
    mCells[x][y] = cell;
}
SpreadsheetCell Spreadsheet::getCellAt(int x, int y)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
    }
    return mCells[x][y];
}
```

代码片段来自 Spreadsheet/Spreadsheet.cpp

请注意，这两个方法使用辅助方法 inRange() 来检查 x 和 y 是否表示电子表格中的有效坐标。尝试访问越界索引的数组元素会导致程序故障。本示例使用异常，异常在第 1 章中提到，并在第 10 章中详细描述。

![](img/54b594caaf7430c479dc1b5dd490a4e6_202_1.png)

## 使用析构函数释放内存

每当您使用完动态分配的内存后，都应该释放它。如果在对象中动态分配内存，释放该内存的地方是在析构函数中。编译器保证在对象销毁时会调用析构函数。以下是带有析构函数的之前的 Spreadsheet 类定义：

```cpp
class Spreadsheet
{
public:
    Spreadsheet(int inWidth, int inHeight);
    ~Spreadsheet(); // Code omitted for brevity
};
```

代码片段来自 Spreadsheet\Spreadsheet.h

析构函数与类名（以及构造函数名）相同，前面加上波浪号（~）。析构函数不接受参数，且只能有一个。

以下是 Spreadsheet 类析构函数的实现：

```cpp
Spreadsheet::~Spreadsheet()
{
    for (int i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}
```

代码片段来自 Spreadsheet\Spreadsheet.cpp

此析构函数释放在构造函数中分配的内存。但是，没有规则要求你在析构函数中释放内存。你可以在析构函数中编写任何想要的代码，但最好仅将其用于释放内存或处置其他资源。

### 处理复制和赋值

回顾第 6 章，如果你不自己编写拷贝构造函数和赋值运算符，C++ 会为你生成它们。这些编译器生成的方法会递归地在对象数据成员上调用拷贝构造函数或赋值运算符。但是，对于 int、double 和指针等原始类型，它们提供浅拷贝或按位拷贝/赋值。它们只是直接将源对象的数据成员复制或赋值给目标对象。当你在对象中动态分配内存时，这会带来问题。例如，以下代码在将 s1 传递给 printSpreadsheet() 函数时，将电子表格 s1 复制以初始化 s。

```cpp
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

代码片段来自 Spreadsheet/SpreadsheetTest.cpp

Spreadsheet 包含一个指针变量：mCells。对电子表格进行浅拷贝会使目标对象获得 mCells 指针的副本，但不会复制底层数据。因此，s 和 s1 都会持有指向相同数据的指针，如图 7-2 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_204_0.png)

## 图 7-2

如果 s 更改了 mCells 指向的内容，该更改也会反映在 s1 中。更糟糕的是，当 printSpreadsheet() 函数退出时，s 的析构函数会被调用，从而释放 mCells 指向的内存。这会导致图 7-3 所示的情况。

![](img/54b594caaf7430c479dc1b5dd490a4e6_205_0.png)

## 图 7-3

现在 s1 拥有一个不再指向有效内存的指针。这称为悬空指针。令人难以置信的是，赋值操作的问题更加严重。假设你有以下代码：

Spreadsheet s1(2, 2), s2(4, 3);
s1 = s2;

两个对象构造完成后，内存布局如图 7-4 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_206_0.png)

## 图 7-4

赋值语句执行后，内存布局如图 7-5 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_207_0.png)

## 图 7-5

现在，s1 和 s2 中的 mCells 指针不仅指向相同的内存，而且 s1 中 mCells 之前指向的内存也变成了孤儿内存。这就是为什么在赋值运算符中，你必须先释放左操作数引用的内存，然后再执行深拷贝。

由此可见，依赖 C++ 的默认拷贝构造函数或赋值运算符并不总是个好主意。

> 只要类中包含动态分配的内存，你就应该编写自己的拷贝构造函数和赋值运算符，以提供内存的深拷贝。

### Spreadsheet 拷贝构造函数

以下是 Spreadsheet 类中拷贝构造函数的声明：

```
class Spreadsheet
{
   public:
   Spreadsheet(int inWidth, int inHeight);
   Spreadsheet(const Spreadsheet& src);
   // Code omitted for brevity
};
```

代码片段来自 Spreadsheet\Spreadsheet.h

以下是拷贝构造函数的第一个定义：

```
Spreadsheet::Spreadsheet(const Spreadsheet& src)
{
   mWidth = src.mWidth;
   mHeight = src.mHeight;
   mCells = new SpreadsheetCell* [mWidth];
   for (int i = 0; i < mWidth; i++)
   {
      mCells[i] = new SpreadsheetCell[mHeight];
   }
   for (int i = 0; i < mWidth; i++)
   {
      for (int j = 0; j < mHeight; j++)
      {
         mCells[i][j] = src.mCells[i][j];
      }
   }
}
```

代码片段来自 Spreadsheet\SpreadsheetNoCopyFrom.cpp

请注意，拷贝构造函数会复制所有数据成员，包括 mWidth 和 mHeight，而不仅仅是指针数据成员。拷贝构造函数中其余的代码对动态分配的 mCells 二维数组执行深拷贝。无需删除现有的 mCells，因为这是拷贝构造函数，因此该对象中目前尚不存在 mCells。

### Spreadsheet 赋值运算符

以下是带有赋值运算符的 Spreadsheet 类定义：

```
class Spreadsheet
{
   public:
   // Code omitted for brevity
   Spreadsheet& operator=(const Spreadsheet& rhs);
   // Code omitted for brevity
};
```

代码片段来自 Spreadsheet\Spreadsheet.h

以下是 `Spreadsheet` 类赋值运算符的实现，中间穿插了说明。请注意，当对象被赋值时，它已经被初始化。因此，在分配新内存之前，必须先释放任何动态分配的内存。你可以将赋值运算符视为析构函数和拷贝构造函数的组合。当你对对象进行赋值时，本质上是在用新生命（或数据）“重生”这个对象。

任何赋值运算符的第一行代码都用于检查自赋值。

```cpp
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }
}
```

代码片段来自 Spreadsheet\SpreadsheetNoCopyFrom.cpp

此自赋值检查是必需的，不仅出于效率考虑，也是为了正确性。如果删除了前面的自赋值测试，代码在自赋值时很可能会崩溃，因为代码的第二步会删除左操作数的 mCells，随后将右操作数的 mCells 复制到左操作数。在自赋值的情况下，两边是同一个对象，因此在复制过程中你会访问悬空指针。

由于这是赋值运算符，被赋值的对象已经初始化了 mCells。你需要释放这些单元。

```
// Free the old memory.
for (int i = 0; i < mWidth; i++) {
    delete [] mCells[i];
}
delete [] mCells;
mCells = nullptr;
```

代码片段来自 Spreadsheet\SpreadsheetNoCopyFrom.cpp

这段代码与析构函数相同。你必须在重新分配内存之前释放所有内存，否则会造成内存泄漏。下一步是复制内存。

```cpp
// Copy the new memory.
mWidth = rhs.mWidth;
mHeight = rhs.mHeight;
mCells = new SpreadsheetCell* [mWidth];
for (int i = 0; i < mWidth; i++) {
    mCells[i] = new SpreadsheetCell[mHeight];
    for (int j = 0; j < mHeight; j++) {
        mCells[i][j] = rhs.mCells[i][j];
    }
}
return *this;
```

代码片段来自 Spreadsheet\SpreadsheetNoCopyFrom.cpp

