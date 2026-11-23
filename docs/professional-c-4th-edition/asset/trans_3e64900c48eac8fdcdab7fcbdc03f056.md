

`set()` 方法的实现保持不变。当你编写代码调用 `set()` 时，编译器根据你传递的参数来确定调用哪个实例：如果你传递一个 `string_view`，编译器会调用 `string` 实例；如果你传递一个 `double`，编译器会调用 `double` 实例。这称为重载决议。

你可能会想对 `getValue()` 和 `getString()` 也做同样的事：将它们各自重命名为 `get()`。然而，这行不通。C++ 不允许仅根据方法的返回类型来重载方法名，因为在许多情况下，编译器无法确定调用哪个方法实例。例如，如果方法的返回值没有被任何地方捕获，编译器就无法判断你试图调用哪个方法实例。

## 基于 const 的重载

你可以基于 `const` 来重载方法。也就是说，你可以编写两个同名且参数相同的方法，其中一个声明为 `const`，另一个不声明。如果你有一个 `const` 对象，编译器会调用 `const` 方法；如果你有一个非 `const` 对象，编译器会调用非 `const` 方法。

通常，`const` 版本和非 `const` 版本的实现是相同的。为了防止代码重复，你可以使用 Scott Meyers 的 `const_cast()` 模式。例如，`Spreadsheet` 类有一个名为 `getCellAt()` 的方法，返回指向 `SpreadsheetCell` 的非 const 引用。你可以按如下方式添加一个返回指向 `SpreadsheetCell` 的 const 引用的 `const` 重载：

```
class Spreadsheet
{
public:
    SpreadsheetCell& getCellAt(size_t x, size_t y);
    const SpreadsheetCell& getCellAt(size_t x, size_t y) const;
    // Code omitted for brevity.
};
```

Scott Meyers 的 `const_cast()` 模式建议你像往常一样实现 `const` 版本，并通过适当的类型转换将调用转发给 `const` 版本来实现非 `const` 版本。基本上，你使用 `std::as_const()`（定义在 `<utility>` 中）将 `*this` 转换为 `const Spreadsheet`，调用 `getCellAt()` 的 `const` 版本，然后使用 `const_cast()` 从结果中移除 `const`：

```
const SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y) const
{
    verifyCoordinate(x, y);
    return mCells[x][y];
}

SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    return const_cast<SpreadsheetCell&>(std::as_const(*this).getCellAt(x, y));
}
```

`std::as_const()` 函数自 C++17 起可用。如果你的编译器尚不支持它，可以改用以下 `static_cast()`：

```
return const_cast<SpreadsheetCell&>(
static_cast<const Spreadsheet&>(*this).getCellAt(x, y));
```

有了这两个 getCellAt() 重载，你现在可以在 const 和非 const Spreadsheet 对象上调用 getCellAt()：

```
Spreadsheet sheet1(5, 6);
SpreadsheetCell& cell1 = sheet1.getCellAt(1, 1);

const Spreadsheet sheet2(5, 6);
const SpreadsheetCell& cell2 = sheet2.getCellAt(1, 1);
```

在这种情况下，getCellAt() 的 const 版本并没有做太多工作，因此使用 const_cast 模式并不能带来太多好处。然而，假设 getCellAt() 的 const 版本做了更多工作，那么将非 const 转发到 const 版本就可以避免重复该代码。

## 显式删除重载

重载方法可以被显式删除，这使你能够禁止使用特定参数调用方法。例如，假设你有以下类：

```
class MyClass
{
public:
void foo(int i);
};
```

foo() 方法可以按如下方式调用：

```
MyClass c;
c.foo(123);
c.foo(1.23);
```

对于第三行，编译器将 double 值（1.23）转换为整数值（1），然后调用 foo(int i)。编译器可能会给你一个警告，但它会执行此隐式转换。你可以通过显式删除 foo() 的 double 实例来阻止编译器执行此转换：

```
class MyClass
{
public:
void foo(int i);
void foo(double d) = delete;
};
```

做出此更改后，尝试使用 double 调用 foo() 会被编译器标记为错误，而不是由编译器执行转换为整数的操作。

