
operator (10) 因为右侧对象不是临时对象，而是一个命名对象。此拷贝赋值运算符创建一个临时副本，这会触发对拷贝构造函数的调用，而拷贝构造函数首先委托给普通构造函数 (11 和 12)。

如果 Spreadsheet 类未实现移动语义，则对移动构造函数和移动赋值运算符的所有调用都将被替换为对拷贝构造函数和拷贝赋值运算符的调用。在前面的示例中，循环中的 Spreadsheet 对象拥有 10,000 (100 x 100) 个元素。Spreadsheet 移动构造函数和移动赋值运算符的实现不需要任何内存分配，而拷贝构造函数和拷贝赋值运算符各需要 101 次分配。因此，在某些情况下，使用移动语义可以大幅提升性能。

## 使用移动语义实现交换函数

作为移动语义提升性能的另一个示例，考虑一个交换两个对象的 swap() 函数。以下 swapCopy() 实现不使用移动语义：

```
void swapCopy(T& a, T& b)
{
    T temp(a);
    a = b;
    b = temp;
}
```

首先，将 a 拷贝到 temp，然后将 b 拷贝到 a，最后将 temp 拷贝到 b。如果类型 T 的拷贝开销很大，此实现会损害性能。使用移动语义，该实现可以避免所有拷贝：

```
void swapMove(T& a, T& b)
{
    T temp(std::move(a));
    a = std::move(b);
    b = std::move(temp);
}
```

这正是标准库中 std::swap() 的实现方式。

## 零规则

本章前面介绍了五规则。迄今为止的所有讨论都是为了解释你必须编写哪五个特殊成员函数：析构函数、拷贝和移动构造函数，以及拷贝和移动赋值运算符。然而，在现代 C++ 中，你应该采用所谓的零规则。

零规则指出，你应该以这样的方式设计类，使其不需要任何这五个特殊成员函数。怎么做呢？基本上，你应该避免拥有任何旧式动态分配的内存。相反，应使用诸如标准库容器之类的现代构造。例如，在 Spreadsheet 类中使用 vector<vector<SpreadsheetCell>> 而不是 SpreadsheetCell** 数据成员。vector 会自动处理内存，因此不需要任何这五个特殊成员函数。

警告 在现代 C++ 中，采用零规则！

## 关于方法的更多内容

C++ 还为方法提供了众多选择。本节解释了所有棘手的细节。

### 静态方法

方法（如同数据成员一样）有时适用于整个类，而非每个对象。你可以编写静态方法，也可以编写静态数据成员。例如，考虑第 8 章中的 SpreadsheetCell 类。它有两个辅助方法：stringToDouble() 和 doubleToString()。这些方法不访问特定对象的信息，因此可以是静态的。以下是将这些方法设为静态的类定义：

```
class SpreadsheetCell
{
    // Omitted for brevity
    private:
    static std::string doubleToString(double inValue);
    static double stringToDouble(std::string_view inString);
    // Omitted for brevity
};
```

这两个方法的实现与之前的实现相同。你不需要在方法定义前重复 static 关键字。但是，请注意，静态方法不是在特定对象上调用的，因此它们没有 this 指针，并且不是针对特定对象执行（无法访问其非静态成员）。事实上，静态方法就像普通函数一样。唯一的区别是，它可以访问类的私有和受保护静态成员。它还可以访问同类型对象上的私有和受保护非静态数据成员，前提是这些对象对静态方法可见，例如，通过传递此类对象的引用或指针。

你可以像在类中的任何方法内部调用普通函数一样调用静态方法。因此，SpreadsheetCell 中所有方法的实现可以保持不变。在类外部，你需要使用作用域解析运算符将类名限定在方法名前。访问控制照常适用。

你可能希望将 stringToDouble() 和 doubleToString() 设为 public，以便类外部的其他代码可以使用它们。如果是这样，你可以从任何地方这样调用它们：

```
string str = SpreadsheetCell::doubleToString(5.0);
```

### const 方法

const 对象是指其值不能更改的对象。如果你拥有 const 对象、const 引用或指向 const 对象的指针，编译器不允许你在该对象上调用任何方法，除非这些方法保证不会更改任何数据成员。保证方法不会更改数据成员的方法是用 const 关键字标记方法本身。以下是将不更改任何数据成员的方法标记为 const 的 SpreadsheetCell 类：

```
class SpreadsheetCell
{
public:
// Omitted for brevity
double getValue() const;
std::string getString() const;
// Omitted for brevity
};
```

const 说明符是方法原型的一部分，也必须随其定义一起出现：

```
double SpreadsheetCell::getValue() const
{
return mValue;
}
std::string SpreadsheetCell::getString() const
{
return doubleToString(mValue);
}
```

将方法标记为 const 相当于与客户端代码签订合同，保证在方法内不会更改对象的内部值。如果你尝试将实际修改数据成员的方法声明为 const，编译器会报错。你也不能将静态方法（如前一节中的 doubleToString() 和 stringToDouble() 方法）声明为 const，因为这是多余的。静态方法没有类的实例，因此它们不可能更改内部值。const 的工作原理是在方法内部让每个数据成员看起来像是一个 const 引用。因此，如果你尝试更改数据成员，编译器会报错。

你可以在非 const 对象上调用 const 和非 const 方法。但是，你只能在 const 对象上调用 const 方法。以下是一些示例：

```
SpreadsheetCell myCell(5);
cout << myCell.getValue() << endl; // OK
myCell.setString("6"); // OK
const SpreadsheetCell& myCellConstRef = myCell;
cout << myCellConstRef.getValue() << endl; // OK
myCellConstRef.setString("6"); // Compilation Error!
```

你应该养成习惯，将所有不修改对象的方法声明为 const，以便在程序中可以使用 const 对象的引用。

请注意，const 对象仍然可以被销毁，并且可以调用其析构函数。尽管如此，析构函数不允许被声明为 const。

### 可变数据成员

有时你会编写一个在“逻辑上”是 const 但却会更改对象数据成员的方法。这种修改对任何用户可见的数据都没有影响，但在技术上是一种更改，因此编译器不允许你将方法声明为 const。例如，假设你想对电子表格应用程序进行性能分析，以获取数据被读取频率的信息。一种粗糙的做法是向 SpreadsheetCell 类添加一个计数器，用于计算每次调用 getValue() 或 getString() 的次数。不幸的是，这会在编译器眼中使这些方法变为非 const，这并非你所期望的。解决方案是将新的计数器变量设为 mutable，这告诉编译器在 const 方法中更改它是可以的。以下是新的 SpreadsheetCell 类定义：

```
class SpreadsheetCell
{
    // Omitted for brevity
    private:
        double mValue = 0;
        mutable size_t mNumAccesses = 0;
};
```

以下是 getValue() 和 getString() 的定义：

```
double SpreadsheetCell::getValue() const
{
    mNumAccesses++;
    return mValue;
}

std::string SpreadsheetCell::getString() const
{
    mNumAccesses++;
    return doubleToString(mValue);
}
```

### 方法重载

你已经注意到，可以在类中编写多个构造函数，它们都具有相同的名称。这些构造函数仅在参数的数量和/或类型上有所不同。你可以对 C++ 中的任何方法或函数做同样的事情。具体来说，你可以通过为多个函数使用相同名称来重载函数或方法名，只要参数的数量和/或类型不同即可。例如，在 SpreadsheetCell 类中，你可以将 setString() 和 setValue() 都重命名为 set()。类定义现在如下所示：

```
class SpreadsheetCell
{
    public:
        // Omitted for brevity
        void set(double inValue);
        void set(std::string_view inString);
    }; // Omitted for brevity
```
