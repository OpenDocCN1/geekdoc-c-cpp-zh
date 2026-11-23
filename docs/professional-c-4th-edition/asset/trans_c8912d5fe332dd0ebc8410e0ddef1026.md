

也有一种 new 的替代版本，它不会抛出异常。相反，它会返回 nullptr，类似于 C 中 malloc() 的行为。使用此版本的语法如下：

```cpp
int* ptr = new(nothrow) int;
```

当然，你仍然会遇到与抛出异常的版本相同的问题——当结果为 nullptr 时该怎么办？编译器不要求你检查结果，因此 nothrow 版本的 new 比抛出异常的版本更容易导致其他错误。出于这个原因，建议你使用标准版本的 new。如果内存不足恢复对你的程序很重要，第 14 章中介绍的技术会为你提供所需的所有工具。

## 数组

数组将多个相同类型的变量打包到带有索引的单个变量中。对新手程序员来说，使用数组很快就会变得自然而然，因为很容易将值想象成编号的槽位。数组的内存表示与这种心智模式并无太大差异。

### 基本类型的数组

当你的程序为数组分配内存时，它会分配连续的内存块，每个块都足够大，可以容纳数组的单个元素。例如，五个 int 的局部数组可以在栈上按如下方式声明：

```cpp
int myArray[5];
```

图 7-5 显示了数组创建后的内存状态。在栈上创建数组时，大小必须是编译时已知的常量值。

> **注意** 某些编译器允许在栈上使用可变大小的数组。这不是 C++ 的标准特性，因此当你看到它时，我建议你谨慎地避开。

![](img/824a9160aaa61f71870f6e44ff1591b0_206_0.png)

图 7-5

在堆上声明数组也无不同，只是你使用指针来引用数组的位置。以下代码为五个 int 的数组分配内存，并将指向该内存的指针存储在名为 myArrayPtr 的变量中：

```cpp
int* myArrayPtr = new int[5];
```

![](img/824a9160aaa61f71870f6e44ff1591b0_207_0.png)

图 7-6

如图 7-6 所示，基于堆的数组与基于栈的数组类似，只是位置不同。myArrayPtr 变量指向数组的第 0 个元素。

每次调用 new[] 都应该配对调用 delete[] 来清理内存。例如，

```cpp
delete [] myArrayPtr;
myArrayPtr = nullptr;
```

将数组放在堆上的优势在于，你可以在运行时定义其大小。例如，以下代码片段从名为 askUserForNumberOfDocuments() 的假设函数接收所需的文档数量，并使用该结果创建 Document 对象的数组。

```cpp
Document* createDocArray() {
    size_t numDocs = askUserForNumberOfDocuments();
    Document* docArray = new Document[numDocs];
    return docArray;
}
```

请记住，每次调用 new[] 都应该配对调用 delete[]，因此在此示例中，createDocArray() 的调用者使用 delete[] 清理返回的内存非常重要。另一个问题是，C 风格的数组不知道自己的大小；因此 createDocArray() 的调用者不知道返回的数组中有多少个元素！

在前面的函数中，docArray 是一个动态分配的数组。不要将其与动态数组混淆。数组本身不是动态的，因为一旦分配，其大小就不会改变。动态内存允许你在运行时指定分配块的大小，但它不会自动调整大小以容纳数据。

> **注意** 有一些数据结构，例如标准库容器，可以动态调整大小并且知道其实际大小。你应该使用这些容器而不是 C 风格的数组，因为它们使用起来安全得多。

C++ 中有一个名为 realloc() 的函数，它是 C 语言的遗留物。不要使用它！在 C 中，realloc() 用于通过分配新大小的新内存块、将所有旧数据复制到新位置并删除原始块来有效地更改数组的大小。这种方法在 C++ 中非常危险，因为用户定义的对象不会对按位复制做出良好响应。

> **警告** 在 C++ 中不要使用 realloc()！它不是你的朋友。

### 对象的数组

