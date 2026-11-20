
## LISTING 3.2 Rectangle.cpp 的完整文本

```cpp
#include <iostream>

int main()
{
    // set up width and length
    unsigned short width = 26, length;
    length = 40;

    // create an unsigned short initialized with the
    // result of multiplying width by length
    unsigned short area = width * length;

    std::cout << "Width: " << width << "\n";
    std::cout << "Length: " << length << "\n";
    std::cout << "Area: " << area << "\n";
    return 0;
}
```

运行该程序时会产生以下输出：

```
Width: 26
Length: 40
Area: 1040
```

与你迄今编写的其他程序一样，Rectangle 使用 #include 指令将标准 iostream 库引入程序。这使得可以使用 std::cout 显示信息。

在程序的 main() 块中，第 6 行创建了变量 width 和 length，并将 width 的初始值设为 26。第 7 行，使用 = 赋值运算符将 length 变量的值设为 40。

第 11 行定义了一个名为 area 的整数。该变量使用变量 width 的值乘以变量 length 的值进行初始化。乘法运算符 * 将一个数乘以另一个数。

第 13-15 行显示所有三个变量的值。

## 使用类型定义

当 C++ 程序包含大量变量时，为每个变量反复编写 unsigned short int 会很繁琐。可以使用关键字 typedef（即类型定义）为现有类型创建快捷方式。

typedef 需要后跟现有类型及其新名称。示例如下：

```
typedef unsigned short USHORT;
```

该语句创建了一个名为 USHORT 的类型定义，可在程序中的任何地方用于替代 unsigned short。清单 3.3 中的 NewRectangle 程序是使用此类型定义的 Rectangle 重写版。

## LISTING 3.3 NewRectangle.cpp 的完整文本

```cpp
#include <iostream>

int main()
{
    // create a type definition
    typedef unsigned short USHORT;

    // set up width and length
    USHORT width = 26;
    USHORT length = 40;

    // create an unsigned short initialized with the
    // result of multiplying width by length
    USHORT area = width * length;

    std::cout << "Width: " << width << "\n";
    std::cout << "Length: " << length << "\n";
    std::cout << "Area: " << area << "\n";
    return 0;
}
```

该程序的输出与 Rectangle 相同：width（26）、length（40）和 area（1040）的值。

第 6 行创建了 USHORT typedef 作为 unsigned short 的快捷方式。类型定义会在使用快捷方式 USHORT 的任何地方替换底层定义 unsigned short。

在第 8 小时“创建基本类”中，你将学习如何在 C++ 中创建新类型。这与创建类型定义不同。

### 注意

某些编译器会警告，在 NewRectangle 程序中可能会出现“转换可能会丢失有效数字”。这是因为第 14 行两个 USHORT 的乘积可能大于 unsigned short 整数所能容纳的值。对于此程序，您可以安全地忽略该警告。

## 常量

常量与变量一样，是存储值的内存位置。与变量不同，常量的值永远不会更改。创建常量时必须对其进行初始化。C++ 有两种常量：字面常量和符号常量。

字面常量是直接在程序中需要的位置键入的值。例如，请考虑以下语句：

```
long width = 19;
```

该语句将整数变量 width 赋值为 19。语句中的 19 是字面常量。不能给 19 赋值，其值也不能更改。

存储在 bool 变量中的值 true 和 false 也是字面常量。

符号常量是由名称表示的常量，就像变量一样。const 关键字位于类型、名称和初始化之前。以下语句设置杀死僵尸的点数奖励：

```
const int KILL_BONUS = 5000;
```

每当消灭一个僵尸时，玩家得分可以增加奖励：

```
playerScore = playerScore + KILL_BONUS;
```

如果后来决定将奖励增加到 10,000 点，可以更改常量 KILL_BONUS，更改将反映到整个程序中。如果改用字面常量 5000，则更难找到所有使用它的位置并更改值。使用常量可以减少出错的可能性。

