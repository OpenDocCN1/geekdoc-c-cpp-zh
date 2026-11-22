

## 第 12 章
C++ 预处理器

### 12.1 简介

预处理器是 C++（和 C）的另一大显著特性。在其他高级语言中，源程序直接提交给相应的语言编译器，进而生成目标代码。但在 C++ 中，源程序首先传递给名为预处理器的程序，预处理器根据源程序中指定给它的指令对源程序进行处理，预处理器生成的输出随后提交给 C++ 编译器。源程序中指定给预处理器的指令称为预处理指令。预处理器在增强 C++ 程序的可读性、可修改性和可移植性方面起着非常重要的作用。

源程序 ---> 预处理器 ---> 展开后的源程序 ---> C++ 编译器

以下是管理预处理指令的一般规则：

- 1. 所有预处理指令都应以符号 # 开头。ANSI 允许该符号前有空格或制表符。
- 2. 一行中只能出现一条指令。
- 3. 指令不以分号结束。
- 4. 预处理指令可以放在源程序的任何位置。指令作用于其后的源代码。

根据预处理指令的用途，可大致分为三类：

- 1. 文件包含指令
- 2. 宏定义指令
- 3. 条件编译指令。

### 12.2 文件包含指令 [#include]

#include 预处理指令在我们的所有程序中都已使用，我们知道它用于将一个文件作为源程序文件的一部分来包含。例如，响应指令 #include <stdio.h>，预处理器会通过嵌入头文件 stdio.h 的内容来扩展源文件，然后再将源程序提交给 C++ 编译器。在我们之前的所有程序中，#include 都用于包含头文件。事实上，借助该指令，任何文本文件的内容都可以作为源程序的一部分来包含。如果文件名用双引号括起来，则该文件应位于当前工作目录中。假设当前工作目录中有一个名为 functions.c 的文件，包含程序所用函数的定义，则可以使用指令 #include “functions.c” 将文件 functions.c 作为源程序的一部分来包含。

```
#include <iostream.h>
#include "functions.c"
int main(void)
{
	return 0;
}
```

在这里，预处理器在程序传递给编译器之前，将头文件 stdio.h 和文件 functions.c 的内容嵌入到源程序中。

### 12.3 宏定义指令 [#define, #undef]

宏被定义为分配给一段文本的符号名称。预处理指令 #define 用于定义宏。其用法语法如下：

```
#define MACRO_NAME segment_of_text
```

在这里，MACRO_NAME 是宏的名称；它应符合构成有效标识符的规则，通常使用大写字母书写，以便与标识符区分开来。segment_of_text 实际上是 MACRO_NAME 所引用的字符串。一旦将符号名称（MACRO_NAME）分配给一段文本，在整个程序中，该符号名称可以用来替代那段文本。预处理器随后将所有出现的 MACRO_NAME 替换为那段文本。

### 示例

- 1. #define COUNT 10

COUNT 成为常量 10 的符号名称。

- 2. #define NO_OF_STUDENTS 100

NO_OF_STUDENTS 成为常量 100 的符号名称。

### 程序 12.1 宏定义示例

```
#define PI 3.14
#include <iostream.h>
int main(void)
{
    int r;
    float area, circum;
    cout << "Enter radius of a circle \n";
    cin >> r;
    area = PI * r * r;
    circum = 2 * PI * r;
    cout << "Area = " << area << "\n";
    cout << "Circumference = " << circum << "\n";
    return 0;
}
```

预处理器对源程序进行处理并生成以下输出。请注意，宏 PI 已被预处理器替换为值 3.14。将宏替换为其对应文本段的过程称为宏替换。预处理器生成的输出随后提交给编译器进行编译。

```
#define PI 3.14
#include <iostream.h>
int main(void)
{
    int r;
    float area, circum;
    cout << "Enter radius of a circle \n";
    cin >> r;
    area = 3.14 * r * r;
    circum = 2 * 3.14 * r;
    cout << " Area = " << area << "\n";
    cout << "Circumference = " << circum << "\n";
    return 0;
}
```

输入-输出：

Enter radius of a circle
4
Area = 50.240002
Circumference = 25.120001

在程序 12.1 中，那段文本恰好是一个数值。事实上，它可以是用双引号括起来的字符串，也可以是一个 C++ 语句。

### 示例

```
#define ACCEPT cout << "Enter two numbers \n"
```

在这里，宏 ACCEPT 被赋予一个 C++ 语句 cout << "Enter two numbers \n"。

### 程序 12.2 宏定义示例

```
#define ACCEPT cout << "Enter two numbers \n"
#include <iostream.h>

int main(void)
{
    int a, b;

    ACCEPT;

    /* Expanded to cout << "Enter two numbers \n" by the preprocessor */
    cin >> a >> b;
    cout << "a = " << a << "b = " << b << "\n";
    return 0;
}
```

输入-输出：

Enter two numbers
4 5
a = 4 b = 5

注意：我们也可以使用 const 限定符来定义常量。

### 12.3.1 带参数的宏

预处理器允许我们向宏传递参数，方式与向函数传递参数非常相似。让我们现在探讨向宏传递参数的可能性，并了解带参数的宏有何帮助。

考虑以下 C++ 语句：

```
if ( a > 0) a = a + 1
```

如果我们要为其分配一个符号名称，可以定义宏 INCREMENT_A 如下：

```
#define INCREMENT_A if ( a > 0) a = a + 1
```

考虑另一个 C++ 条件语句：

```
if ( b > 0) b = b + 1
```

如果我们要为该语句分配一个符号名称，可以定义另一个宏 INCREMENT_B 如下：

```
#define INCREMENT_B if ( b > 0) b = b + 1
```

可以看出，两条语句的结构相同，只是变量名不同。在这里，我们可以定义一个名为 INCREMENT 的宏，带有一个参数，它可以表示前面考虑的两个条件语句。该宏定义如下：

```
#define INCREMENT(x) if ( x > 0 ) x = x + 1
```

现在，
INCREMENT (a) 将被展开为语句 if ( a > 0 ) a = a + 1
INCREMENT (b) 将被展开为语句 if ( b > 0 ) b = b + 1
INCREMENT (c) 将被展开为语句 if ( c > 0 ) c = c + 1
以此类推。

### 程序 12.3 带参数的宏示例

```
#include <iostream.h>
#define INCREMENT(x) if (x > 0) x = x + 1

int main(void)
{
 int a, b;

 cout << "Enter the value of a \n";
 cin >> a;
 cout << " Given value of a = " << a << "\n";
 INCREMENT(a); /* would expand to if ( a > 0) a = a + 1 */
 cout << "New Value of a = " << a << "\n";

 cout << "Enter the value of b \n";
 cin >> b;
 cout << "Given value of b = " << b << "\n";
 INCREMENT(b); /* would expand to if ( b > 0) b = b + 1 */
 cout << "New Value of b = " << b << "\n";

 return 0;
}
```

输入-输出：

Enter the value of a
4
Given value of a = 4
New Value of a = 5

Enter the value of b
6
Given value of b = 6
New Value of b = 7

考虑预处理指令 #define SQUARE(x) x * x。宏 SQUARE (x) 用于求参数 x 的平方。现在，宏 SQUARE (3) 展开为 3 * 3。我们将得到 3 的平方，即 9。要计算表达式 a + 2 的平方，我们将使用宏 SQUARE (a + 2)。宏 SQUARE (a + 2) 展开为 a + 2 * a + 2，该表达式的值将不是平方

