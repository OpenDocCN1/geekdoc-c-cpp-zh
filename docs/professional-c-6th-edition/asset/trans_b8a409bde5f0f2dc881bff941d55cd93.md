

```
static double stringToDouble(std::string_view value);
double m_value;
};
```

在真正的电子表格应用程序中，单元格可以存储不同的内容。一个单元格可以存储 `double`，但也可能存储一段文本。还可能需要其他类型的单元格，例如公式单元格或日期单元格。你该如何支持这一点？

## 设计多态电子表格单元格

`SpreadsheetCell` 类急需进行层次结构重构。一种合理的方法是将 `SpreadsheetCell` 的范围缩小到仅涵盖字符串，在此过程中或许将其重命名为 `StringSpreadsheetCell`。为了处理双精度浮点数，第二个类 `DoubleSpreadsheetCell` 将继承自 `StringSpreadsheetCell` 并提供特定于其自身格式的功能。图 10.7 说明了这种设计。这种方法模拟了为了复用而进行的继承，因为 `DoubleSpreadsheetCell` 仅为了利用 `StringSpreadsheetCell` 的某些内置功能而从中派生。

![](img/1e3dba313b3eae12647163eeefc3f762_432_0.png)

如果你实现图 10.7 所示的设计，可能会发现派生类会覆盖基类的大部分，如果不是全部的话，功能。因为在几乎所有情况下，`doubles` 与 `strings` 的处理方式不同，这种关系可能不如最初理解的那样。然而，包含 `strings` 的单元格与包含 `doubles` 的单元格之间显然存在一种关系。与其使用图 10.7 中的模型（该模型暗示某种 `doubles` 是 `StringSpreadsheetCell` 的一种），不如采用更好的设计，使这些类在更好的父类 `SpreadsheetCell` 下成为对等类。图 10.8 展示了这种设计。

![](img/1e3dba313b3eae12647163eeefc3f762_432_1.png)

图 10.8 中的设计展示了针对 `SpreadsheetCell` 层次结构的多态方法。因为 `DoubleSpreadsheetCell` 和 `StringSpreadsheetCell` 都继承自共同的父类 `SpreadsheetCell`，所以在其他代码看来，它们是可互换的。从实际角度来看，这意味着以下几点：

- 两个派生类都支持基类定义的相同接口（成员函数集）。
- 使用 `SpreadsheetCell` 对象的代码可以调用接口中的任何成员函数，而无需知道单元格是 `DoubleSpreadsheetCell` 还是 `StringSpreadsheetCell`。
- 通过 `virtual` 成员函数的神奇之处，接口中每个成员函数的适当实例会根据对象的类进行调用。
- 其他数据结构（例如第 9 章中描述的 `Spreadsheet` 类）可以通过引用基类型来包含多类型单元格的集合。

## `SpreadsheetCell` 基类

由于所有电子表格单元格都从 `SpreadsheetCell` 基类派生，因此最好先编写该类。在设计基类时，需要考虑派生类之间的关系。根据这些信息，可以推导出将放入父类中的共性。例如，字符串单元格和双精度浮点数单元格的相似之处在于它们都包含单个数据。因为数据来自用户并将显示回用户，所以值被设置为字符串并作为字符串检索。这些行为将构成基类的共享功能。

### 初步尝试

`SpreadsheetCell` 基类负责定义所有 `SpreadsheetCell` 派生类将支持的行为。在此示例中，所有单元格都需要能够将其值设置为字符串。所有单元格还需要能够以字符串形式返回其当前值。基类定义声明了这些成员函数，以及一个显式默认的虚析构函数，但请注意它没有数据成员。该定义位于 spreadsheet_cell 模块中。

```
export module spreadsheet_cell;
import std;

export class SpreadsheetCell
{
public:
    virtual ~SpreadsheetCell() = default;
    virtual void set(std::string_view value);
    virtual std::string getString() const;
};
```

当你开始为这个类编写 .cpp 文件时，很快就会遇到一个问题。考虑到电子表格单元格的基类既不包含 double 数据成员也不包含 string 数据成员，你该如何实现它？更一般地说，如何编写一个基类，它声明派生类支持的行为，但不实际定义这些行为的实现？

一种可能的方法是为这些行为实现“什么都不做”的功能。例如，在 `SpreadsheetCell` 基类上调用 set() 成员函数将没有任何效果，因为基类没有可设置的内容。然而，这种方法仍然不太合适。理想情况下，不应该存在基类的实例对象。调用 set() 应该始终有效，因为它应该始终在 `DoubleSpreadsheetCell` 或 `StringSpreadsheetCell` 上调用。一个好的解决方案会强制执行此约束。

### 纯虚成员函数和抽象基类

纯虚成员函数是在类定义中被显式声明为未定义的成员函数。通过将成员函数设为纯虚函数，你是在告诉编译器当前类中不存在该成员函数的定义。包含至少一个纯虚成员函数的类被称为抽象类，因为其他代码无法实例化它。编译器强制执行这一事实：如果一个类包含一个或多个纯虚成员函数，则它永远不能用于构造该类型的对象。

指定纯虚成员函数有一种特殊语法。成员函数声明后跟 =0。不需要编写实现。

```
export class SpreadsheetCell
{
    public:
        virtual ~SpreadsheetCell() = default;
        virtual void set(std::string_view value) = 0;
        virtual std::string getString() const = 0;
};
```

既然基类是抽象类，就无法创建 `SpreadsheetCell` 对象。以下代码无法编译，并返回诸如“SpreadsheetCell”: cannot instantiate abstract class”之类的错误：

```
SpreadsheetCell cell; // Error! Attempts creating abstract class instance.
```

但是，一旦实现了 `StringSpreadsheetCell` 类，以下代码就可以正常编译，因为它实例化了抽象基类的派生类：

```
unique_ptr<SpreadsheetCell> { new StringSpreadsheetCell {} };
```

> **注意** 抽象类提供了一种方法，防止其他代码直接实例化该类的对象，而必须实例化其派生类之一。

请注意，`SpreadsheetCell` 类没有任何内容需要实现。所有成员函数都是纯虚函数，析构函数是显式默认的。

### 各个派生类

编写 `StringSpreadsheetCell` 和 `DoubleSpreadsheetCell` 类只是实现父类中定义的功能的问题。因为你希望客户端能够实例化并使用字符串单元格和双精度浮点数单元格，所以这些单元格不能是抽象的——它们必须实现从父类继承的所有纯虚成员函数。如果派生类没有实现基类中的所有纯虚成员函数，那么该派生类也是抽象的，客户端将无法实例化该派生类的对象。

### StringSpreadsheetCell 类定义

`StringSpreadsheetCell` 类在其名为 string_spreadsheet_cell 的模块中定义。编写 `StringSpreadsheetCell` 类定义的第一步是继承自 `SpreadsheetCell`。为此，需要导入 spreadsheet_cell 模块。

接下来，重写继承的纯虚成员函数，这次不再将其设为零。

最后，字符串单元格添加了一个名为 m_value 的私有数据成员，用于存储实际的单元格数据。该数据成员是一个 std::optional，在第 1 章“C++ 和标准库速成”中介绍。通过使用 optional，可以区分单元格的值是从未设置过还是已设置为空字符串。

