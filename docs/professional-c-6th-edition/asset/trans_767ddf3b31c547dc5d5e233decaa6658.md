

内联关键字和模板定义。对于这两者，编译器需要知道客户端代码使用它们时的完整实现。因此，对内联函数或模板定义的任何更改都可能触发客户端代码的重新编译。

> 注意 当头文件中的类定义包含成员函数实现时，这些成员函数是隐式内联的，即使没有使用 inline 关键字标记。这对于模块接口文件中类定义的成员函数实现不成立。如果这些需要内联，则需要显式标记。

尽管从技术上讲，不再需要将接口与实现分开，但在某些情况下我仍然建议这样做。主要目标应该是拥有简洁且易于阅读的接口。函数实现可以留在接口中，只要它们不遮蔽接口并使用户更难快速了解公共接口提供的内容。例如，如果一个模块有一个相当大的公共接口，最好不要用实现来遮蔽该接口，以便用户能更好地了解所提供的内容。不过，小的 getter 和 setter 函数可以留在接口中，因为它们并不真正影响接口的可读性。

将接口与实现分开有多种方法。一种方法是将模块拆分为接口文件和实现文件，如前一节所讨论。另一种方法是在单个模块接口文件中分离接口和实现。例如，下面是在单个模块接口文件（person.cppm）中定义的 Person 类，但实现与接口分开：

```
export module person;
import std;
// Class definition
export class Person
{
public:
    Person(std::string firstName, std::string lastName);
    const std::string& getFirstName() const;
    const std::string& getLastName() const;
private:
    std::string m_firstName;
    std::string m_lastName;
};
// Implementations
Person::Person(std::string firstName, std::string lastName)
    : m_firstName{ std::move(firstName) }, m_lastName{ std::move(lastName) } { }
const std::string& Person::getFirstName() const { return m_firstName; }
const std::string& Person::getLastName() const { return m_lastName; }
```

## 可见性与可达性

如前所述，当你在不属于 person 模块的另一个源文件中导入 person 模块时，例如在 test.cpp 文件中，你不会隐式继承 person 模块接口文件中的 std 导入声明。如果没有在 test.cpp 中显式导入 std，例如 std::string 名称不可见，这意味着以下高亮代码行无法编译：

```cpp
import person;

int main()
{
    std::string str;
}
```

不过，即使不向 test.cpp 添加显式的 std 导入，以下代码行也能正常工作：

```cpp
Person person { "Kole", "Webb" };
const auto lastName { person.getLastName() };
auto length { lastName.length() };
```

为什么这能工作？在 C++ 中，实体的可见性和可达性是有区别的。通过导入 person 模块，std 的功能变得可达但不可见。可达类的成员函数会自动变得可见。这意味着你可以使用 std 的某些功能，例如使用 auto 类型推导将 getLastName() 的结果存储在变量中，并对其调用成员函数（如 length()）。

要使 test.cpp 中的 std::string 名称正确可见，需要显式导入 std 或 <string>。

## 子模块

C++ 标准本身并未提及子模块；但是，允许在模块名称中使用点号，这使得你可以按任何想要的层次结构组织模块。例如，前面给出了 DataModel 命名空间的示例：

```cpp
export module datamodel;
import std;
export namespace DataModel
{
    class Person { /* ... */ };
    class Address { /* ... */ };
    using Persons = std::vector<Person>;
}
```

Person 和 Address 类都位于 DataModel 命名空间和 datamodel 模块中。可以通过定义两个子模块：datamodel.person 和 datamodel.address 来重构。datamodel.person 子模块的模块接口文件如下：

```cpp
export module datamodel.person; // datamodel.person submodule
export namespace DataModel { class Person { /* ... */ }; }
```

以下是 datamodel.address 的模块接口文件：

```cpp
export module datamodel.address; // datamodel.address submodule
export namespace DataModel { class Address { /* ... */ }; }
```

最后，datamodel 模块定义如下。它导入并立即导出这两个子模块。

