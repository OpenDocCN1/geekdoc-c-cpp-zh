使用委托构造函数时，务必避免构造函数递归。以下是一个示例：

```cpp
class MyClass
{
    MyClass(char c) : MyClass { 1.2 } { }
    MyClass(double d) : MyClass { 'm' } { }
};
```

第一个构造函数委托给第二个构造函数，而第二个又委托回第一个。此类代码的行为未由标准定义，具体取决于你的编译器。

## 转换构造函数与显式构造函数

SpreadsheetCell 当前的构造函数集合如下：

```cpp
export class SpreadsheetCell
{
public:
    SpreadsheetCell() = default;
    SpreadsheetCell(double initialValue);
    SpreadsheetCell(std::string_view initialValue);
    SpreadsheetCell(const SpreadsheetCell& arc);
    // 其余部分因篇幅省略
};
```

单参数的 double 和 string_view 构造函数可用于将 double 或 string_view 转换为 SpreadsheetCell。这类构造函数称为转换构造函数。编译器可以借助此类构造函数为你执行隐式转换。示例如下：

```cpp
SpreadsheetCell myCell { 4 };
myCell = 5;
myCell = "6"sv; // 一个 string_view 字面量（见第 2 章）。
```

这可能并非你始终想要的行为。你可以通过将构造函数标记为 explicit 来阻止编译器执行此类隐式转换。explicit 关键字只能出现在类定义中。示例如下：

```cpp
export class SpreadsheetCell
{
public:
    SpreadsheetCell() = default;
    SpreadsheetCell(double initialValue);
    SpreadsheetCell(std::string_view initialValue);
    explicit SpreadsheetCell(std::string_view initialValue);
    SpreadsheetCell(const SpreadsheetCell& arc);
    // 其余部分因篇幅省略
};
```

做了这一改动后，如下一行代码将无法编译：`myCell = "6"sv; // 一个 string_view 字面量（见第 2 章）。`

在 C++11 之前，转换构造函数只能有一个参数，如 SpreadsheetCell 示例所示。自 C++11 起，由于支持列表初始化，转换构造函数可以有多个参数。我们来看一个示例。假设你有如下类：

```cpp
class MyClass
{
public:
    MyClass(int) {}
    MyClass(int, int) {}
};
```

这个类有两个构造函数，自 C++11 起，两者都是转换构造函数。下面的示例展示了编译器如何利用这些转换构造函数将 `1`、`(1)` 和 `{1, 2}` 等实参自动转换为 MyClass 的实例：

```cpp
void process(const MyClass& c) {}

int main()
{
    process(1);
    process((1, 1));
    process({1, 2, });
}
```

要防止这些隐式转换，可以将两个转换构造函数都标记为 explicit：

```cpp
class MyClass
{
    public:
        explicit MyClass(int) {}
        explicit MyClass(int, int) {}
};
```

改动之后，你必须显式执行这些转换；示例如下：

```cpp
process(MyClass{1});
process(MyClass{1, 2});
```

可以向 explicit 传入一个布尔参数，使其变为条件式显式。语法如下：

```cpp
explicit(true) MyClass(int);
```

当然，直接写 explicit(true) 与 explicit 等价，但在使用类型特征的泛型模板代码中，它变得更有用。借助 explicit，可以查询给定类型的某些属性，例如某个类型是否可转换为另一个类型。这类类型特征的结果可作为参数传给 `explicit()`。类型特征允许编写高级泛型代码，第 26 章“高级模板”中会详细讨论。

> 注意 建议至少将任何可以用单个参数调用的构造函数标记为 explicit，以避免意外的隐式转换。如果确实存在隐式转换的真实用例，可以将构造函数标记为 `explicit(false)`。这样做是向类的使用者表明：这种隐式转换是被有意允许的。

## 编译器生成的构造函数小结

编译器可以为每个类自动生成默认构造函数和复制构造函数。不过，编译器自动生成哪些构造函数取决于你自行定义了哪些构造函数，具体规则如下表所示：

