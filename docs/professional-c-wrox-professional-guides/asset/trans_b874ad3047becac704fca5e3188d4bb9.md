

- 不应在函数 try 块的 catch 语句中访问对象的成员变量。

- 函数 try 块中的 catch 语句不能使用 return 关键字从其包围的函数返回值。这对构造函数无关紧要，因为构造函数不返回任何内容。

基于此限制列表，构造函数的函数 try 块仅在非常有限的数量的情况下有用：

- 将 ctor-initializer 抛出的异常转换为另一个异常。

- 将消息记录到日志文件中。

让我们通过示例来了解如何使用函数 try 块。以下代码定义了一个名为 SubObject 的类。它只有一个构造函数，该构造函数抛出类型为 runtime_error 的异常。

```
class SubObject
{
public:
    SubObject(int i) throw(std::runtime_error);
};
SubObject::SubObject(int i) throw(std::runtime_error)
{
    throw std::runtime_error("Exception by SubObject ctor");
}
```

代码片段来自 FunctionTryBlock\FunctionTryBlocks.cpp

MyClass 类具有一个类型为 SubObject 的成员变量：

```
class MyClass
{
public:
    MyClass() throw(std::runtime_error);
protected:
    SubObject mSubObject;
};
```

代码片段来自 FunctionTryBlock\FunctionTryBlocks.cpp

SubObject 类没有默认构造函数。这意味着你需要在 MyClass 的 ctor-initializer 中初始化 mSubObject。MyClass 类的构造函数将使用函数 try 块来捕获其 ctor-initializer 中抛出的异常：

```
MyClass::MyClass() throw(std::runtime_error)
try
: mSubObject(42)
{
    /* ... constructor body ... */
}
catch (const std::exception& e)
{
    cout << "function-try-block caught: " << e.what() << " " << endl;
}
```

代码片段来自 FunctionTryBlock/FunctionTryBlocks.cpp

请记住，构造函数的函数 try 块中的 catch 语句必须重新抛出当前异常或抛出新异常。前面的 catch 语句没有抛出任何内容，因此 C++ 运行时会自动重新抛出当前异常。以下是使用前面类的简单函数：

```
int main()
{
    try {
        MyClass m;
    } catch (const std::exception& e) {
        cout << "main() caught: " << e.what() << " " << endl;
    }
    return 0;
}
```

代码片段来自 FunctionTryBlock/FunctionTryBlocks.cpp

前面示例的输出如下：

```
function-try-block caught: 'Exception by SubObject ctor'
main() caught: 'Exception by SubObject ctor'
```

函数 try 块不仅限于构造函数。它们也可以用于普通函数。但是，对于普通函数，使用函数 try 块没有任何有用的理由，因为它们同样可以轻松转换为函数体内的简单 try/catch 块。在普通函数上使用函数 try 块与构造函数相比的一个显著区别是，catch 语句中不需要重新抛出当前异常或抛出新异常，且 C++ 运行时不会自动重新抛出异常。

## 析构函数中的错误

你应该在析构函数本身中处理析构函数中出现的所有错误条件。你不应让任何异常从析构函数抛出，原因有三：

- 1. 析构函数可能在存在另一个未决异常的情况下运行，即在栈展开过程中。如果你在栈展开过程中从析构函数抛出异常，程序将终止。对于勇敢和好奇的人，C++ 确实提供了在析构函数中确定你是由于正常函数退出或 delete 调用而执行，还是由于栈展开而执行的功能。在 <exception> 头文件中声明的函数 uncaught_exception()，如果存在未捕获异常且你正处于栈展开过程中，则返回 true。否则，它返回 false。但是，这种方法很混乱，应避免使用。

- 2. 客户端会采取什么行动？客户端不会显式调用析构函数：它们调用 delete，而 delete 调用析构函数。如果你从析构函数抛出异常，客户端应该怎么做？它不能再次对对象调用 delete，也不应该显式调用析构函数。客户端无法采取合理的行动，因此没有理由用异常处理来加重该代码的负担。

- 3. 析构函数是释放对象所使用的内存和资源的唯一机会。如果你因为异常而过早退出函数来浪费这个机会，你将永远无法返回来释放内存或资源。

因此，要小心在析构函数中捕获析构函数中所做的调用可能抛出的任何异常。通常，析构函数只调用 delete 和 delete[]，它们不会抛出异常，因此不应该有问题。

## 把所有内容放在一起