对象的数组与简单类型的数组无不同。当你使用 new[] 分配 N 个对象的数组时，会分配足够 N 个连续块的空间，每个块都足够大，可以容纳单个对象。使用 new[] 时，每个对象的零参数（= 默认）构造函数会自动调用。因此，使用 new[] 分配对象数组将返回指向完全形成和初始化的对象数组的指针。

例如，考虑以下类：

```cpp
class Simple
{
public:
    Simple() { cout << "Simple constructor called." << endl; }
    ~Simple() { cout << "Simple destructor called." << endl; }
};
```

如果你分配四个对象的数组，Simple 构造函数会被调用四次。

```cpp
Simple* mySimpleArray = new Simple[4];
```

此数组的内存图如图 7-7 所示。如你所见，它与基本类型的数组无不同。

![](img/824a9160aaa61f71870f6e44ff1591b0_208_0.png)

### 删除数组

如前所述，当你使用 new 的数组版本（new[]）分配内存时，必须使用 delete 的数组版本（delete[]）释放它。此版本在释放与对象关联的内存的同时，还会自动析构数组中的对象。

```cpp
Simple* mySimpleArray = new Simple[4];
// Use mySimpleArray ...
delete [] mySimpleArray;
mySimpleArray = nullptr;
```

如果你不使用 delete 的数组版本，你的程序可能会表现出奇怪的行为。在某些编译器中，只有数组第一个元素的析构函数会被调用，因为编译器只知道你正在删除指向对象的指针，而数组的所有其他元素都将成为孤儿对象。在其他编译器中，可能会发生内存损坏，因为 new 和 new[] 可能使用完全不同的内存分配方案。

> **警告** 始终对使用 new 分配的任何内容使用 delete，始终对使用 new[] 分配的任何内容使用 delete[]。

当然，只有当数组的元素是对象时，析构函数才会被调用。如果你有一个指针数组，你仍然需要单独删除每个指向的对象，就像你单独分配每个对象一样，如以下代码所示：

```cpp
const size_t size = 4;
Simple** mySimplePtrArray = new Simple*[size];
// Allocate an object for each pointer.
for (size_t i = 0; i < size; i++) { mySimplePtrArray[i] = new Simple(); }
// Use mySimplePtrArray ...
// Delete each allocated object.
for (size_t i = 0; i < size; i++) { delete mySimplePtrArray[i]; }
// Delete the array itself.
delete [] mySimplePtrArray;
mySimplePtrArray = nullptr;
```

> **警告** 在现代 C++ 中，你应该避免使用原始 C 风格指针。不要在 C 风格数组中存储老式的原始指针，而应该在现代标准库容器中存储智能指针。此类智能指针将在本章后面讨论，它们会在适当的时候自动释放与其关联的内存。

## 多维数组

多维数组将索引值的概念扩展到多个索引。例如，井字游戏可能使用二维数组来表示三乘三的网格。以下示例显示了在栈上声明、零初始化并用一些测试代码访问的此类数组：

```cpp
char board[3][3] {};
// Test code
board[0][0] = 'X'; // X puts marker in position (0,0).
board[2][1] = 'O'; // O puts marker in position (2,1).
```

你可能会好奇，二维数组中的第一个下标是 x 坐标还是 y 坐标。事实是，只要你保持一致，这并不重要。四乘七的网格可以声明为 `char board[4][7]` 或 `char board[7][4]`。对于大多数应用程序，最容易将第一个下标视为 x 轴，第二个下标视为 y 轴。

### 多维栈数组

在内存中，基于栈的二维数组看起来像图 7-8。因为内存没有两个轴（地址只是顺序的），计算机将二维数组表示为与一维数组相同。区别在于数组的大小和访问它的方法。

![](img/824a9160aaa61f71870f6e44ff1591b0_210_0.png)

多维数组的大小是其所有维度相乘，然后再乘以数组中单个元素的大小。在图 7-8 中，三乘三的棋盘是 3 x 3 x 1 = 9 字节，假设字符为 1 字节。对于四乘七的字符棋盘，数组将是 4 x 7 x 1 = 28 字节。