```cpp
export module datamodel; // datamodel module
export import datamodel.person; // Import and export person submodule
export import datamodel.address; // Import and export address submodule
import std;
export namespace DataModel { using Persons = std::vector<Person>; }
```

当然，子模块中类的成员函数实现也可以放入模块实现文件。例如，假设 Address 类有一个默认构造函数，它只是向标准输出打印一条语句。该实现可以放在名为 datamodel.address.cpp 的文件中：

```cpp
module datamodel.address; // datamodel.address submodule
import std;
using namespace std;
DataModel::Address::Address() { println("Address::Address()"); }
```

使用子模块组织代码的一个好处是，客户端可以一次性导入所有内容，也可以只导入想要使用的特定部分。例如，如果客户端代码需要访问 datamodel 模块中的所有内容，那么以下导入声明是最简单的：

```cpp
import datamodel;
```

另一方面，如果客户端代码只对使用 Address 类感兴趣，那么以下导入声明就足够了：

```cpp
import datamodel.address;
```

一次性导入所有内容比选择性导入所需内容更方便，尤其是对于很少更改的稳定模块。然而，通过对不太稳定的模块使用选择性导入，如果对模块进行更改，可能可以改善构建时间。例如，如果对 datamodel.address 子模块的接口进行更改，那么只有导入该子模块的文件需要重新编译。

## 模块分区

组织模块的另一种选择是将它们拆分为单独的分区。子模块和分区之间的区别在于，子模块结构对模块的用户可见，允许用户选择性地仅导入他们想要使用的子模块。另一方面，分区用于在内部结构化模块。分区不会暴露给模块的用户。在模块接口分区文件中声明的所有分区，最终都必须由主模块接口文件直接或间接导出。一个模块始终只有一个这样的主模块接口文件，即包含 export module 名称声明的接口文件。

模块分区是通过用冒号分隔模块名称和分区名称来创建的。分区名称可以是任何合法标识符。例如，前一节中的 DataModel 模块可以使用分区而不是子模块来重构。以下是 datamodel.person.cppm 模块接口分区文件中的人员分区：

```cpp
export module datamodel:person; // datamodel:person partition
export namespace DataModel { class Person { /* ... */ }; }
```

以下是地址分区，包含一个默认构造函数：

```cpp
export module datamodel:address; // datamodel:address partition
export namespace DataModel
{
    class Address
    {
    public:
        Address(); // ... ...
    };
}
```

不幸的是，将实现文件与分区结合使用时有一个注意事项：某个分区名称只能有一个文件。因此，以以下声明开头的实现文件是不合规的：

```cpp
module datamodel:address;
```

相反，你可以将地址分区的实现放在 datamodel 模块的实现文件中，如下所示：

```cpp
module datamodel; // Not datamodel:address!
import std;
using namespace std;
DataModel::Address::Address() { println("Address::Address()"); }
```

> 警告：多个文件不能具有相同的分区名称。具有相同分区名称的多个模块接口分区文件是非法的，模块接口分区中声明的实现不能放入具有相同分区名称的实现文件中。相反，只需将这些实现放入模块的模块实现文件中即可。

编写按分区结构化的模块时需要记住的重要一点是，每个模块接口分区最终都必须由主模块接口文件直接或间接导出。要导入一个分区，只需指定带冒号前缀的分区名称，例如 import :person。说 import datamodel:person 之类的话是非法的。请记住，分区不会暴露给模块的用户；分区仅在内部结构化模块。因此，用户不能导入特定分区；他们必须导入整个模块。分区只能在模块内部导入，因此在冒号之前指定模块名称是多余的（也是非法的）。以下是 datamodel 模块的主模块接口文件：

```cpp
export module datamodel; // datamodel module (primary module interface file)
export import :person; // Import and export person partition
export import :address; // Import and export address partition
import std;
export namespace DataModel { using Persons = std::vector<Person>; }
```

这种按分区结构化的 datamodel 模块可以如下使用：

```cpp
import datamodel;
int main() { DataModel::Address a; }
```

