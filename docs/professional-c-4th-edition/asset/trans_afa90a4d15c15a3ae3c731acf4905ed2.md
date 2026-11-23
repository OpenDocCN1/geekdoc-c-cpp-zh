

## 为多态性而继承

现在你已经了解派生类与其父类之间的关系，可以在继承最强大的场景——多态性中使用它。第 5 章讨论了多态性如何允许你互换使用具有共同父类的对象，并使用对象代替其父类。

### 电子表格的回归

第 8 章和第 9 章使用电子表格程序作为适合面向对象设计的应用程序示例。SpreadsheetCell 表示单个数据元素。到目前为止，该元素始终存储一个 double 值。以下是 SpreadsheetCell 的简化类定义。请注意，单元格可以设置为 double 或 string，但始终存储为 double。然而，在本示例中，单元格的当前值始终作为 string 返回。

```cpp
class SpreadsheetCell
{
    public:
        virtual void set(double inDouble);
        virtual void set(std::string_view inString);
        virtual std::string getString() const;
    private:
        static std::string doubleToString(double inValue);
        static double stringToDouble(std::string_view inString);
        double mValue;
};
```

在真实的电子表格应用程序中，单元格可以存储不同的内容。单元格可以存储 double，也可能同样存储一段文本。还可能需要其他类型的单元格，例如公式单元格或日期单元格。你该如何支持这一点？

### 设计多态电子表格单元格

SpreadsheetCell 类亟需进行层次结构重构。一种合理的方法是将 SpreadsheetCell 的范围缩小到仅涵盖字符串，在此过程中可能将其重命名为 StringSpreadsheetCell。为了处理 double，第二个类 DoubleSpreadsheetCell 将从 StringSpreadsheetCell 继承，并提供特定于其自身格式的功能。图 10-6 说明了这种设计。这种方法模拟了用于重用的继承，因为 DoubleSpreadsheetCell 仅从 StringSpreadsheetCell 派生以利用其一些内置功能。

![](img/824a9160aaa61f71870f6e44ff1591b0_337_0.png)

如果实现图 10-6 所示的设计，你可能会发现派生类将覆盖基类的大部分，如果不是全部，功能。因为在几乎所有类中，double 与 string 处理方式不同，这种关系可能不如最初理解的那样。然而，包含字符串的单元格和包含 double 的单元格之间显然存在关系。与其使用图 10-6 中的模型（该模型暗示 DoubleSpreadsheetCell 以某种方式“是一种” StringSpreadsheetCell），不如采用更好的设计，使这些类成为具有共同父类 `SpreadsheetCell` 的对等类。这种设计如图 10-7 所示。

![](img/824a9160aaa61f71870f6e44ff1591b0_338_0.png)

图 10-7 中的设计展示了 `SpreadsheetCell` 层次结构的多态方法。因为 `DoubleSpreadsheetCell` 和 `StringSpreadsheetCell` 都从共同父类 `SpreadsheetCell` 继承，所以在其他代码看来它们是可互换的。从实际角度来看，这意味着以下几点：

- 两个派生类都支持基类定义的相同接口（方法集）。
- 使用 `SpreadsheetCell` 对象的代码可以调用接口中的任何方法，而无需知道单元格是 `DoubleSpreadsheetCell` 还是 `StringSpreadsheetCell`。
- 通过虚方法的神奇之处，根据对象的类调用接口中每个方法的适当实例。
- 其他数据结构，例如第 9 章中描述的 `Spreadsheet` 类，可以通过引用父类型来包含多类型单元格的集合。

### SpreadsheetCell 基类

因为所有电子表格单元格都从 `SpreadsheetCell` 基类派生，所以最好先编写该类。在设计基类时，你需要考虑派生类之间如何相互关联。根据这些信息，你可以推导出将放入父类中的共同点。例如，`string` 单元格和 `double` 单元格相似之处在于它们都包含单个数据。因为数据来自用户并将显示回用户，所以值设置为 `string` 并作为 `string` 检索。这些行为将构成基类的共享功能。

### 第一次尝试

`SpreadsheetCell` 基类负责定义所有 `SpreadsheetCell` 派生类将支持的行为。在此示例中，所有单元格都需要能够将其值设置为字符串。所有单元格还需要能够将其当前值作为 `string` 返回。基类定义声明了这些方法，以及一个显式默认的虚析构函数，但请注意它没有数据成员：

