

### 10.2.6 头文件

计算器使用了标准库的功能。因此，必须 `#included` 适当的头文件才能完成程序：

```cpp
#include<iostream> // I/O
#include<string>    // strings
#include<map>       // map
#include<cctype>    // isalpha(), etc.
```

所有这些头文件都在 `std` 命名空间中提供功能，因此要使用它们提供的名字，我们必须或者用 `std::` 显式限定，或者通过下面的方式把这些名字引入全局命名空间：

```cpp
using namespace std;
```

为了避免把表达式的讨论与模块化问题混为一谈，我采用了后一种做法。第 14 章和第 15 章讨论如何用命名空间把这个计算器组织成模块，以及如何把它组织成源文件。

### 10.2.7 命令行参数

程序编写并测试完成之后，我发现先启动程序、再输入表达式、最后退出这一流程很麻烦。我最常见的用法是求单个表达式的值。如果能把该表达式作为命令行参数给出，就能少敲几次键。

程序通过调用 `main()` 启动（§2.2.1、§15.4）。此时，`main()` 会收到两个参数：一个指定参数个数，习惯上称为 `argc`；另一个是参数数组，习惯上称为 `argv`。这些参数是 C 风格的字符字符串（§2.2.5、§7.3），因此 `argv` 的类型是 `char*argv[argc+1]`。程序名（即它在命令行上出现的形式）作为 `argv[0]` 传入，所以 `argc` 总是至少为 1。参数列表以零结尾；也就是说，`argv[argc]==0`。例如，对于命令

```
dc 150/1.1934
```

参数具有如下取值：

![](img/5a770be110e10d07c9c365ae98349a20_267_0.png)

由于调用 `main()` 的约定与 C 共用，因此这里使用 C 风格的数组和字符串。

思路是：从命令字符串读取的方式与从输入流读取的方式相同。从字符串读取的流毫不意外地被称为 `istringstream`（§38.2）。因此，为了对命令行上给出的表达式求值，我们只需让 `Token_stream` 从一个合适的 `istringstream` 读取：

```cpp
Token_stream ts (cin);

int main(int argc, char* argv[])
{
    switch (argc) {
    case 1:
        break;                                    // read from standard input
    case 2:
        ts.set_input(new istringstream(argv[1])); // read from argument string
        break;
    default:
        error("too many arguments");
        return 1;
    }

    table["pi"] = 3.1415926535897932385;          // insert predefined names
    table["e"] = 2.7182818284590452354;

    calculate();

    return no_of_errors;
}
```

要使用 istringstream，需包含 <sstream>。

修改 main() 让它接受多个命令行参数并不难，但这似乎没有必要，尤其是因为可以把多个表达式作为单个参数传入：

```cpp
dc "rate=1.1934;150/rate;19.75*rate;217*rate"
```

我用引号是因为在我的 UNIX 系统上 ; 是命令分隔符。其他系统在程序启动时向程序提供参数有着不同的约定。

尽管简单，argc 和 argv 仍然是小而恼人的 bug 之源。为了避免这些问题，尤其是为了让程序参数的传递更加容易，我倾向于用一个简单的函数来创建 vector<string>：

```cpp
vector<string> arguments(int argc, char* argv[])
{
    vector<string> res;
    for (int i = 0; i!=argc; ++i)
        res.push_back(argv[i]);
    return res;
}
```

更精细复杂的参数解析函数也很常见。

### 10.2.8 关于风格的一点说明

对于不熟悉关联数组的程序员来说，把标准库的 **map** 用作符号表几乎像是在作弊。其实不然。标准库和其他库本来就是供人使用的。通常，一个库在设计和实现上所倾注的心血，要多于程序员为一段只在某个程序中使用的手写代码所能投入的精力。

看看计算器的代码，尤其是第一个版本，可以看到其中并没有太多传统的 C 风格底层代码。许多传统的棘手细节都被标准库类的使用所取代，例如 ostream、string 和 map（§4.3.1、§4.2、§4.4.3、§31.4、第 36 章、第 38 章）。

注意循环、算术运算和赋值相对而言少之又少。对于不直接操作硬件、也不实现底层抽象的代码来说，本来就应该如此。

### 10.3 运算符概览

本节给出表达式的一个概览和一些示例。每个运算符后面都跟着一个或多个常用的名称以及一个使用示例。在这些表格中：