## 内联方法

C++ 让你能够建议，对方法（或函数）的调用不应在生成的代码中实际实现为对单独代码块的调用。相反，编译器应将方法的主体直接插入到调用方法的代码中。此过程称为内联，希望获得此行为的方法称为内联方法。内联比使用 #define 宏更安全。

你可以通过在方法定义中将 inline 关键字放在方法名前面来指定内联方法。例如，你可能希望将 SpreadsheetCell 类的访问器方法设为内联，在这种情况下，你会这样定义它们：

```
inline double SpreadsheetCell::getValue() const
{
    mNumAccesses++;
    return mValue;
}
```

```
inline std::string SpreadsheetCell::getString() const
{
    mNumAccesses++;
    return doubleToString(mValue);
}
```

这会向编译器提供提示，用实际的方法主体替换对 getValue() 和 getString() 的调用，而不是生成代码来进行函数调用。请注意，inline 关键字只是对编译器的一个提示。如果编译器认为这样做会影响性能，它可以忽略该提示。

有一个注意事项：内联方法（和函数）的定义必须在调用它们的每个源文件中都可用。仔细想想这很合理：如果编译器看不到方法定义，它如何替换方法的主体？因此，如果你编写内联方法，应该将定义连同它们的原型一起放在头文件中。

> NOTE 高级 C++ 编译器不要求你将内联方法的定义放在头文件中。例如，Microsoft Visual C++ 支持链接时代码生成（LTCG），它会自动内联小函数主体，即使它们未声明为内联，也即使它们未定义在头文件中。GCC 和 Clang 具有类似功能。当你使用这样的编译器时，请充分利用它，不要将定义放在头文件中。这样，你的接口文件将保持整洁，没有任何可见的实现细节。

C++ 提供了一种声明内联方法的替代语法，完全不使用 inline 关键字。相反，你将方法定义直接放在类定义中。以下是使用此语法的 SpreadsheetCell 类定义：

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    double getValue() const { mNumAccesses++; return mValue; }

    std::string getString() const
    {
    mNumAccesses++;
    return doubleToString(mValue);
    }
    // Omitted for brevity
};
```

> NOTE 如果你在调试器中对内联函数调用进行单步调试，一些高级 C++ 调试器会跳转到内联函数的实际源代码，让你产生一种函数调用的错觉，而实际上代码是内联的。

许多 C++ 程序员发现了内联方法语法并使用它，却不了解将方法标记为内联的后果。将方法或函数标记为内联仅向编译器提供一个提示。编译器只会内联最简单的方法和函数。如果你定义了一个编译器不想内联的内联方法，它会静默地忽略该提示。现代编译器在决定是否内联方法或函数之前，会考虑代码膨胀等指标，并且不会内联任何不划算的内容。

## 默认参数

与 C++ 中方法重载类似的一个特性是默认参数。你可以在原型中为函数和方法参数指定默认值。如果用户指定了这些参数，则忽略默认值。如果用户省略了这些参数，则使用默认值。不过有一个限制：你只能为从最右侧参数开始的连续参数列表提供默认值。否则，编译器将无法将缺失的参数与默认参数匹配。默认参数可用于函数、方法和构造函数。例如，你可以为 Spreadsheet 构造函数中的宽度和高度分配默认值：

```
class Spreadsheet
{
public:
	Spreadsheet(size_t width = 100, size_t height = 100);
	// Omitted for brevity
};
```

Spreadsheet 构造函数的实现保持不变。请注意，你只在方法声明中指定默认参数，而不是在定义中。

现在你可以用零个、一个或两个参数调用 Spreadsheet 构造函数，尽管只有一个非拷贝构造函数：

```
Spreadsheet s1;
Spreadsheet s2(5);
Spreadsheet s3(3, 6);
```

所有参数都有默认值的构造函数可以充当默认构造函数。也就是说，你可以在不指定任何参数的情况下构造该类的对象。如果你尝试同时声明一个默认构造函数和一个所有参数都有默认值的多参数构造函数，编译器会报错，因为如果你不指定任何参数，它将不知道调用哪个构造函数。

