

int main()
{
    SpreadsheetCell* cellPtr1 { new SpreadsheetCell { 5 } };
    SpreadsheetCell* cellPtr2 { new SpreadsheetCell { 6 } };
    println(*cellPtr1); // cellPtr1->getValue();
    delete cellPtr1; // Destroys cellPtr1
    cellPtr1 = nullptr;
} // cellPtr2 is NOT destroyed because delete was not called on it.

## 将对象赋值给对象

正如你可以在 C++ 中将一个 int 的值赋给另一个 int 一样，你也可以将一个对象的值赋给另一个对象。例如，以下代码将 myCell 的值赋给 anotherCell：

```
SpreadsheetCell myCell { 5 }, anotherCell;
anotherCell = myCell;
```

你可能会想说 myCell 被"复制"到了 anotherCell。然而，在 C++ 的世界里，"复制"仅在对象被初始化时发生。如果一个对象已经有一个正在被覆盖的值，更准确的术语是"赋值"。请注意，C++ 提供的用于复制的机制是复制构造函数。因为它是构造函数，只能用于对象创建，而不能用于对象的后续赋值。

因此，C++ 在每个类中提供另一个成员函数来执行赋值。这个成员函数称为赋值运算符。它的名字是 operator=，因为它实际上是该类中 = 运算符的重载。在前面的示例中，会为 anotherCell 调用赋值运算符，并将 myCell 作为参数传入。

> 注意 本节中解释的赋值运算符有时也被称为复制赋值运算符，因为数据是从右侧对象复制到左侧对象的。第 9 章讨论了另一种赋值运算符，即移动赋值运算符，其中数据被移动而不是复制，这可以提高某些用例的性能。

通常，如果你不编写自己的赋值运算符，C++ 会为你生成一个，以允许对象之间相互赋值。C++ 的默认赋值行为几乎与其默认复制行为相同：它会递归地将源对象的每个数据成员赋值给目标对象。

### 声明赋值运算符

以下是 SpreadsheetCell 类的赋值运算符：

```
export class SpreadsheetCell
{
public:
    SpreadsheetCell& operator=(const SpreadsheetCell& rhs);
    // Remainder of the class definition omitted for brevity
};
```

赋值运算符通常接受一个指向源对象的常量引用，就像复制构造函数一样。在这种情况下，源对象被称为 rhs，它代表等号右侧（right-hand side），但你当然可以随意命名。调用赋值运算符的对象是等号左侧。

与复制构造函数不同，赋值运算符返回一个指向 SpreadsheetCell 对象的引用。原因是赋值可以链式进行，如下例所示：

```
myCell = anotherCell = aThirdCell;
```

执行该行时，首先发生的是为 anotherCell 调用赋值运算符，并将 aThirdCell 作为其“右侧”参数传入。接下来，会为 myCell 调用赋值运算符。然而，它的参数不是 anotherCell；它的右侧是将 aThirdCell 赋值给 anotherCell 的结果。等号仅仅是真正成员函数调用的简写。当你查看此处所示的该行完整函数语法时，你可以看到问题：

```
myCell.operator=(anotherCell.operator=(aThirdCell));
```

现在，你可以看到来自 anotherCell 的 operator= 调用必须返回一个值，该值会被传递给 myCell 的 operator= 调用。正确的返回值是对 anotherCell 本身的引用，这样它就可以作为 myCell 赋值的源。

> 警告 你实际上可以将赋值运算符声明为返回任何你想要的类型，包括 void。但是，你应该始终返回对调用它的对象的引用，因为客户端期望如此。

### 定义赋值运算符

赋值运算符的实现与复制构造函数类似，但有几个重要区别。首先，复制构造函数仅用于初始化，因此目标对象尚未拥有有效值。赋值运算符可以覆盖对象中的当前值。直到你的对象中包含动态分配的资源（例如内存）时，这一考虑才真正发挥作用。详情请参见第 9 章。

其次，在 C++ 中，将对象赋值给自身是合法的。例如，以下代码可以编译并运行：

```
SpreadsheetCell cell { 4 };
cell = cell; // Self-assignment
```