-   名字（name）是标识符（例如 sum 和 map）、运算符名（例如 operator int、operator+ 和 operator* * km），或者模板特化的名字（例如 sort<Record> 和 array<int,10>），可以是用 :: 限定的（例如 std::vector 和 vector<T>::operator()）。
-   类名（class-name）是类的名字（包括 decltype(expr)，其中 expr 表示一个类）。
-   成员（member）是成员名（包括析构函数的名字或成员模板的名字）。
-   对象（object）是产生类对象的表达式。
-   指针（pointer）是产生指针的表达式（包括 this，以及支持指针运算的该类型对象）。
-   表达式（expr）是表达式，包括字面量（例如 17、"mouse" 和 true）
-   表达式列表（expr-list）是（可能为零个的）表达式列表。
-   左值（lvalue）是表示可修改对象的表达式（§6.4.1）。
-   类型（type）只有在出现在括号中时才可以是完全一般的类型名（带 *、() 等）；在其他位置则有限制（§iso.A）。
-   lambda 声明符（lambda-declarator）是（可能为空、以逗号分隔的）参数列表，其后可选地跟 mutable 说明符，再可选地跟 noexcept 说明符，再可选地跟返回类型（§11.4）。
-   捕获列表（capture-list）是（可能为空）指定上下文依赖的列表（§11.4）。
-   语句列表（stmt-list）是（可能为零个的）语句列表（§2.2.4、第 9 章）。

表达式的语法与操作数类型无关。这里给出的含义适用于操作数为内置类型的情况（§6.2.1）。此外，你还可以为应用于用户定义类型操作数的运算符定义含义（§2.3、第 18 章）。

表格只能近似地表示语法规则。细节请参见 §iso.5 和 §iso.A。

| 运算符概览（续）（§iso.5.1） | | |
|---|---|---|
| 括号表达式 | ( expr ) | |
| Lambda | [ capture-list ] lambda-declarator { stmt-list } | §11.4 |
| 作用域解析 | class-name :: member | §16.2.3 |
| 作用域解析 | namespace-name :: member | §14.2.1 |
| 全局 | :: name | §14.2.1 |
| 成员选择 | object . member | §16.2.3 |
| 成员选择 | pointer -> member | §16.2.3 |
| 下标 | pointer [ expr ] | §7.3 |
| 函数调用 | expr ( expr-list ) | §12.2 |
| 值构造 | type { expr-list } | §11.3.2 |
| 函数式类型转换 | type ( expr-list ) | §11.5.4 |
| 后置递增 | lvalue ++ | §11.1.4 |
| 后置递减 | lvalue -- | §11.1.4 |
| 类型标识 | typeid ( type ) | §22.5 |
| 运行时类型标识 | typeid ( expr ) | §22.5 |
| 运行时检查转换 | dynamic_cast < type > ( expr ) | §22.2.1 |
| 编译时检查转换 | static_cast < type > ( expr ) | §11.5.2 |
| 不检查转换 | reinterpret_cast < type > ( expr ) | §11.5.2 |
| const 转换 | const_cast < type > ( expr ) | §11.5.2 |
| 对象大小 | sizeof expr | §6.2.8 |
| 类型大小 | sizeof( type ) | §6.2.8 |
| 参数包大小 | sizeof... name | §28.6.2 |
| 类型对齐 | alignof ( type ) | §6.2.9 |
| 前置递增 | ++ lvalue | §11.1.4 |
| 前置递减 | -- lvalue | §11.1.4 |
| 取反 | ~ expr | §11.1.2 |
| 逻辑非 | ! expr | §11.1.1 |
| 一元负号 | - expr | §2.2.2 |
| 一元正号 | + expr | §2.2.2 |
| 取地址 | & lvalue | §7.2 |
| 解引用 | * expr | §7.2 |
| 创建（分配） | new type | §11.2 |
| 创建（分配并初始化） | new type ( expr-list ) | §11.2 |
| 创建（分配并初始化） | new type { expr-list } | §11.2 |
| 创建（定位） | new ( expr-list ) type | §11.2.4 |
| 创建（定位并初始化） | new ( expr-list ) type ( expr-list ) | §11.2.4 |
| 创建（定位并初始化） | new ( expr-list ) type { expr-list } | §11.2.4 |
| 销毁（释放） | delete pointer | §11.2 |
| 销毁数组 | delete [] pointer | §11.2.2 |
| 表达式会抛出异常吗？ | noexcept ( expr ) | §13.5.1.2 |
| 强制转换（类型转换） | ( type ) expr | §11.5.3 |
| 成员选择 | object . pointer-to-member | §20.6 |
| 成员选择 | pointer -> pointer-to-member | §20.6 |

每个方框中的运算符具有相同的优先级。位于更高方框中的运算符具有更高的优先级。例如，N::x.m 表示 (N::x).m，而不是非法的 N::(x.m)。

例如，后置 ++ 的优先级高于一元 +，所以 +p++ 表示 *(p++)*，而不是 *(++p)*。

