

```
// Copy the new memory.
copyFrom(rhs);
return *this;
}
```

Code snippet from MethodTemplatesNonTypeGrid.b

## 模板类特化

您可以为特定类型提供类模板的替代实现。例如，您可能会决定 `Grid` 对 `char` 类型（C 风格字符串）的行为没有意义。网格目前存储指针类型的浅拷贝。对于 `char*` 类型，对字符串进行深拷贝可能更有意义。

模板的替代实现称为 _模板特化_。同样，语法有点奇怪。当你编写模板类特化时，必须指定它是一个模板，并且你正在为特定类型编写该模板的版本。以下是为 `Grid` 的原始版本对 `char` 类型进行特化的语法：

![](img/54b594caaf7430c479dc1b5dd490a4e6_734_0.png)

// When the template specialization is used, the original template must be
// visible too. #including it here ensures that it will always be visible
// when this specialization is visible.
#include "Grid.h"
template <>
class Grid<char*>
{
public:
    Grid(size_t inWidth = kDefaultWidth, size_t inHeight = kDefaultHeight);
    Grid(const Grid<char*>& src);
    virtual ~Grid();

    Grid<char*>& operator=(const Grid<char*>& rhs);

    void setElementAt(size_t x, size_t y, const char* inElem);
    char* getElementAt(size_t x, size_t y) const;

    size_t getHeight() const { return mHeight; }
    size_t getWidth() const { return mWidth; }

    static const size_t kDefaultWidth = 10;
    static const size_t kDefaultHeight = 10;

protected:
    void copyFrom(const Grid<char*>& src);
    char*** mCells;

    size_t mWidth, mHeight;
};

Code snippet from GridSpecializationGridString.b

请注意，在特化中不引用任何类型变量，例如 `T`：您直接使用 `char` 类型。此时一个明显的问题是，为什么这个类仍然是一个模板。也就是说，以下语法有什么用？

```
template <>
class Grid<char*>
```

此语法告诉编译器，这个类是 Grid 类的 char* 特化。假设你没有使用该语法，而只是尝试编写以下内容：

```
class Grid
```

编译器不会允许你这样做，因为已经存在一个名为 Grid 的类（原始模板类）。只有通过特化才能重用该名称。特化的主要好处是它们对用户不可见。当用户创建 int 或 SpreadsheetCells 的 Grid 时，编译器从原始 Grid 模板生成代码。当用户创建 char* 的 Grid 时，编译器使用 char* 特化。这一切都可以在“幕后”进行。

![](img/54b594caaf7430c479dc1b5dd490a4e6_735_0.png)

```
Grid<int> myIntGrid; // Uses original Grid template
Grid<char*> myStringGrid(2, 2); // Uses char* specialization
string dummy = "dummy";
myStringGrid.setElementAt(0, 0, "hello");
myStringGrid.setElementAt(0, 1, dummy.c_str());
myStringGrid.setElementAt(1, 0, dummy.c_str());
myStringGrid.setElementAt(1, 1, "there");
Grid<char*> StringGrid2(myStringGrid);
```

Code snippet from GridSpecialization/GridTest.cpp

当你特化模板时，你不会“继承”任何代码：特化不像子类。你必须重写类的整个实现。没有要求你提供同名或行为相同的方法。事实上，你可以编写一个与原始类完全无关的完全不同的类。当然，那将滥用模板特化能力，除非有充分理由，否则不应该这样做。以下是 char* 特化的方法实现。与模板定义不同，你不需要在每个方法或静态成员定义前重复 template<> 语法：

![](img/54b594caaf7430c479dc1b5dd490a4e6_735_1.png)

```
Grid<char*>::Grid(size_t inWidth, size_t inHeight) :
    mWidth(inWidth), mHeight(inHeight)
{
    mCells = new char** [mWidth];
    for (size_t i = 0; i < mWidth; i++)
    {
        mCells[i] = new char* [mHeight];
        for (size_t j = 0; j < mHeight; j++)
            mCells[i][j] = nullptr;
    }
}

Grid<char*>::Grid(const Grid<char*>& src)
{
    copyFrom(src);
}

Grid<char*>::~Grid()
{
    // Free the old memory.
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            delete [] mCells[i][j];
        }
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}
```

```
void Grid<char*>::copyFrom(const Grid<char*>& src)
{
    mWidth = src.mWidth;
    mHeight = src.mHeight;
    mCells = new char** [mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new char* [mHeight];
    }
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            if (src.mCells[i][j] == nullptr) {
                mCells[i][j] = nullptr;
            } else {
                size_t len = strlen(src.mCells[i][j]) + 1;
                mCells[i][j] = new char[len];
                strcpy(mCells[i][j], src.mCells[i][j]);
            }
        }
    }
}
```