命名良好的符号常量也能使程序更易理解。程序员通常将常量全部大写，以便与变量区分开来。C++ 并不强制要求这样做，但常量在出现的任何语句中大小写必须保持一致，因为该语言区分大小写。

## 定义常量

定义常量的另一种方法可以追溯到早期版本的 C 语言（即 C++ 的预处理器）。预处理器指令 #define 可以通过指定常量的名称和值（用空格分隔）来创建常量：

```
#define KILLBONUS 5000
```

该常量没有 int 或 char 之类的类型。#define 指令启用简单的文本替换，将代码中每个 KILLBONUS 实例替换为 5000。编译器只看到最终结果。

由于这些常量没有类型，编译器无法确保常量具有适当的值。由于这些定义的常量无法进行类型检查，因此最好使用标准常量，避免仅为了设置常量而使用指令。

## 枚举常量

枚举常量使用单个语句创建一组常量。它们使用关键字 enum 定义，后跟一系列用逗号分隔的名称，并用大括号括起来，如以下示例所示：

```
enum COLOR { RED, BLUE, GREEN, WHITE, BLACK };
```

该语句创建了一个名为 COLOR 的枚举常量集，包含五个名为 RED、BLUE、GREEN、WHITE 和 BLACK 的值。这组常量称为枚举。

内部，枚举常量保存整数值。值从集合中的第一个值 0 开始，每次加 1 递增。因此 RED 等于 0，BLUE 等于 1，GREEN 等于 2，WHITE 等于 3，BLACK 等于 4。所有值均为整数。

常量也可以使用 = 赋值运算符指定其值：

```
enum Color { RED=100, BLUE, GREEN=500, WHITE, BLACK=700 };
```

该语句将 RED 设置为 100，GREEN 设置为 500，BLACK 设置为 700。集合中未赋值的成员将比前一个成员大 1，因此 BLUE 等于 101，WHITE 等于 501。

此技术的优点是，您可以使用 BLACK 或 WHITE 之类的符号名称，而不是 1 或 700 之类可能无意义的数字。

清单 3.4 中的 Compass 程序为八个罗盘方向使用枚举常量，并将其中一个值存储在名为 heading 的变量中。

## LISTING 3.4 Compass.cpp 的完整文本

```cpp
#include <iostream>

int main()
{
    // set up enumeration
    enum Direction { North, Northeast, East, Southeast, South,
    Southwest, West, Northwest };

    // create a variable to hold it
    Direction heading;
    // initialize that variable
    heading = Southeast;

    std::cout << "Moving " << heading << std::endl;
    return 0;
}
```

您可能想知道，当第 14 行将 heading 变量的值发送到输出流时，会显示什么。

编译并运行程序以生成以下输出：

Moving 3

第 6-7 行定义了枚举。创建了一个变量来保存这八个枚举常量之一，并将其设置为 Southeast 的值。

显示时，将显示该常量的整数值，而不是其名称。

Compass 程序在第 14 行末尾有一个不寻常的地方：对对象 std::endl 的引用。与 std::cout 一样，这是 C++ 标准库的一部分。它显示换行符，就像使用 "\n" 字符一样。

## 自动类型变量

如您所学，C++ 中的变量必须具有指示其持有信息类型的类型，例如 long 用于长整数，bool 用于布尔值。作为程序员，您在创建变量时确定类型：

```
int seconds = 86400;
```

C++ 中的 auto 关键字允许根据最初分配给变量的值推断类型。编译器会找出合适的数据类型。

以下是一些示例：

```
auto index = 3;
auto multiple = 2.5f;
auto rate = 500 / 3.0;
```

这些语句创建了一个保存 int 值的 index 变量、一个保存 float 的 multiple 变量和一个保存 double 的 rate 变量。初始化时分配给变量的字面量决定了类型。

在 rate 语句中，表达式 500 / 3.0 会产生一个 double，因为其中一个操作数是 double 值。（您将在第 4 小时“使用表达式、语句和运算符”中了解更多有关表达式的内容。）
