

s.substr(pos, len)

参数：
两个无符号整数，pos 和 len，分别表示位置和长度。pos 的值必须小于 s.length()。

函数返回值：
一个临时字符串对象，保存从 s 的位置 pos 开始的最多 len 个字符的子串。如果 len 过大，则表示“直到字符串 s 的末尾”。

注意：
字符串中字符的位置从 0 开始编号。

### C.10 头文件 sstream

此头文件提供了从 iostream 派生的各种类，使用户能够对字符串而非文件应用类似流的操作。在本文中，我们仅使用 ostringstream 类，它使我们能够将数值类型转换为格式化的字符串值。我们可以将插入运算符 (<<) 应用于 ostringstream 对象以向其中追加值，然后使用 str 成员函数以字符串形式读回其内容。在以下内容中，oss 是一个 ostringstream 对象。

- ostringstream()
  - 参数：无
  - 返回值：一个空的 ostringstream 对象

- ostringstream(arg)
  - 参数：一个字符串
  - 返回值：一个用参数字符串初始化的 ostringstream 对象
  - 左参数：一个 ostringstream 对象
  - 右参数：一个可以转换为字符串的表达式，包括输出操纵符。

- oss.str()
  - 参数：无
  - 返回值：一个包含已追加到 oss 的所有内容的字符串

- oss.str(arg)
  - 参数：一个字符串
  - 效果：将参数的值赋给 oss。使用空字符串作为参数实际上将 ostringstream 对象的内容设置为空。

## 附录 D 在非标准版本的 C++ 中使用本书

### D.1 标准头文件和命名空间

历史上，C 和 C++ 的标准头文件文件名均以 .h 结尾（意为“头文件”）。某些头文件——例如 iostream.h、iomanip.h 和 fstream.h——专门与 C++ 相关。其他头文件，如 math.h、stddef.h、stdlib.h 和 string.h，是从 C 标准库继承而来的，可供 C 和 C++ 程序使用。当你在程序开头附近使用诸如下面的 #include 指令时：

```
#include <math.h>
```

靠近程序开头处，math.h 中声明的所有标识符都以全局作用域引入你的程序（如第 8 章所述）。随着 ISO/ANSI 标准 C++ 中命名空间机制的出现（参见第 2 章和更详细的第 8 章），所有标准头文件都已修改，使得标识符在名为 std 的命名空间中声明。在标准 C++ 中，当你 #include 一个标准头文件时，其中的标识符不会自动放入全局作用域。

为了与仍然需要原始文件（如 iostream.h、math.h 等）的旧版 C++ 保持兼容，新的标准头文件重命名如下：与 C++ 相关的头文件移除了 .h，而来自 C 库的头文件移除了 .h 并在开头插入字母 c。下面列出了一些最常用头文件的旧名称和新名称。

| 旧名称 | 新名称 |
|----------|----------|
| iostream.h | iostream |
| iomanip.h | iomanip |
| fstream.h | fstream |
| assert.h | cassert |
| ctype.h | cctype |
| float.h | cfloat |
| limits.h | climits |
| math.h | cmath |
| stddef.h | cstddef |
| stdlib.h | cstdlib |
| string.h | cstring |

注意：上述列表中的最后一项指的是 C 语言中的字符串概念，与 C++ 标准库中定义的 string 类型无关。

如果你使用的非标准编译器不识别新的头文件名或命名空间，请在书中遇到时，直接用旧的头文件名替换新的头文件名。例如，在我们写下的地方：

```
#include <iostream>
using namespace std;
```

你会写：

```
#include <iostream.h>
```

### D.2 fixed 和 showpoint 操纵符

第 3 章介绍了用于格式化输出的五个操纵符：endl、setw、fixed、showpoint 和 setprecision。如果你使用带有 iostream.h 头文件的非标准编译器，fixed 和 showpoint 操纵符可能不可用。

代替第 3 章中显示的以下代码：

```
#include <iostream>
using namespace std;

cout << fixed << showpoint;    // Set up floating-pt.
                                   // output format
```

你可以使用以下代码替换：

```
#include <iostream.h>

cout.setf(ios::fixed, ios::floatfield);
cout.setf(ios::showpoint);
```

这两条语句使用了一些高级的 C++ 表示法。我们的建议是，照着看到的使用这些语句，无需担心细节。大致思路如下。setf 是与 cout 流关联的 void 函数。（注意，cout 和 setf 之间的点或句点是必需的。）第一个函数调用确保浮点数始终以十进制形式而非科学计数法打印。第二个函数调用指定始终打印小数点，即使是整数也是如此。换句话说，这两个函数调用实现了与 fixed 和 showpoint 操纵符相同的效果。

注意：如果你的编译器对 ios::fixed、ios::floatfield 或 ios::showpoint 的语法提出异议，你可能需要按以下方式将 ios 替换为 ios_base：

```
cout.setf(ios_base::fixed, ios_base::floatfield);
cout.setf(ios_base::showpoint);
```

### D.3 bool 类型