现在你已经了解了错误处理和异常，让我们看看在一个更大的示例中，即 GameBoard 类，所有内容是如何结合在一起的。这个 GameBoard 类将在第 19 章中再次出现。首先，这是没有任何异常的类定义。

![](img/54b594caaf7430c479dc1b5dd490a4e6_386_0.png)

```
class GameBoard
{
public:
   // general-purpose GameBoard allows user to specify its dimensions
   GameBoard(int inWidth = kDefaultWidth,
             int inHeight = kDefaultHeight);
   GameBoard(const GameBoard& src); // Copy constructor
   virtual ~GameBoard(); // Destructor
   GameBoard& operator=(const GameBoard& rhs); // Assignment operator
   void setPieceAt(int x, int y, const GamePiece& inPiece);
   GamePiece& getPieceAt(int x, int y);
   const GamePiece& getPieceAt(int x, int y) const;
   int getHeight() const { return mHeight; }
   int getWidth() const { return mWidth; }
   static const int kDefaultWidth = 100;
   static const int kDefaultHeight = 100;
protected:
   void copyFrom(const GameBoard& src);
   // Objects dynamically allocate space for the game pieces.
   GamePiece** mCells;
   int mWidth, mHeight;
};
```

以下是没有任何异常的实现：

```
GameBoard::GameBoard(int inWidth, int inHeight) :
    mWidth(inWidth), mHeight(inHeight)
{
    mCells = new GamePiece* [mWidth];
    for (int i = 0; i < mWidth; i++) {
        mCells[i] = new GamePiece[mHeight];
    }
}
GameBoard::GameBoard(const GameBoard& src)
{
    copyFrom(src);
}
GameBoard::~GameBoard()
{
    // Free the old memory
    for (int i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}
void GameBoard::copyFrom(const GameBoard& src)
{
    mWidth = src.mWidth;
    mHeight = src.mHeight;
    mCells = new GamePiece* [mWidth];
    for (int i = 0; i < mWidth; i++) {
        mCells[i] = new GamePiece[mHeight];
    }
    for (int i = 0; i < mWidth; i++) {
        for (int j = 0; j < mHeight; j++) {
            mCells[i][j] = src.mCells[i][j];
        }
    }
}
GameBoard& GameBoard::operator=(const GameBoard& rhs)
{
    // Check for self-assignment
    if (this == &rhs)
        return *this;
    // Free the old memory
    for (int i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
    // Copy the memory
    copyFrom(rhs);
    return *this;
}
```

```
void GameBoard::setPieceAt(int x, int y, const GamePiece& inElem)
{
    mCells[x][y] = inElem;
}
GamePiece& GameBoard::getPieceAt(int x, int y)
{
    return mCells[x][y];
}
const GamePiece& GameBoard::getPieceAt(int x, int y) const
{
    return mCells[x][y];
}
```

代码片段来自 GameBoardNoExceptions/GameBoard.cpp

现在，让我们对前面的类进行改造以包含错误处理和异常。构造函数、operator= 和 copyFrom() 都可以抛出 bad_alloc，因为它们执行内存分配。析构函数、getHeight() 和 getWidth() 不抛出异常。setPieceAt() 和 getPieceAt() 如果调用者提供无效坐标，则抛出 out_of_range。以下是改造后的类定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_388_0.png)

```
#include <stdexcept>
#include <new>
using std::bad_alloc;
using std::out_of_range;

class GameBoard
{
public:
    GameBoard(int inWidth = kDefaultWidth,
              int inHeight = kDefaultHeight) throw(bad_alloc);
    GameBoard(const GameBoard& src) throw(bad_alloc);
    virtual ~GameBoard() noexcept;
    GameBoard& operator=(const GameBoard& rhs) throw(bad_alloc);
    void setPieceAt(int x, int y, const GamePiece& inPiece)
        throw(out_of_range);
    GamePiece& getPieceAt(int x, int y) throw(out_of_range);
    const GamePiece& getPieceAt(int x, int y) const
        throw(out_of_range);
    int getHeight() const noexcept { return mHeight; }
    int getWidth() const noexcept { return mWidth; }
    static const int kDefaultWidth = 100;
    static const int kDefaultHeight = 100;
protected:
    void copyFrom(const GameBoard& src) throw(bad_alloc);
    GamePiece** mCells;
    int mWidth, mHeight;
};
```

代码片段来自 GameBoard/GameBoard.h

以下是带有异常处理的构造函数、copyFrom() 和 setPieceAt() 方法的实现。未显示 getPieceAt()，因为它与 setPieceAt() 类似。The

