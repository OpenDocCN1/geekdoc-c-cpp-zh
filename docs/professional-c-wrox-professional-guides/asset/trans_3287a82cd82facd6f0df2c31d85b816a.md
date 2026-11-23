
当你在堆上创建对象时，你通过“箭头”运算符：-> 来调用其方法并访问其成员。箭头结合了解引用（*）和方法或成员访问（.）。你可以使用这两个运算符代替，但这样做在风格上会很别扭：

```cpp
SpreadsheetCell* myCell = new SpreadsheetCell();
(*myCell).setValue(3.7);
cout << "cell 1: " << (*myCell).getValue() <<
    " * " << (*myCell).getString() << endl;
delete myCell;
myCell = nullptr;
```

代码片段来自 SpreadsheetCellNumText\SpreadsheetCellHeapAlternate.cpp

正如你必须释放在堆上分配的其他内存一样，你必须通过对对象调用 delete 来释放在堆上分配的对象的内存。为了避免内存问题，强烈建议按如下方式使用智能指针：

```cpp
shared_ptr<SpreadsheetCell> myCell(new SpreadsheetCell());
myCell->setValue(3.7);
cout << "cell 1: " << myCell->getValue() <<
    " * " << myCell->getString() << endl;
```

代码片段来自 SpreadsheetCellNumText\SpreadsheetCellHeapSmartPointer.cpp

使用智能指针时，您无需手动释放内存，它会自动发生。智能指针在第 21 章中有详细讨论。

> 如果使用 new 分配对象，在使用完毕后请用 delete 释放它，或使用智能指针自动管理内存。

> 如果不使用智能指针，在删除指针所指向的对象后，将指针重置为空指针始终是个好主意。你不需要这样做，但如果在删除对象后意外使用了指针，这样做会使调试更容易。在上面的示例中，指针被重置为 nullptr，这是 C++11 特有的功能。如果你的编译器尚不支持 nullptr，请改用“myCell = NULL”。

## 对象生命周期

对象生命周期涉及三项活动：创建、销毁和赋值。理解对象如何以及何时被创建、销毁和赋值，以及如何自定义这些行为非常重要。

### 对象创建

对象在声明它们的点上创建（如果它们在栈上），或者当你使用 new 或 new[] 显式为它们分配空间时创建。当创建对象时，其所有嵌入对象也会被创建。例如：

```cpp
#include <string>
class MyClass
{
    protected:
    std::string mName;
};

int main()
{
    MyClass obj;
    return 0;
}
```

嵌入的字符串对象在 main() 函数中创建 MyClass 对象的点上创建，并在其包含对象被析构时销毁。

在声明变量时为其赋予初始值通常很有帮助。例如，你通常应该像这样将整数变量初始化为 0：

```cpp
int x = 0;
```

同样，你应该为对象提供初始值。你可以通过声明和编写一个称为构造函数的特殊方法来提供此功能，在其中可以为对象执行初始化工作。每当创建对象时，就会执行其一个构造函数。

> C++ 程序员通常将构造函数称为 ctor。

### 编写构造函数

在语法上，构造函数由与类名相同的方法名指定。构造函数从不具有返回类型，可能有参数也可能没有参数。没有参数的构造函数称为默认构造函数。在许多情况下，你可能需要提供默认构造函数，如果没有提供，将会出现编译器错误。默认构造函数将在本章后面讨论。

下面是向 SpreadsheetCell 类添加构造函数的第一个尝试：

![](img/54b594caaf7430c479dc1b5dd490a4e6_174_0.png)

```cpp
class SpreadsheetCell
{
    public:
    SpreadsheetCell(double initialValue);
    // Remainder of the class definition omitted for brevity
};
```

正如你必须为普通方法提供实现一样，你必须为构造函数提供实现：

```cpp
SpreadsheetCell::SpreadsheetCell(double initialValue)
{
 setValue(initialValue);
 }
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCell.cpp

SpreadsheetCell 构造函数是 SpreadsheetCell 类的一个方法，因此 C++ 要求在方法名前使用正常的 SpreadsheetCell:: 作用域解析。方法名本身也是 SpreadsheetCell，因此代码最终变成了看起来奇怪的 SpreadsheetCell::SpreadsheetCell。该实现只是调用 setValue() 以同时设置数值和文本表示。

### 使用构造函数

使用构造函数会创建对象并初始化其值。你可以将构造函数与基于栈和基于堆的分配一起使用。

### 栈上的构造函数

当在栈上分配 SpreadsheetCell 对象时，你可以这样使用构造函数：

```cpp
SpreadsheetCell myCell(5), anotherCell(4);
cout << "cell 1: " << myCell.getValue() << endl;
cout << "cell 2: " << anotherCell.getValue() << endl;
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCellTest.cpp

