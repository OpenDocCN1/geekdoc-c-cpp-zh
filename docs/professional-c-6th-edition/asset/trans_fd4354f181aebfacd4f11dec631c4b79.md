
C++20（及更高版本）可以为你生成这些。例如，正如拷贝构造函数可以显式默认化一样，`operator==` 和 `<=>` 也可以被默认化，在这种情况下编译器会为你编写它们，并按类定义中声明的顺序逐个比较每个数据成员来实现它们，这也称为 *成员逐项字典序比较*。

此外，如果你仅显式默认化 `operator<=>`，编译器会自动包含一个默认化的 `operator==`。因此，对于没有针对 double 显式 `operator==` 和 `<=>` 的 `SpreadsheetCell` 版本（我将在本节稍后回到此问题），你可以只需编写以下单行代码，即可为比较两个 `SpreadsheetCell` 添加对所有六个比较运算符的完整支持：

```cpp
[[nodiscard]] std::partial_ordering operator<=>(const SpreadsheetCell&) const = default;
```

此外，你可以使用 `auto` 作为 `operator<=>` 的返回类型，在这种情况下，编译器会根据数据成员的 `<=>` 运算符的返回类型推断返回类型：

```cpp
[[nodiscard]] auto operator<=>(const SpreadsheetCell&) const = default;
```

如果类的不是所有数据成员都有可访问的 `operator<=>`，那么该类的默认化 `operator==` 会被隐式删除。

如果类有不支持 `operator<=>` 的数据成员，默认化的 `operator<=>` 会回退到对这些数据成员使用 `operator<` 和 `==`。在这种情况下，返回类型推断无法工作，你需要显式指定返回类型为 `strong_ordering`、`partial_ordering` 或 `weak_ordering` 之一。如果数据成员甚至没有可访问的 `operator==` 和 `<=`，那么默认化的 `operator<=>` 会被隐式删除。

总结一下，为了让编译器能够编写默认化的 `<=>` 运算符，类的所有数据成员需要要么支持 `operator<=>`（在这种情况下返回类型可以是 `auto`），要么支持 `operator==` 和 `<=`（在这种情况下返回类型不能是 `auto`）。由于 `SpreadsheetCell` 只有一个 `double` 作为数据成员，编译器将返回类型推断为 `partial_ordering`。

在本节开头，我提到这个单个显式默认化的 `operator<=>` 适用于没有针对 double 显式 `operator==` 和 `<=>` 的 `SpreadsheetCell` 版本。如果你确实添加了这些显式 double 版本，你就是在添加一个用户声明的 `operator==(double)`。由于这个原因，编译器不再自动生成 `operator==(const SpreadsheetCell&)`，因此你需要自己显式默认化一个，如下所示：

```cpp
export class SpreadsheetCell
{
 public:
 // Omitted for brevity
 [[nodiscard]] auto operator<=>(const SpreadsheetCell&) const = default;
 [[nodiscard]] bool operator==(const SpreadsheetCell&) const = default;

 [[nodiscard]] bool operator==(double rhs) const;
 [[nodiscard]] std::partial_ordering operator<=>(double rhs) const;
 // Omitted for brevity
};
```

如果你能为你的类显式默认化 `operator<=>`，我建议这样做，而不是自己实现它。通过让编译器为你编写它，它将与新添加或修改的数据成员保持同步。如果你自己实现运算符，那么每当你添加数据成员或更改现有数据成员时，你都需要记住更新你对 operator<=> 的实现。对于 operator== 也是如此，如果编译器没有自动生成它。

只有当 operator== 和 <=> 的参数是定义这些运算符的类类型的 const 引用时，才能显式默认化它们。例如，以下代码无法工作：

```cpp
[[nodiscard]] auto operator<=>(double) const = default; // Does not work!
```

注意 要在 C++20 或更高版本中为类添加对所有六个比较运算符的支持：

- 如果默认化的 operator<=> 对你的类有效，那么只需一行代码将 operator== 作为成员函数显式默认化即可。在某些情况下，你可能还需要显式默认化 operator==。
- 否则，只需将 operator== 和 <=> 作为成员函数重载并实现即可。

不需要手动实现其他比较运算符。

## 构建稳定接口

既然你已经了解了在 C++ 中编写类的所有语法，回顾第 5 章“使用类设计”和第 6 章“设计可复用性”中的设计原则将会有所帮助。类是 C++ 中的主要抽象单元。你应该将抽象原则应用于你的类，以尽可能将接口与实现分离。具体来说，你应该将所有数据成员设为私有，并可选地提供 getter 和 setter 成员函数。SpreadsheetCell 类的实现就是这样：m_value 是私有的，而公共 set() 成员函数设置值，公共 getValue() 和 getString() 检索值。

## 使用接口类和实现类

即使采用了上述措施和最佳设计原则，C++ 语言从根本上也不友好于抽象原则。语法要求你将公共接口和私有（或受保护）数据成员及成员函数合并在一个类定义中，从而将类的一些内部实现细节暴露给其客户端。这的缺点是，如果你需要向类添加新的非公共成员函数或数据成员，那么类的所有客户端都必须重新编译。在大型项目中，这可能成为一种负担。

好消息是，你可以让接口更加简洁并隐藏所有实现细节，从而获得稳定的接口。坏消息是，这需要编写一些代码。基本原则是为你想要编写的每个类定义两个类：接口类和实现类。实现类与你不采用这种方法时会编写的类完全相同。接口类提供与实现类相同的公共成员函数，但它只有一个数据成员：指向实现类对象的指针。这被称为 pimpl 惯用法、私有实现惯用法或桥接模式。接口类的成员函数实现只是简单地调用实现类对象上的等效成员函数。其结果是，无论实现如何变化，都不会影响公共接口类。这减少了重新编译的需求。如果实现（且仅实现）发生变化，使用接口类的客户端都不需要重新编译。请注意，这种惯用法只有在单个数据成员是指向实现类的指针时才有效。如果它是按值的数据成员，当实现类的定义发生变化时，客户端就必须重新编译。

要将这种方法应用于 Spreadsheet 类，请定义以下名为 Spreadsheet 的公共接口类。重要部分已高亮。

```cpp
export module spreadsheet;

import spreadsheet_cell;
import std;

export class Spreadsheet
{
    public:
        explicit Spreadsheet(
            std::size_t width = MaxWidth, std::size_t height = MaxHeight);
        Spreadsheet(const Spreadsheet& other);
        Spreadsheet(Spreadsheet&&) noexcept;
        ~Spreadsheet();

        Spreadsheet& operator=(const Spreadsheet& rhs);
        Spreadsheet& operator=(Spreadsheet&&) noexcept;

        void setCellAt(std::size_t x, std::size_t y, const SpreadsheetCell& cell);
        SpreadsheetCell& getCellAt(std::size_t x, std::size_t y);
        const SpreadsheetCell& getCellAt(std::size_t x, std::size_t y) const;

        std::size_t getId() const;

        static constexpr std::size_t MaxHeight { 100 };
        static constexpr std::size_t MaxWidth { 100 };

        void swap(Spreadsheet& other) noexcept;

    private:
        class Impl;
        std::unique_ptr<Impl> m_impl;
};

export void swap(Spreadsheet& first, Spreadsheet& second) noexcept;
```

实现类 Impl 是一个私有嵌套类，因为除了 Spreadsheet 类之外，没有其他人需要知道这个实现类。Spreadsheet 类现在只包含一个数据成员：指向 Impl 实例的指针。公共成员函数与旧的 Spreadsheet 相同。