```
Grid<char*>& Grid<char*>::operator=(const Grid<char*>& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }
    // Free the old memory.
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            delete [] mCells[i][j];
        }
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
    // Copy the new memory.
    copyFrom(rhs);
    return *this;
}
```

```
void Grid<char*>::setElementAt(size_t x, size_t y, const char* inElem)
{
    delete [] mCells[x][y];
    if (inElem == nullptr) {
        mCells[x][y] = nullptr;
    } else {
        size_t len = strlen(inElem) + 1;
        mCells[x][y] = new char[len];
        strcpy(mCells[x][y], inElem);
    }
}

char* Grid<char*>::getElementAt(size_t x, size_t y) const
{
    if (mCells[x][y] == nullptr) {
        return nullptr;
    }
    size_t len = strlen(mCells[x][y]) + 1;
    char* ret = new char[len];
    strcpy(ret, mCells[x][y]);
    return ret;
}
```

Code snippet from GridSpecialization/GridString.b

getElementAt() 返回字符串的深拷贝，因此您不需要一个返回 const char* 的重载。但是，由于它确实返回深拷贝，调用者有责任使用 delete[] 释放 getElementAt() 返回的内存。

本节讨论了如何使用模板类特化。它允许您为模板编写特殊实现，其中模板类型被特定类型替换。下一章将通过一种称为偏特化的更高级功能继续讨论特化。

## 子类化模板类

您可以编写模板类的子类。如果子类继承自模板本身，它也必须是模板。或者，您可以编写一个子类来继承模板类的特定实例化，在这种情况下，您的子类不需要是模板。作为前者的示例，假设您决定通用 Grid 类不提供足够的功能来用作游戏板。具体来说，您希望为游戏板添加一个 move() 方法，将棋子从板上的一个位置移动到另一个位置。以下是 GameBoard 模板的类定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_737_0.png)

```
template <typename T>
class GameBoard : public Grid<T>
{
    public:
        GameBoard(size_t inWidth = Grid<T>::kDefaultWidth,
                  size_t inHeight = Grid<T>::kDefaultHeight);
        void move(size_t xSrc, size_t ySrc, size_t xDest, size_t yDest);
};
```

Code snippet from GridSubclass/GameBoard.h

此 GameBoard 模板子类化 Grid 模板，从而继承其所有功能。您不需要重写 setElementAt()、getElementAt() 或任何其他方法。您也不需要添加拷贝构造函数、operator= 或析构函数，因为 GameBoard 中没有任何动态分配的内存。Grid 父类中的动态分配内存将由 Grid 的拷贝构造函数、operator= 和析构函数处理。

继承语法看起来正常，只是父类是 Grid<T>，而不是 Grid。之所以使用这种语法，是因为 GameBoard 模板并不真正子类化通用 Grid 模板。相反，GameBoard 模板针对特定类型的每个实例化都会子类化该类型的 Grid 实例化。例如，如果您使用 ChessPiece 类型实例化 GameBoard，那么编译器也会为 Grid<ChessPiece> 生成代码。“public Grid<T>”语法表示该类子类化为 T 类型参数合理的任何 Grid 实例化。请注意，C++ 模板继承的名称查找规则要求您指定 kDefaultWidth 和 kDefaultHeight 在 Grid<T> 父类中声明，因此依赖于它。

以下是构造函数和 move() 方法的实现。同样，请注意在调用父类构造函数时使用 Grid<T>。此外，尽管许多编译器不强制执行此规则，但名称查找规则要求您使用 this 指针来引用父类中的数据成员和方法：

![](img/54b594caaf7430c479dc1b5dd490a4e6_738_0.png)

```
template <typename T>
GameBoard<T>::GameBoard(size_t inWidth, size_t inHeight) :
    Grid<T>(inWidth, inHeight)
{
}

template <typename T>
void GameBoard<T>::move(size_t xSrc, size_t ySrc, size_t xDest, size_t yDest)
{
    this->mCells[xDest][yDest] = this->mCells[xSrc][ySrc];
    this->mCells[xSrc][ySrc] = T(); // default construct the src cell
}
```

Code snippet from GridSubclass/GameBoard.h

如您所见，move() 使用了在“带非类型参数的方法模板”节中描述的 T() 语法。

您可以按以下方式使用 GameBoard 模板：

![](img/54b594caaf7430c479dc1b5dd490a4e6_738_1.png)

```
GameBoard<ChessPiece> chessBoard;
ChessPiece pawn;
chessBoard.setElementAt(0, 0, pawn);
chessBoard.move(0, 0, 0, 1);
```

Code snippet from GridSubclass/GameBoardTest.cpp