| 如果你定义了…… | 那么编译器会生成…… | 并且你可以创建对象…… |
|---|---|---|
| [没有构造函数] | 默认构造函数<br>复制构造函数 | 无参数：`SpreadsheetCell a;`<br>作为副本：`SpreadsheetCell b(a);` |
| 仅默认构造函数 | 复制构造函数 | 无参数：`SpreadsheetCell a;`<br>作为副本：`SpreadsheetCell b(a);` |
| 仅复制构造函数 | 不生成构造函数 | 理论上，可作为另一个对象的副本<br>（实际上，你无法创建任何对象，因为<br>没有非复制构造函数） |
| 仅单参数或多参数的非复制构造函数 | 复制构造函数 | 有参数：`SpreadsheetCell a(6);`<br>作为副本：`SpreadsheetCell b(a);` |
| 既有默认构造函数，又有单参数或多参数的非复制构造函数 | 复制构造函数 | 无参数：`SpreadsheetCell a;`<br>有参数：`SpreadsheetCell b(5);`<br>作为副本：`SpreadsheetCell c(a);` |

注意默认构造函数与复制构造函数之间的不对称性。只要你没有显式定义复制构造函数，编译器就会为你生成一个。另一方面，一旦你定义了*任何*构造函数，编译器便会停止生成默认构造函数。

如前文所述，将默认构造函数和默认复制构造函数显式定义为 default 或 delete，可以影响它们的自动生成。

> 注意 最后一种构造函数是移动构造函数，用于实现移动语义。移动语义用于在某些情况下提升性能，第 9 章将详细讨论。

## 对象销毁

当一个对象被销毁时，会发生两件事：对象的析构成员函数被调用，它所占据的内存被释放。析构函数是你执行对象清理工作的机会，例如释放动态分配的内存或关闭文件句柄。如果你不声明析构函数，编译器会为你写一个：逐成员递归销毁，并允许对象被删除。类的析构函数是一个成员函数，其名称是类名加上波浪号（~）前缀。析构函数不返回任何值，也没有任何参数。以下是一个析构函数示例，它只是向标准输出写入一些内容：

```cpp
export class SpreadsheetCell
{
    public:
    ~SpreadsheetCell(); // 析构函数。
    // 类定义的其余部分因篇幅省略
};

SpreadsheetCell::~SpreadsheetCell()
{
    println("Destructor called.");
}
```

栈上的对象在超出作用域时被销毁，也就是说，当当前函数或其他执行块结束时。换句话说，只要代码遇到结束的花括号，花括号内创建于栈上的所有对象都会被销毁。下面的程序展示了这一行为：

```cpp
int main()
{
    SpreadsheetCell myCell { 5 };
    if (myCell.getValue() == 5) {
        SpreadsheetCell anotherCell { 6 };
        // anotherCell 在此代码块结束时被销毁。
    }
    println("myCell: {}", myCell.getValue());
    // myCell 在此代码块结束时被销毁。
}
```

栈上的对象按照其声明（和构造）的相反顺序被销毁。例如，在下面的代码片段中，myCell12 先于 anotherCell12 创建，因此 anotherCell12 先于 myCell12 被销毁（注意，你可以在程序的任意位置用左花括号开始一个新的代码块）：

```cpp
{
    SpreadsheetCell myCell2 { 4 };
    SpreadsheetCell anotherCell2 { 5 }; // myCell2 先于 anotherCell2 构造
} // anotherCell2 先于 myCell2 销毁
```

这种顺序也适用于作为其他对象数据成员的对象。回忆一下，数据成员按照其在类中的声明顺序初始化。因此，遵循对象按构造相反顺序销毁的规则，数据成员对象按照其在类中声明顺序的相反顺序被销毁。

在不借助智能指针的情况下，在自由存储区上分配的对象不会被自动销毁。你必须对对象指针调用 delete，才能调用其析构函数并释放其内存。下面的程序展示了这一行为。

> 警告 不要编写像下一个示例那样不删除 cellPtr2 的程序。务必总是通过调用 delete 或 delete[] 来释放动态分配的内存，具体取决于内存是使用 new 还是 new[] 分配的。或者更好的是，如前文讨论的那样使用智能指针！

