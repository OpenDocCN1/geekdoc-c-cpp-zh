

同样，你应该为运算符编写 const 和非 const 两个版本。const 版本的实现与非 const 版本相同，因此此处不予展示。

你可能会发现 operator* 和 operator-> 是不对称的，这让人感到困惑，但见过几次之后，你就会习惯了。

## 到底什么是 operator ->* 运算符？

在 C++ 中，获取类成员和方法的地址以获得指向它们的指针，这是完全合法的。但是，如果没有对象，你就无法访问非静态成员或调用非静态方法。类成员和方法的整个要点在于，它们是按对象存在的。因此，当你想要通过指针调用方法或访问成员时，必须在对象的上下文中解引用该指针。以下示例演示了这一点。第 21 章在名为“指向方法和成员的指针”的部分讨论了语法细节。对于本示例，你可以忽略这些细节；目前重要的部分只有 .* 和 ->* 运算符：

```
SpreadsheetCell myCell;
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;
```

请注意使用 .* 运算符来解引用方法指针并调用方法。还有一个等价的 operator->* 运算符，用于在你拥有对象指针而非对象本身时，通过指针调用方法。该运算符如下所示：

```
SpreadsheetCell* myCell = new SpreadsheetCell();
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell->*methodPtr)() << endl;
```

C++ 不允许你重载 operator.*（就像你不能重载 operator., 一样），但你可以重载 operator->*。然而，这非常棘手，而且，考虑到大多数 C++ 程序员甚至不知道可以通过指针访问方法和成员，这可能不值得费这个劲。例如，标准库中的 C++11 shared_ptr 模板就没有重载 operator->*。

## 编写转换运算符

回到 SpreadsheetCell 示例，请考虑以下两行代码：

```
SpreadsheetCell cell(1.23);
string str = cell; // DOES NOT COMPILE!
```

SpreadsheetCell 包含一个字符串表示形式，因此将其赋值给字符串变量似乎很合理。可是，你不能。编译器告诉你，它不知道如何将 SpreadsheetCell 转换为字符串。你可能会想尝试强行让编译器按你的意愿行事，像这样：

```
string str = (string)cell; // STILL DOES NOT COMPILE!
```

首先，前面的代码仍然无法编译，因为编译器仍然不知道如何将 SpreadsheetCell 转换为字符串。它从第一行就已经知道你想要做什么，如果可能的话，它就会这么做。其次，通常在程序中添加不必要的强制转换是个坏主意。即使编译器允许这个强制转换编译，它在运行时也可能不会做正确的事情。例如，它可能会尝试将表示你对象的位解释为字符串。

如果你想允许这种赋值，就必须告诉编译器如何执行。具体来说，你可以编写一个转换运算符，将 SpreadsheetCell 转换为字符串。原型如下所示：

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    operator string() const;
    // Omitted for brevity
};
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCell.h

该函数的名字是 operator string。它没有返回类型，因为返回类型由运算符的名称指定：string。它是 const 的，因为它不会更改调用它的对象。实现如下所示。

```
SpreadsheetCell::operator string() const
{
    return mString;
}
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCell.cpp

编写从 SpreadsheetCell 到 string 的转换运算符，你只需要做这些。现在编译器接受以下代码行，并在运行时做正确的事情：

```
SpreadsheetCell cell(1.23);
string str = cell; // Works as expected
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

你可以使用相同的语法为任何类型编写转换运算符。例如，以下是从 SpreadsheetCell 到 double 的转换运算符原型：

```
class SpreadsheetCell
{
 public:
 // Omitted for brevity
 operator string() const;
 operator double() const;
 };
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCell.h

实现如下所示：

```
SpreadsheetCell::operator double() const
{
 return mValue;
 }
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCell.cpp

现在你可以编写如下代码：

```
SpreadsheetCell cell(1.23);
double d1 = cell;
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

## 转换运算符的歧义问题

请注意，为 SpreadsheetCell 对象编写 double 转换运算符会引入歧义问题。请考虑这一行：

```
SpreadsheetCell cell(1.23);
double d2 = cell + 3.3; // DOES NOT COMPILE IF YOU DEFINE operator double()
```

这一行现在无法编译。在你编写 operator double() 之前，它是可以工作的，那么现在问题出在哪里？问题在于，编译器不知道是应该使用 operator double() 将 cell 转换为 double 并执行 double 加法，还是使用 double 构造函数将 3.3 转换为 SpreadsheetCell 并执行 SpreadsheetCell 加法。在你编写 operator double() 之前，编译器只有一种选择：使用 double 构造函数将 3.3 转换为 SpreadsheetCell 并执行 SpreadsheetCell 加法。然而，现在编译器可以二选一。它不想替你做决定，因为你可能不喜欢，所以它干脆不做任何选择。

解决这一难题的常规 pre-C++11 方案是将相关构造函数声明为 explicit，从而阻止使用该构造函数的自动转换。然而，我们不希望该构造函数是 explicit 的，因为我们通常喜欢 double 到 SpreadsheetCells 的自动转换，如第 7 章所述。你可能会尝试通过将 double 转换运算符声明为 explicit 来解决问题，但在 pre-C++11 中这是不允许的。在 C++11 中，这是允许的，如下所示：

```
explicit operator double() const;
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCell.h

以下代码演示了其用法：

```
SpreadsheetCell cell = 6.6;    // [1]
string str = cell;            // [2]
double d1 = static_cast<double>(cell); // [3]
double d2 = static_cast<double>(cell + 3.3); // [4]
```

代码片段来自 Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

前面代码中的不同行在以下列表中有所解释：

- [1] 使用从 double 到 SpreadsheetCell 的隐式转换。由于这是在声明中，这是通过调用接受 double 的构造函数来完成的。
- [2] 使用 operator string() 转换运算符。
- [3] 使用 operator double() 转换运算符。请注意，由于此转换运算符现在声明为 explicit，因此需要强制转换。
- [4] 使用 3.3 到 SpreadsheetCell 的隐式转换，然后对两个 SpreadsheetCell 使用 operator+，最后使用必要的显式强制转换来调用 operator double()。

## 布尔表达式的转换

有时，能够在布尔表达式中使用对象很有用。例如，程序员经常在条件语句中使用指针，像这样：

```
if (ptr != nullptr) ( /* Perform some dereferencing action. */ )
```

有时他们会编写简写条件，例如：

```
if (ptr) ( /* Perform some dereferencing action. */ )
```

有时，你会看到如下代码：

```
if (ptr) ( /* Do something. */ )
```

目前，前面的任何表达式都不符合前面定义的 Pointer 智能指针类。但是，你可以向该类添加一个转换运算符，将其转换为指针类型。然后，对 nullptr 的比较，以及 if 语句中单独的对象，都会触发转换为指针类型。转换运算符通常使用的指针类型是 void*。以下是修改后的 Pointer 类：