你的赋值运算符需要考虑自赋值的可能性。在 SpreadsheetCell 类中，这并不重要，因为它的唯一数据成员是原始类型 double。但是，当你的类包含动态分配的内存或其他资源时，考虑自赋值至关重要，如第 9 章详细讨论的那样。为了防止此类情况出现问题，赋值运算符通常首先检查自赋值，如果是，则立即返回。

以下是 SpreadsheetCell 类赋值运算符定义的开头：

```
SpreadsheetCell& SpreadsheetCell::operator=(const SpreadsheetCell& rhs)
{
    if (this == &rhs) {
```

这一行检查自赋值，但可能有点晦涩。当等号左侧和右侧是同一个对象时，就会发生自赋值。判断两个对象是否相同的一种方法是，如果它们占据相同的内存位置——更明确地说，如果指向它们的指针相等。请回顾，this 是可从对象上调用的任何成员函数中访问的对象指针。因此，this 是指向左侧对象的指针。同样，&rhs 是指向右侧对象的指针。如果这些指针相等，则该赋值必然是自赋值，但由于返回类型是 SpreadsheetCell&，仍然必须返回一个正确的值。所有赋值运算符都按如下方式返回 *this，自赋值情况也不例外：

```
    return *this;
```

this 是成员函数执行所在对象的指针，因此 *this 就是对象本身。编译器返回对该对象的引用以匹配声明的返回类型。现在，如果不是自赋值，则需要对每个成员进行赋值：

```
    m_value = rhs.m_value;
    return *this;
```

这里成员函数复制值，最后，如前所述，返回 *this。

敏锐的读者会注意到，复制赋值运算符和复制构造函数之间存在一些代码重复；它们都需要复制所有数据成员。第 9 章介绍了复制-交换惯用法，以防止这种代码重复。

> 注意 此处展示的 SpreadsheetCell 赋值运算符仅用于演示目的。实际上，在这种情况下，可以省略赋值运算符，因为默认的编译器生成版本已经足够好；它会对所有数据成员执行简单的逐成员赋值。但是，在某些条件下，此编译器生成的赋值运算符不够用。这些条件将在第 9 章中介绍。

> 警告 如果你的类对复制操作需要特殊处理，请始终同时实现复制构造函数和复制赋值运算符。

### 显式默认和删除的赋值运算符

你可以按如下方式显式默认或删除编译器生成的赋值运算符：

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = default;
```

或

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = delete;
```

### 编译器生成的复制构造函数和复制赋值运算符

C++11 弃用了在类具有用户声明的复制赋值运算符或析构函数时生成复制构造函数的行为。如果在这种情况下你仍然需要编译器生成的复制构造函数，可以显式默认一个：

```
MyClass(const MyClass& src) = default;
```

C++11 还弃用了在类具有用户声明的复制构造函数或析构函数时生成复制赋值运算符的行为。如果在这种情况下你仍然需要编译器生成的复制赋值运算符，可以显式默认一个：

```
MyClass& operator=(const MyClass& rhs) = default;
```

### 区分复制与赋值

有时很难判断对象是使用复制构造函数初始化，还是使用赋值运算符进行赋值。基本上，看起来像声明的内容将使用复制构造函数，而看起来像赋值语句的内容将由赋值运算符处理。考虑以下代码：

```
SpreadsheetCell myCell { 5 };
SpreadsheetCell anotherCell { myCell };
```

anotherCell 使用复制构造函数构造。现在考虑以下内容：

```
SpreadsheetCell aThirdCell = myCell;
```

aThirdCell 也使用复制构造函数构造，因为这是一个声明。这一行不会调用 operator=！这种语法只是编写 SpreadsheetCell aThirdCell(myCell); 的另一种方式。但是，考虑以下代码：

```
anotherCell = myCell; // Calls operator= for anotherCell
```

在这里，anotherCell 已经被构造，因此编译器会调用 operator=。

### 作为返回值的对象

当从函数返回对象时，有时很难确切地看出发生了什么复制和赋值。例如，SpreadsheetCell::getString() 的实现如下：

```
string SpreadsheetCell::getString() const
{
    return doubleToString(m_value);
}
```

现在考虑以下代码：

```
SpreadsheetCell myCell2 { 5 };
string s1;
s1 = myCell2.getString();