在 ISO/ANSI C++ 语言标准之前，C++ 没有 bool 数据类型。某些非标准编译器在标准获批前实现了 bool 类型，但其他编译器没有。如果你的编译器不识别 bool 类型，以下讨论将帮助你编写与本书中程序兼容的代码。

在没有 bool 类型的 C++ 版本中，值 0 表示 false，任何非零值表示 true。在非标准 C++ 中，习惯使用 int 类型表示布尔数据：

```
int dataOK;

dataOK = 1;    // Store "true" into dataOK

dataOK = 0;    // Store "false" into dataOK
```

为了使代码更具自文档性，许多非标准 C++ 程序员使用 typedef 语句定义自己的布尔数据类型。该语句允许你为现有数据类型引入新名称：

```
typedef int bool;
```

该语句所做的只是告诉编译器，在程序的其余部分中用 `int` 替换每个出现的 `bool`。因此，当编译器遇到如下语句时：

```
bool dataOK;
```

它将该语句翻译为：

```
int dataOK;
```

有了 typedef 语句和两个名为 `true` 和 `false` 的命名常量声明，本讨论开头的代码变为如下内容：

```
typedef int bool;
const int true = 1;
const int false = 0;
bool dataOK;
dataOK = true;
dataOK = false;
```

在整本书中，我们的程序在操作布尔数据时使用 `bool`、`true` 和 `false` 这几个词。如果你的编译器将 `bool` 识别为内置类型，则无需做任何事情。否则，你可以采取以下三个步骤。

- 1. 使用系统的编辑器创建一个包含以下行的文件：

```
#ifndef BOOL_H
#define BOOL_H
typedef int bool;
const int true = 1;
const int false = 0;
#endif
```

不必担心第一行、第二行和最后一行的含义。直接按上面所示输入这些行。

- 2. 保存步骤 1 中创建的文件，将其命名为 `bool.h`。将此文件保存到你处理 C++ 程序的同一目录中。

- 3. 在每个需要 `bool` 变量的程序开头附近，输入以下行：

```
#include "bool.h"
```

请确保用双引号而不是尖括号（`< >`）括起文件名。引号告诉预处理器在当前目录而不是 C++ 系统目录中查找 `bool.h`。

以这种方式定义 bool、true 和 false 后，本书中的程序即可正确运行，即使 bool 不是内置类型，你也可以在自己的程序中使用 bool。

## 附录 E 字符集

下表显示了两种广泛使用的字符集：ASCII（美国信息交换标准代码）和 EBCDIC（扩展二进制编码十进制交换代码）中的字符顺序。每个字符的内部表示以二进制形式显示。例如，字母 A 在 ASCII 中内部表示为整数 65，在 EBCDIC 中表示为 193。空格（空白）字符用“□”表示。

| 左侧数字 | 右侧数字 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---------------|-------------|---|---|---|---|---|---|---|---|---|---|
| 0 | | NUL | SOH | STX | ETX | EOT | ENQ | ACK | BEL | BS | HT |
| 1 | | LF | VT | FF | CR | SO | SI | DLE | DC1 | DC2 | DC3 |
| 2 | | DC4 | NAK | SYN | ETB | CAN | EM | SUB | ESC | FS | GS |
| 3 | | RS | US | □ | ! | " | # | $ | % | & | ' |
| 4 | | ( | ) | * | + | , | - | . | / | 0 | 1 |
| 5 | | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; |
| 6 | | < | = | > | ? | @ | A | B | C | D | E |
| 7 | | F | G | H | I | J | K | L | M | N | O |
| 8 | | P | Q | R | S | T | U | V | W | X | Y |
| 9 | | Z | [ | \ | ] | ^ | _ | ` | a | b | c |
| 10 | | d | e | f | g | h | i | j | k | l | m |
| 11 | | n | o | p | q | r | s | t | u | v | w |
| 12 | | x | y | z | { | &#124; | } | ~ | DEL | | |

代码 00–31 和 127 是以下不可打印的控制字符：

| 代码 | 描述 | 代码 | 描述 | 代码 | 描述 |
|------|-------------|------|-------------|------|-------------|
| NUL | 空字符 | VT | 垂直制表符 | SYN | 同步空闲 |
| SOH | 报文头开始 | FF | 换页 | ETB | 传输块结束 |
| STX | 文本开始 | CR | 回车 | CAN | 取消 |
| ETX | 文本结束 | SO | 移出 | EM | 介质结束 |
| EOT | 传输结束 | SI | 移入 | SUB | 替换 |
| ENQ | 查询 | DLE | 数据链路转义 | ESC | 转义 |
| ACK | 确认 | DC1 | 设备控制一 | FS | 文件分隔符 |
| BEL | 铃声字符（蜂鸣） | DC2 | 设备控制二 | GS | 组分隔符 |
| BS | 退格 | DC3 | 设备控制三 | RS | 记录分隔符 |
| HT | 水平制表符 | DC4 | 设备控制四 | US | 单元分隔符 |
| LF | 换行 | NAK | 负确认 | DEL | 删除 |