请注意，你不会显式调用 SpreadsheetCell 构造函数。例如，请勿使用类似以下的内容：

```cpp
SpreadsheetCell myCell.SpreadsheetCell(5); // WILL NOT COMPILE!
```

同样，你不能稍后调用构造函数。以下内容也是不正确的：

```cpp
SpreadsheetCell myCell;
myCell.SpreadsheetCell(5); // WILL NOT COMPILE!
```

同样，在栈上使用构造函数的唯一正确方式是像这样：

```cpp
SpreadsheetCell myCell(5);
```

### 堆上的构造函数

当动态分配 `SpreadsheetCell` 对象时，你可以这样使用构造函数：

```cpp
SpreadsheetCell *myCell = new SpreadsheetCell(5);
SpreadsheetCell *anotherCellp = nullptr;
anotherCellp = new SpreadsheetCell(4);
// ... do something with the cells
delete myCell;
delete anotherCellp;
anotherCellp = nullptr;
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCellTest.cpp

请注意，你可以声明指向 `SpreadsheetCell` 对象的指针而不立即调用构造函数，这与栈上的对象不同，栈上的对象在声明点调用构造函数。

每当你在栈或类中声明指针时，都应该像之前为 `anotherCell` 声明的那样将其初始化为 `nullptr`。如果不将其赋值为 `nullptr`，则指针是未定义的。意外使用未定义的指针会导致意外且难以诊断的内存损坏。如果将其初始化为 `nullptr`，在大多数操作环境中使用该指针会导致内存访问错误，而不是产生意外结果。

像往常一样，请记住对使用 `new` 动态分配的对象调用 `delete`，或使用智能指针！

### 提供多个构造函数

你可以在一个类中提供多个构造函数。所有构造函数都有相同的名称（类名），但不同的构造函数必须接受不同数量的参数或不同的参数类型。在 C++ 中，如果有多个同名函数，编译器将选择其参数类型与调用点处的类型匹配的那个。这称为 *重载*，并在第 7 章中详细讨论。

在 `SpreadsheetCell` 类中，拥有两个构造函数很有帮助：一个接受初始 double 值，另一个接受初始 `string` 值。以下是带有第二个构造函数的类定义：

```cpp
class SpreadsheetCell
{
 public:
 SpreadsheetCell(double initialValue);
 SpreadsheetCell(string initialValue);
 // Remainder of the class definition omitted for brevity
};
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCell.h

以下是第二个构造函数的实现：

```cpp
SpreadsheetCell::SpreadsheetCell(string initialValue)
{
    setString(initialValue);
}
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCell.cpp

以下是使用两个不同构造函数的一些代码：

```cpp
SpreadsheetCell aThirdCell("test"); // Uses string-arg ctor
SpreadsheetCell aFourthCell(4.4); // Uses double-arg ctor
SpreadsheetCell* aThirdCell = new SpreadsheetCell("4.4"); // string-arg ctor
cout << *aThirdCell << " < aThirdCell.getValue() << endl;
cout << *aFourthCell << " < aFourthCell.getValue() << endl;
delete aThirdCell;
aThirdCell = nullptr;
```

代码片段来自 SpreadsheetCellCtors/SpreadsheetCellTest.cpp

当你有多个构造函数时，很想尝试用另一个构造函数来实现一个构造函数。例如，你可能希望像下面这样从字符串构造函数中调用 double 构造函数：

```cpp
SpreadsheetCell::SpreadsheetCell(string initialValue)
{
    SpreadsheetCell(stringToDouble(initialValue));
}
```

这似乎很合理。毕竟，你可以在其他方法中调用普通类方法。代码会编译、链接和运行，但不会按你预期的方式工作。对 SpreadsheetCell 构造函数的显式调用实际上会创建一个新的临时无名 SpreadsheetCell 类型对象。它不会为你本应初始化的对象调用构造函数。

C++11 引入了一种称为委托构造函数的新功能，它允许构造函数调用同一类中的另一个构造函数。这将在本章后面讨论。

### 默认构造函数

默认构造函数是不接受参数的构造函数。它也称为 0 参数构造函数。使用默认构造函数，即使客户端未指定，也可以为数据成员提供初始值。

### 何时需要默认构造函数

考虑对象数组。创建对象数组的操作完成两项任务：为所有对象分配连续内存空间，并对每个对象调用默认构造函数。