```cpp
class SpreadsheetCell
{
    public:
    virtual ~SpreadsheetCell() = default;
    virtual void set(std::string_view inString);
    virtual std::string getString() const;
};
```

当你开始为这个类编写 .cpp 文件时，你很快就会遇到一个问题。考虑到电子表格单元格的基类既不包含 double 也不包含 string 数据成员，你该如何实现它？更一般地说，如何编写一个父类，它声明派生类支持的行为，但不实际定义这些行为的实现？

一种可能的方法是为这些行为实现“什么都不做”的功能。例如，在 SpreadsheetCell 基类上调用 set() 方法将没有效果，因为基类没有可设置的内容。然而，这种方法仍然感觉不对。理想情况下，不应该存在基类的实例对象。调用 set() 应该始终有效，因为它应该始终在 DoubleSpreadsheetCell 或 StringSpreadsheetCell 上调用。一个好的解决方案强制执行此约束。

### 纯虚方法和抽象基类

纯虚方法是在类定义中明确未定义的方法。通过将方法设为纯虚，你告诉编译器当前类中不存在该方法的定义。包含至少一个纯虚方法的类被称为抽象类，因为其他代码无法实例化它。编译器强制执行：如果类包含一个或多个纯虚方法，则永远不能用于构造该类型的对象。

指定纯虚方法有一种特殊语法。方法声明后跟 =0。不需要编写实现。

```cpp
class SpreadsheetCell
{
public:
virtual ~SpreadsheetCell() = default;
virtual void set(std::string_view inString) = 0;
virtual std::string getString() const = 0;
};
```

现在基类是抽象类，无法创建 SpreadsheetCell 对象。以下代码无法编译，并返回诸如“error C2259: ‘SpreadsheetCell’: cannot instantiate abstract class”之类的错误：

```
SpreadsheetCell cell; // Error! Attempts creating abstract class instance
```

但是，一旦实现了 StringSpreadsheetCell 类，以下代码就可以正常编译，因为它实例化了抽象基类的派生类：

```
std::unique_ptr<SpreadsheetCell> cell(new StringSpreadsheetCell());
```

> 注意 抽象类提供了一种防止其他代码直接实例化对象（而不是其派生类之一）的方法。

请注意，不需要 SpreadsheetCell.cpp 源文件，因为没有任何内容需要实现。大多数方法都是纯虚方法，析构函数在类定义中显式默认。

### 各个派生类

编写 StringSpreadsheetCell 和 DoubleSpreadsheetCell 类只是实现父类中定义的功能的问题。因为你希望客户端能够实例化并使用字符串单元格和 double 单元格，所以单元格不能是抽象的——它们必须实现从父类继承的所有纯虚方法。如果派生类没有实现基类中的所有纯虚方法，那么该派生类也是抽象的，客户端将无法实例化该派生类的对象。

### StringSpreadsheetCell 类定义

编写 StringSpreadsheetCell 类定义的第一步是从 SpreadsheetCell 继承。

接下来，重写继承的纯虚方法，这次不将其设置为零。

最后，字符串单元格添加了一个私有数据成员 mValue，用于存储实际单元格数据。该数据成员是一个 std::optional，自 C++17 起在 <optional> 头文件中定义。optional 类型是一个类模板，因此你需要在尖括号之间指定实际需要的类型，例如 optional<string>。类模板在第 12 章中详细讨论。通过使用 optional，可以区分单元格是否已设置值。optional 类型在第 20 章中详细讨论，但其基本用法相当简单，如下一节所示。

```cpp
class StringSpreadsheetCell : public SpreadsheetCell
{
public:
    virtual void set(std::string_view inString) override;
    virtual std::string getString() const override;

private:
    std::optional<std::string> mValue;
};
```

### StringSpreadsheetCell 实现

StringSpreadsheetCell 的源文件包含方法的实现。set() 方法很简单，因为内部表示已经是字符串。getString() 方法需要考虑到 mValue 是 optional 类型，并且可能没有值。当 mValue 没有值时，getString() 应该返回空字符串。使用 std::optional 的 value_or() 方法可以轻松实现这一点。通过使用 mValue.value_or("")，如果 mValue 包含实际值，则返回实际值，否则返回空字符串。

```cpp
void StringSpreadsheetCell::set(std::string_view inString)
{
    mValue = inString;
}
```

