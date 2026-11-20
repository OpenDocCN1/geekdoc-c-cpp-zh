# Let Us C 解答：Let Us C 练习真正解答（英文版）





## 献给

Nalinee 和 Prabhakar Kanetkar

## 关于作者

通过他的书籍以及关于 C、C++、数据结构、VC++、.NET、嵌入式系统等的在线 Quest 视频课程，Yashavant Kanetkar 在过去二十五年中创建、塑造和培养了大量的 IT 职业生涯。Yashavant 的书籍和在线课程在印度和国外培养顶尖 IT 人才方面做出了重大贡献。

Yashavant 的书籍在全球广受认可，数百万学生/专业人士从中受益。他的书籍已被翻译成印地语、古吉拉特语、日语、韩语和中文。他的许多书籍在印度、美国、日本、新加坡、韩国和中国出版。

Yashavant 是 IT 领域备受追捧的演讲者，并在 TEDx、IIT、NIT、IIIT 和全球软件公司举办了研讨会/讲习班。

Yashavant 因其创业、专业和学术卓越，荣获 IIT Kanpur 颁发的“杰出校友奖”。该奖项授予过去 50 年中在其职业和社会改善方面做出重大贡献的 IIT Kanpur 前 50 名校友。

为表彰他对印度 IT 教育的巨大贡献，他连续 5 年获得微软颁发的“最佳 .NET 技术贡献者”和“最有价值专业人士”奖项。Yashavant 拥有 VJTI Mumbai 的 BE 学位和 IIT Kanpur 的 M. Tech. 学位。他目前的任职包括担任 KICIT Pvt. Ltd. 董事和 IIIT, Bangalore 的兼职教员。可以通过 kanetkar@kicit.com 或 http://www.ykanetkar.com 联系他。

## 简介

对类似《让我们学C语言 解答》一书的首批请求始于《让我们学C语言》第三版发布时。我通过编写此书来回应这些请求。从那以后，我遇到了许多读者，他们说《让我们学C语言》的每个新版本都应该配套两本书——一个新版本的《让我们学C语言 解答》和一个新版本的《让我们学C语言 练习册》。我决定满足这一要求，并从第五版开始同时发布这三本书。

过去18版本书的成功验证了我的信念：如果你有一本书可以让读者交叉核对他创建的解答/程序，那么这将增强他的信心并改善整体语言学习过程。

在本书的所有版本中，有一个人从未厌倦帮助我，那就是 BPB 的 Manish Jain。无论我提出什么请求，他总是同意。

Amol Tambat、Ajay Daga、Prachi Garaye、Amit Mendhe、Vikrant Sahoo、Shoeb Parvez、Monali Nikhare 和 Devshree Satpute 在检查本书多个版本的所有解答方面起了关键作用。非常感谢他们！我重新组织并合理化了《让我们学C语言》第19版的练习。所有这些练习的解答都已包含在本版的《让我们学C语言 解答》中。

## 第零章

### 开始之前

要理解 C 语言并获得使用它的信心，你需要输入本书中的程序，然后指示机器执行它们。要输入任何程序，你需要一个称为编辑器的程序。程序输入后，需要将其转换为机器语言（0 和 1），然后机器才能执行。为了进行此转换，我们需要另一个称为编译器的程序。编译器厂商提供集成开发环境（IDE），它由编辑器和编译器组成。本附录讨论了这些 IDE 及其在线替代方案。

### 集成开发环境（IDE）

有多种 IDE 可用，每种针对不同的处理器和操作系统组合。下面是流行 IDE 的简要描述，以及可以从中下载它们的链接。

### Windows 下的 Turbo C/C++

如果你希望使用 Turbo C/C++，它可在以下网址获取：

https://www.developerinsider.in/download-turbo-c-for-windows-7-8-8-1-and-windows-10-32-64-bit-full-screen/

它非常容易安装，并且支持 Windows 7、8、8.1 和 Windows 10（32/64 位）的全屏/窗口模式。

### Windows 下的 NetBeans

NetBeans 不是编译器。它仅仅是一个 IDE。其 Windows 版本可从以下网址下载：

http://www.netbeans.org

在 Windows 下使用 NetBeans 开发 C 程序时，你还需要安装 Cygwin 软件。Cygwin 附带 GCC 编译器。它可在以下网址获取：

https://www.cygwin.com/

如果在设置 Cygwin 和 NetBeans 时遇到任何困难，以下链接有一个很好的教程：

https://www.wikihow.com/Run-C/%2B%2B-Program-in-Netbeans-on-Windows

### Linux 下的 NetBeans

如果你打算在 Linux 下使用 NetBeans，则不需要 Cygwin，因为大多数 Linux 安装（例如 Ubuntu）都预装了 GCC 编译器。因此，你只需下载并安装适用于 Linux 环境的 NetBeans 即可。

### Windows 下的 Visual Studio

如果你希望使用 Visual Studio Community，它可在以下网址获取：

https://www.visualstudio.com/vs/express/

你可以自由使用上述任何 IDE 来编译本书中的程序。如果你想了解我的个人选择，我更喜欢 NetBeans + Cygwin 或 Visual Studio Community Edition。所有 IDE 都易于使用且免费。

### 在线编译器

随着互联网的普及，如果你愿意，可以完全避免在机器上安装 IDE。使用浏览器，你可以连接到以下任何一个网站来输入、编译和执行你的程序：

https://www.onlinegdb.com/

https://www.tutorialspoint.com/compile_c_online.php

使用在线编译器的局限性是，在使用过程中需要稳定的互联网连接。这些编译器大多使用 gcc 编译器来编译我们的程序。




### 在 IDE 中的编译与执行步骤

前一节中提到的各个 IDE 的编译和执行过程略有不同。因此，为了方便您，我将在此列出每个 IDE 的步骤。

### 使用 Turbo C++ 进行编译与执行

使用 Turbo C++ 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | Turbo C++”启动 NetBeans。
- (b) 从出现的对话框中单击“启动 Turbo C++”。
- (c) 从菜单中选择“文件 | 新建”。
- (d) 输入程序。
- (e) 使用 F2 以适当名称（例如 Program1.c）保存程序。
- (f) 使用 Ctrl + F9 编译并执行程序。
- (g) 使用 Alt + F5 查看输出。

### 使用 NetBeans 进行编译与执行

使用 NetBeans 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | NetBeans”启动 NetBeans。
- (b) 从“文件”菜单中选择“文件 | 新建项目...”。在弹出的对话框中，将项目类别选择为 C/C++，将项目类型选择为 C/C++ 应用程序。单击“下一步”按钮。
- (c) 在“项目名称”文本框中输入合适的项目名称（例如 Program1）。单击“完成”。
- (d) 输入程序。
- (e) 使用 Ctrl + S 保存程序。
- (f) 使用 F6 编译并执行程序。

### 使用 Visual Studio Community 进行编译与执行

使用 Visual Studio Community 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | Microsoft Visual C++ Community”启动 Visual Studio Community。
- (b) 从“文件”菜单中选择“文件 | 新建项目...”。将项目类型选择为 C++ 控制台应用程序。在“项目名称”文本框中输入合适的项目名称（例如 Program1）。选择希望创建项目文件夹的合适位置。单击“创建”。
- (c) 输入程序。
- (d) 使用 Ctrl + S 保存程序。
- (e) 使用 Ctrl + F5 编译并执行程序。

### 在 Linux 命令行中进行编译与执行

C 程序甚至可以在命令行（即不使用任何 IDE）中编译和执行。许多程序员偏爱这种模式。在这种情况下，我们需要使用 Vim 之类的编辑器输入程序，并使用 GCC 编译器对其进行编译。在这种情况下，您需要遵循以下步骤来编译和执行程序。

- (a) 输入程序，并以合适的名称（例如 ‘hello.c’）保存。
- (b) 在命令提示符下，使用 cd 命令切换到包含 ‘hello.c’ 的目录。
- (c) 使用 GCC 编译器编译程序，如下所示。
  ```
  $ gcc hello.c
  ```
- (d) 编译成功后，GCC 会生成一个名为 ‘a.out’ 的文件。该文件包含程序的机器语言代码，现在可以执行。
- (e) 使用以下命令执行程序：
  ```
  $ ./a.out
  ```

### 使用在线编译器进行编译与执行

使用在线编译器时，请记住要从下拉列表中选择语言（在我们的例子中是 C）。接下来，我们需要输入程序并单击“运行/执行”按钮。这样做后，输入的程序会被发送到 Web 服务器，在那里进行编译和执行。执行时生成的输出会被发送回并在浏览器中显示。如果编译过程中在程序中发现任何错误，它们也会被返回并在浏览器中显示。

过去，在线编译器有一个限制，即只能使用它们运行单文件程序。现在这一限制已被克服。例如，在 www.onlinegdb.com 上，您可以轻松创建多文件项目。为此，您需要先使用 Google 帐户登录，然后单击浏览器窗口左侧列中的菜单项“创建新项目”。这将创建一个名为 ‘main.c’ 的骨架文件。在此文件中，您可以输入 main( )。然后，您可以使用 Ctrl M，或单击顶部工具栏中的“新建文件”图标，以合适的名称添加新文件。我们可以以这种方式添加多个文件。然后，像往常一样单击“运行”按钮来运行项目。

Onlinegdb.com 还提供了提供命令行参数、使用调试器调试程序、创建文件夹并在其中存储多个文件的功能。从安全性的角度来看，在线编译器不是进行 C 语言严肃软件开发的首选。不过，在学习 C 语言时，它是一个无需安装和配置的好选择。

## 第一章

### 入门

- [A] 以下哪些是无效的 C 常量，原因是什么？
  - '3.15' 无效。字符常量只能包含 1 个字符
  - 35,550 无效。整数常量不能包含逗号
  - 3.25e2 有效
  - 2e-3 有效
  - 'eLearning' 无效。字符常量只能包含 1 个字符
  - "show" 无效。字符常量只能包含 1 个字符
  - 'Quest' 无效。字符常量只能包含 1 个字符
  - 2^3 无效。数字不能以这种形式表示
  - 4 6 5 2 无效。常量内不能包含空格

- [B] 以下哪些是无效的变量名，原因是什么？
  - B'day 无效。变量名中不允许使用 "
  - int 无效。关键字不能用作变量名
  - 5hello 无效。变量名必须以字母或下划线开头
  - #HASH 无效。变量名必须以字母或下划线开头
  - dot. 无效。变量名中不允许使用 '.'

| 变量 | 状态 |
|---|---|
| number | 有效 |
| totalArea | 有效 |
| __main() | 有效 |
| temp_in_Deg | 有效 |
| total% | 无效。变量名中不允许使用 '%' |
| 1st | 无效。变量名必须以字母或下划线开头 |
| stack-queue | 无效。变量名中不能使用连字符 |
| variable name | 无效。变量名不能包含空格 |
| %name% | 无效。变量名必须以字母或下划线开头 |
| salary | 有效 |

### [C] 判断以下陈述是真是假：

- (a) C 语言由 Dennis Ritchie 开发。
  答案：真

- (b) Windows、Unix、Linux 和 Android 等操作系统是用 C 编写的。
  答案：真

- (c) C 语言程序可以轻松与 PC/笔记本电脑的硬件交互。
  答案：真

- (d) C 中的实常数可以用小数形式和指数形式表示。
  答案：真

- (e) 字符变量一次只能存储一个字符。
  答案：真

- (f) 整数常量可以具有的最大值因编译器而异。
  答案：真

- (g) 通常，所有 C 语句都以小写字母输入。

- (h) 可以在 C 语句的两个单词之间插入空格。
  答案：真

- (i) 变量名内不能包含空格。
  答案：真

- (j) C 程序借助名为编辑器的程序转换为机器语言。
  答案：假

- (k) 大多数开发环境都提供一个用于输入 C 程序的编辑器和一个用于将其转换为机器语言的编译器。
  答案：真

- (l) int、char、float、real、integer、character、char、main、printf 和 scanf 都是关键字。
  答案：假

### [D] 匹配以下各对：

| (a) \n | (4) 转义序列 |
| (b) 3.145 | (12) 实常数 |
| (c) -6513 | (7) 整数常数 |
| (d) 'D' | (3) 字符常数 |
| (e) 4.25e-3 | (11) 指数形式 |
| (f) main() | (6) 函数 |
| (g) %f, %d, %c | (10) 格式说明符 |
| (h) ; | (2) 语句终止符 |
| (i) 常量 | (1) 字面量 |
| (j) 变量 | (13) 标识符 |
| (k) & | (8) 地址运算符 |
| (l) printf() | (9) 输出函数 |
| (m) scanf() | (5) 输入函数 |

### [E] 指出以下程序中的错误（如有）：

- (a)
  ```
  int main()
  {
      int a ; float b ; int c ;
      a = 25 ; b = 3.24 ; c = a + b * b - 35 ;
  }
  ```
  无错误。多个 C 语句可以写在同一行。

- (b)
  ```
  #include <stdio.h>
  int main()
  {
  int a = 35 ; float b = 3.24 ;
  printf ( "%d %f %d", a, b + 1.5, 235 ) ;
  }
  ```
  无错误。printf() 中要打印的列表可以包含变量、常量或表达式。

- (c)
  ```
  #include <stdio.h>
  int main()
  {
  int a, b, c ;
  scanf ( "%d %d %d", a, b, c ) ;
  }
  ```
  有错误。在 scanf() 中使用的每个变量前都应使用 &。

- (d)
  ```
  #include <stdio.h>
  int main()
  {
  int m1, m2, m3
  printf ( "Enter values of marks in 3 subjects: " )
  scanf ( "%d %d %d", &m1, &m2, &m3 )
  printf ( "You entered %d %d %d", m1, m2, m3 )
  }
  ```
  有错误。类型声明、printf() 和 scanf() 语句末尾应有分号。

### [F] 尝试回答以下问题：

- (a) 通过键盘输入某城市的华氏温度。编写一个程序将该温度转换为摄氏温度。




```
Program:
/* Conversion of temperature from Fahrenheit to Centigrade */
#include <stdio.h>
int main()
{
    float f, cent;
    printf("\nEnter the temperature (F): ");
    scanf("%f", &f);
    cent = 5.0 / 9.0 * (f - 32);
    printf("Temperature in centigrade = %f\n", cent);
    return 0;
}
```

- (b) 矩形的长和宽以及圆的半径通过键盘输入。编写一个程序来计算矩形的面积和周长，以及圆的面积和周长。

```
Program:
/* Calculation of perimeter & area of rectangle and circle */
#include <stdio.h>
int main()
{
    int l, b, r, area1, perimeter;
    float area2, circum;
    printf("\nEnter Length & Breadth of Rectangle: ");
    scanf("%d %d", &l, &b);
    area1 = l * b; /* Area of a rectangle */
    perimeter = 2 * l + 2 * b; /* Perimeter of a rectangle */
    printf("Area of Rectangle = %d\n", area1);
    printf("Perimeter of Rectangle = %d\n", perimeter);
    printf("\n\nEnter Radius of circle: ");
    scanf("%d", &r);
    area2 = 3.14 * r * r; /* Area of Circle */
    circum = 2 * 3.14 * r; /* Circumference of a circle */
    printf("Area of Circle = %f\n", area2);
    printf("Circumference of Circle = %f\n", circum);
    return 0;
}
```

- (c) A0 纸的尺寸为 1189 mm × 841 mm。每个后续尺寸 A(n) 定义为将 A(n-1) 沿其较短边平行方向对半切割。编写一个程序来计算并打印纸张尺寸 A0、A1、A2、... A8。

程序：

```
Program:
/* Calculation of Paper Sizes A0 to A8 */
#include <stdio.h>
int main()
{
    int a0ht, a0wd;
    int a1ht, a1wd, a2ht, a2wd, a3ht, a3wd, a4ht, a4wd;
    int a5ht, a5wd, a6ht, a6wd, a7ht, a7wd, a8ht, a8wd;
    a0ht = 1189; a0wd = 841;
    printf("Size of A0 paper Ht = %d Width = %d\n", a0ht, a0wd);
    a1ht = a0wd; a1wd = a0ht / 2;
    printf("Size of A1 paper Ht = %d Width = %d\n", a1ht, a1wd);
    a2ht = a1wd; a2wd = a1ht / 2;
    printf("Size of A2 paper Ht = %d Width = %d\n", a2ht, a2wd);
    a3ht = a2wd; a3wd = a2ht / 2;
    printf("Size of A3 paper Ht = %d Width = %d\n", a3ht, a3wd);
    a4ht = a3wd; a4wd = a3ht / 2;
    printf("Size of A4 paper Ht = %d Width = %d\n", a4ht, a4wd);
    a5ht = a4wd; a5wd = a4ht / 2;
    printf("Size of A5 paper Ht = %d Width = %d\n", a5ht, a5wd);
    a6ht = a5wd; a6wd = a5ht / 2;
    printf("Size of A6 paper Ht = %d Width = %d\n", a6ht, a6wd);
    a7ht = a6wd; a7wd = a6ht / 2;
    printf("Size of A7 paper Ht = %d Width = %d\n", a7ht, a7wd);
    a8ht = a7wd; a8wd = a7ht / 2;
    printf("Size of A8 paper Ht = %d Width = %d\n", a8ht, a8wd);
    return 0;
}
```

## 第二章

### C 语句

- [A] 指出以下 C 语句中的错误（如果有）：

- (a) x = (y + 3);
  无错误。

- (b) cir = 2 * 3.141593 * r;
  无错误。

- (c) char = '3';
  错误。关键字不能用作变量名。

- (d) 4 / 3 * 3.14 * r * r * r = vol_of_sphere;
  错误。等号（=）左侧只能是变量。

- (e) volume = a^3;
  错误。a^3 不是有效语句。相反，我们可以使用 a * a * a。

- (f) area = 1 / 2 * base * height;
  无错误。

- (g) si = p * r * n / 100;
  无错误。

- (h) area of circle = 3.14 * r * r;
  错误。area of circle 是无效的变量名。

- (i) peri_of_tri = a + b + c;
  无错误。

- (j) slope = (y2 - y1) / (x2 - x1);
  错误。‘=’ 是无效运算符。

- (k) 3 = b = 4 = a;
  错误：‘=’ 运算符左侧必须存在变量名。

- (l) count = count + 1;
  无错误。

- (m) char ch = '25 Apr 12';
  错误。char 变量不能存储多个字符。

### [B] 计算以下表达式并展示其运算顺序。

- (a) ans = 5 * b * b * x - 3 * a * y * y - 8 * b * b * x + 10 * a * y;
  (a = 3, b = 2, x = 5, y = 4 假设 ans 为 int 类型)
  答案：
  ans = 5 * 2 * 2 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 10 * 2 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 20 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 9 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 36 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 16 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 32 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 30 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 90 * 4      运算：*
  ans = 100 - 144 - 160 + 360      运算：+
  ans = -44 - 160 + 120      运算：-
  ans = -204 + 120      运算：-
  ans = -84      运算：+

- (b) res = 4 * a * y / c - a * y / c;
  (a = 4, y = 1, c = 3, 假设 res 为 int 类型)
  答案：
  res = 4 * 4 * 1 / 3 - 4 * 1 / 3      运算：*
  res = 16 * 1 / 3 - 4 * 1 / 3      运算：*
  res = 16 / 3 - 4 * 1 / 3          运算：/
  res = 5 - 4 * 1 / 3               运算：*
  res = 5 - 4 / 3                   运算：/
  res = 5 - 1                       运算：-
  res = 4

- (c) s = c + a * y * y / b;
  (a = 2.2, b = 0.0, c = 4.1, y = 3.0, 假设 s 为 float 类型)
  答案：
  s = 4.1 + 2.2 * 3.0 * 3.0 / 0.0   运算：*
  s = 4.1 + 6.6 * 3.0 / 0.0         运算：*
  s = 4.1 + 19.8 / 0.0              运算：/
  这里不能除以 0

- (d) R = x * x + 2 * x + x / 2 * x * x + x + 1;
  (x = 3.5, 假设 R 为 float 类型)
  答案：
  R = 3.5 * 3.5 + 2 * 3.5 + 1 / 2 * 3.5 * 3.5 + 3.5 + 1   运算：*
  R = 12.25 + 7.0 + 1 / 2 * 3.5 * 3.5 + 3.5 + 1       运算：*
  R = 12.25 + 7.0 + 1 / 7.0 * 3.5 * 3.5 + 3.5 + 1         运算：/
  R = 12.25 + 7.0 + 1 / 24.5 * 3.5 + 1                    运算：/
  R = 12.25 + 7.0 + 0.04081 + 3.5 + 1                     运算：+
  R = 19.25 + 0.04081 + 3.5 + 1                           运算：+
  R = 19.29081 + 3.5 + 1                                  运算：+
  R = 22.79081 + 1                                        运算：+
  R = 23.79081

### [C] 指示以下表达式的求值顺序。

- (a) g = 10 / 5 / 2 / 1;
  求值顺序如下：
  g = 10 / 5 / 2 / 1 ;          运算：/
  g = 2 / 2 / 1 ;               运算：/
  g = 1 / 1 ;                   运算：/
  g = 1 ;                       运算：=

- (b) b = 3 / 2 + 5 * 4 / 3 ;
  求值顺序如下：
  b = 3 / 2 + 5 * 4 / 3          运算：/
  b = 1 + 5 * 4 / 3              运算：*
  b = 1 + 20 / 3                 运算：/
  b = 1 + 6                      运算：+
  b = 7                          运算：=

- (c) a = b = c = 3 + 4 ;
  求值顺序如下：
  a = b = c = 3 + 4      运算：+
  a = b = c = 7          运算：=
  a = b = 7              运算：=
  a = 7                  运算：=

- (d) x = 2 - 3 + 5 * 2 / 8 % 3 ;
  求值顺序如下：
  x = 2 - 3 + 5 * 2 / 8 % 3   运算：*
  x = 2 - 3 + 10 / 8 % 3      运算：/
  x = 2 - 3 + 1 % 3           运算：%
  x = 2 - 3 + 1               运算：-
  x = -1 + 1                  运算：+
  x = 0                       运算：=

- (e) z = 5 % 3 / 8 * 3 + 4 ;
  求值顺序如下：
  z = 5 % 3 / 8 * 3 + 4   运算：%
  z = 2 / 8 * 3 + 4       运算：/
  z = 0 * 3 + 4           运算：*
  z = 0 + 4               运算：+
  z = 4                   运算：=

- (f) y = z = -3 % -8 / 2 + 7 ;
  求值顺序如下：
  y = z = -3 % -8 / 2 + 7   运算：%
  y = z = -3 % -8 / 2 + 7   运算：-
  y = z = -3 % -8 / 2 + 7   运算：%
  y = z = -3 / 2 + 7          运算：/
  y = z = -1 + 7              运算：+
  y = z = 6                   运算：-
  y = 6                       运算：=

### [D] 以下程序的输出将是什么？

- (a)
```
#include <stdio.h>
int main()
{
    int i = 2, j = 3, k, l;
    float a, b;
    k = i / j * j;
    l = j / i * j;
    a = i / j * j;
    b = j / i * i;
    printf("%d %d %f %f\n", k, l, a, b);
    return 0;
}
Output:
0 2 0.000000 2.000000
```

- (b)
```
#include <stdio.h>
int main()
{
    int a, b, c, d;
    a = 2 % 5;
    b = -2 % 5;
    c = 2 % -5;
    d = -2 % -5;
    printf("a = %d b = %d c = %d d = %d\n", a, b, c, d);
    return 0;
}
Output:
a = 2 b = -2 c = 2 d = -2
```

- (c)
```
#include <stdio.h>
int main()
{
    float a = 5, b = 2 ;




int c, d ;
c = a % b ;
d = a / 2 ;
printf ( "%d\n", d ) ;
return 0 ;
}

输出：
错误。取模（%）运算符不能用于浮点数

```c
# include <stdio.h>
int main( )
{
    printf ( "\n \n \n \n \n" ) ;
    printf ( "nn /n nn /n" ) ;
    return 0 ;
}
```

输出：
nn

nn
nn /n nn /n

```c
# include <stdio.h>
int main( )
{
    int a, b ;
    printf ( "Enter values of a and b" ) ;
    scanf ( " %d %d ", &a, &b ) ;
    printf ( "a = %d b = %d", a, b ) ;
    return 0 ;
}
```

输出：
由于在 **scanf()** 的双引号前后都有空格，我们必须先输入一个空格，然后是两个数字，再输入一个空格并回车。**printf()** 将输出你输入的两个数字。

### [E] 判断下列语句是否正确：

- (a) * 或 /，+ 或 - 表示 C 语言中算术运算符的正确优先级。
  答案：正确

- (b) [ ] 和 { } 可用于算术指令。
  答案：错误

- (c) 优先级决定先使用哪个运算符。
  答案：正确

- (d) 在 C 语言中，算术指令的等号左侧不能包含常量。
  答案：正确

- (e) 在 C 语言中，** 运算符用于幂运算。
  答案：错误

- (f) % 运算符不能用于浮点数。
  答案：正确

### [F] 填空：

- (a) 在 y = 10 * x / 2 + z ; 中，10 * x 运算将首先执行。

- (b) 如果 a 是整型变量，a = 11 / 2 将在 a 中存储 5。

- (c) 表达式 a = 22 / 7 * 5 / 3 的求值结果为 5。

- (d) 表达式 x = -7 % 2 - 8 的求值结果为 -9。

- (e) 如果 d 是浮点数，操作 d = 2 / 7.0 将在 d 中存储 0.285714。

### [G] 尝试回答以下问题：

- (a) 如果通过键盘输入一个五位数，编写一个程序计算其各位数字之和。（提示：使用取模运算符 %）

### 程序：

```c
/* Obtain sum of digits of a 5-digit number */
# include <stdio.h>
int main( )
{
    int num, a, n ;
    int sum = 0 ;
    printf( "\nEnter a 5 digit number (less than 32767). " ) ;
    scanf( "%d", &num ) ;
    a = num % 10 ;      /* 5th digit extracted as remainder */
    n = num / 10 ;      /* remaining digits */
    sum = sum + a ;     /* sum updated by adding extracted digit */
    a = n % 10 ;        /* 4th digit */
    n = n / 10 ;
    sum = sum + a ;
    a = n % 10 ;        /* 3rd digit */
    n = n / 10 ;
    sum = sum + a ;
    a = n % 10 ;        /* 2nd digit */
    n = n / 10 ;
    sum = sum + a ;
    a = n % 10 ;        /* 1st digit */
    sum = sum + a ;
    printf( "Sum of 5 digits of %d is %d\n", num, sum ) ;
    return 0 ;
}
```

- (b) 编写一个程序，接收点的笛卡尔坐标 (x, y) 并将其转换为极坐标 (r, φ)。

### 程序：

```c
/* Convert Cartesian co-ordinates to Polar co-ordinates */
# include <stdio.h>
# include <math.h>
int main( )
{
    float x, y, r, theta ;
    printf( "\nEnter x and y co-ordinates: " ) ;
    scanf( "%f %f", &x, &y ) ;
    r = sqrt ( x * x + y * y ) ;
    theta = atan2 ( y, x ) ;
    theta = theta * 180 / 3.14 ;   /* convert to degrees */
    printf ( "r = %f theta = %f\n", r, theta ) ;
    return 0 ;
}
```

- (c) 编写一个程序，接收地球上两个地点的纬度 (L1, L2) 和经度 (G1, G2) 值（以度为单位），并输出它们之间的距离（海里）。海里距离公式为：

D = 3963 acos ( sin L1 sin L2 + cos L1cos L2 * cos ( G2 – G1 )

### 程序：

```c
/* Calculate distance between two places in Nautical Miles */
# include <stdio.h>
# include <math.h>
int main( )
{
    float lat1, lat2, lon1, lon2, d ;
    printf ( "\nEnter Latitude and Longitude of Place 1: " ) ;
    scanf ( "%f %f", &lat1, &lon1 ) ;
    printf ( "\nEnter Latitude and Longitude of Place 2: " ) ;
    scanf ( "%f %f", &lat2, &lon2 ) ;
    lat1 = lat1 * 3.14 / 180 ;
    lat2 = lat2 * 3.14 / 180 ;
    lon1 = lon1 * 3.14 / 180 ;
    lon2 = lon2 * 3.14 / 180 ;
    d = 3963 * acos ( sin ( lat1 ) * sin ( lat2 ) + cos ( lat1 ) * cos ( lat2 )
    * cos ( lon2 - lon1 ) ) ;
    printf ( "\nDistance between Place1 and Place 2: %f\n", d ) ;
    return 0 ;
}
```

- (d) 风寒指数是由于风导致裸露皮肤感受到的空气温度。风寒温度始终低于空气温度，并根据以下公式计算：

wcf = 35.74 + 0.6215t + ( 0.4275t - 35.75 ) * v^0.16

其中 t 是温度，v 是风速。编写一个程序，接收 t 和 v 的值并计算风寒指数。

### 程序：

```c
/* Calculation of wind chill factor */
# include <stdio.h>
# include <math.h>
int main( )
{
    float temp, vel, wcf ;
    printf ( "\nEnter values of temp and velocity : " ) ;
    scanf ( " %f %f", &temp, &vel ) ;
    wcf = 35.74 + 0.6215 * temp + ( 0.4275 * temp - 35.75 )
        * pow ( vel, 0.16f ) ;
    printf ( "Wind Chill Factor = %f\n", wcf ) ;
    return 0 ;
}
```

- (e) 如果通过键盘输入一个角度的值，编写一个程序打印其所有三角函数比值。

### 程序：

```c
/* Print all Trigonometric ratios of an angle */
/* include <stdio.h> */
/* include <math.h> */
int main( )
{
    float angle, s, c, t ;
    printf ( "\nEnter an angle : " ) ;
    scanf ( " %f", &angle ) ;
    /* convert angle to radians */
    angle = angle * 3.14 / 180 ;
    s = sin ( angle ) ;
    c = cos ( angle ) ;
    t = tan ( angle ) ;
    printf ( "sin = %f cos = %f tan = %f\n", s, c, t ) ;
    return 0 ;
}
```

- (f) 两个数字通过键盘输入到位置 C 和 D 中。编写一个程序交换 C 和 D 的内容。

### 程序：

```c
/* Interchanging of contents of two variables c & d */
# include <stdio.h>
int main( )
{
int c, d, e ;
printf( "\nEnter the number at location C: " ) ;
scanf( "%d", &c ) ;
printf( "\nEnter the number at location D: " ) ;
scanf( "%d", &d ) ;
e = c ;
c = d ;
d = e ;
printf( "New Number at location C = %d\n", c ) ;
printf( "New Number at location D = %d\n", d ) ;
return 0 ;
}
```

## 第三章

### 决策控制指令

### [A] 以下程序的输出将是什么？

- (a)

```c
# include <stdio.h>
int main()
{
 int a = 300, b, c ;
 if ( a >= 400 )
 b = 300 ;
 c = 200 ;
 printf ( "%d %d\n", b, c ) ;
 return 0 ;
}
```

输出：
**b** 将包含一些垃圾值，而 **c** 将等于 200

- (b)

```c
# include <stdio.h>
int main()
{
 int x = 10, y = 20 ;
 if ( x == y ) ;
 printf ( "%d %d\n", x, y ) ;
 return 0 ;
}
```

输出：
10 20

- (c)

```c
int main()
{
    int x = 3 ;
    float y = 3.0 ;
    if ( x == y )
        printf( "x and y are equal\n" ) ;
    else
        printf( "x and y are not equal\n" ) ;
    return 0 ;
}
```

输出：
x 和 y 相等

- (d)

```c
# include <stdio.h>
int main()
{
    int x = 3, y, z ;
    y = x = 10 ;
    z = x < 10 ;
    printf( "x = %d y = %d z = %d\n", x, y, z ) ;
    return 0 ;
}
```

输出：
x = 10 y = 10 z = 0

- (e)

```c
# include <stdio.h>
int main()
{
    int i = 65 ;
    char j = 'A' ;
    if ( i == j )
        printf( "C is WOW\n" ) ;
    else
        printf( "C is a headache\n" ) ;
    return 0 ;
}
```

输出：
C 是 WOW

### [B] 指出以下程序中的错误（如果有）：

```c
# include <stdio.h>
int main()
{
float a = 12.25, b = 12.52 ;
if ( a == b )
printf( "a and b are equal\n" ) ;
return 0 ;
}
```

无错误。12.52 将被赋值给 a，条件将被求值为真，printf() 将被执行。

```c
# include <stdio.h>
int main()
{
int j = 10, k = 12 ;
if ( k >= j )
{
{
k = j ;
j = k ;
}
}
return 0 ;
}
```

无错误。可以使用任意数量的花括号对。

```c
# include <stdio.h>
int main()
{
if ( 'X' < 'x' )
printf( "ascii value of X is smaller than that of x\n" ) ;
}
```

无错误。正在比较 x 和 X 的 ASCII 值。

```c
# include <stdio.h>
int main()
{
int x = 10 ;
if ( x >= 2 ) then
printf( "%d\n", x ) ;
```

return 0 ;
}

错误。'then' 不能在 C 中使用。

```c
#include <stdio.h>
int main( )
{
    int x = 10, y = 15 ;
    if ( x % 2 == y % 3 )
    printf ( "Carpathians\n" ) ;
    return 0 ;
}
```

错误。比较请使用 == 而非 =。

```c
#include <stdio.h>
int main( )
{
    int a, b ;
    scanf ( "%d %d", a, b ) ;
    if ( a > b ) ;
    printf ( "This is a game\n" ) ;
    else
    printf ( "You have to play it\n" ) ;
    return 0 ;
}
```

## [C] 判断以下语句是否正确：

- (a) ; 是一条有效的语句。
- 答案：正确

- (b) if 语句可以嵌套。
- 答案：正确

- (c) 如果 if 或 else 块中有多条语句，应将它们括在一对 { } 内。
- 答案：正确

- (d) if 可以出现在 if 块中，但不能出现在 else 块中。
- 答案：错误

## [D] 将以下各项配对：

| (a) 多条语句 | (1) { } |
| (b) else 块 | (2) 可选 |
| (c) ; | (3) 空语句 |
| (d) < <= > >= == != | (4) 关系运算符 |
| (e) == | (5) 比较运算符 |
| (f) + - * / % | (6) 算术运算符 |
| (g) = | (7) 赋值运算符 |
| (h) 默认控制指令 | (8) 顺序 |
| (i) 决策控制指令 | (9) if - else |

## [E] 以下哪些是有效的 if：

- (a) if (-25)
- (b) ( if 3.14 )
- (c) if ( a )
- (d) if ( a + b )
- (e) if ( a >= b )

答案：(a), (b), (c), (d), (e)

## [F] 尝试回答以下问题：

### (a) 通过键盘输入一个五位数。编写一个程序，获取其逆序数，并判断原数与逆序数是否相等。

程序：

```c
/* Check whether a number and its reversed number are equal */
#include <stdio.h>
int main()
{
    int n, a, b, num ;
    long int revnum = 0 ;
    printf ( "\nEnter a 5-digit number <= 32767." ) ;
    scanf ( "%d", &n ) ;
    num = n ;
    a = n % 10 ;      /* last digit */
    n = n / 10 ;      /* remaining digits */
    revnum = revnum + a * 10000L ;
    a = n % 10 ;      /* 4th digit */
    n = n / 10 ;      /* remaining digits */
    revnum = revnum + a * 1000 ;
    a = n % 10 ;      /* 3rd digit */
    n = n / 10 ;      /* remaining digits */
    revnum = revnum + a * 100 ;
    a = n % 10 ;      /* 2nd digit */
    n = n / 10 ;      /* remaining digits */
    revnum = revnum + a * 10 ;
    a = n % 10 ;      /* 1st digit */
    revnum = revnum + a ;
    if ( revnum == num )
       printf ( "Given No. & its reversed number are equal\n" ) ;
    else
       printf ( "Given No. & its reversed number are not equal\n" ) ;
    return 0 ;
}
```

### (b) 如果通过键盘输入 Ram、Shyam 和 Ajay 的年龄，编写一个程序来确定三人中最年轻的一个。

程序：

```c
/* Find the youngest amongst three friends */
#include <stdio.h>
int main( )
{
   int r, s, a, young ;
   printf ( "\nEnter age of Ram, Shyam and Ajay: " ) ;
   scanf ( "%d %d %d", &r, &s, &a ) ;
   if ( r < s )
   {
      if ( r < a )
         young = r ;
      else
         young = a ;
   }
   else
   {
      if ( s < a )
          young = s ;
      else
          young = a ;
   }
   printf( "The youngest of Ram(%d), Shyam(%d) and Ajay(%d) is %d\n", r, s, a, young ) ;
   return 0 ;
}
```

### (c) 编写一个程序，如果通过键盘输入三角形的三个角，检查该三角形是否有效。如果三个角的和等于 180 度，则三角形有效。

程序：

```c
/* Check whether a triangle is valid or not */
#include <stdio.h>
int main( )
{
    float angle1, angle2, angle3 ;
    printf( "\nEnter three angles of the triangle : " ) ;
    scanf( " %f %f %f ", &angle1, &angle2, &angle3 ) ;
    if ( ( angle1 + angle2 + angle3 ) == 180 )
        printf( " The triangle is a valid triangle\n" ) ;
    else
        printf( " The triangle is an invalid triangle\n" ) ;
    return 0 ;
}
```

### (d) 编写一个程序，求通过键盘输入的数字的绝对值。

程序：

```c
/* To find absolute value of number entered through keyboard */
#include <stdio.h>
int main( )
{
    int no ;
    printf ( "\nEnter any number : " ) ;
    scanf ( "%d", &no ) ;
    if ( no < 0 )
    no = no * -1 ;
    printf ( "The absolute value of given number is %d\n", no ) ;
    return 0 ;
}
```

### (e) 给定矩形的长和宽，编写一个程序来判断矩形的面积是否大于其周长。例如，长为 5、宽为 4 的矩形面积大于其周长。

```c
/* Find whether area of rectangle is greater than its perimeter */
#include <stdio.h>
int main( )
{
    int l, b, area, peri ;
    printf ( "\nEnter length and breadth of the rectangle: " ) ;
    scanf ( "%d %d", &l, &b ) ;
    area = l * b ;
    peri = 2 * ( l + b ) ;
    if ( area > peri )
    printf ( "Area is greater than perimeter\n" ) ;
    else
    printf ( "Area is lesser than perimeter\n" ) ;
    return 0 ;
}
```

### (f) 给定三个点 (x1, y1)、(x2, y2) 和 (x3, y3)，编写一个程序来检查这三个点是否在同一条直线上。

```c
/* Check whether three points are co-linear */
#include <stdio.h>
#include <math.h>
int main( )
{
    int x1, y1, x2, y2, x3, y3 ;
    int s1, s2, s3 ;
    printf ( "\nEnter the values of x1 and y1 coord. of first point: " ) ;
    scanf ( "%d%d", &x1, &y1 ) ;
    printf ( "\nEnter the values of x2 and y2 coord. of first point: " ) ;
    scanf ( "%d%d", &x2, &y2 ) ;
    printf ( "\nEnter the values of x3 and y3 coord. of first point: " ) ;
    scanf ( "%d%d", &x3, &y3 ) ;
    /* Calculate Slope of line between each pair of points */
    s1 = abs ( x2 - x1 ) / abs ( y2 - y1 ) ;
    s2 = abs ( x3 - x1 ) / abs ( y3 - y1 ) ;
    s3 = abs ( x3 - x2 ) / abs ( y3 - y2 ) ;
    if ( ( s1 == s2 ) && ( s1 == s3 ) )
    printf ( "Points are Co-linear\n" ) ;
    else
    printf ( "Points are NOT Co-linear\n" ) ;
    return 0 ;
}
```

### (g). 给定圆心坐标 (x, y) 和半径，编写一个程序来判断一个点位于圆内、圆上还是圆外。（提示：使用 sqrt() 和 pow() 函数）

程序：

```c
/* Determine position of point with respect to a circle */
/* The center of the circle has been assumed to be at (0, 0) */
#include <stdio.h>
int main( )
{
    int x, y, r ;
    int dis, d ;
    printf ( "\n\nEnter radius of circle & coordinates of point (x, y): " ) ;
    scanf ( "%d %d %d", &r, &x, &y ) ;
    dis = x * x + y * y ; /* or use pow( ) function */
    d = r * r ;
    if ( dis == d )
    printf ( "Point is on the circle\n" ) ;
    else
    {
    if ( dis > d )
        printf( "Point is outside the circle\n" );
    else
        printf( "Point is inside the circle\n" );
    }
    return 0 ;
}
```

### (h) 给定一个点 (x, y)，编写一个程序来判断它位于 x 轴、y 轴还是原点。

程序：

```c
/* Determine position of a point with respect to X and Y axes */
#include <stdio.h>
int main( )
{
    int x, y ;
    printf( "\nEnter the x and y coordinates of a point : " );
    scanf( "%d%d", &x, &y ) ;
    if ( x == 0 && y == 0 )
        printf( "Point lies on origin\n" );
    else
    if ( x == 0 && y != 0 )
        printf( "Point lies on Y axis\n" );
    else
    if ( x != 0 && y == 0 )
        printf( "Point lies on X axis\n" );
    else
        printf( "Point neither lies on any axis, nor origin\n" );
    return 0 ;
}
```

### (i) 根据公历，01/01/01 是星期一。如果通过键盘输入任意年份，编写一个程序来找出该年 1 月 1 日是星期几。

程序：

```c
/* Calculate the day on 1st January of any year */
#include <stdio.h>
int main( )
{
    int leapdays, firstday, yr ;
    long int normaldays, totalsdays ;
    printf ( "Enter year:" );
    scanf ( "%d", &yr );
    normaldays = ( yr - 1 ) * 365L ;
    leapdays = ( yr - 1 ) / 4 - ( yr - 1 ) / 100 + ( yr - 1 ) / 400 ;
    totalsdays = normaldays + leapdays ;
    firstday = totalsdays % 7 ;
    if ( firstday == 0 )
        printf ( "Monday\n" ) ;
    if ( firstday == 1 )
        printf ( "Tuesday\n" ) ;
    if ( firstday == 2 )
        printf ( "Wednesday\n" ) ;
    if ( firstday == 3 )
        printf ( "Thursday\n" ) ;
    if ( firstday == 4 )
        printf ( "Friday\n" ) ;
    if ( firstday == 5 )
        printf ( "Saturday\n" ) ;
    if ( firstday == 6 )
        printf ( "Sunday\n" ) ;
    return 0 ;
}

## 更复杂的决策

[A] 如果 a = 10, b = 12, c = 0，求下表中表达式的值：

| 表达式 | 值 |
| --- | --- |
| a |= 6 && b > 5 | 1 |
| a == 9 || b < 3 | 0 |
| ! ( a < 10 ) | 1 |
| ! ( a > 5 && c ) | 1 |
| 5 && c != 1 | 1 |

[B] 以下程序的输出将是什么？

```
# include <stdio.h>
int main( )
{
   int i = 4, z = 12 ;
   if ( i = 5 || z > 50 )
      printf( "\nDean of students affairs\n" ) ;
   else
      printf( "Dosa\n" ) ;
   return 0 ;
}
```

输出：
Dean of students affairs

```
(b) # include <stdio.h>
int main()
{
 int i = 4, j = -1, k = 0, w, x, y, z ;
 w = i || j || k ;
 x = i && j && k ;
 y = i || j && k ;
 z = i && j || k ;
 printf ( "w = %d x = %d y = %d z = %d\n", w, x, y, z ) ;
 return 0 ;
}
```

输出：

w = 1 x = 0 y = 1 z = 1

```
(c) # include <stdio.h>
int main()
{
 int x = 20, y = 40, z = 45 ;
 if ( x > y && x > z )
 printf ( "biggest = %d\n", x ) ;
 else if ( y > x && y > z )
 printf ( "biggest = %d\n", y ) ;
 else if ( z > x && z > y )
 printf ( "biggest = %d\n", z ) ;
 return 0 ;
}
```

输出：

biggest = 45

```
(d) # include <stdio.h>
int main()
{
 int i = -4, j, num ;
 j = ( num < 0 ? 0 : num * num ) ;
 printf ( "%d\n", j ) ;
 return 0 ;
}
```

输出：
不可预测。num 未初始化

```
(e) # include <stdio.h>
int main()
{
 int k, num = 30;
 k = (num > 5 ? (num <= 10 ? 100 : 200) : 500) ;
 printf ("%d\n", num) ;
 return 0;
}
```

输出：
30

[C] 指出以下程序中的错误（如果有）：

```
(a) # include <stdio.h>
int main()
{
 char spy = 'a', password = 'z' ;
 if (spy == 'a' or password == 'z' )
 printf ( "All the birds are safe in the nest\n" ) ;
 return 0;
}
```

错误。'or' 不能用于组合条件。使用 ||。

```
(b) # include <stdio.h>
int main()
{
 int i = 10, j = 20;
 if ( i = 5 &&& if ( j = 10 )
 printf ( "Have a nice day\n" ) ;
 return 0;
}
```

错误。条件应为 if ( i == 5 && j == 10 )。

```
(c) # include <stdio.h>
int main()
{
 int x = 10, y = 20 ;
if ( x > 2 and y <= 50 ) ;
    printf ( "%d\n", x ) ;
return 0 ;
}
```

错误。将 and 替换为 && 以组合条件。

```
(d) # include <stdio.h>
int main()
{
    int x = 2 ;
    if ( x == 2 && x != 0 ) ;
        printf ( "Hello\n" ) ;
    else
        printf ( "Bye\n" ) ;
    return 0 ;
}
```

错误。if 语句不应以分号结尾。

```
(e) # include <stdio.h>
int main()
{
    int j = 65 ;
    printf ( " j >= 65 ? %d : %c\n", j, j ) ;
    return 0 ;
}
```

无错误。

```
(f) # include <stdio.h>
int main()
{
    int i = 10, j ;
    i >= 5 ? j = 10 : j = 15 ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
```

错误。需要左值。用括号括起 j = 10 和 j = 15 以消除错误。

```
# include <stdio.h>
int main( )
{
    int a = 5, b = 6 ;
    ( a = b ? printf( "%d\n", a ) ) ;
    return 0 ;
}
```

错误。? 运算符必须有匹配的 : 运算符。

```
# include <stdio.h>
int main( )
{
    int n = 9 ;
    ( n = 9 ? printf ( "Correct\n" ) : printf ( "Wrong\n" ) ) ;
    return 0 ;
}
```

错误。删除每个 printf( ) 后的分号。

## [D] 尝试以下问题：

(a) 如果通过键盘输入三角形的三边长度，编写一个程序来检查该三角形是等腰三角形、等边三角形、不等边三角形还是直角三角形。

程序：

```
/* Determine the type of triangle */
# include <stdio.h>
int main( )
{
    int s1, s2, s3, a, b, c ;
    printf ( "\nEnter three sides of a triangle: " ) ;
    scanf ( "%d %d %d", &s1, &s2, &s3 ) ;
    if ( s1 == s2 && s2 == s3 && s3 != s1 )
        printf ( "Scalene triangle\n" ) ;
    if ( ( s1 == s2 ) && ( s2 != s3 ) )
        printf ( "Isosceles triangle\n" ) ;
    if ( ( s2 == s3 ) && ( s3 != s1 ) )
        printf ( "Isosceles triangle\n" ) ;
    if (( s1 == s3 ) && ( s3 != s2 ))
        printf( "Isosceles triangle\n" );
    if ( s1 == s2 && s2 == s3 )
        printf( "Equilateral triangle\n" );
    a = ( s1 * s1 ) == ( s2 * s2 ) + ( s3 * s3 );
    b = ( s2 * s2 ) == ( s1 * s1 ) + ( s3 * s3 );
    c = ( s3 * s3 ) == ( s1 * s1 ) + ( s2 * s2 );
    if ( a || b || c )
        printf( "Right-angled triangle\n" );
    return 0;
}
```

(b) 在数字世界中，颜色以红绿蓝（RGB）格式指定，R、G、B 的值在 0 到 255 的整数范围内变化。在印刷出版中，颜色以青品红黄黑（CMYK）格式表示，C、M、Y、K 的值在 0.0 到 1.0 的实数范围内变化。编写一个程序，根据以下公式将 RGB 颜色转换为 CMYK 颜色：

白色 = Max(Red / 255, Green / 255, Blue / 255)

青色 = \left( \frac{White - Red / 255}{White} \right)

品红色 = \left( \frac{White - Green / 255}{White} \right)

黄色 = \left( \frac{White - Blue / 255}{White} \right)

黑色 = 1 - White

注意，如果 RGB 值均为 0，则 CMY 值均为 0，K 值为 1。

程序：

```
/* Color conversion from RGB to CMYK format */
# include <stdio.h>
int main( )
{
    float red, green, blue ;
    float white, cyan, magenta, yellow, black ;
    float max ;
    printf ( "\nEnter Red, Green, Blue values (0 to 255): " ) ;
    scanf ( "%f %f %f", &red, &green, &blue ) ;
    if ( red == 0 && green == 0 && blue == 0 )
    {
        cyan = magenta = yellow = 0 ;
        black = 1 ;
    }
    else
    {
        red = red / 255 ;
        green = green / 255 ;
        blue = blue / 255 ;
        max = red ;
        if ( green > max )
            if ( blue > max )
                max = blue ;
        max = blue ;
        white = max ;
        cyan = ( white - red ) / white ;
        magenta = ( white - green ) / white ;
        yellow = ( white - blue ) / white ;
        black = 1 - white ;
    }
    printf ( "CMYK = %f %f %f %f\n", cyan, magenta, yellow, black ) ;
    return 0 ;
}
```

(c) 某种钢材的等级根据以下条件评定：

- (i) 硬度必须大于 50
- (ii) 碳含量必须小于 0.7
- (iii) 抗拉强度必须大于 5600

等级如下：

- 如果满足所有三个条件，等级为 10
- 如果满足条件 (i) 和 (ii)，等级为 9
- 如果满足条件 (ii) 和 (iii)，等级为 8
- 如果满足条件 (i) 和 (iii)，等级为 7
- 如果只满足一个条件，等级为 6
- 如果没有满足任何条件，等级为 5

编写一个程序，要求用户输入所考虑钢材的硬度、碳含量和抗拉强度，并输出钢材的等级。

### 程序：

```
/* Check the grade of steel */
# include <stdio.h>
# include <stdlib.h>
int main()
{
    float hard, carbon, tensile ;
    printf ( "\nEnter Hardness of steel: " ) ;
    scanf ( "%f", &hard ) ;
    printf ( "\nEnter Carbon content: " ) ;
    scanf ( "%f", &carbon ) ;
    printf ( "\nEnter Tensile strength: " ) ;
    scanf ( "%f", &tensile ) ;
    if ( hard > 50 && carbon < 0.7 && tensile > 5600 )
    {
        printf ( "Grade 10\n" ) ;
        exit ( 0 ) ; /* Terminates the execution */
    }
    if ( hard > 50 && carbon < 0.7 && tensile <= 5600 )
    {
        printf ( "Grade 9\n" ) ;
        exit ( 0 ) ;
    }
    if ( hard <= 50 && carbon < 0.7 && tensile > 5600 )
    {
        printf ( "Grade 8\n" ) ;
        exit ( 0 ) ;
    }
    if ( hard > 50 && carbon >= 0.7 && tensile > 5600 )
    {
        printf ( "Grade 7\n" ) ;
        exit ( 0 ) ;
    }
    if ( hard > 50 || carbon < 0.7 || tensile > 5600 )
    {
        printf ( "Grade 6\n" ) ;
        exit ( 0 ) ;
    }
    printf ( "Grade 5\n" ) ;
    return 0 ;
}
```

(d) 身体质量指数（BMI）定义为人的体重（千克）与身高（米）平方的比值。编写一个程序，接收体重和身高，计算 BMI，并根据以下表格报告 BMI 类别：

| BMI 类别 | BMI |
| :--- | :--- |
| 饥饿 | < 15 |
| 厌食症 | 15.1 至 17.5 |
| 体重不足 | 17.6 至 18.5 |
| 理想 | 18.6 至 24.9 |
| 超重 | 25 至 25.9 |
| 肥胖 | 30 至 30.9 |
| 病态肥胖 | >= 40 |

程序：

```
/* Determine BMI category */
# include <stdio.h>
# include <math.h>
int main ( )
{
  float wt, ht, bmi ;
  printf ( "Enter weight in kg and height in meters: " ) ;
  scanf ( " %f %f ", &wt, &ht ) ;
  bmi = wt / ( ht * ht ) ;
  printf ( "Body Mass Index = %f\n", bmi ) ;
  if ( bmi < 15 )
    printf ( "BMI Category: Starvation\n" ) ;
  else if ( bmi < 17.5 )
    printf ( "BMI Category: Anorexic\n" ) ;
  else if ( bmi < 18.5 )
    printf ( "BMI Category: Underweight\n" ) ;





```c
else if (bmi < 25)
    printf("BMI Category: Ideal\n");
else if (bmi < 30)
    printf("BMI Category: Overweight\n");
else if (bmi < 40)
    printf("BMI Category: Obese\n");
else
    printf("BMI Category: Morbidly Obese\n");
return 0;
}
```

## [E] 回答以下问题：

- (a) 使用条件运算符确定：

  - (1) 通过键盘输入的字符是否为小写字母。

### 程序：

```c
/* Determine character case using conditional operators */
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter character");
    scanf("%c", &ch);
    ch >= 97 && ch <= 122 ? printf("Character is lower case\n") : printf("Character is not lower case\n");
    return 0;
}
```

- (2) 通过键盘输入的字符是否为特殊符号。

### 程序：

```c
/* Determine whether a character is a special symbol */
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter character: ");
    scanf("%c", &ch);
    ((ch >= 0 && ch <= 47) || (ch >= 58 && ch <= 64) ||
    (ch >= 91 && ch <= 96) || (ch >= 123)) ?
    printf("Character entered is a special symbol\n") :
    printf("Character entered is not a special symbol\n");
    return 0;
}
```

- (b) 编写一个程序，使用条件运算符确定通过键盘输入的年份是否为闰年。

### 程序：

```c
/* Determine whether a year is leap or not */
#include <stdio.h>
int main()
{
    int year;
    printf("Enter Year: ");
    scanf("%d", &year);
    year % 100 == 0 ? year % 400 == 0 ? printf(" Leap Year\n")
    : printf("Not a Leap Year\n") : (year % 4 == 0 ?
    printf("Leap Year\n") : printf("Not A Leap Year\n"));
    return 0;
}
```

- (c) 编写一个程序，找出通过键盘输入的三个数中的最大数。使用条件运算符。

### 程序：

```c
/* Determine greatest of 3 numbers using conditional operators */
#include <stdio.h>
int main()
{
    int n1, n2, n3, great;
    printf("\nEnter three numbers: ");
    scanf("%d %d %d", &n1, &n2, &n3);
    great = n1 > n2 ? (n1 > n3 ? n1 : n3) : (n2 > n3 ? n2 : n3);
    printf("Greatest number is: %d\n", great);
    return 0;
}
```

- (d) 编写一个程序，接收以度为单位的角度值，并检查该角度正弦和余弦的平方和是否等于 1。

### 程序：

```c
/* Determine whether sum of squares of sine and cosine of an angle
is equal to 1 */
#include <stdio.h>
#include <math.h>
int main()
{
    int n1, n2, n3;
    float angle, sum;
    printf("\nEnter angle in degrees: ");
    scanf("%f", &angle);
    angle = angle * 3.14 / 180;
    sum = pow(sin(angle), 2) + pow(cos(angle), 2);
    if (sum == 1)
        printf("sum of squares of sin & cos is equal to 1\n");
    else
        printf("sum of squares of sin & cos is not equal to 1\n");
    return 0;
}
```

- (e) 使用条件运算符重写以下程序。

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary");
    scanf("%f", &sal);
    if (sal > 25000 && sal <= 40000)
        printf("Manager\n");
    else
        if (sal >= 15000 && sal < 25000)
            printf("Accountant\n");
        else
            printf("Clerk\n");
    return 0;
}
```

### 程序：

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary");
    scanf("%f", &sal);
    (sal >= 25000 && sal <= 40000 ? printf("Manager\n") :
    (sal >= 15000 && sal <= 25000 ? printf("Accountant\n") :
    printf("Clerk\n")));
    return 0;
}
```

## 循环控制指令

### [A] 以下程序的输出将是什么？

```c
#include <stdio.h>
int main()
{
    int i = 1;
    while (i <= 10) ;
    {
        printf("%d\n", i);
        i++;
    }
    return 0;
}
```

输出：

无输出。由于 while 末尾有分号，导致无限 while 循环。

```c
#include <stdio.h>
int main()
{
    int x = 4, y, z;
    y = -x;
    z = x--;
    printf("%d %d %d\n", x, y, z);
    return 0;
}
```

输出：

2 3 3

- (c)

```c
#include <stdio.h>
int main()
{
    int x = 4, y = 3, z;
    z = x-- - y;
    printf("%d %d %d\n", x, y, z);
    return 0;
}
```

输出：

3 3 1

- (d)

```c
#include <stdio.h>
int main()
{
    while ('a' < 'b')
        printf(" malayalam is a palindrome\n");
    return 0;
}
```

输出：

'malayalam is a palindrome' 将被无限打印。

- (e)

```c
#include <stdio.h>
int main()
{
    int i;
    while (i = 10)
    {
        printf("%d\n", i);
        i = i + 1;
    }
    return 0;
}
```

输出：

10 将被无限打印。

- (f)

```c
#include <stdio.h>
int main()
{
    float x = 1.1;
    while (x == 1.1)
    {
        printf("%f\n", x);
        x = x - 0.1;
    }
    return 0;
}
```

输出：

无输出。由于 **浮点型** 变量与 **双精度型** 常量进行比较，条件不会被满足。

### [B] 尝试回答以下问题：

- (a) 使用 **while** 循环编写一个程序，打印所有 ASCII 值及其对应的字符。ASCII 值范围从 0 到 255。

### 程序：

```c
/* Print ASCII values and their corresponding characters */
#include <stdio.h>
int main()
{
    int i = 0;
    while (i <= 255)
    {
        printf("%d %c\n", i, i);
        i++;
    }
    return 0;
}
```

- (b) 编写一个程序，打印 1 到 500 之间的所有阿姆斯壮数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯壮数。例如，153 = (1 * 1 * 1) + (5 * 5 * 5) + (3 * 3 * 3)。

### 程序：

```c
/* Generate all Armstrong numbers between 1 & 500 */
#include <stdio.h>
int main()
{
    int i = 1, a, b, c;
    printf("Armstrong numbers between 1 & 500 are:\n");
    while (i <= 500)
    {
        a = i % 10; /* extract last digit */
        b = i % 100;
        b = (b - a) / 10; /* extract second digit */
        c = i / 100; /* extract first digit */
        if ((a * a * a) + (b * b * b) + (c * c * c) == i)
            printf("%d\n", i);
        i++;
    }
    return 0;
}
```

- (c) 编写一个计算机与用户之间进行的火柴棒游戏程序。你的程序应确保计算机始终获胜。游戏规则如下：

  - 共有 21 根火柴棒。
  - 计算机要求玩家拿 1、2、3 或 4 根火柴棒。
  - 玩家拿完后，计算机进行拿取。
  - 谁被迫拿走最后一根火柴棒，谁就输掉游戏。

### 程序：

```c
/* Match stick game */
#include <stdio.h>
int main()
{
    int m = 21, p, c;
    while (1)
    {
        printf("\n\nNo. of matches left = %d\n", m);
        printf("Pick up 1, 2, 3 or 4 matches : ");
        scanf("%d", &p);
        if (p > 4 || p < 1)
            continue;

        m = m - p;
        printf("No. of matches left = %d\n", m);
        c = 5 - p;
        printf("Out of which computer picked up %d\n", c);
        m = m - c;
        if (m == 1)
        {
            printf("Number of matches left %d\n\n", m);
            printf("You lost the game !!\n");
            break;
        }
    }
    return 0;
}
```

- (d) 编写一个程序，根据用户意愿输入数字。最后应显示输入的正数、负数和零的个数。

### 程序：

```c
/* Count number of positives, negatives and zeros */
#include <stdio.h>
int main()
{
    int pos, neg, zero, num;
    char ans = 'Y';
    pos = neg = zero = 0;
    while (ans == 'Y' || ans == 'y')
    {
        printf("\nEnter a number. ");
        scanf("%d", &num);
        if (num == 0)
            zero++;
        if (num > 0)
            pos++;
        if (num < 0)
            neg++;
        fflush(stdin); // clears standard input stream
        printf("\nDo you want to continue ? ");
        scanf("%c", &ans);
    }
    printf("You entered %d positive number(s)\n", pos);
    printf("You entered %d negative number(s)\n", neg);
    printf("You entered %d zero(s)\n", zero);
    return 0;
}
```

- (e) 编写一个程序，接收一个整数并求其八进制等价数。
提示：要获得整数的八进制等价数，需不断将其除以 8，直到被除数不再为零，然后将得到的余数按逆序写出。

### 程序：

```c
/* Find octal equivalent of a number */
#include <stdio.h>
#include <math.h>
int main()
{
    int n1, n2, rem, oct, p;
    printf("\nEnter any number. ");
    scanf("%d", &n1);
    n2 = n1;
    p = oct = 0;
    while (n1 > 0)
    {
        rem = n1 % 8;
        n1 = n1 / 8;
        oct = oct + rem * pow(10.0, p);
        p++;
    }
    printf("The octal equivalent of %d is %d\n", n2, oct);
    return 0;
}
```

- (f) 编写一个程序，求一组数字的范围。范围是列表中最小数与最大数之差。





## 程序：

```c
/* Program to find the range of a set of numbers */
#include <stdio.h>
int main()
{
    int n, no, flag, small, big, range ;
    flag = 0 ;
    printf( "\nHow many numbers are there in a set? " ) ;
    scanf( "%d", &n ) ;
    while ( n > 0 )
    {
        printf( "\nEnter no: " ) ;
        scanf( "%d", &no ) ;
        if ( flag == 0 )
        {
            small = big = no ;
            flag = 1 ;
        }
        else
        {
            if ( no > big )
                big = no ;
            if ( no < small )
                small = no ;
        }
        n-- ;
    }
    if ( small < 0 )
        range = small + big ;
    else
        range = big - small ;
    if ( range < 0 )
        range = range * -1 ;
    printf( "\nThe range of given set of numbers is %d\n", range ) ;
    return 0 ;
}
```

## 第六章

### 更复杂的循环

### [A] 回答以下问题：

- (a) break 语句用于退出：
  - 1. if 语句
  - 2. for 循环
  - 3. 程序
  - 4. main() 函数

  答案：
  - (2) for 循环

- (b) 当我们希望循环内的语句必须执行时，do-while 循环很有用：
  - 1. 只执行一次
  - 2. 至少执行一次
  - 3. 执行多次
  - 4. 以上都不是

  答案：
  - (2) 至少执行一次

- (c) 在 do-while 循环中，初始化、测试和循环体执行的顺序是什么？
  - 1. 初始化、执行循环体、测试
  - 2. 执行循环体、初始化、测试
  - 3. 初始化、测试、执行循环体
  - 4. 以上都不是

  答案：
  - 1. 初始化、执行循环体、测试

- (d) 以下哪项不是无限循环？

```c
1. int i = 1 ;
   while ( 1 )
   {
   i++ ;
   }

2. for ( ; ; ) ;

3. int True = 0, false ;
   while ( True )
   {
   False = 1 ;
   }

4. int y, x = 0 ;
   do
   {
   y = x ;
   } while ( x == 0 ) ;
```

答案：
- 3

- (e) 以下哪些语句对于下面的程序是正确的？

```c
#include <stdio.h>
int main()
{
int x = 10, y = 100 % 90 ;
for ( i = 1 ; i <= 10 ; i++ ) ;
if ( x <= y )
printf ( "x = %d y = %d\n", x, y ) ;
return 0 ;
}
```

- (1) printf() 函数被调用 10 次。
- (2) 程序将输出 x = 10 y = 10。
- (3) if ( x <= y ) 后面的 ; 不会产生错误。
- (4) 程序不会产生任何输出。
- (5) printf() 函数被无限次调用。

答案：
- (2) 程序将输出 x = 10 y = 10。

- (f) 关于 C 程序中使用的 for 循环，以下哪项陈述是正确的？

- (1) for 循环比 while 循环快。
- (2) 使用 for 循环能做的所有事情，也都可以使用 while 循环来完成。
- (3) for ( ; ; ) 实现一个无限循环。
- (4) 如果我们希望循环中的语句至少执行一次，可以使用 for 循环。
- (5) for 循环比 do-while 循环快。

答案：
- (2), (3), (4)。

### [B] 尝试以下问题：

- (a) 编写一个程序，打印用户输入的数字的乘法表。表格应以以下形式显示：

  29 * 1 = 29
  29 * 2 = 58
  ...

  程序：

  ```c
  /* Generate and print table of a given number */
  #include <stdio.h>
  int main()
  {
      int i, num ;
      printf ( "\nEnter the number: " ) ;
      scanf ( "%d", &num ) ;
      for ( i = 1 ; i <= 10 ; i++ )
          printf ( "%d * %d = %d\n", num, i, num * i ) ;
      return 0 ;
  }
  ```

- (b) 根据一项研究，一个人的近似智力水平可以使用以下公式计算：
  i = 2 + ( y + 0.5 x )

  编写一个程序，生成 i、y 和 x 的值表，其中 y 从 1 变化到 6，对于每个 y 值，x 从 5.5 变化到 12.5，步长为 0.5。

  程序：

  ```c
  /* Generate and print intelligence table */
  #include <stdio.h>
  int main ( )
  {
  	int y ;
  	float i, x ;
  	for ( y = 1 ; y <= 6 ; y++ )
  	{
  		for ( x = 5.5 ; x <= 12.5 ; x += 0.5 )
  		{
  			i = 2 + ( y + 0.5 * x ) ;
  			printf ( "y = %d, x = %f, i = %f\n", y, x, i ) ;
  		}
  	}
  	return 0 ;
  }
  ```

- (c) 当年利率为 r %、每年复利 q 次、持续 n 年时，本金 p 会根据以下公式复利为金额 a：

  a = p (1 + r / q) ^ nq

  编写一个程序，读取 10 组 p、r、n 和 q，并计算相应的 a。

  程序：

  ```c
  /* Compound interest calculation */
  #include <stdio.h>
  #include <math.h>
  int main ( )
  {
  float q, r, n, p, a;
  int i;
  for (i = 1; i <= 10; i++)
  {
      printf( "\nEnter the principal amount." );
      scanf( "%f", &p );
      printf( "\nEnter the rate of interest." );
      scanf( "%f", &r );
      printf( "\nEnter the number of years: " );
      scanf( "%f", &n );
      printf( "\nEnter the compounding period: " );
      scanf( "%f", &q );
      a = p * pow( (1 + (r / q)), (n * q) );
      printf( "\n\nTotal amount = %f\n", a );
  }
  return 0;
  }
  ```

- (d) 自然对数可以通过以下级数近似。

  \(\frac{x-1}{x} + \frac{1}{2}\left(\frac{x-1}{x}\right)^2 + \frac{1}{2}\left(\frac{x-1}{x}\right)^3 + \frac{1}{2}\left(\frac{x-1}{x}\right)^4 + ....\)

  如果 x 通过键盘输入，编写一个程序来计算该级数前七项的和。

  程序：

  ```c
  /* Compute natural logarithm */
  #include <stdio.h>
  #include <math.h>
  int main()
  {
      int x, i;
      float result = 0;
      printf( "\nEnter the value of x: " );
      scanf( "%d", &x );
      for (i = 1; i < 7; i++)
      {
          if (i == 1)
              result = result + pow ( ( x - 1.0 ) / x, i );
          else
              result = result + ( 1.0 / 2 ) * pow ( ( x - 1.0 ) / x, i );
      }
      printf ( "\nLog ( %d ) = %f\n", x, result );
      return 0;
  }
  ```

- (e) 编写一个程序，生成所有边长小于或等于 30 的勾股三元组。

  程序：

  ```c
  /* Generate Pythagorean Triplets */
  #include <stdio.h>
  int main()
  {
  int i, j, k ;
  for ( i = 1 ; i <= 30 ; i++ )
  {
  for ( j = 1 ; j <= 30 ; j++ )
  {
  for ( k = 1 ; k <= 30 ; k++ )
  {
  if ( i * i + j * j == k * k )
  printf ( "%d %d %d\n", i, j, k );
  }
  }
  }
  return 0 ;
  }
  ```

- (f) 一个城镇今天的人口是 100000。过去 10 年里，人口以每年 10% 的稳定速度增长。编写一个程序，确定过去十年中每年末的人口。

  程序：

  ```c
  /* Determine population growth over last decade */
  #include <stdio.h>
  #include <math.h>
  int main()
  {
   int pop, n;
   float p, r;
   r = 10 ;
   p = 100000 ;
   for ( n = 1 ; n <= 10 ; n++ )
   {
   pop = p / pow ( ( 1 + r / 100 ), n ) ;
   printf ( "Population %d years ago = %d\n", n, pop ) ;
   }
   return 0 ;
  }
  ```

- (g) 拉马努扬数（1729）是最小的可以表示为两个立方数之和的两种不同方式的数——1729 可以表示为 1³ + 12³ 和 9³ + 10³。编写一个程序，打印合理限度内所有这样的数。

  程序：

  ```c
  /* Generate Ramanujan numbers */
  #include <stdio.h>
  int main()
  {
   int i, j, k, l ;
   for ( i = 1 ; i <= 30 ; i++ )
   {
   for ( j = 1 ; j <= 30 ; j++ )
   {
   for ( k = 1 ; k <= 30 ; k++ )
   {
   for ( l = 1 ; l <= 30 ; l++ )
   {
   if ( i == j && i == k && i == l ) &&
   ( j == i && j == k && j == l ) &&
   ( k == i && k == j && k == l ) &&
   ( l == i && l == j && l == k ) )
   {
   if ( i * i * i + j * j * j == k * k * k + l * l * l )
   printf ( "%d %d %d %d\n", i, j, k, l ) ;
   }
   }
   }
   }
   }
   }
   } }
 } }
return 0 ;
}
  ```

- (h) 编写一个程序，打印一天 24 小时，并加上合适的后缀，如 AM、PM、正午和午夜。

  程序：

  ```c
  /* Print hours of the day with suitable suffixes */
  #include <stdio.h>
  int main()
  {
      int hour ;
      for ( hour = 0 ; hour <= 23 ; hour++ )
      {
          if ( hour == 0 )
          {
              printf ( "12 Midnight\n" ) ;
              continue ;
          }
          if ( hour < 12 )
              printf ( "%d AM\n", hour ) ;
          if ( hour == 12 )
              printf ( "12 Noon\n" ) ;
          if ( hour > 12 )
              printf ( "%d PM\n", hour % 12 ) ;
      }
      return 0 ;
  }
  ```



(i) 编写一个程序以产生以下输出：

1
2   3
4   5   6
7   8   9   10

## 程序：

```c
/* Produce the given pattern */
# include <stdio.h>
int main()
{
int i, j, k, l, sp ;
sp = 20 ;
for ( i = 10, k = 1 ; i < 5 ; i++ )
{
    for ( l = 1 ; l <= sp ; l++ )
    printf ( " " ) ;
    sp = 2 ;
    for ( j = 1 ; j <= i ; j++, k++ )
    printf ( " %d ", k ) ;
    printf ( "\n" ) ;
}
return 0 ;
}
```

## 第七章

### 分支控制语句

### [A] 以下程序的输出将是什么？

- (a)
```c
# include <stdio.h>
int main()
{
    char suit = 3 ;
    switch ( suit )
    {
        case 1 :
            printf ( "Diamond\n" ) ;
        case 2 :
            printf ( "Spade\n" ) ;
        default :
            printf ( "Heart\n" ) ;
    }
    printf ( "I thought one wears a suit\n" ) ;
    return 0 ;
}
```

输出：
红心
我以为一个人要穿西装

- (b)
```c
# include <stdio.h>
int main ()
{
    int c = 3 ;
    switch ( c )
    {
        case '3' :
            printf ( "You never win the silver prize\n" ) ;
            break ;
        case 3 :
            printf ( "You always lose the gold prize\n" ) ;
            break ;
        default :
            printf ( "Of course provided you win a prize\n" ) ;
    }
    return 0 ;
}
```

输出：
你总是失去金奖

- (c)
```c
# include <stdio.h>
int main( )
{
    int i = 3 ;
    switch ( i )
    {
        case 0 :
            printf ( "Customers are dicey\n" ) ;
        case 1 + 2 :
            printf ( "Markets are pricey\n" ) ;
        case 4 / 2 :
            printf ( "Investors are moody\n" ) ;
    }
    return 0 ;
}
```

输出：
市场物价高昂

- (d)
```c
# include <stdio.h>
int main( )
{
    int k ;
    float j = 2.0 ;
    switch ( k + j + 1 )
    {
        case 3 :
            printf ( "Trapped\n" ) ;
            break ;
        default :
            printf ( "Caught!\n" ) ;
    }
    return 0 ;
}
```

输出：

被困住

- (e)
```c
# include <stdio.h>
int main( )
{
    int ch = 'a' + 'b' ;
    switch ( ch )
    {
        case 'a' :
        case 'b' :
            printf ( "Look at 10 ideas, 11th will occur to you\n" ) ;
        case 'A' :
            printf ( "If you have a good idea, project it\n" ) ;
        case 'b' + 'a' :
            printf ( "Have ideas, will fly\n" ) ;
    }
    return 0 ;
}
```

输出：

你输入了a和b

### [B] 指出以下程序中的错误（如果有）：

- (a)
```c
# include <stdio.h>
int main( )
{
    int suit = 1 ;
    switch ( suit ) ;
    {
        case 0 ;
            printf ( "Club\n" ) ;
        case 1 ;
            printf ( "Diamond\n" ) ;
    }
    return 0 ;
}
```

错误。switch语句后以及case 0和case 1后都有分号。

- (b)
```c
# include <stdio.h>
int main( )
{
    int temp ;
    scanf ( "%d", &temp ) ;
    switch ( temp )
    {
        case ( temp <= 20 ) :
            printf ( "Oooooohhhh!! Damn cool! \n" ) ;
        case ( temp > 20 && temp <= 30 ) :
            printf ( "Rain rain here again \n" ) ;
        case ( temp > 30 && temp <= 40 ) :
            printf ( "Wish I am on Everest\n" ) ;
        default :
            printf ( "Good old Nagpur weather\n" ) ;
    }
    return 0 ;
}
```

错误。关系运算符不能用于case中。

- (c)
```c
# include <stdio.h>
int main( )
{
    float a = 3.5 ;
    switch ( a )
    {
        case 0.5 :
            printf ( "The art of C" ) ;
            break ;
        case 1.5 :
            printf ( "The spirit of C\n" );
            break ;
        case 2.5 :
            printf ( "See through C\n" ) ;
            break ;
    }
    return 0 ;
}
```

错误。浮点数不能用于case中。

- (d)
```c
# include <stdio.h>
int main()
{
int a = 3, b = 4, c ;
c = b - a ;
switch ( c )
{
case 1 || 2 :
    printf ( "God give me a chance to change things\n" ) ;
    break ;
case a || b :
    printf ( "God give me chance to run my show\n" ) ;
    break ;
}
return 0 ;
}
```

错误。case需要常量表达式。逻辑运算符不能用于case中。

### [C] 编写一个程序，使用switch查找学生的加分。用户应输入学生获得的等级以及他不及格的科目数量。使用以下逻辑：

- 如果学生获得一等成绩且不及格科目超过3门，则不获得任何加分。否则，每门科目获得5分加分。
- 如果学生获得二等成绩且不及格科目超过2门，则不获得任何加分。否则，每门科目获得4分加分。
- 如果学生获得三等成绩且不及格科目超过1门，则不获得任何加分。否则，获得5分加分。

## 程序：

```c
/* Determine the grace marks obtained by student */
# include <stdio.h>

int main()
{
    int c, sub ;

    printf ( "\nEnter the class and number of subjects failed : " ) ;
    scanf ( "%d %d", &c, &sub ) ;

    switch ( c )
    {
        case 1 :
            if ( sub <= 3 )
                printf ( "Student gets total of %d grace marks\n",
                        5 * sub ) ;
            else
            {
                printf ( "No grace marks\n" ) ;
                break ;
            }

        case 2 :
            if ( sub <= 2 )
                printf ( "Student gets total of %d grace marks\n",
                        4 * sub ) ;
            else
            {
                printf ( "No grace marks\n" ) ;
                break ;
            }

        case 3 :
            if ( sub == 1 )
                printf ( "Student gets 5 grace marks\n" ) ;
            else
                printf ( "No grace marks\n" );
                break ;
        default :
            printf ( "Wrong class entered\n" );
    }
    return 0 ;
}
```

## 第八章

### 函数

### [A] 指出以下程序中的错误（如果有）：

- (a)
```c
# include <stdio.h>
int addmult ( int, int )
int main()
{
    int i = 3, j = 4, k, l ;
    k = addmult ( i, j ) ;
    l = addmult ( i, j ) ;
    printf ( "%d %d\n", k, l ) ;
    return 0 ;
}
int addmult ( int x, int y )
{
    int u, v ;
    u = x + y ;
    v = x * y ;
    return ( u, v ) ;
}
```

错误。**addmult( )**原型声明中缺少分号。此外，函数一次不能返回两个值。

- (b)
```c
# include <stdio.h>
int main()
{
    int a ;
    a = message() ;
    return 0 ;
}
void message()
{
    printf("Learn from him online at ykanetkar.com\n") ;
    return ;
}
```

错误。**message()**的原型缺失。

- (c)
```c
# include <stdio.h>
int main()
{
    float a = 15.5 ;
    char ch = 'C' ;
    printf ( a, ch ) ;
    return 0 ;
}
printf ( a, ch )
{
    printf ( "%c %c\n", a, ch ) ;
}
```

错误。在函数**printf()**中，**a**和**ch**应分别声明为**float**和**char**。

- (d)
```c
# include <stdio.h>
int main()
{
    let_us_c()
    {
        printf ( "Learn C online...\n" ) ;
        printf ( "At ykanetkar.com\n" ) ;
    }
    return 0 ;
}
```

错误。一个函数不能定义在另一个函数内部。

### [B] 判断以下陈述是真还是假：

- (a) 程序中常用的变量可供所有函数使用。

答案：错误

- (b) 要将控制权返回给调用函数，必须使用关键字return。
答案：错误

- (c) 不同函数中可以使用相同的变量名而不会发生冲突。
答案：正确

- (d) 每个被调用的函数必须包含return语句。
答案：错误

- (e) 一个函数可以包含多个return语句。
答案：正确

- (f) 函数中的每个return语句可以返回不同的值。
答案：正确

- (g) 即使不向函数传递任何参数且函数不返回任何值，函数仍然有用。
答案：正确

- (h) 不同函数可以使用相同的名称而不会发生冲突。
答案：错误

- (i) 一个函数可以从任何其他函数中被调用多次。
答案：正确

### [C] 回答以下问题：

(a) 通过键盘输入任意年份。编写一个函数来确定该年份是否为闰年。

程序：

```c
/* Using a function, determine whether a year is leap year or not */
# include <stdio.h>
void leapyear ( int );
int main ( )
{



```c
int year ;
printf ( "\nEnter year: " ) ;
scanf ( "%d", &year ) ;
leapyear ( year ); /* Function call */
return 0 ;
}
void leapyear ( int year )
{
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
printf ( "%d is leap year\n", year ) ;
else
printf ( "%d is not a leap year\n", year ) ;
}
```

- (b) 通过键盘输入一个正整数。编写一个函数来获取该数的质因数。

例如，24 的质因数是 2、2、2 和 3，而 35 的质因数是 5 和 7。

### 程序：

```c
/* Obtain prime factors of a number */
# include <stdio.h>
void main()
{
int num ;
printf ( "Enter Number: " ) ;
scanf ( "%d", &num ) ;
prime ( num ); /* Function call */
return 0 ;
}
void prime ( int num )
{
int i = 2 ;
printf ( "Prime factors of %d are ", num ) ;
while ( num != 1 )
{
if ( num % i == 0 )
printf ( "%d ", i ) ;
else
{
    i++;
    continue ;
}
num = num / i ;
}
}
```

## 第九章
### 指针

### [A] 以下程序的输出结果是什么？

```c
# include <stdio.h>
void fun ( int, int ) ;
int main( )
{
    int i=5, j=2 ;
    fun ( i, j ) ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
void fun ( int i, int j )
{
    i = i * i ;
    j = j * j ;
}
```

输出：
5 2

```c
# include <stdio.h>
void fun ( int * , int * ) ;
int main( )
{
    int i=5, j=2 ;
    fun ( &i, &j ) ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
void fun ( int *i, int *j )
{
    *i = *i * *i ;
    *j = *j * *j ;
}
```

输出：
25 4

- (c)
```c
# include <stdio.h>
int main()
{
 float a = 13.5 ;
 float *b, *c;
 b = &a ; /* suppose address of a is 1006 */
 c = b;
 printf ( "%u %u %u\n", &a, b, c ) ;
 printf ( "%f %f %f %f %f\n", a, *(&a), *&a, b, *c ) ;
 return 0;
 }
```

输出：
1006 1006 1006
13.500000 13.500000 13.500000 13.500000 13.500000

注意：您可能会得到其他地址，而不是 1006

### [B] 指出以下程序中的错误（如果有）：

- (a)
```c
# include <stdio.h>
int main()
{
 float p = 23.24 ;
 int *q, **r;
 q = &p;
 r = &q;
 printf ( "%f %f\n", *q, **r ) ;
 return 0;
 }
```

错误。q 应声明为 float 指针，r 应声明为指向 float 指针的指针。

- (b)
```c
# include <stdio.h>
int main()
{
char ch = 'A' ;
int k = 35 ;
float a = 3.14 ;
printf ( "%p %p %p\n", &ch, &k, &a ) ;
return 0 ;
}
```

无错误。

- (c)
```c
# include <stdio.h>
void function ( int * );
int main()
{
int i = 35, *z ;
z = function ( &i ) ;
printf ( "%d\n", z ) ;
return 0 ;
}
void function ( int *m )
{
return ( m + 2 ) ;
}
```

错误。不允许的类型。

### [C] 尝试以下问题：

- (a) 给定三个变量 x、y、z，编写一个函数将它们的值向右循环移位。换句话说，如果 x = 5，y = 8，z = 10，循环移位后 y = 5，z = 8，x = 10。使用变量 a、b、c 调用该函数以循环移位值。

### 程序：

```c
/* Circular shifting of values */
# include <stdio.h>
void fun ( int, int, int ) ;
int main()
{
int x, y, z ;
printf ( "Enter the values x, y, z:\n" ) ;
scanf ( "%d%d%d", &x, &y, &z ) ;
printf ( "\nValues of x, y & z entered." ) ;
printf ( "\nx = %d\ty = %d\tz = %d\n", x, y, z ) ;
fun ( x, y, z ) ;
return 0 ;
}
/* Function to shift values of x, y & z */
void fun ( int x, int y, int z )
{
    int i, t ;
    for ( i = 0 ; i < 2 ; i++ )
    {
        t = z ;
        z = y ;
        y = x ;
        x = t ;
        printf ( "\nAfter right shifting %d time(s):\n", i + 1 ) ;
        printf ( "x = %d\ty = %d\tz = %d\n", x, y, z ) ;
    }
}
```

- (b) 定义一个函数，接收以千克为单位的商品重量，并返回等效的克、吨和磅重量。从 main() 调用该函数并在 main() 中打印结果。

### 程序：

```c
/* Weight conversion program */
# include <stdio.h>
void convert ( float, float *, float *, float * ) ;
int main( )
{
    float kg, gm, ton, pound ;
    printf ( "\nEnter weight in Kilograms: " ) ;
    scanf ( "%f", &kg ) ;
    convert ( kg, &gm, &ton, &pound ) ;
    printf ( "Kg = %f\n ", kg ) ;
    printf ( "Gm = %f Tonne = %f Pounds = %f\n", gm, ton, pound ) ;
    return 0 ;
}
void convert ( float kg, float *g, float *t, float *p )
{
*g = kg * 1000 ;
*t = kg * 0.001 ;
*p = kg * 2.204 ;
}
```

- (c) 定义一个函数来计算两点之间的距离，并使用它来开发另一个函数，该函数将计算顶点为 A(x1, y1)、B(x2, y2) 和 C(x3, y3) 的三角形的面积。使用这些函数开发一个函数，如果点 (x, y) 位于三角形 ABC 内部，则返回值 1，否则返回值 0。如果按照按引用传递原则开发这些函数，您会获得任何优势吗？

### 程序：

```c
/* Calculate distance between two points and use the function
to calculate area of triangle given its three vertices */
# include <stdio.h>
# include <math.h>

float distance ( int x1, int y1, int x2, int y2 ) ;
float area ( ) ;
int main()
{
    int x1, x2, y1, y2 ;
    float z, x ;
    printf ( "\nEnter the co-ordinates of two points : " ) ;
    scanf ( "%d%d%d%d", &x1, &y1, &x2, &y2 ) ;
    z = distance ( x1, y1, x2, y2 ) ;
    printf ( "\nDistance between Two points = %f\n", z ) ;
    x = area() ;
    printf ( "\nArea of the triangle = %f\n", x ) ;
    return 0 ;
}

/* Function to calculate distance */
float distance ( int x1, int y1, int x2, int y2 )
{
    float m, d ;
    m = pow ( ( x2 - x1 ), 2 ) + pow ( ( y2 - y1 ), 2 ) ;
    d = sqrt ( m ) ;
    return d ;
}
/* Get vertices of triangle */
float area()
{
    float triarea ( float, float, float ) ;
    float a, b, c, d ;
    int x1, x2, x3, x4, y1, y2, y3, y4 ;
    float area1, area2, area3, totalarea ;
    float a1, b1, c1 ;
    printf ( "\nEnter the co-ordinates of three points : " ) ;
    scanf ( "%d%d%d%d%d%d", &x1, &y1, &x2, &y2, &x3, &y3 ) ;
    printf ( "\nEnter the co-ordinates of one more point : " ) ;
    scanf ( "%d%d", &x4, &y4 ) ;
    a = distance ( x1, y1, x2, y2 ) ;
    b = distance ( x1, y1, x3, y3 ) ;
    c = distance ( x2, y2, x3, y3 ) ;
    d = triarea ( a, b, c ) ;
    a1 = distance ( x1, y1, x4, y4 ) ;
    b1 = distance ( x2, y2, x4, y4 ) ;
    c1 = distance ( x3, y3, x4, y4 ) ;
    area1 = triarea ( a, a1, b1 ) ;
    area2 = triarea ( b, a1, c1 ) ;
    area3 = triarea ( c, b1, c1 ) ;
    totalarea = area1 + area2 + area3 ;
    if ( ( totalarea - d ) <= 0.0009 )
        printf ( "\nPoint ( %d, %d ) is inside Triangle\n", x4, y4 ) ;
    else
        printf ( "\nPoint ( %d, %d ) lies outside Triangle\n", x4, y4 ) ;
    return d ;
}
/* Function to calculate area from a formula */
float triarea ( float a, float b, float c )
{
    float s, m, x ;
    s = ( a + b + c ) / 2 ;
    m = s * ( s - a ) * ( s - b ) * ( s - c ) ;
    x = sqrt ( m ) ;
    return ( x ) ;
}
```

由于 distance()、area() 和 triarea() 在调用时都只返回一个值，因此使用按引用传递原则没有明显优势。

## 递归

### [A] 以下程序的输出结果是什么？

- (a)
```c
# include <stdio.h>
int main()
{
    printf ( "I C, you C, we all C\n" );
    main() ;
    return 0 ;
}
```

输出：
该消息将无限期打印。

- (b)
```c
# include <stdio.h>
# include <stdlib.h>
int main()
{
    int i = 0 ;
    i++ ;
    if ( i <= 5 )
    {
    printf ( "C adds wings to your thoughts\n" ) ;
    exit ( 0 ) ;
    main() ;
    }
    return 0 ;
}
```

输出：
C 为您的思想增添翅膀

### [B] 尝试以下问题：

- (a) 通过键盘输入一个正整数，编写一个函数来查找该数的二进制等效值：

  - (1) 不使用递归
  - (2) 使用递归

### 程序：

```c
/* Binary equivalent of a decimal number */
# include <stdio.h>
int binary ( int ) ;
int main( )
{
    int num ;
    printf ( "\nEnter the number: " ) ;
    scanf ( "%d", &num ) ;
    binary ( num ) ; /* Function call */
    return 0 ;
}
/* function to convert decimal to binary */
int binary ( int n )
{
    int r ;
    r = n % 2 ;
    n = n / 2 ;
    if ( n == 0 )
    {
        printf ( "\nThe binary equivalent is %d", r ) ;
        return ( r ) ;
    }
    else
    {
        binary ( n ) ; /* Recursive call */
        printf ( "%d", r ) ;
    }
}
```

- (b) 编写一个递归函数来获取前 25 个自然数的累加和。





## Program:

```c
/* Program to obtain running sum of natural numbers */
# include <stdio.h>
int getsun ( int ) ;
int main()
{
    int s ;
    s = getsun ( 0 ) ;
    printf ( "The sum of first 25 natural numbers is %d\n", s ) ;
    return 0 ;
}
int getsun ( int n )
{
    int sum = 0 ;
    if ( n == 25 )
        return sum ;
    sum = n + getsun ( ++n ) ;
    return ( sum ) ;
}
```

(c) 有三个标记为 A、B 和 C 的柱子。四个盘子放在柱子 A 上。最底部的盘子最大，盘子大小依次递减，最顶部的盘子最小。游戏的目标是将盘子从柱子 A 移动到柱子 C，使用柱子 B 作为辅助柱。游戏规则如下：

- (1) 每次只能移动一个盘子，且必须是某个柱子上的顶部盘子。

- (2) 不能将较大的盘子放在较小的盘子之上。

编写一个程序，打印出盘子应移动的顺序，使得柱子 A 上的所有盘子最终都转移到柱子 C。

## Program:

```c
#include <stdio.h>
void move( int, char, char, char );
int main()
{
    int n = 4 ;
    move ( n, 'A', 'B', 'C' ) ;
    return 0 ;
}

void move ( int n, char sp, char ap, char ep )
{
    if ( n == 1 )
        printf ( "Move from %c to %c\n", sp, ep ) ;
    else
    {
        move ( n - 1, sp, ep, ap ) ;
        move ( 1, sp, ap, ep ) ;
        move ( n - 1, ap, sp, ep ) ;
    }
}
```

## 第十一章

### 数据类型回顾

### [A] 以下程序的输出将是什么？

```c
(a) # include <stdio.h>
int i = 0 ;
void val() ;
int main()
{
    printf ( "main's i = %d\n", i ) ;
    i++ ;
    val() ;
    printf ( "main's i = %d\n", i ) ;
    val() ;
    return 0 ;
}

void val()
{
    i = 100 ;
    printf ( "val's i = %d\n", i ) ;
    i++ ;
}
```

输出：

main's i = 0
val's i = 100
main's i = 101
val's i = 100

```c
(b) # include <stdio.h>
int main()
{
    static int count = 5 ;
    printf ( "count = %d\n", count-- ) ;
    if ( count != 0 )
        main() ;
    return 0 ;
}
```

输出：
count = 5
count = 4
count = 3
count = 2
count = 1

```c
(c) # include <stdio.h>
void func() ;
int main()
{
    func() ; func() ;
    return 0 ;
}
void func()
{
    auto int i = 0 ;
    register int j = 0 ;
    static int k = 0 ;
    i++ ; j++ ; k++ ;
    printf ( " %d %d %d\n", i, j, k ) ;
}
```

输出：
1 1 1
1 1 2

```c
(d) # include <stdio.h>
int x = 10 ;
int main()
{
    int x = 20 ;
    {
        int x = 30 ;
        printf( "%d\n", x ) ;
    }
    printf( "%d\n", x ) ;
    return 0 ;
}
```

输出：

30
20

### [B] 指出以下程序中的错误（如果有）：

- (a) # include <stdio.h>
  int main()
  {
      long num ;
      num = 2 ;
      printf( "%d\n", num ) ;
      return 0 ;
  }
  
  无错误

- (b) # include <stdio.h>
  int main()
  {
      char ch = 200 ;
      printf( "%d\n", ch ) ;
      return 0 ;
  }
  
  无错误

- (c) # include <stdio.h>
  int main()
  {
      unsigned a = 25 ; long unsigned b = 251 ;
      printf( "%lu %u\n", a, b ) ;
      return 0 ;
  }
  
  错误。应为 b 使用格式 %lu，为 a 使用格式 %u。

```c
(d) # include <stdio.h>
int main()
{
    long float a = 25.345e454 ; unsigned double b = 25 ;
    printf ( "%lf %d\n", a, b ) ;
    return 0 ;
}
```

错误。应为 b 使用格式 %lf。

### [C] 判断以下陈述是真还是假：

- (a) 自动存储类变量的值在各种函数调用之间保持不变。
  答案：错误

- (b) 如果 CPU 寄存器不可用，寄存器存储类变量将被视为静态存储类变量。
  答案：错误

- (c) 如果尝试对 float 变量使用寄存器存储类，编译器将报告错误消息。
  答案：错误

- (d) 自动变量的默认值为零。
  答案：错误

- (e) 静态变量的生命周期持续到控制权留在其定义所在的块中。
  答案：错误

- (f) 如果要定义全局变量，则其声明中需要 extern 关键字。
  答案：错误

- (g) 寄存器变量的地址不可访问。
  答案：正确。

## 第十二章

### C 预处理器

### [A] 回答以下问题：

- (a) 预处理器指令是：
  1. 来自编译器向程序员的消息
  2. 来自编译器向链接器的消息
  3. 来自程序员向预处理器的消息
  4. 来自程序员向微处理器的消息

  答案：
  (3) 来自程序员向预处理器的消息

- (b) 以下哪些是正确形成的 #define 语句？

  ```c
  #define INCH PER FEET 12
  #define SQR (X) ( X * X )
  #define SQR(X) X * X
  #define SQR(X) ( X * X )
  ```

  答案：
  #define SQR(X) ( X * X )

- (c) 判断真或假：

  - (1) 宏必须始终用大写字母编写。
    答案：错误

  - (2) 宏必须始终容纳在单行中。
    答案：通常为真。某些编译器允许多行宏

  - (3) 预处理后，当程序被送往编译时，宏将从展开的源代码中移除。
    答案：正确

  - (4) 不允许带参数的宏。
    答案：错误

  - (5) 允许嵌套宏。
    答案：错误

  - (6) 在宏调用中，控制权被传递给宏。
    答案：错误

- (d) 头文件是：
  1. 包含标准库函数的文件
  2. 包含函数声明和宏的文件
  3. 包含用户定义函数的文件
  4. 位于当前工作目录中的文件

  答案：
  2. 包含定义和宏的文件

- (e) 程序中的所有宏替换都在
  1. 程序编译之前完成
  2. 程序编译之后完成
  3. 程序执行期间完成
  4. 链接期间完成

  答案：
  1. 程序编译之前完成

### [B] 以下程序的输出将是什么？

```c
(a) # include <stdio.h>
int main()
{
    int i = 2 ;
    # ifdef DEF
    i *= i ;
    # else
    printf ( "%d\n", i ) ;
    # endif
    return 0 ;
}
```

输出：
2

```c
(b) # include <stdio.h>
# define PRODUCT(x) ( x * x )
int main()
{
    int i = 3, j, k, l ;
    j = PRODUCT( i + 1 ) ;
    k = PRODUCT( ++i ) ;
    l = PRODUCT( i++ ) ;
    printf ( "%d %d %d %d\n", i, j, k, l ) ;
    return 0 ;
}
```

输出：
7 7 9 49

```c
(c) # include <stdio.h>
# define PI 3.14
# define AREA( x, y, z ) ( PI * x * x + y * y * z ) ;
int main()
{
    float a = AREA ( 1, 5, 8 ) ;
    float b = AREA ( 1, 5, 8 ), 4, 5 ) ;
    printf ( " a = %f\n", a ) ;
    printf ( " b = %f\n", b ) ;
    return 0 ;
}
```

输出：
错误。由于 AREA 宏定义中存在分号。如果去掉分号，程序将成功编译。允许嵌套宏。

### [C] 尝试回答以下问题：

- (a) 如果宏未按预期展开，如何了解预处理器正在如何展开它。

  答案：

  在这种情况下，我们应该预处理程序并查看展开的源代码。假设你的程序存储在名为 PR1.C 的文件中。对于 Turbo C++ 环境，可以按如下所示完成。

  ```
  C:\> CPP PR1.C
  ```

  这里 CPP 代表 C 预处理器。在 PR1.C 上运行此预处理器后，将创建一个名为 PR1.I 的文件。该文件包含展开的源代码。可以在 Turbo C++ 编辑器（或任何其他编辑器）中打开此文件并查看其内容，以了解预处理器如何展开了宏。

- (b) 为以下内容编写宏定义：

  1. 求两个数的算术平均值。
  2. 求一个数的绝对值。
  3. 将大写字母转换为小写。
  4. 获取两个数中的较大值。

## Program:

```c
# include <stdio.h>
/* Macros Defined Below */
#define MEAN(x,y) ( ( x + y ) / 2 )
#define ABS(x) ( x < 0 ? x * -1 : x )
#define TOLOWER(x) ( x + 32 )
#define BIG(x,y,z) ( x > y && x > z ? x : y > x && y > z ? y : z )
int main()
{
	char ch ;
```



int d, a, b, c;
printf ( "\nEnter any two numbers: " );
scanf ( "%d %d", &a, &b ) ;
d = MEAN ( a, b ) ; /* Macro substitution */
printf ( "Mean is %d\n", d ) ;
printf ( "\nEnter any number: " );
scanf ( "%d", &a ) ;
d = ABS ( a ) ;
printf ( "Absolute value is %d\n", d ) ;
fflush ( stdin ) ;
printf ( "\nEnter any upper case character: " );
scanf ( "%c", &ch ) ;
ch = TOLOWER ( ch ) ;
printf ( "Lower case character is %c\n", ch ) ;
printf ( "\nEnter any three numbers: " );
scanf ( "%d %d %d", &a, &b, &c ) ;
d = BIG ( a, b, c ) ;
printf ( "Big number is: %d\n", d ) ;
return 0 ;
}

(c) 编写带参数的宏定义，用于计算单利和本利和。将这些宏定义存储在文件“interest.h”中。在程序中包含此文件，并使用宏定义计算单利和本利和。

# 程序：

```c
/* interest.h */
/* Storing the macro definitions of Simple Interest and Amount in
the “interest.h” header file */
#define SI( p, n, r ) ( p * n * r / 100 )
#define AMT( p, SI ) ( p + SI )
```

```c
/* Main Program to calculate simple interest and amount by
including “interest.h” header file*/
# include <stdio.h>
# include "interest.h"
int main()
{
    int p, n ;
    float si, amt, r ;
    printf ( "\nEnter Principal, no. of years and rate of interest: " ) ;
    scanf ( " %d %d %f", &p, &n, &r ) ;
    si = SI ( p, n, r ) ;
    amt = AMT ( si, p ) ;
    printf ( "Simple interest is: %f\nAmount is: %f\n", si, amt ) ;
    return 0 ;
}
```

## 第十三章

### 数组

### [A] 回答以下问题：

- (a) 以下数组声明是否正确？

```c
int a (25) ;
int size = 10, b[ size ] ;
```

答案：

否。所有声明均错误。

- (b) 该表达式引用数组的哪个元素？

```c
num[ 4 ]
```

答案：

第五个元素。

- (c) 这两个表达式中的 5 有什么区别？（选择正确答案）

```c
int num [ 5 ] ;
num[ 5 ] = 11 ;
```

答案：

第一个 5 是数组大小，第二个 5 指的是数组中的第 5 个元素。

- (d) 如果在初始化数组时尝试放入的值过多，导致超出数组大小，会发生什么？

答案：

可能导致系统故障

- (e) 如果在初始化数组时放入的元素太少，会发生什么？

答案：

未使用的元素将被填充为 0 或垃圾值

- (f) 如果给下标超过数组大小的数组元素赋值，会发生什么？

答案：

其他数据可能会被覆盖

- (g) 将数组作为参数传递给函数时，实际传递的是什么？

答案：

数组的地址

- (h) 如果不初始化静态数组，其元素将被设置为什么？

答案：

0

- (i) 如果 int s[5] 是一个一维整数数组，以下哪项使用指针表示法引用数组中的第三个元素？

答案：

1. * (s + 2 )

### [B] 尝试回答以下问题：

- (a) 从键盘输入二十五个数字到数组中。编写一个程序，找出其中有多少个正数、多少个负数、多少个偶数和多少个奇数。

# 程序

```c
/* Program to count positive, negative, odds & evens in an array */
# include <stdio.h>
int main( )
{
    int num[ 25 ], i, neg = 0, pos = 0, odd = 0, even = 0 ;
    printf ( "Enter 25 elements of array" ) ;
    for ( i = 0 ; i < 24 ; i++ )
    {
        scanf ( "%d", &num[ i ] ) ; /* Array Elements */
    }
    for ( i = 0 ; i < 24 ; i++ )
    {
        num[ i ] < 0 ? neg++ : ( pos++ ) ; /* conditional operators */
        num[ i ] % 2 ? odd++ : ( even++ ) ;
    }
    printf ( "Negative elements = %d\n", neg ) ;
    printf ( "Positive elements = %d\n", pos ) ;
    printf ( "Even elements = %d\n", even ) ;
    printf ( "Odd elements = %d\n", odd ) ;
    return 0 ;
}
```

- (b) 如果数组 arr 包含 n 个元素，则编写一个程序来检查 arr[0] = arr[n-1]、arr[1] = arr[n-2] 等等。

# 程序：

```c
/* Program to check if arr[ 0 ] = arr[ n - 1 ] and so on */
# include <stdio.h>
int main( )
{
    int arr[ 10 ], i, j ;
    printf ( "\nEnter 10 elements of array:\n" ) ;
    for ( i = 0 ; i < 9 ; i++ )
        scanf ( "%d", &arr[ i ] ) ;
    for ( i = 0 ; i < 4 ; i++ )
    {
        printf ("arr[%d] and arr[%d] are ", i, 10 - (i + 1));
        if (arr[i] == arr[10 - (i + 1)])
            printf ("equal\n");
        else
            printf ("unequal\n");
    }
    return 0;
}
```

- (c) 编写一个使用指针的程序，在 25 个整数的数组中找到最小的数。

# 程序：

```c
/* Program to find smallest element using pointer */
# include <stdio.h>
int main()
{
    int arr[25], i, n;
    printf ("\nEnter 25 elements of array:\n");
    for (i = 0; i <= 24; i++)
        scanf ("%d", &arr[i]);
    n = *arr;
    for (i = 0; i <= 24; i++)
    {
        if (*(arr+i) < n)
            n = *(arr+i);
    }
    printf ("Smallest number in array is %d\n", n);
    return 0;
}
```

- (d) 对一组 25 个数字实现图 13.3 中所示的插入排序算法。

![](img/418ee47257395b664ed4f2b241fb6679_114_0.png)

# 程序

```c
/* Insertion Sort */
# include <stdio.h>
int main()
{
    int a[ 25 ], i, j, k, t;
    printf( "\nEnter 25 Numbers:\n" );
    for ( i = 0; i < 24 ; i++ )
        scanf( "%d", &a[ i ] );

    for ( i = 1; i < 24 ; i++ ) /* number of passes */
    {
        t = a[ i ];
        for ( j = 0; j < i; j++ )
        {
            if ( t < a[ j ] )
            {
                for ( k = i ; k >= j; k-- )
                a[ k ] = a[ k - 1 ]; /* shift elements to left */
                a[ j ] = t;
                break;
            }
        }
    }
    printf( "\nSorted Numbers are:\n" );
    for ( i = 0; i < 24 ; i++ )
        printf( "%d\n", a[ i ] );
    return 0;
}
```

- (e) 编写一个程序，执行以下任务：

- - 在 main() 中初始化一个包含 10 个元素的整数数组
- - 将整个数组传递给函数 modify()
- - 在 modify() 中将数组的每个元素乘以 3
- - 将控制权返回 main() 并在 main() 中打印新的数组元素

程序：

```c
/* Program to pass the entire array & multiply each element by 3 */
# include <stdio.h>
void modify ( int *arr, int n );
int main( )
{
    int i ;
    static int array[ ] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 } ;
    printf ( "\nOriginal Array is:\n" ) ;
    for ( i = 0 ; i < 10 ; i++ )
        printf ( " %d", array[ i ] ) ;
    modify ( array, 10 ) ;
    printf ( "\n\nModified Array is: \n" ) ;
    for ( i = 0 ; i < 10 ; i++ )
        printf ( " %d", array[ i ] ) ;
    return 0 ;
}
void modify ( int *arr, int n )
{
    int i ;
    for ( i = 0 ; i < n ; i++ )
    {
        *arr = *arr * 3 ;
        arr++ ;
    }
}
```

- (f) 对以下样本数据集，计算标准差和均值。

-6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2

标准差的公式为

\(\sqrt{\frac{(x_i - \bar{x})^2}{n}}\)

其中 x<sub>i</sub> 是数据项，x̄ 是均值。

# 程序：

```c
/* Computation of standard deviation \*/
# include <stdio.h>
# include <math.h>
int main()
{
int data[] = { -6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2 };
float sum, xi, std, mean = 0;
int i, n = 15 ;
sum = 0 ;
for ( i = 0 ; i <= 14 ; i++ )
sum = sum + data[ i ] ;
mean = sum / n ;
/* Calculate standard deviation \*/
sum = 0 ;
for ( i = 0 ; i <= 14 ; i++ )
sum = sum + pow ( ( data[ i ] - mean ), 2 ) ;
std = sqrt ( sum ) / n ;
for ( i = 0 ; i <= 14 ; i++ )
printf ( "%d\n", data[ i ] ) ;
printf ( "\nMean = %f\n", mean ) ;
printf ( "Standard Deviation = %f\n", std ) ;
return 0 ;
}
```

- (g) 当已知三角形的两边及其夹角时，可以使用正弦定理计算三角形的面积。

面积 = (1 / 2) ab sin(角度)

给定以下 6 块三角形土地，编写一个程序来计算它们的面积，并确定哪块最大。

| 地块编号 | a | b | 角度 |
|---|---|---|---|
| 1 | 137.4 | 80.9 | 0.78 |
| 2 | 155.2 | 92.62 | 0.89 |
| 3 | 149.3 | 97.93 | 1.35 |
| 4 | 160.0 | 100.25 | 9.00 |
| 5 | 155.6 | 68.95 | 1.25 |
| 6 | 149.7 | 120.0 | 1.75 |

# 程序：

```c
/* Calculate Area = ( 1 / 2 ) ab sin ( angle ) */
# include <stdio.h>
# include <math.h>
int main( )
{
    float t, a[ 6 ], b[ 6 ], angle[ 6 ], area[ 6 ], largest = 0.0 ;
    int i, plot ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        printf( "\nEnter the values of the following data :" ) ;
        printf( "\na[%d] = ", i + 1 ) ;
        scanf( "%f", &a[ i ] ) ;
        printf( "\nb[%d] = ", i + 1 ) ;
        scanf( "%f", &b[ i ] ) ;
        printf( "\nangle[%d] = ", i + 1 ) ;
        scanf( "%f", &angle[ i ] ) ;
    /* Calculate area */
    area[ i ] = ( 1.0 / 2 ) * a[ i ] * b[ i ] * sin ( angle[ i ] ) ;
    /* Note the largest value of area */
    if ( area[ i ] > largest )
    {
        largest = area[ i ] ;
        plot = i ; /* note the element with largest area */
    }
}
/* Print area of all plots */
printf( "\n\nEntered Plot dimensions and Area is:\n" ) ;
printf( "\nPlot No.\t|a\t|b\t|Angle\t|Area" );
```





```c
for (i = 0; i <= 5 ; i++)
{
    printf ( "\n%d %2f %2f %2f %3f ", i+1, a[ i ], b[ i ],
    angle[ i ], area[ i ] ) ;
}
printf ( "\n\nLargest Triangular Area = %3f:", largest ) ;
printf ( "\n\na = %2f\tb = %2f\ttangle = %2f", a [ plot ], b [ plot ],
angle[ plot ] ) ;
return 0 ;
}
```

(h) 对于以下 n 组数据点 (x, y)，计算相关系数 r，公式为

$r = \frac{\sum xy - \sum x \sum y}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}$

| x | y |
|---|---|
| 34.22 | 102.43 |
| 39.87 | 100.93 |
| 41.85 | 97.43 |
| 43.23 | 97.81 |
| 40.06 | 98.32 |
| 53.29 | 98.32 |
| 53.29 | 100.07 |
| 54.14 | 97.08 |
| 49.12 | 91.59 |
| 40.71 | 94.85 |
| 55.15 | 94.65 |

程序：

```c
/* Calculation correlation coefficient */
# include <stdio.h>
# include <math.h>
int main()
{
    int n = 11, i, j ;
    float x[ 11 ] = { 34.22, 39.87, 41.85, 43.23, 40.06, 53.29, 53.29,
    54.14, 49.12, 40.71, 55.15 } ;
    float y[ 11 ] = { 102.43, 100.93, 97.43, 97.81, 98.32, 98.32,
    100.07, 97.08, 91.59, 94.85, 94.65 } ;
    float r ;
    float sx = 0.0, sxy = 0.0, sy = 0.0, sxs = 0.0, sys = 0.0 ;
    float r1, r2 ;
    for ( i = 0 ; i < 10 ; i++ )
    {
        sx = sx + x [ i ] ; /* Summation of X */
        sxy = sxy + x [ i ] * y [ i ] ; /* Summation of XY */
        sy = sy + y [ i ] ; /* Summation of Y */
        sxs = sxs + x [ i ] * x [ i ] ; /* Summation of square of X */
        sys = sys + y [ i ] * y [ i ] ; /* Summation of square of Y */
    }
    printf ( "\n\n%c X = %.2f\n", 228, sx ) ;
    printf ( "%c Y = %.2f\n", 228, sy ) ;
    printf ( "%c XY = %.2f\n", 228, sxy ) ;
    printf ( "%c*X = %.2f\n", 228, sxs ) ;
    printf ( "%c*Y = %.2f\n", 228, sys ) ;
    r1 = ( sx - sx * sy ) ;
    r2 = ( sqrt ( ( n * sxs - sx * sx ) * ( n * sys - sy * sy ) ) ) ;
    r = r1 / r2 ;
    printf ( "\n\n( Numerator ) r1 = %f\n", r1 ) ;
    printf ( "( Denominator ) r2 = %f\n", r2 ) ;
    printf ( "Corelation coefficient r1/r2 = %f\n", r ) ;
    return 0 ;
}
```

(i) 通过键盘输入 10 个不同点的 X 和 Y 坐标。编写一个程序，求最后一个点到第一个点的距离（相邻点之间距离之和）。

### 程序：

```c
/* Distance between two points */
# include <stdio.h>
# include <math.h>
int main( )
{
    int i, x [ 10 ], y [ 10 ] ;
    float sum = 0 ;
    printf ( "\nEnter the coordinates for the points. " ) ;
    for ( i = 0 ; i < 9 ; i++ )
    {
        printf( "\nX[%d] = ", i + 1 );
        scanf( "%d", &x[ i ] );
        printf( "\nY[%d] = ", i + 1 );
        scanf( "%d", &y[ i ] );
    }
    for ( i = 0; i <= 8; i++ )
        sum = sum + sqrt ( pow ( ( x[ i + 1 ] - x[ i ] ), 2 ) + pow ( (
        y[ i + 1 ] - y[ i ] ), 2 ) );
    printf( "\nDistance of the last point from the first point =
%.2f\n", sum );
    return 0;
}
```

(i) 双端队列是一个有序元素集合，元素可以从任一端插入或检索。使用数组模拟字符双端队列及操作：从左检索、从右检索、从左插入、从右插入。应报告双端队列已满或为空等异常情况。使用两个指针 **左** 和 **右** 进行此模拟。

```c
/* Implementation of a deque using an array */
# include <stdio.h>
void add_front ( int ) ;
void add_rear ( int ) ;
int retrieve_front ( ) ;
int retrieve_rear ( ) ;
void display ( ) ;
int *front, *rear ;
int a[ 26 ] ;
int main ( )
{
    int item ;
    front = NULL ;
    rear = NULL ;
    printf ( "\nAdding elements at front of a deque: " ) ;
    add_front ( 10 ) ;
    add_front ( 40 ) ;
    add_front ( 30 ) ;
    display();
    printf ( "\nAdding an element at rear of a deque: " );
    add_rear (50);
    display();
    printf ( "\nRetrieving an element from front of a deque: " );
    item = retrieve_front();
    if ( item == -1 )
        printf ( "\nDeQueue Empty " );
    else
    {
        printf ( "\nFront Item = %d ", item );
        display();
    }
    printf ( "\nRetrieving an element from rear of a deque: " );
    item = retrieve_rear();
    if ( item == -1 )
        printf ( "\nDeQueue Empty " );
    else
        printf ( "\nRear Item = %d ", item );
    display();
    return 0;
}
/* Function to retrieve item from rear */
int retrieve_rear()
{
    int item, i, j;
    if ( rear == NULL )
    {
        printf ( "\n DeQueue Empty " );
        return -1;
    }
    else
    {
        item = *rear;
        i = rear - front;
        if ( i == 0 )
        {
            front = NULL;
            rear = NULL;
        }
        else
        {
            *rear = 0;
            rear-- ;
        }
    }
    return item ;
}
/* Function to retrieve item from front */
int retrieve_front()
{
    int item, i, j;
    if ( front == NULL )
    {
        printf ( "\n DeQueue Empty " );
        return -1;
    }
    else
    {
        item = *front ;
        i = rear - front ;
        if ( i == 0 )
        {
            front = NULL ;
            rear = NULL ;
        }
        else
        {
            for (j = 0 ; j <= i - 1 ; j ++ )
            front [ j ] = front [ j + 1 ] ;
            *rear = 0 ;
            rear-- ;
        }
    }
    return item ;
}
/* Function to add item to rear */
void add_rear ( int item )
{
    int i, j;
    if ( front == NULL )
    {
        front = a ;
        *front = item ;
        rear = a ;
    }
    else
    {
        i = rear - front ;
        if ( i == 25 )
        {
            rear++ ;
            *rear = item ;
        }
        else
        printf( "\nDeQueue full " );
    }
}
```

```c
/* Function to add item at front */
void add_front ( int item )
{
    int i, j ;
    if ( front == NULL )
    {
        front = a ;
        *( front ) = item ;
        rear = a ;
    }
    else
    {
        front = a ;
        j = rear - front ;
        if ( j == 25 )
        {
            for ( i = j + 1 ; i >= 0 ; i-- )
            front [ i ] = front [ i - 1 ] ;
            *( front + 0 ) = item ;
            rear++ ;
        }
        else
        printf( "\n DeQueue Full " );
    }
}
```

```c
/* Function to display the deque */
void display( )
{
    int i ;
    int *p = front ;
    if ( p == NULL )
    {
        printf ( "\n\nDeQueue Empty " ) ;
    }
    else
    {
        printf ( "\n" ) ;
        for ( i = 0 ; i <= ( rear - front ) ; i++ )
        printf ( "\n a [ %d ] = %d ", i, *p++ ) ;
    }
}
```

## 第十四章

### 多维数组

### [A] 以下程序的输出将是什么？

```c
(a) # include <stdio.h>
int main()
{
    int n[3][3] = {
        {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
    };
    printf( "%d %d %d\n", *n, n[3][3], n[2][2] );
    return 0;
}
```

输出：
<基地址><垃圾值> 1

```c
(b) # include <stdio.h>
int main()
{
    int n[3][3] = {
        {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
    };
    int i, *ptr ;
    ptr = &n[0][0] ;
    for ( i = 0 ; i <= 8 ; i++ )
        printf ( "%d\n", * ( ptr + i ) ) ;
    return 0 ;
}
```

输出：
2
4
3
6
8
5
5
5
1

```c
# include <stdio.h>
int main( )
{
    int n [ 3 ] [ 3 ] = {
        2, 4, 3, 6, 8, 5, 3, 5, 1
    };
    int i , j ;
    for ( i = 0 ; i <= 2 ; i++ )
        for ( j = 0 ; j <= 2 ; j++ )
            printf ( "%d %d\n", n [ i ] [ j ], * ( * ( n + i ) + j ) ) ;
    return 0 ;
}
```

输出：
2 2
4 4
3 3
6 6
.....
.....
1 1

### [B] 指出以下程序中的错误（如果有）：

```c
(a) # include <stdio.h>
int main( )
{
int twod [ ] [ ] = { 2, 4, 6, 8 };
printf ( "%d\n", twod );
return 0;
}
```

错误。声明二维数组时，必须指定列维度。

```c
(b) # include <stdio.h>
int main()
{
int three [ 3 ] [ ] = { { 2, 4, 3 }, { 6, 8, 2 }, { 2, 3, 1 } };
printf ( "%d\n", three [ 1 ] [ 1 ] );
return 0;
}
```

错误。声明二维数组时，必须指定列维度。

### [C] 尝试回答以下问题：

(a) 你将如何初始化三维数组 three[3][2][3]？你将如何引用该数组中的第一个元素和最后一个元素？

答案：

```c
int arr[3][2][3] = {
    {
        { 1, 2, 3, },
        { 4, 5, 6 }
    },
    {
        { 1, 2, 3, },
        { 4, 5, 6 }
    },
    {
        { 1, 2, 3, },
        { 4, 5, 6 }
    }
};
```

数组的第一个元素是 arr[ 0 ][ 0 ][ 0 ] 或 ***arr。数组的最后一个元素是 arr[ 2 ][ 1 ][ 2 ] 或 *(*(*(arr + 2) + 1) + 2)。

(b) 参照以下程序片段，进行匹配：
```c
int i, j, = 25 ;
int *pi, *pj = &i ;
*pj = j + 5 ;
j = *pj + 5 ;
pj = pi ;
*pi = i + j ;
```

每个整数量占用 2 字节内存。赋给 i 的值从（十六进制）地址 F9C 开始，赋给 j 的值从地址 F9E 开始。将左列中表达式表示的值与右列中的值匹配。

- 1. &i	a. 30
- 2. &j	b. F9E
- 3. pj	c. 35
- 4. *pj	d. FA2
- 5. i	e. F9C
- 6. pi	f. 67
- 7. *pj	g. 未指定
- 8. ( pi + 2 )	h. 65
- 9. (*pi + 2 )	i. F9E
- 10. * ( pi + 2 )	j. F9E
- k. FA0
- l. F9D

答案
- 1. &i	e. F9C
- 2. &j	b. F9E




3. pj i. F9E
4. *pj h. 65
5. i c. 35
6. pi j. F9E
7. *pi h. 65
8. (pi + 2) d. FA2
9. (*pi + 2) f. 67
10. *(pi + 2) g. 未指定

### (c) 根据以下程序片段，将下列项进行匹配：

```c
int x[3][5] = {
{ 1, 2, 3, 4, 5 },
{ 6, 7, 8, 9, 10 },
{ 11, 12, 13, 14, 15 }
}, *n = &x;
```

1. *(*(x + 2) + 1) a. 9
2. *(*(x + 2) + 5) b. 13
3. *(*(x + 1)) c. 4
4. *(*(x) + 2) + 1 d. 3
5. *(*(x + 1) + 3) e. 2
6. *n f. 12
7. *(n + 2) g. 14
8. (*(n + 3) + 1) h. 7
9. *(n + 5) + 1 i. 1
10. ++*n j. 8
k. 5
l. 10
m. 6

### 答案：

1. *(*(x + 2) + 1) f. 12
2. *(*x + 2) + 5 j. 8
3. *(*(x + 1)) m. 6
4. *(*(x + 2) + 1) c. 4
5. *(*(x + 1) + 3) a. 9
6. *n i. 1
7. *(n + 2) d. 3
8. *(n + 3) + 1 k. 5
9. *(n + 5) + 1 h. 7
10. ++*n e. 2

### (d) 根据以下程序片段，将下列项进行匹配：

```c
unsigned int arr[3][3] = {
    2, 4, 6,
    9, 1, 10,
    16, 64, 5
};
```

1. **arr a. 64
2. **arr < *(*arr + 2) b. 18
3. *(arr + 2) / (*(*arr + 1) > **arr) c. 6
4. *(arr[1] + 1) | arr[1][2] d. 3
5. *(arr[0]) | *(arr[2]) e. 0
6. arr[1][1] < arr[0][1] f. 16
7. arr[2][1] && arr[2][0] g. 1
8. arr[2][2] | arr[0][1] h. 11
9. arr[0][1] ^ arr[0][2] i. 20
10. ++**arr + -arr[1][1] j. 2

k. 5
l. 4

### 答案：

1. **arr j. 2
2. **arr < *(*arr + 2) g. 1
3. *(arr + 2) / (*(*arr + 1) > **arr) c. 6
4. *(arr[1] + 1) | arr[1][2] h. 11
5. *(arr[0]) | *(arr[2]) b. 18
6. arr[1][1] < arr[0][1] g. 1
7. arr[2][1] && arr[2][0] e. 0
8. arr[2][2] | arr[0][1] k. 5
9. arr[0][1] ^ arr[0][2] j. 2
10. ++**arr + -arr[1][1] d. 3

### (e) 编写一个程序来判断方阵是否对称。

### 程序：

```c
/* To check if a square matrix is symmetric */
#include <stdio.h>
int main()
{
    int arr[3][3], i, j, count = 0;

    printf("\nEnter the elements of the Matrix:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            scanf("%d", &arr[i][j]);
    }
    printf("\nThe matrix formed is...\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            printf("%d ", arr[i][j]);
        printf("\n");
    }
    /* Check for symmetry */
    for (i = 0; i <= 2; i++)
    {
        for (j = i; j <= 2; j++)
        {
            if (arr[i][j] == arr[j][i])
                count++;
        }
    }
    if (count == 6)
    {
        printf("\n\nThe matrix is symmetric\n");
    }
    else
        printf("\n\nThe matrix is not symmetric\n");
    return 0;
}
```

### (f) 编写一个程序来添加两个 6 x 6 矩阵。

### 程序：

```c
/* Program to add two 6 x 6 matrices */
#include <stdio.h>
int main()
{
    int mat1[6][6], mat2[6][6], mat3[6][6], i, j;
    printf("\nEnter values for first 6 x 6 matrix:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat1[i][j]); /* Enter 1st Matrix */
    }
    printf("\nEnter values for second 6 x 6 matrix:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat2[i][j]); /* Enter 2nd Matrix */
    }
    /* print both matrices as entered */
    printf("\nMatrices entered by you are: \nMatrix 1:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat1[i][j]); /* print each row */
            printf("\n"); /* new row on new line */
        }
    }
    printf("\nMatrix 2:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat2[i][j]); /* print each row */
            printf("\n"); /* new row on new line */
        }
    }
    /* Calculate the sum of two matrices */
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
            mat3[i][j] = mat1[i][j] + mat2[i][j];
    }
    /* print the matrix with the sum */
    printf("\nThe new matrix after addition of the above two matrices is:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat3[i][j]);
            printf("\n");
        }
    }
    return 0;
}
```

### (g) 编写一个程序来乘以任意两个 3 x 3 矩阵。

### 程序：

```c
/* Program to multiply two 3 x 3 matrices */
#include <stdio.h>
int main()
{
    int mat1[3][3], mat2[3][3], mat3[3][3], i, j, k, sum;
    /* get values for first matrix */
    printf("\nEnter values for first 3 x 3 matrix : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat1[i][j]);
    }
    /* get values for second matrix */
    printf("\nEnter values for second 3 x 3 matrix : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat2[i][j]);
    }
    /* print the first matrix as entered */
    printf("\nThe first 3 x 3 matrix entered by you is : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat1[i][j]);
        printf("\n");
    }
    /* print the second matrix as entered */
    printf("\nThe second 3 x 3 matrix entered by you is : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat2[i][j]);
        printf("\n");
    }
    /* calculate the product of the two matrices */
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
        {
            sum = 0;
            for (k = 0; k <= 2; k++)
                sum = sum + mat1[i][k] * mat2[k][j];
            mat3[i][j] = sum;
        }
    }
    /* print the new matrix containing the product */
    printf("\nThe product of the above two matrices is:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            printf("%d\t", mat3[i][j]);
        printf("\n");
    }
    return 0;
}
```

### (h) 给定一个数组 p[5]，编写一个函数将其循环左移两位。因此，如果原始数组是 { 15, 30, 28, 19, 61 }，则移位后将是 { 28, 19, 61, 15, 30 }。对一个 4 x 5 矩阵调用此函数，并使其行左移。

### 程序：

```c
/* Circular rotation of array elements and its use in matrix */
#include <stdio.h>
void swap(int *);
int main()
{
    int p[4][5];
    int i, j;
    /* Enter data for a matrix */
    for (i = 0; i < 3; i++)
    {
        printf("\nEnter the %d row elements:\n", i);
        for (j = 0; j < 4; j++)
        {
            scanf("%d", &p[i][j]);
        }
    }
    /* Print matrix as entered */
    printf("\nMatrix elements as entered:\n");
    for (i = 0; i < 3; i++)
    {
        printf("\nThe %d row elements: ", i);
        for (j = 0; j < 4; j++)
            printf("\t%d", p[i][j]);
        printf("\n");
    }
    /* Function call to left shift rows */
    swap(p); /* Base address of array passed to function */

    /* Print new Matrix after left shifting */
    printf("\nMatrix after left shifting the row elements:");
    for (i = 0; i < 3; i++)
    {
        printf("\nThe %d row elements: ", i);
        for (j = 0; j < 4; j++)
            printf("\t%d", p[i][j]);
    }
    return 0;
}

/* Function for left shifting of the rows */
void swap(int *p)
{
    int k, i, j, tt, t;
    for (k = 0; k < 3; k++) /* 4 rows to be shifted */
    {
        for (i = 0; i < 1; i++) /* shifting done twice */
        {
            t = *(p + k * 5 + 0);
            for (j = 0; j <= 3; j++)
            {
                tt = *(p + k * 5 + j);
                *(p + k * 5 + j) = *(p + k * 5 + j + 1);
                *(p + k * 5 + j + 1) = tt;
            }
            *(p + k * 5 + j) = t;
        }
    }
}
```

## 第十五章

### 字符串

### [A] 以下程序的输出将是什么？

```c
(a) #include <stdio.h>
int main()
{
    char c[2] = "A";
    printf("%c\n", c[0]);
    printf("%s\n", c);
    return 0;
}
```

输出：
A
A

```c
(b) #include <stdio.h>
int main()
{
    char s[] = "Get organised ! learn C!!";
    printf("%s\n", &s[2]);
    printf("%s\n", s);
    printf("%s\n", &s);
    printf("%c\n", s[2]);
    return 0;
}
```

输出：
t organised ! learn c !!
Get organised ! learn c !!





## 组织起来！学习 C！！

```c
#include <stdio.h>
int main()
{
    char s[] = "Borrowers of books spoil the symmetry of shelves";
    int i = 0;
    while (s[i] != 0)
    {
        printf("%c %c%c\n", s[i], *(s + i));
        printf("%c %c%c\n", i[s], *(i + s));
        i++;
    }
    return 0;
}
```

输出：
```
B B
B B
o o
o o
r r
r r
......
......
s s
s s
```

```c
#include <stdio.h>
int main()
{
    char str1[] = { 'H', 'e', 'l', 'l', 'o', '\0', 0 };
    char str2[] = "Hello";
    printf("%s\n%s", str1);
    printf("%s\n", str2);
    return 0;
}
```

输出：
Hello
Hello

### (e)
```c
#include <stdio.h>
int main()
{
    printf(5 + "Good Morning ");
    printf("%c\n", "abcdefgh"[4]);
    return 0;
}
```

输出：
Morning e

### (f)
```c
#include <stdio.h>
int main()
{
    printf("%d %d %d\n", sizeof('3'), sizeof("3"), sizeof(3));
    return 0;
}
```

输出：
4 2 4

## [B] 填空：

- (a) "A" 是字符串，而 'A' 是字符。
- (b) 字符串由空字符终止，空字符写作 \0。
- (c) 数组 char name[10] 最多可包含 9 个字符。
- (d) 数组元素始终存储在连续的内存位置。

## [C] 尝试以下问题：

### (a) 如果将字符串 "Alice in wonder land" 输入到以下 scanf() 语句中，数组 str1、str2、str3 和 str4 的内容将是什么？

```c
char str1[20], str2[20], str3[20], str4[20];
scanf("%s%s%s%s", str1, str2, str3, str4);
```

答案：
str1 - Alice
str2 - in
str3 - wonder
str4 - land

### (b) 要唯一标识一本书，使用 10 位 ISBN 号码。ISBN 中最右边的数字是校验位。该数字由其他 9 位数字确定，条件是 d1 + 2d2 + 3d3 + ... + 10d10 必须是 11 的倍数（其中 di 表示从右数第 i 位数字）。校验位 d1 可以是 0 到 10 之间的任何值：ISBN 约定是使用值 X 表示 10。编写一个程序，接收一个 10 位整数，计算校验和，并报告 ISBN 号码是否正确。

程序：

```c
/* Check correctness of ISBN number */
#include <stdio.h>
#include <string.h>
int main()
{
    char str[11];
    int i, j, sum;
    printf("Enter 10 digit ISBN number: ");
    scanf("%s", str);
    j = 2;
    sum = 0;
    for (i = 8; i >= 0; i--)
    {
        sum = sum + (str[i] - '0') * j;
        j++;
    }
    for (i = 0; i < 9; i++)
    {
        if ((sum + i) % 11 == 0)
            break;
    }
    if (i == str[9] - '0')
        printf(" ISBN Number is verified & found to be correct\n");
    else
        printf(" Checksum error in ISBN Number\n");
    return 0;
}
```

### (c) 信用卡号码通常是一个 16 位数字。有效的信用卡号码将满足下面借助虚拟信用卡号码 -4567 1234 5678 9129 解释的规则。从最右边 -1 位数字开始，将每隔一个数字乘以 2。

4 5 6 7   1 2 3 4   5 6 7 8   9 1 2 9

8 12   2   6   10   14   18   4

然后从大于 10 的数字中减去 9。因此，我们得到：

8 3 2 6 1 5 9 4

将它们全部相加得到 38。

将所有其他数字相加得到 42。

38 和 42 的和是 80。由于 80 可以被 10 整除，信用卡号码有效。

编写一个程序，接收一个信用卡号码，并使用上述规则检查信用卡号码是否有效。

程序：

```c
/* Verify correctness of Credit Card Number */
#include <stdio.h>
#include <string.h>
int main()
{
    int len, i, sum, digit, multiple;
    char str[20];
    printf(" Enter the Credit Card number: ");
    scanf("%s", str);
    len = strlen(str);
    sum = 0;
    for (i = 15; i >= 0; i--)
    {
        digit = str[i] - '0';
        if (i % 2 == 0)
        {
            multiple = digit * 2;
            digit = multiple < 10 ? multiple : multiple - 9;
        }
        sum += digit;
    }
    printf("%d\n", sum);

    if (sum % 10 == 0)
        printf("Valid credit card number\n");
    else
        printf("Invalid credit card number\n");
    return 0;
}
```

## 第十六章

### 处理多个字符串

### [A] 回答以下问题：

### (a) 以下指向字符串的指针数组在内存中将占用多少字节？在二维字符数组中存储相同字符串需要多少字节？

```c
char *mess[] = {
    "Hammer and tongs",
    "Tooth and nail",
    "Spit and polish",
    "You and C"
};
```

答案：

使用指针数组存储字符串需要 58 字节
使用二维数组存储字符串需要 68 字节

### (b) 编写一个程序，从句子中删除所有元音。假设句子长度不超过 80 个字符。

程序：

```c
/* Delete all vowels from a sentence */
#include <stdio.h>
int main()
{
    char str[80], str1[80];
    char *s, *p;
    printf("\nEnter a sentence of max 80 characters:\n");
    gets(str);
    s = str;
    p = str1;
    while (*s)
    {
        if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
            s++;
        else
        if (*s == 'A' || *s == 'E' || *s == 'I' || *s == 'O' || *s == 'U')
            s++;
        else
            *p++ = *s++;
    }
    *p = '\0';
    printf("\n\nSentence after removing all vowels is:\n");
    puts(str1);
    return 0;
}
```

### (c) 编写一个程序，读取一行并从中删除所有单词 "the" 的出现。

程序：

```c
/* Delete all occurrences of "the" from a sentence */
#include <stdio.h>
int main()
{
    char str[80], str2[80];
    char *s, *q, *p;
    int i;
    printf("\nEnter a sentence not more than 80 chars long:\n");
    gets(str);
    s = str; /* Base address of the string */
    p = str2; /* Base address of new string */
    while (*s)
    {
        if (*s == 't' || *s == 'T')
        {
            s++;
            if (*s == 'h')
            {
                s++;
                if (*s == 'e')
                    ;
                else
                {
                    for (i = 0; i <= 2; i++)
                        *p++ = *q++;
                }
            }
            else
            {
                *p++ = *q++;
                s--;
            }
        }
        else
        {
            *p++ = *s;
            s++;
        }
    }
    *p = '\0';
    printf("\nSentence after deleting all occurrences of 'the' is:\n");
    puts(str2);
    return 0;
}
```

### (d) 编写一个程序，存储一组个人姓名，并将除姓氏外的名、中间名和其他名称缩写为首字母。

程序：

```c
/* Convert a full name into initials & last name */
#include <stdio.h>
#include <string.h>
int main()
{
    char str1[30], str2[30], target[30];
    char lastname[20];
    char *p, *token;
    int count, i, j;
    printf("\nEnter name, middle name and surname:\n");
    gets(str1);
    strcpy(str2, str1);
    count = 0;
    token = strtok(str1, " ");
    while (token != NULL)
    {
        count++;
        token = strtok(NULL, " ");
    }

    j = 0;
    i = 0;
    p = strtok(str2, " ");
    while (p != NULL)
    {
        if (i == count - 1)
        {
            strcpy(lastname, p);
            target[j] = '\0';
        }
        else
        {
            target[j] = *p;
            j++;
            target[j] = '.';
            j++;
        }
        i++;
        p = strtok(NULL, " ");
    }
    strcat(target, lastname);
    printf("%s\n", target);
    return 0;
}
```

### (e) 编写一个程序，统计文本行中任何两个连续元音出现的次数。例如，在句子
“Please read this application and give me gratuity”

中，此类出现为 ea、ea、ui。

程序：

```c
/* Check for 2 vowels in succession */
#include <stdio.h>
int main()
{
    char str[80];
    int count = 0;
    char *s = str;

    printf("\nEnter the string:\n");
    gets(str);
    while (*s)
    {
        if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
        {
            s++;
            if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' ||
                *s == 'u')
                count++;
        }
        s++;
    }
    printf("No. of occurrences: %d\n", count);
    return 0;
}
```

### (f) 编写一个程序，接收一个整数（长度小于或等于九位数），并以单词形式打印出该数字。例如，如果输入的数字是 12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

程序：

```c
/* Convert number to words */
#include <stdio.h>
void convert(long, char[]);
char *one[] = {
    "", "One", "Two", "Three", "Four", "Five",
```





```c
" Six"," Seven"," Eight"," Nine"," Ten",
" Eleven"," Twelve"," Thirteen"," Fourteen",
"Fifteen"," Sixteen"," Seventeen"," Eighteen",
" Nineteen"
};
char *ten[] = {
" "," "," Twenty"," Thirty"," Forty"," Fifty",
" Sixty"," Seventy"," Eighty"," Ninety"
};
int main()
{
long num ;
printf( "\nEnter any Number (max 9 digits): " );
scanf( "%ld",&num );
if ( num < 0 )
printf( "No negative numbers please...\n" );
else
{
convert( ( num / 10000000 ), "Crore" ) ;
convert( ( ( num / 100000 ) % 100 ), "Lakh" ) ;
convert( ( ( num / 1000 ) % 100 ), "Thousand" ) ;
convert( ( ( num / 100 ) % 10 ), "Hundred" ) ;
convert( ( num % 100 )," " );
}
}
void convert( long n, char *s )
{
if ( n > 19 )
printf( "%s %s ", ten[ n / 10 ], one[ n % 10 ] ) ;
else
printf( "%s ", one[ n ] ) ;
if ( n )
printf( "%s ", s);
}
```

## 第十七章

### 结构体

### [A] 回答以下问题：

(a) 给定语句，
maruti.engine.bolts = 25 ;
以下哪项为正确？

- (1) bolts 是结构体变量
- (2) engine 是结构体变量
- (3) maruti 是结构体变量
- (4) (2) 和 (3)

答案：
(4)

```c
struct time
{
 int hours ; int minutes ; int seconds ;
} t ;
struct time *pt ;
pt = &t ;
```

参照上述声明，以下哪项正确引用 seconds：

- (1) pt.seconds
- (2) (*pt).seconds
- (3) time.seconds
- (4) pt -> seconds

答案：
(4) pt -> seconds

### [B] 尝试以下问题：

(a) 创建一个名为 student 的结构体，可包含以下数据：

学号、姓名、系所、课程、入学年份

假设学院内学生不超过 450 人。

- (1) 编写一个函数，打印在特定年份入学的所有学生姓名。
- (2) 编写一个函数，打印函数接收到学号的学生数据。

### 程序：

```c
/* create structure to hold student data */
# include <stdio.h>
struct stud
{
    int r_n ; /* Roll Number */
    char name[ 20 ] ; /* Name */
    char dep[ 15 ] ; /* Department */
    char course[ 10 ] ; /* Course */
    int y_o_j ; /* Year Of Joining */
};
struct stud s[ 450 ] ; /* array of structure */
void set_student_data( ) ;
void display( ) ;
void name_acc_year( int ) ;
void data_acc_rollno( int ) ;
int main( )
{
    int i, r ;
    int y ;
    printf( "\nEnter the data for each Student:\n " ) ;
    /* Initialize the values for the students structure */
    set_student_data( ) ;
    /* Display all the elements of the student structure */
    display( ) ;
    /* Search data on year of Joining */
    printf ( "\nEnter the Year of Joining of the Student " );
    scanf ( "%d", &y );
    name_acc_year ( y );
    /* Search data based on roll number */
    printf ( "\nEnter the Roll Number of the Student" );
    scanf ( "%d", &r );
    data_acc_rollno ( r ); /* roll number passed to function */
    return 0;
}
void set_student_data() /* Enter student data */
{
    int i;
    for ( i = 0; i < 450; i++ )
    {
        fflush ( stdin ); /* Flush the input buffer */
        printf ( "\nEnter the Roll Number of the student\n" );
        scanf ( "%d", &s[i].r_n );
        fflush ( stdin );
        printf ( "Enter the name of the student\n" );
        scanf ( "%s", s[i].name );
        fflush ( stdin );
        printf ( "Enter the name of the Department\n" );
        scanf ( "%s", s[i].dep );
        fflush ( stdin );
        printf ( "Enter the name of the Course\n" );
        scanf ( "%s", s[i].course );
        fflush ( stdin );
        printf ( "Enter the Year of Joining of the student\n" );
        scanf ( "%d", &s[i].y_o_j );
    }
}
/* function to display data */
void display()
{
    int i;
    for ( i = 0; i < 450; i++ )
    {
        printf ( "\nRoll Number %d = %d \n", i+1, s[i].r_n );
        printf ( "\nName of student %d = %s \n", i+1, s[i].name );
        printf ( "\nName of the Department = %s \n", s[i].dep );
        printf ( "\nName of the Course = %s \n", s[i].course );
        printf ( "\nYear of Joining %d = %d\n", i+1, s[i].y_o_j );
    }
}
/* function to get name based on year of joining */
void name_acc_year ( int y )
{
    int i, j = 0 ;
    for ( i = 0 ; i < 450 ; i++ )
    {
        if ( y == s[i].y_o_j )
        {
            printf ( "%s joined in the year %d\n", s[i].name,
            s[i].y_o_j );
            j = 1 ;
        }
    }
    if ( j == 0 )
    printf ( "\nNo student joined in the year %d", y ) ;
}
/* function to get student data based on roll number */
void data_acc_rollno ( int r )
{
    int i, j = 0 ;
    for ( i = 0 ; i < 450 ; i++ )
    {
        if ( s[i].r_n == r )
        {
            printf ( "\n\tRoll Number of student = %d\n", s[i].r_n ) ;
            printf ( "\n\tName of student = %s\n", s[i].name ) ;
            printf ( "\n\tDepartment = %s\n", s[i].dep ) ;
            printf ( "\n\tName of the Course = %s\n", s[i].course ) ;
            printf ( "\n\tYear of Joining = %d\n\n", s[i].y_o_j ) ;
            j = 1 ;
        }
    }
    if ( j == 0 )
    printf ( "\nNo such Roll Number present." ) ;
}
```

(b) 创建一个结构体，可包含银行客户的数据。需存储的数据为账户号码、姓名和账户余额。假设银行最多有 200 名客户。

- (1) 定义一个函数，打印余额低于 1000 卢比的每位客户的账户号码和姓名。
- (2) 如果客户请求取款或存款，应接收账户号码、金额和代码作为输入（1 表示存款，0 表示取款）。

定义一个函数，如果取款导致余额低于 1000 卢比，则打印消息“余额不足，无法进行指定取款”。

### 程序：

```c
/* Create structure of 200 customer's banks data */
# include <stdio.h>
/* function to link the floating point formats */
void fun()
{
 float f, *ff = &f;
}
/* structure for customer */
struct customer
{
 int acc_no ;
 char name[ 20 ] ;
 float bal_i_acc ;
};
struct customer cust[ 200 ];
/* function prototypes */
void with_dep ( int ano, float amount ) ;
void deposit ( int ano, float amount ) ;
void withdrawal ( int ano, float amount ) ;
void low_bal( );
void display( );
void set_cust_data( ) ;
int main()
{
 int i, ano, choice ;
 float amount ;
 /* initialise Customer record */
 set_cust_data ();
 /* display record of all the customers */
 display ();
 /* print name and account number of the customer
 whose balance is less then 1000 */
 low_bal ();
 /* withdraw or deposit the amount in account */
 printf ( "\nEnter acc no number and amount : " );
 scanf ( "%d%f", &ano, &amount );
 with_dep ( ano, amount );
 /* display all the records of the customers*/
 display ();
 return 0 ;
}
void with_dep ( int ano, float amount )
{
 int choice ;
 printf ( "Enter 1 for Deposit\tEnter 0 for Withdrawal" );
 scanf ( "%d", &choice );
 switch ( choice )
 {
 case 1 :
 deposit ( ano, amount );
 break ;
 case 0 :
 withdrawal ( ano, amount );
 break ;
 default :
 printf ( "You entered wrong choice\n" );
 }
}
void deposit ( int ano, float amount )
{
 int i, j = 0 ;
 for ( i = 0 ; i < 200 ; i++ )
 {
 if ( cust[i].acc_no == ano )
 {
 cust[i].bal_i_acc += amount ;
 j = 1 ;
 }
 }
 if ( j == 0 )
 printf ( "\n\tWrong Account Number\n" );
}
void withdrawal ( int ano, float amount )
{
 int i, j = 0 ;
 for ( i = 0 ; i < 200 ; i++ )
 {
 if ( cust [ i ].acc_no == ano )
 {
 j = 1 ;
 if ( cust [ i ].bal_i_acc < 1000 )
 {
 printf ( "\n\n\tThe Balance is insufficient for the specified Withdrawal\n" );
 }
 else
 if ( cust [ i ].bal_i_acc - 1000 >= amount )
 cust [ i ].bal_i_acc -= amount ;
 else
 printf ( "\nwithdrawal amount should be <= %f Rs.\n", cust [ i ].bal_i_acc - 1000 ) ;
 }
 }
 if ( j == 0 )
 printf ( "\n\tWrong Account Number\n" );
}
void low_bal ( )
{
 int i, j = 0 ;
 printf ( "\n\n\tName and Account no. with balance < 1000\n" ) ;
 for ( i = 0 ; i < 200 ; i++ )
 {
 if ( cust [ i ].bal_i_acc < 1000 )
 {
 j = 1 ;
 printf ( "\tCustomer Number = %d\n", i + 1 ) ;
 printf ( "\t\tAccount Number of Customer = %d\n", cust[i].acc_no ) ;
 printf ( "\n\tName of Customer = %s\n", cust[i].name ) ;
 }
 }
 if ( j == 0 )
 printf ( "\n\tAll customers have sufficient balance\n" ) ;
}
void display()
{
 int i ;
 for ( i = 0 ; i < 200 ; i++ )
 {
 printf ( "\n\nCustomer Number = %d\n", i+1 ) ;
 printf ( "\tAccount Number of Customer = %d\n", cust[i].acc_no ) ;
 printf ( "\tName of Customer = %s\n", cust[i].name ) ;
 printf ( "\tBalance Amount of Customer = %.3f\n", cust[i].bal_i_acc ) ;
 }
}
void set_cust_data()
{
 int i ;
 for ( i = 0 ; i < 200 ; i++ )
 {
 printf ( "\n\nEnter Account number of the Customer\n\t" ) ;
 scanf ( "%d", &cust[i].acc_no ) ;
 fflush ( stdin ) ;
 printf ( "\nEnter the name of the Customer\n\t" ) ;
 scanf ( "%s", cust[i].name ) ;
 fflush ( stdin ) ;
 printf ( "\nEnter balance amount in account\n\t" ) ;
 scanf ( "%f", &cust[i].bal_i_acc ) ;
 }
}
```

(c) 一家汽车公司为发动机零件编有序列号，从 AA0 到 FF9。零件的其他特性包括制造年份、材料和制造数量。

(1) 指定一个结构体以存储与零件对应的信息。





## (2)

编写一个程序，检索序列号在 BB1 和 CC6 之间的零件信息。

### 程序：

```c
/* Create structure to store engine parts data */
#include <stdio.h>
struct automobile
{
    int s_no ;
    int year_o_manu ;
    char material[ 20 ] ;
    int quantity ;
};
struct automobile part[ 2 ] ;
void retrieve( );
void display( );
void set_auto_data( );
int main( )
{
    int i ;
    /* set the values for the records*/
    set_auto_data( );
    /* list all the records*/
    display( );
    /* retrieve info on parts from BB1 to CC6*/
    retrieve( );
    return 0;
}
void retrieve( )
{
    int i, j = 0 ;
    printf( "\nList of parts between BB1 & CC6:" ) ;
    for ( i = 0 ; i < 2 ; i++ )
    {
        if ( ( part[ i ].s_no >= 0xbb1 ) && ( part[ i ].s_no <= 0xcc6 ) )
        {
            j = 1 ;
            printf( "\n\n\tPart Number = %d", i ) ;
            printf( "\nSerial Number = %x", part[ i ].s_no ) ;
            printf( "\nYear of manufacturing = %d", part[i].year_o_manu );
            printf( "\nMaterial used = %s", part[i].material );
            printf( "\nMfg Quantity = %d", part[i].quantity );
        }
    }
    if ( j == 0 )
        printf( "\nNo such record present" );
}

void display( )
{
    int i;
    for ( i = 0 ; i < 2 ; i++ )
    {
        printf( "\n\n\tPart Number = %d", i );
        printf( "\nSerial Number = %s", part[i].s_no );
        printf( "\nYear of mfg = %d", part[i].year_o_manu );
        printf( "\nMaterial used : %s", part[i].material );
        printf( "\nManufacture Quantity = %d", part[i].quantity );
    }
}

void set_auto_data( )
{
    int i;
    for ( i = 0 ; i < 2 ; i++ )
    {
        while ( 1 )
        {
            printf( "\nEnter the serial Number of the part" );
            printf( "\nNumber must be between AA0 and FF9 " );
            scanf( "%s", &part[i].s_no ) ;
            if ( part[i].s_no > 0xAA0 && part[i].s_no <= 0xFF9 )
                break ;
        }
        printf( "\nEnter the Year of manufacturing of the part" );
        scanf( "%d", &part[i].year_o_manu ) ;
        printf( "\nEnter the material of the part" );
        scanf( "%s", &part[i].material ) ;
        fflush( stdin ) ;
        printf( "\nEnter the quantity of the part" );
        scanf( "%d", &part[i].quantity ) ;
    }
}
```

## (d)

一条记录包含板球运动员的姓名、年龄、参加的测试赛场数以及得分的平均得分。创建一个结构体数组来存储 20 名此类板球运动员的记录，然后编写一个程序来读取这些记录，并按平均得分升序排列。使用 qsort( ) 标准库函数。

### 程序：

```c
/* Create array of structures, sort and display */
#include <malloc.h>
#include <stdio.h>
#include <stdlib.h>
void fun( );
int sort_fun( const void *, const void * );
void sortbyavg( );
void display( ) ;
void setdata( );
/* Function to link the floating point formats */
void fun( )
{
    float f, *ff = &f;
}
struct cric_player
{
    char name[ 20 ] ;
    int age ;
    int notest ;
    float avgrun ;
};
struct cric_player cpl[ 3 ] ;
int main( )
{
    /* set the values of the structure elements */
    setdata( ) ;
    /* display all the entries present in the structure */
    printf( "\nData as entered : \n" ) ;
    display( ) ;
    /* sort the array of structures */
    sortbyavg( ) ;
    printf( "\nData sorted on Average Runs :\n" ) ;
    display( ) ;
    return 0 ;
}
/* Function used for sorting the array of structures */
void sortbyavg( )
{
    int i, j ;
    struct cric_player t ;
    qsort ( ( struct cric_player * ) cpl, 3, sizeof ( cpl[ 0 ] ), sort_fun ) ;
}

int sort_fun ( const void *f, const void *ff )
{
    return ( ( ( struct cric_player * ) f ) -> avgrun -
             ( ( struct cric_player * ) ff ) -> avgrun ) ;
}

/* Function to display all the entries present in the structure */
void display( )
{
    int i ;
    for ( i = 0 ; i < 3 ; i++ )
    {
        printf ( "\n\n\tName : %s", cpl[ i ].name ) ;
        printf ( "\n\tAge : %d", cpl[ i ].age ) ;
        printf ( "\n\tNo of tests : %d", cpl[ i ].notest ) ;
        printf ( "\n\tAverage : %f", cpl[ i ].avgrun ) ;
    }
}

/* Function to set the values of the structure */
void setdata( )
{
    int i ;
    for ( i = 0 ; i < 3 ; i++ )
    {
        printf ( "\nEnter the name : " ) ;
        scanf ( "%s", &cpl[ i ].name ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the age : " ) ;
        scanf ( "%d", &cpl[ i ].age ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the total number of test matches played." ) ;
        scanf ( "%d", &cpl[ i ].notest ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the average number of runs:\n\t" ) ;
        scanf ( "%f", &cpl[ i ].avgrun ) ;
        fflush ( stdin ) ;
    }
}
```

## (e)

假设存在一个名为 **员工** 的结构体，用于存储员工代码、姓名和入职日期等信息。编写一个程序来创建结构体数组并向其中输入一些数据。然后提示用户输入当前日期。显示那些任期大于等于 3 年的员工姓名。

### 程序：

```c
/* To display the names of those employees whose tenure is
greater than equal to 3 years */
#include <stdio.h>
#include <stdlib.h>
#define NOOFEMP 5
struct date
{
    int day, month, year ;
} ;
int check_date ( struct date *dt ) ;
int main( )
{
    struct employee
    {
        int code ;
        char emp_name [ 20 ] ;
        struct date doj ;
    } ;
    struct employee emp [ NOOFEMP ] ;
    int i, chkdt ;
    struct date curr ;
    printf ( "\nEnter current date. " ) ;
    chkdt = check_date ( &curr ) ;
    if ( chkdt == 0 )
    {
        printf ( "\nImproper date entered" );
        exit ( 0 );
    }
    printf ( "\nEnter the info for %d employees : ", NOOFEMP );
    for ( i = 0 ; i < NOOFEMP ; i++ )
    {
        fflush ( stdin ) ;
        printf ( "\nEmp no %d : \nCode : ", i ) ;
        scanf ( "%d", &emp[ i ].code ) ;
        printf ( "\nName : " ) ;
        scanf ( "%s", emp[ i ].emp_name ) ;
        printf ( "\nDate of Joining (dd-mm-yyyy) : " ) ;
        chkdt = check_date ( &emp[ i ].doj ) ;
        if ( chkdt == 0 )
        {
            printf ( "\nImproper date entered" );
            exit ( 0 );
        }
    }
/* Print names of employees whose tenure is 3 years or more */
printf ( "\nEmployees whose tenure is 3 years or more : " );
for ( i = 0 ; i < NOOFEMP ; i++ )
{
    if ( curr.year > emp[ i ].doj.year + 3 )
    {
        printf ( "\n%s", emp[ i ].emp_name ) ;
        break ;
    }
    else
    {
        if ( curr.year == emp[ i ].doj.year + 3 )
        {
            if ( curr.month > emp[ i ].doj.month )
            {
                printf ( "\n%s", emp[ i ].emp_name ) ;
            }
            else
            {
                if ( ( curr.month == emp[ i ].doj.month ) &&
                ( curr.day >= emp[ i ].doj.day ) )
                printf ( "\n%s", emp[ i ].emp_name ) ;
            }
        }
    }
}
    }
    }
}
return 0 ;
}
/* Function to check the date entered */
int check_date( struct date *dt )
{
    printf( "\nEnter date (dd): " ) ;
    scanf ( "%d", &dt -> day ) ;
    printf ( "\nEnter month (mm): " ) ;
    scanf ( "%d", &dt -> month ) ;
    printf ( "\nEnter year (yyyy): " ) ;
    scanf ( "%d", &dt -> year ) ;
    if ( ( dt -> day > 31 || dt -> day < 0 ) ||
         ( dt -> month > 12 || dt -> month < 0 ) ||
         ( dt -> year > 9999 || dt -> year < 1000 ) )
    {
        return ( 0 ) ;
    }
    else
        return ( 1 ) ;
}
```

## (f)

创建一个名为 library 的结构体，用于存储入馆号、书名、作者姓名、书籍价格以及指示图书是否已借出的标志。编写一个菜单驱动程序来实现图书馆的工作。菜单选项应为：

- (1) 添加图书信息
- (2) 显示图书信息
- (3) 列出指定作者的所有图书
- (4) 列出由入馆号指定的书名
- (5) 列出图书馆中的图书数量
- (6) 按入馆号顺序列出图书
- (7) 退出

### 程序：

```c
/* A menu driven program */
#include <stdio.h>
#include <string.h>
#include <stdio.h>
void add_book( );
void disp_book( );
void disp_book_auth ( int aut_ano );
void sortbyano( );
int sort_function ( const void *f, const void *ff );
void linkfloat( );
struct library
{
    char book_title [ 20 ] ;
    char author_name [ 20 ] ;
    int accno ;
    float price ;
    int flag ;
} ;
int count ;
struct library book [ 10 ] ;
int main( )
{
    int choice ;
    while ( 1 )
    {
        printf( "\n1. Add book information" ) ;
        printf( "\n2. Display book information" ) ;
        printf( "\n3. List all books of given author" ) ;
        printf( "\n4. List the title of specified book" ) ;
        printf( "\n5. List the count of books in the library" ) ;
        printf( "\n6. List the books in order of accession number" ) ;
        printf( "\n7. Exit" ) ;
        printf( "\nYour choice ?" ) ;
        scanf( "%d", &choice ) ;
        switch ( choice )
        {
            case 1 :
                /* add book information */
                add_book( ) ;
                break ;
            case 2 :
                /* display book information */
                disp_book( ) ;
```





```c
break;
case 3:
    /* list all books of given author */
    disp_book_auth(0);
    break;
case 4:
    /* list the title of specified book */
    disp_book_auth(1);
    break;
case 5:
    /* list the count of books in the library */
    printf("\nTotal number of books = %d", count);
    break;
case 6:
    /* list the books in the order of accession number */
    sortbyano();
    break;
case 7:
    exit(0);
}
}
return 0;
}
/* Function to add a new book */
void add_book()
{
    if (count == 9)
    {
        printf("\nNo more space");
        return;
    }
    printf("\nEnter the details of the book");
    printf("\nName of the book: ");
    scanf("%s", book[count].book_title);
    printf("\nName of the author: ");
    scanf("%s", book[count].author_name);
    printf("\nAccession number of the book: ");
    scanf("%d", &book[count].accno);
    printf("\nPrice of the book: ");
    scanf("%f", &book[count].price);
    printf("\nIssued / Not Issued (0/1): ");
    scanf("%d", &book[count].flag);
    if ((book[count].flag != 0) && (book[count].flag != 1))
    {
        printf("\nImproper Status");
        return;
    }
    count++;
    printf("\nBook details entered");
}
/* Function to display books' info */
void disp_book()
{
    int i;
    printf("\nDetails of %d books in the library: ", count);
    for (i = 0; i < count; i++)
    {
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession number: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book: ");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
}
/* Function to display books' info for a given author */
void disp_book_auth(int aut_ano)
{
    char nm[20];
    int accno;
    int i = 0;
    int dec = 0;
    /* check if author name is given or accession no is given */
    if (aut_ano == 0)
    {
        printf("\nEnter the name of the author: ");
        scanf("%s", nm);
        printf("\nDetails of books by author %s in library. ", nm);
    }
    else
    {
        printf("\nEnter the accession number of the book: ");
        scanf("%d", &accno);
        printf("\nDetails of books with accession no %d: ", accno);
    }
    for (i = 0; i < count; i++)
    {
        if ((strcmp(nm, book[i].author_name) == 0) &&
            (aut_ano == 0))
            dec++;
        else
        {
            if (aut_ano == 1)
            {
                if (book[i].accno == accno)
                    dec++;
                else
                    continue;
            }
            else
                break;
        }
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession num of book: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book: ");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
    if (dec == 0)
        printf("\nNo such book");
}
/* Function to sort books by accession number */
void sortbyano()
{
    qsort((struct library *)book, count, sizeof(book[0]),
          sort_function);
    printf("\nAfter sorting by accession number ");
    disp_book();
}
int sort_function(const void *f, const void *ff)
{
    return (((struct library *)f)->accno -
            ((struct library *)ff)->accno);
}
void linkfloat()
{
    float a = 0, *b;
    b = &a;
    a = *b;
}
```

### (g) 定义一个函数来比较两个给定的日期。要存储日期，请使用包含三个成员的结构体，分别是 day、month 和 year。如果日期相等，该函数应返回 0，否则应返回 1。

## Program:

```c
/* Create Date structure and compare the dates */
#include <stdio.h>
#include <stdlib.h>
struct date
{
   int day, month, year ;
};
int check_date ( struct date *dt ) ;
int main( )
{
   int chkdt ;
   struct date d1, d2 ;
   /* Input the dates to be compared */
   printf ( "\nEnter the dates to be compared: " ) ;
   chkdt = check_date ( &d1 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   fflush ( stdin ) ;
   chkdt = check_date ( &d2 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   /*Compare the two structures*/
   if ( ( d1.day == d2.day ) && ( d1.month == d2.month )
      && ( d1.year == d2.year ) )
   {
      printf ( "\nDates are Equal" ) ;
   }
   else
   {
      printf ( "\nDates are Unequal" ) ;
   }
   return 0;
}
/* Function to check the date entered */
int check_date ( struct date *dt )
{
   printf ( "\nEnter date (dd: ) " );
   scanf ( "%d", &dt -> day ) ;
   printf ( "\nEnter month (mm): " );
   scanf ( "%d", &dt -> month ) ;
   printf ( "\nEnter year (yyyy): " );
   scanf ( "%d", &dt -> year ) ;
   if (( dt -> day > 31 || dt -> day < 0 ) ||
   ( dt -> month > 12 || dt -> month < 0 ) ||
   ( dt -> year > 9999 || dt -> year < 1000 ) )
   {
   printf ( "\nImproper date entered" );
   return ( 0 ) ;
   }
   else
   return ( 1 ) ;
}
```

## 控制台输入/输出

### [A] 以下程序的输出结果是什么？

```c
(a) #include <stdio.h>
#include <ctype.h>
int main()
{
    char ch;
    ch = getchar();
    if (islower(ch))
        putchar(toupper(ch));
    else
        putchar(tolower(ch));
    return 0;
}
```

| 输入 | 输出 |
|------|------|
| a    | A    |
| Z    | z    |

```c
(b) #include <stdio.h>
int main()
{
    int i = 2;
    float f = 2.5367;
    char str[] = "Life is like that";
    printf("%4d\%1.3f\%14s\n", i, f, str);
    return 0;
}
```

输出：

```
2 2.537 Life is like that
```

```c
(c) #include <stdio.h>
int main()
{
   printf( "More often than \\b\\b not \\rthe person who \\
   wins is the one who thinks he can\\n" );
   return 0 ;
}
```

输出：

```
the person who                      wins is the one who thinks he can!
```

```c
(d) #include <conio.h>
char p[] = "The sixth sick sheikh's sixth ship is sick";
int main()
{
   int i = 0;
   while (p[i] != '\\0')
   {
      putchar(p[i]);
      i++;
   }
   return 0;
}
```

输出：

```
The sixth sick sheikh's sixth ship is sick
```

### [B] 指出以下程序中的错误（如有）：

```c
(a) #include <stdio.h>
int main()
{
   int i;
   char a[] = "Hello";
   while (a[i] != '\\0')
   {
      printf( "%c",*a );
      a++;
   }
   return 0;
}
```

错误。需要左值。后缀递增运算符不能用于数组名。

```c
(b) #include <stdio.h>
int main()
{
   double dval;
   scanf("%f", &dval);
   printf("Double Value = %lf\n", dval);
   return 0;
}
```

无错误。但 scanf() 中用于 double 的格式说明符应为 lf 而非 f。

```c
(c) #include <stdio.h>
int main()
{
   int ival;
   scanf("%d\n", &n);
   printf("Integer Value = %d\n", ival);
   return 0;
}
```

错误。未定义符号 n。

```c
(d) #include <stdio.h>
int main()
{
   int dd, mm, yy;
   printf("Enter day, month and year\n");
   scanf("%d%d*c%d%*c%d", &dd, &mm, &yy);
   printf("The date is: %d- %d- %d\n", dd, mm, yy);
   return 0;
}
```

无错误。星号（*）充当抑制字符。在 scanf() 中给出 '*' 会跳过将下一个扫描值赋给指定地址。

```c
(e) #include <stdio.h>
int main()
{
   char text;
   sprintf(text, "%4d\t%2.2f\n%s", 12, 3.452, "Merry Go Round");
   printf("%s\n", text);
   return 0;
}
```

错误。text 必须是 char *。

```c
(f) #include <stdio.h>
int main()
{
   char buffer[50];
   int no = 97;
   double val = 2.34174;
   char name[10] = "Shweta";
   sprintf(buffer, "%%d %lf %%s", no, val, name);
   printf("%s\n", buffer);
   sscanf(buffer, "%%ad %2.2lf %s", &no, &val, name);
   printf("%s\n", buffer);
   printf("%%d %%lf %%s\n", no, val, name);
   return 0;
}
```

无错误。

### [C] 回答以下问题：

(a) 要将字符串 "We have got the guts, you get the glory!" 接收到数组 char str[100] 中，应使用以下哪个函数。

- 1. scanf("%s", str);
- 2. gets(str);
- 3. getche(str);
- 4. fgetchar(str);

答案：
2. gets()




- (b) 如果要通过键盘输入一个整数，应该使用哪个函数？
  - 1. scanf()
  - 2. gets()
  - 3. getche()
  - 4. getchar()

  答案：1. scanf()

- (c) printf() 函数的格式字符串可以包含以下哪项：
  - 1. 字符、格式说明符和转义序列
  - 2. 字符、整数和浮点数
  - 3. 字符串、整数和转义序列
  - 4. 引号、百分号和反斜杠字符

  答案：1. 字符、转换说明符和转义序列

- (d) printf() 函数中字段宽度说明符的用途是：
  - 1. 控制程序清单的页边距
  - 2. 指定数字的最大值
  - 3. 控制打印数字所用字体的大小
  - 4. 指定打印数字应使用多少列

  答案：4. 指定打印数字将使用多少列

- (e) 如果要正确对齐地显示以下输出，你会使用哪些格式说明符？

Discovery of India       Jawaharlal Nehru      425.50
My Experiments with Truth  Mahatma Gandhi      375.50
Sunny Days                 Sunil Gavaskar      95.50
One More Over              Erapalli Prasanna   85.00

  程序：
  ```c
  #include <stdio.h>
  int main( )
  {
   printf( "%-30s%-20s%-10.2f\n", "Discovery of India",
   "Jawaharlal Nehru", 425.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "My Experiments with Truth",
   "Mahatma Gandhi", 375.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "Sunny Days",
   "Sunil Gavaskar", 95.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "One More Over",
   "Erapalli Prasanna", 85.00 ) ;
   return 0 ;
  }
  ```

## 第十九章

### 文件输入/输出

### [A] 回答以下问题：

- (a) FILE 结构在哪个文件中定义？

  答案：stdio.h

- (b) 如果文件包含行“I am a boy\r\n”，则使用 fgets() 将此行读入数组 str[] 时，str[] 将包含什么？

  答案：I am a boy\r\n\0

- (c) 判断正误：
  - 1. 高级文件 I/O 函数的缺点是程序员必须管理文件缓冲区。答案：错误
  - 2. 如果以读取方式打开文件，则该文件必须存在。答案：正确
  - 3. 如果以写入方式打开的文件已存在，其内容将被覆盖。答案：正确
  - 4. 以追加模式打开文件时，文件必须存在。答案：错误

- (d) 以读取方式打开文件时，会执行以下哪些操作：
  - 1. 在磁盘上搜索文件是否存在。
  - 2. 将文件内容读入内存。
  - 3. 设置一个指向文件第一个字符的指针。
  - 4. 以上全部。

  答案：
  4. 以上全部

- (e) 以文本模式创建的文件，后续操作是否必须始终以文本模式打开？

  答案：
  是

### [B] 尝试回答以下问题：

- (a) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序来读取这些记录，并按姓名排序后显示。

  程序：
  ```c
  #include <stdio.h>
  #include <string.h>
  int main( )
  {
  FILE *fp ;
  struct stud
  {
  char name[ 40 ] ;
  int age ;
  } ;
  struct stud s, stud[ 10 ], temp ;
  int n, j, k, ii ;
  fp = fopen ( "STUDENT.DAT", "rb" ) ;
  n = 0 ;
  while ( fread ( &s, sizeof ( s ), 1, fp ) == 1 )
  {
      stud[ n ] = s ;
      n++ ;
  }
  for ( j = 0 ; j < n - 1 ; j++ )
  {
      for ( k = j + 1 ; k < n ; k++ )
      {
          if ( strcmp ( stud[ j ].name, stud[ k ].name ) > 0 )
          {
              temp = stud[ j ] ;
              stud[ j ] = stud[ k ] ;
              stud[ k ] = temp ;
          }
      }
  }
  fclose ( fp ) ;
  for ( j = 0 ; j < n ; j++ )
      printf ( "Name: %s age: %d\n", stud[ j ].name, stud[ j ].age ) ;
  return 0 ;
  }
  ```

- (b) 编写一个程序，将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。

  程序：
  ```c
  /* Program to copy one text file to another and replace all
  lowercase characters to uppercase */
  #include <stdio.h>
  #include <stdlib.h>
  #include <ctype.h> /* for prototypes of islower( ), toupper( ) */
  int main( )
  {
      FILE *fs, *ft ;
      char ch ;
      char source[ 67 ], target[ 67 ] ;
      puts ( "Enter source file name: " ) ;
      gets ( source ) ;
      puts ( "Enter target file name. " ) ;
      gets ( target ) ;
      fs = fopen ( source, "r" ) ;
      if ( fs == NULL )
      {
          puts ( "Unable to open source file" ) ;
          exit ( 0 ) ;
      }
      ft = fopen ( target, "w" ) ;
      if ( ft == NULL )
      {
          fclose ( fs ) ;
          puts ( "Unable to open target file" ) ;
          exit ( 0 ) ;
      }
      while ( ( ch = fgetc ( fs ) ) != EOF )
      {
          if ( islower ( ch ) )
              fputc ( toupper ( ch ), ft ) ;
          else
              fputc ( ch, ft ) ;
      }
      printf ( "\nFile copied!\n" ) ;
      fclose ( fs ) ;
      fclose ( ft ) ;
      return 0 ;
  }
  ```

- (c) 编写一个程序，从两个文件中交替合并行，并将结果写入新文件。如果一个文件的行数少于另一个文件，则较大文件的剩余行应直接复制到目标文件中。

  程序：
  ```c
  /* Copy the contents of two files alternatively in a new text file */
  #include <stdio.h>
  #include <string.h>
  int main( )
  {
      FILE *fs1, *fs2, *ft ;
      char str1[ 80 ], str2[ 80 ] ;
      char source1[ 67 ], source2[ 67 ], target[ 67 ] ;
      char *ptrch, newl = '\n' ;
      int flag = 0 ;
      puts ( "Enter source1 file name : " ) ;
      gets ( source1 ) ;
      puts ( "Enter source2 file name : " ) ;
      gets ( source2 ) ;
      puts ( "Enter target file name : " ) ;
      gets ( target ) ;
      fs1 = fopen ( source1, "r" ) ;
      if ( fs1 == NULL )
      {
          puts ( "Unable to open source1" ) ;
          exit ( 0 ) ;
      }
      fs2 = fopen ( source2, "r" ) ;
      if ( fs2 == NULL )
      {
          puts ( "Unable to open source2" ) ;
          fclose ( fs2 ) ;
          exit ( 0 ) ;
      }
      ft = fopen ( target, "w+" ) ;
      if ( ft == NULL )
      {
          fclose ( fs1 ) ;
          fclose ( fs2 ) ;
          puts ( "Unable to create target file" ) ;
          exit ( 0 ) ;
      }
      /* read the source files and copy the strings alternately */
      /* read till the eof of any one of the files is reached */
      while ( fgets ( str1, 79, fs1 ) != NULL )
      {
          ptrch = strchr ( str1, newl ) ;
          fputs ( str1, ft ) ;
          if ( !ptrch )
              fputs ( "\n", ft ) ;
          if ( fgets ( str2, 79, fs2 ) != NULL )
          {
              fputs ( str2, ft ) ;
              ptrch = strchr ( str2, newl ) ;
              flag = 1 ;
              if ( !ptrch )
                  fputs ( "\n", ft ) ;
          }
          else
              fputs ( "\n", ft ) ;
      }
      /* copy the contents of the file whose eof is not reached */
      if ( flag == 1 )
      {
          while ( fgets ( str2, 79, fs2 ) != NULL )
          {
              ptrch = strchr ( str2, newl ) ;
              fputs ( str2, ft ) ;
              if ( ptrch )
                  fputs ( "\n", ft ) ;
          }
      }
      printf ( "\nCopying files completed!!\n" ) ;
      fclose ( fs1 ) ;
      fclose ( fs2 ) ;
      fclose ( ft ) ;
      return 0 ;
  }
  ```

- (d) 编写一个程序，使用以下方法对文件进行加密/解密：

  - (1) 偏移密码：在偏移密码中，源文件中的每个字符都与一个固定值进行偏移，然后写入目标文件。

    例如，如果从源文件读取的字符是 'A'，则通过将 'A' 偏移一个固定值（例如 128）将其转换为新字符，然后将新字符写入目标文件。

    程序：
    ```c
    /* Encrypt / Decrypt a file using offset cipher */
    #include <stdio.h>
    FILE *fs, *ft ;
    void code ( ) ;
    void decode ( ) ;
    int main ( int argc, char *argv[ ] )
    {
        if ( argc != 4 )
        {
            puts ( "Improper usage. Correct usage is:\n" ) ;
            puts ( "CH161GF1 <source file> <target file> <C/D>\n" ) ;
            exit ( 1 ) ;
        }

        fs = fopen ( argv[ 1 ], "r" ) ;
        if ( fs == NULL )
        {
            printf ( "Cannot open source file\n" ) ;
            puts ( argv[ 1 ] ) ;
            exit ( 2 ) ;
        }

        ft = fopen ( argv[ 2 ], "w" ) ;
        if ( ft == NULL )
        {
            puts ( "Cannot open target file\n" ) ;
            puts ( argv[ 2 ] ) ;
            fclose ( fs ) ;
            exit ( 3 ) ;
        }

        if ( *argv[ 3 ] == 'c' || *argv[ 3 ] == 'C' )
            code ( ) ;
        else
        {
            decode ( ) ;
            fclose ( fs ) ;
            fclose ( ft ) ;
            printf ( "Mission Accomplished\n" ) ;
            return 0 ;
        }
    }

    void code ( )
    {
        int ch ;
        while ( ( ch = getc ( fs ) != EOF )
        {
    ```




```c
ch = ch + 128 ; /* encrypt */
putc ( ch, ft ) ;
}
}
void decode( )
{
int ch ;
while ( ( ch = getc ( fs ) ) != EOF )
{
ch = ch - 128 ; /* decrypt */
putc ( ch, ft ) ;
}
}
```

## (2) 替换密码

在这种密码中，从源文件读取的每个字符都会将一个相应的预定义字符写入目标文件。

例如，如果从源文件读取字符 'A'，并且我们决定将每个 'A' 替换为 '1'，那么每个 'A' 都会被 '1' 取代写入目标文件。同样，每个 'B' 都会被替换为 '5'，以此类推。

### 程序：

```c
/* Encrypt / Decrypt a file using substitution cipher */
/* Type the strings in arr1 and arr2 very meticulously */
/* Include <stdio.h> */
#include <stdio.h>
FILE *fs, *ft ;
void code( ) ;
void decode( ) ;
int main ( int argc, char *argv[ ] )
{
if ( argc != 4 )
{
puts ( "Improper usage. Correct usage is:\n" ) ;
puts ( "CH19Bd2 <source file> <target file> C/D\n" ) ;
exit ( 1 ) ;
}
fs = fopen ( argv[ 1 ], "r" ) ;
if ( fs == NULL )
{
puts ( "Cannot open source file\n" ) ;
exit ( 2 ) ;
}

ft = fopen ( argv[ 2 ], "w" ) ;
if ( ft == NULL )
{
puts ( "Cannot open target file\n" ) ;
fclose ( fs ) ;
exit ( 3 ) ;
}

if ( *argv[ 3 ] == 'c' || *argv[ 3 ] == 'C' )
    code() ;
else
{
    if ( *argv[ 3 ] == 'd' || *argv[ 3 ] == 'D' )
        decode() ;
    else
    {
        fclose ( fs ) ;
        fclose ( ft ) ;
        puts ( "Improper usage\n" ) ;
        exit ( 4 ) ;
    }
}

fclose ( fs ) ;
fclose ( ft ) ;

return 0 ;
}

void code()
{
    char ch ;
    int i = 0 ;
    char arr1[ 97 ] = " IOP{asdfghjkl;ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?`1234567890-=~!@#$%^&*()_+|qwertyuiop[QWERTYUIOP" ;
    char arr2[ 97 ] = " 1234567890-=~!@#$%^&*()_+|qwertyuiop[]QWERTYUIOP{asdfghjkl;ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?`" ;
    arr2[ 93 ] = '\\';
    arr1[ 93 ] = '\\';
    arr2[ 94 ] = '\\';
    arr1[ 94 ] = '\\';
    arr2[ 95 ] = '\\n';
    arr1[ 95 ] = '\\n';
    arr2[ 96 ] = '\\t';
    arr1[ 96 ] = '\\t';
    while ( ( ch = getc ( fs ) ) != EOF )
    {
        for ( i = 0 ; i <= 96 ; i++ )
        {
            if ( ch == arr1[ i ] )
                break ;
        }
        putc ( arr2[ i ], ft ) ;
    }
}

void decode( )
{
    char ch ;
    int i = 0 ;
    char arr1[ 97 ] = " 1234567890-=~!@#$%^&*()_+|qwertyuiop[]QWERTYUIOP{asdfghjkl;'ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?`" ;
    char arr2[ 97 ] = " IOP{asdfghjkl;'ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?`1234567890-=~!@#$%^&*()_+|qwertyuiop[QWERTYU" ;
    arr1[ 93 ] = '\\';
    arr2[ 94 ] = '\\';
    arr1[ 94 ] = '\\';
    arr2[ 95 ] = '\\n';
    arr1[ 95 ] = '\\n';
    arr2[ 96 ] = '\\t';
    arr1[ 96 ] = '\\t';
    while ( ( ch = getc ( fs ) ) != EOF )
    {
        for ( i = 0 ; i <= 96 ; i++ )
        {
            if ( ch == arr2[ i ] )
                break ;
        }
        putc ( arr1[ i ] , ft ) ;
    }
}
```

## (e) 在文件 'CUSTOMER.DAT' 中有 10 条记录，结构如下：

```c
struct customer
{
    int accno ;
    char name[ 30 ] ;
    float balance ;
};
```

在另一个文件 'TRANSACTIONS.DAT' 中有若干条记录，结构如下：

```c
struct trans
{
    int accno ;
    char trans_type ;
    float amount ;
};
```

元素 trans_type 包含 D/W，表示存款或取款。编写一个程序来更新 'CUSTOMER.DAT' 文件，即如果 trans_type 是 'D'，则通过将 amount 加到 balance 上来更新 'CUSTOMER.DAT' 中相应 accno 的余额。同样，如果 trans_type 是 'W'，则从余额中减去 amount。但是，在减去 amount 时，要确保金额不会透支，即账户中至少应保留 100 卢比。

### 程序：

```c
/* To copy a field from a data file to another data file */
# include <stdio.h>
# include <stdlib.h>
struct customer
{
    int accno ;
    char name[ 30 ] ;
    float balance ;
} ;
struct trans
{
    int accno ;
    char trans_type ;
    float amount ;
} ;
int main( )
{
    struct customer s ;
    struct trans ss ;
    FILE *fs, *ft ;
    int slen = sizeof( struct customer ) ;
    fs = fopen( "TRANSACTION.DAT", "rb" ) ;
    if ( fs == NULL )
    {
    puts( "Cannot open file: TRANSACTION.DAT\n" ) ;
    exit( 1 ) ;
    }
    ft = fopen( "CUSTOMER.DAT", "rb+" ) ;
    if ( ft == NULL )
    {
    puts ( "Cannot open file: CUSTOMER.DAT\n" ) ;
    fclose ( fs ) ;
    exit ( 2 ) ;
    }
    while ( fread( &ss, sizeof( ss ), 1, fs ) == 1 )
    {
    fseek( ft, 0, SEEK_SET ) ;
    while ( fread( &s, slen, 1, ft ) == 1 )
    {
    if ( s.accno == ss.accno )
    {
    if ( ss.trans_type == 'D' )
    s.balance += ss.amount ;
    else
    {
    if ( ( ss.trans_type == 'W' ) &&
    ( s.balance - ss.amount > 100 ) )
    s.balance -= ss.amount ;
    else
    s.balance = 100 ;
    }
    fseek ( ft, -slen, SEEK_CUR ) ;
    fwrite ( &s, slen, 1, ft ) ;
    break ;
    }
    }
    }
    fclose ( fs ) ;
    fclose ( ft ) ;
    return 0 ;
}
```

## (f) 文件中有 10 条记录，结构如下：

```c
struct date
{
    int d, m, y ;
};
struct employee
{
    int empcode[ 6 ] ;
    char empname[ 20 ] ;
    struct date join_date ;
    float salary ;
};
```

编写一个程序来读取这些记录，按 join_date 升序排列，并将其写入目标文件。

### 程序：

```c
/* To arrange records in a file in ascending order of joining date */
# include <stdio.h>
# include <stdlib.h>
struct date
{
    int d, m, y ;
};
int isgreater ( struct date, struct date ) ;
int main( )
{
    struct employee
    {
        int empcode[ 6 ] ;
        char empname[ 20 ] ;
        struct date join_date ;
        float salary ;
    } ;
    struct employee emp[ 100 ], s, temp ;
    int j, k ;
    FILE *fs, *ft ;
    int n ;
    fs = fopen ( "EMP.DAT", "rb" ) ;
    if ( fs == NULL )
    {
        puts ( "Cannot open file: EMP.DAT\n" ) ;
        exit ( 1 ) ;
    }
    ft = fopen ( "ASCEMP.DAT", "wb" ) ;
    if ( ft == NULL )
    {
        puts ( "Cannot open file: ASCEMP.DAT\n" ) ;
        fclose ( fs ) ;
        exit ( 2 ) ;
    }
    n = 0 ;
    while ( fread ( &s, sizeof( s ), 1, fs ) == 1 )
    {
        emp[ n ] = s ;
        n++ ;
    }
    for ( j = 0 ; j < n - 1 ; j++ )
    {
        for ( k = j + 1 ; k < n ; k++ )
        {
            if ( isgreater ( emp[ j ].join_date, emp[ k ].join_date ) )
            {
                temp = emp[j] ;
                emp[j] = emp[k] ;
                emp[j] = emp[k] ;
            }
        }
    }
    emp[ k ] = temp ;
}
for ( j = 0 ; j < n ; j++ )
    fwrite ( &emp[ j ] , sizeof ( s ) , 1 , ft ) ;
fclose ( fs ) ;
fclose ( ft ) ;
printf ( "Records arranged in ascending order\n" ) ;
return 0 ;
}

int isgreater ( struct date d1, struct date d2 )
{
    if ( d1.y > d2.y )
        return ( 1 ) ;
    else
    {
        if ( d1.y == d2.y )
        {
            if ( d1.m > d2.m )
                return ( 1 ) ;
            else
            {
                if ( ( d1.m == d2.m ) && ( d1.d >= d2.d ) )
                    return ( 1 ) ;
            }
        }
    }
    return 0 ;
}
```

## (g) 一家医院保存了一份献血者文件，其中每条记录的格式如下：

| 字段 | 大小 |
|------|------|
| 姓名 | 20 列 |
| 地址 | 40 列 |
| 年龄 | 2 列 |
| 血型 | 1 列（类型 1、2、3 或 4） |

编写一个程序来读取文件并打印所有年龄低于 25 岁且血型为 2 的献血者列表。

### 程序：

```c
/* To Read file in binary mode and display its contents */
# include <stdio.h>
int main( )
{
    struct donors
    {
        char name[ 21 ] ;
        char address[ 41 ] ;
        int age ;
        char bloodtype ;
    } ;
    struct donors hospital ;
    FILE *fp ;
    fp = fopen ( "hospital.dat", "rb" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file\n" ) ;
        exit ( 1 ) ;
    }
    while ( fread ( &hospital, sizeof ( hospital ), 1, fp ) == 1 )
    {
        if ( hospital.age < 25 && hospital.bloodtype == '2' )
            printf ( "%s %s %d %c\n", hospital.name,
                    hospital.address, hospital.age, hospital.bloodtype ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

要运行此程序，您必须有一个名为 "Hospital.dat" 的文件。如果您没有这样的文件，可以使用以下代码创建包含 5 条记录的文件。

```c
# include <stdio.h>
# include <stdlib.h>
int main( )
{
    struct donors
    {
```




```c
char name[21];
char address[41];
int age;
char bloodtype;
};
struct donors hospital;
int i;
FILE *fp;
fp = fopen("hospital.dat", "wb");
if (fp == NULL)
{
    puts("Cannot open file\n");
    exit(1);
}
for (i = 0; i < 5; i++)
{
    printf("\nName: ");
    scanf("%s", hospital.name);
    fflush(stdin);
    printf("\nAddress: ");
    scanf("%s", hospital.address);
    fflush(stdin);
    printf("\nAge: ");
    scanf("%d", &hospital.age);
    fflush(stdin);
    printf("\nType: ");
    scanf("%c", &hospital.bloodtype);
    fflush(stdin);
    fwrite(&hospital, sizeof(hospital), 1, fp);
}
fcloseall();
return 0;
}
```

### (h) 给定一个班级学生姓名列表，编写一个程序将姓名存储在磁盘文件中。提供显示列表中第 n 个姓名的功能，其中 n 从键盘读取。

### 程序:

```c
/* Create a file on disk, retrieve data as required */
```

```c
#include <stdio.h>
int main()
{
    FILE *fp;
    char name[21], ch, another = 'Y';
    int num, n;

    fp = fopen("student.dat", "w+");
    if (fp == NULL)
    {
        puts("Unable to create file\n");
        exit(1);
    }

    /* Loop for data entry */
    while (another == 'y' || another == 'Y')
    {
        puts("\nEnter the name of student : ");
        gets(name);
        fputs(name, fp); /* write data to file */
        fputs("\n", fp); /* add newline character at the end of record */
        puts("Do you want to add more names y/n");
        fflush(stdin);
        another = getch();
    }

    fseek(fp, 0L, SEEK_SET); /* File pointer reset to start of file */
    puts("\nEnter any number from the list");
    scanf("%d", &num);
    n = num;
    while (fgets(name, 21, fp) != NULL)
    {
        num--; /* count downwards to reach the required record */
        if (num == 0)
            printf("\nName of student no. %d is : %s\n", n, name);
    }
    if (num > 0)
        puts("No such number exists in the list\n");
    fseek(fp, 0L, SEEK_SET); /* reset file pointer */
    puts("\nList of students whose name starts with S : ");
    while (fgets(name, 21, fp) != NULL)
    {
        if (name[0] == 's' || name[0] == 'S')
            printf("%s", name);
    }
    fclose(fp);
    return 0;
}
```

### (i) 假设主文件包含两个字段——学号和学生姓名。学年末，一组学生加入班级，另一组学生离开。事务文件包含学号以及添加或删除学生的相应代码。

编写一个程序，创建另一个包含更新后的姓名和学号列表的文件。假设主文件和事务文件均按学号升序排列。更新后的文件也应按学号升序排列。

### 程序:

```c
/* Create an updated file from Master & Transaction File */
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *mf, *tf, *uf;
    struct master /* Master file structure */
    {
        int rollno;
        char name[20];
    };
    struct transaction /* Transaction file structure */
    {
        char code;
        int rollup;
        char name1[20];
    };
    struct master student, newstudent;
    struct transaction add_del;
    int msz = sizeof(struct master);
    mf = fopen("master.dat", "r");
    if (mf == NULL)
    {
        puts("Unable to open master file\n");
        exit(1);
    }
    tf = fopen("transact.dat", "r");
    if (tf == NULL)
    {
        puts("Unable to open transaction file\n");
        fclose(mf);
        exit(2);
    }
    uf = fopen("updated.dat", "w+");
    if (uf == NULL)
    {
        puts("Unable to create updated file\n");
        fclose(mf);
        fclose(tf);
        exit(3);
    }
    while (fread(&add_del, sizeof(struct transaction), 1, tf) == 1)
    {
        fread(&student, msz, 1, mf);
        /* if code = d, don't do anything */
        if (add_del.code == 'd')
        {
            if (student.rollno == add_del.rollup)
                continue;
            else
            {
                /* code != d, write to updated file from master file */
                while (student.rollno != add_del.rollup)
                {
                    fwrite(&student, msz, 1, uf);
                    fread(&student, msz, 1, mf);
                }
            }
            continue;
        }
        /* write all records from master file to updated file where
        roll no of master file < roll no of transaction file */
        if (student.rollno < add_del.rollup)
        {
            fwrite(&student, msz, 1, uf);
            fread(&student, msz, 1, mf);
        }
        /* copy record from transaction file to updated file where
        code != d (new student has to be added) */
        newstudent.rollno = add_del.rollup;
        strcpy(newstudent.name, add_del.name1);
        fwrite(&newstudent, msz, 1, uf);
        fseek(mf, -msz, SEEK_CUR);
    } /* end of while loop */
    /* write rest of the records from master file to updated file for
    which there is no matching record in transaction file */
    while (fread(&student, msz, 1, mf) == 1)
        fwrite(&student, msz, 1, uf);
    fclose(mf);
    fclose(tf);
    fclose(uf);
    printf("Updated file saved\n");
    return 0;
}
```

可以使用以下代码创建 "master.dat" 和 "transact.dat" 文件。请确保目录设置正确。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *mf, *tf, *uf;
    struct master
    {
        int rollno;
        char name[20];
    };
    struct transaction
    {
        char code;
        int rollup;
        char name[20];
    };
    struct master student, newstudent;
    struct transaction add_del;
    int i, msz = sizeof(struct master);
    mf = fopen("master.dat", "w");
    if (mf == NULL)
    {
        puts("Unable to open master file\n");
        exit(1);
    }
    for (i = 0; i < 2; i++)
    {
        printf("\nRollno: ");
        scanf("%d", &student.rollno);
        fflush(stdin);
        printf("\nName: ");
        scanf("%s", &student.name);
        fflush(stdin);
        fwrite(&student, sizeof(student), 1, mf);
    }
    fcloseall();

    tf = fopen("transact.dat", "w");

    if (tf == NULL)
    {
        puts("Unable to open master file\n");
        exit(2);
    }
    for (i = 0; i < 1; i++)
    {
        printf("\nCode: ");
        scanf("%c", &add_del.code);
        fflush(stdin);
        printf("\nRollno: ");
        scanf("%d", &add_del.rollup);
        fflush(stdin);
        printf("\nName: ");
        scanf("%s", &add_del.name1);
        fflush(stdin);
        fwrite(&add_del, sizeof(add_del), 1, tf);
    }
    fcloseall();

    return 0;
}
```

### (j) 给定一个文本文件，编写一个程序创建另一个文本文件，删除单词“a”、“the”、“an”，并将每个替换为一个空格。

### 程序:

```c
/* Create a new text file after replacing "a", "an" & "the" with a blank space from a given text file */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
FILE *ft;
int charcount;
void newstr(char *, char *);
int main()
{
    FILE *fs;
    char str[80], source[67], target[67];
    char *apstr[] = { "a", "the", "an" };
    int i;
    puts("Enter source file name. ");
    gets(source);
    puts("Enter target file name. ");
    gets(target);
    fs = fopen(source, "r"); /* read only mode for source file */
    if (fs == NULL)
    {
        puts("Unable to open source file\n");
        exit(1);
    }
    ft = fopen(target, "w+");
    if (ft == NULL)
    {
        fclose(fs);
        puts("Unable to create target file\n");
        exit(2);
    }
    while (fgets(str, 79, fs) != NULL)
    {
        newstr(str, apstr[0]);
        for (i = 1; i <= 2; i++)
        {
            fseek(ft, -charcount, SEEK_CUR);
            fgets(str, charcount, ft);
            fseek(ft, -charcount, SEEK_CUR);
            newstr(str, apstr[i]);
        }
    }
    fclose(fs);
    fclose(ft);
    return 0;
}

void newstr(char *p, char *t)
{
    int len = strlen(t);
    charcount = 0;
    while (*p)
    {
        if (((!strncmp(p, t, len) && (*(p - 1) == ' ')) && (*(p + len) == ' ' || *(p + len) == '\n'))
           || ((!strncmp(p, t, len) && charcount == 0) && (*(p + len) == ' ' || *(p + len) == '\n')))
        {
            fputc(' ', ft);
            p = p + strlen(t) - 1;
        }
        else
            fputc(*p, ft);
        p++;
        charcount++;
    }
}
```





## 输入/输出中的更多问题

### [A] 回答以下问题：

(a) 你将如何使用下面给出的程序来执行以下操作？

- 将一个文件的内容复制到另一个文件中。
- 创建一个新文件并向其中添加一些文本。
- 显示现有文件的内容。

```
#include <stdio.h>
int main()
{
    char ch, str[10];
    while ((ch = getc(stdin)) != -1)
        putc(ch, stdout);
    return 0;
}
```

答案：

假设上述程序存储在名为'Sample.c'的文件中，编译后将生成名为'Sample.exe'的文件。

要将一个文件的内容复制到另一个文件中：

C:>Sample.exe < trial.txt > newtrial.txt

要创建一个新文件并向其中添加一些文本：

C:>Sample.exe > trial.txt

要显示现有文件的内容：

C:>Sample.exe < trial.txt

### (b) 判断正误：

- (1) 即使在定义main()函数时没有参数，我们也可以在命令行中发送参数。
  答案：错误

- (2) 使用标准文件指针时，不需要使用fopen()打开文件。
  答案：正确

- (3) argv数组的第0个元素始终指向可执行文件的名称。
  答案：错误

### (c) 编写一个使用命令行参数的程序，在文件中查找一个单词并将其替换为指定的单词。程序的用法如下所示。

C> change <old word> <new word> <filename>

程序：

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
FILE *fs, *ft;
int newstr(char *, char *, char *);
int main(int argc, char *argv[])
{
    char str[80];
    int newstr(char *s, char *t, char *n);
    if (argc != 4)
    {
        puts("Improper number of arguments\n");
        exit(1);
    }
    fs = fopen(argv[3], "r");
    printf("%s\n%s\n%s\n%s\n", argv[0], argv[1],
           argv[2], argv[3]);
    if (fs == NULL)
    {
        puts("Unable to open source file\n");
        exit(2);
    }
    ft = fopen("temp.txt", "w");
    if (ft == NULL)
    {
        puts("Unable to open target file\n");
        fclose(fs);
        exit(3);
    }
    while (fgets(str, 79, fs) != NULL)
        newstr(str, argv[1], argv[2]);
    fclose(fs);
    fclose(ft);
    remove(argv[3]);
    rename("temp.txt", argv[3]);
    return 0;
}
int newstr(char *line, char *search, char *replace)
{
    char *p;
    int offset;
    char pre[80], post[80], final[80];
    p = strstr(line, search);
    if (p == NULL)
        return;
    offset = p - line;
    strncpy(pre, line, offset);
    pre[offset] = '\0';
    strcpy(post, "");
    strcpy(post, p + strlen(search));
    strcpy(final, pre);
    strcat(final, replace);
    strcat(final, post);
    fputs(final, ft);
}
```

### (d) 编写一个可在命令提示符下用作计算实用程序的程序。程序的用法如下所示。

C> calc <switch> <n> <m>

其中，n和m是两个整数操作数，switch是算术运算符或比较运算符之一。如果提供算术运算符，则输出应为运算结果。如果提供比较运算符，则输出应为True或False。

### 程序：

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main(int argc, char *argv[])
{
    int i, first, second, result;
    /* arithmetic and logical operators */
    char *str[] = { "+", "-", "*", "/", "%", "<", ">", "<=", ">=",
                    "==", "!=" };
    /* check if proper no of arguments are passed */
    if (argc != 4)
    {
        puts("Improper number of arguments\n");
        exit(1);
    }
    /* check if the entered operator is valid */
    for (i = 0; i < 11; i++)
    {
        if (strcmp(argv[1], str[i]) == 0)
            break;
    }
    if (i == 11)
    {
        printf("\nNot a valid operator\n");
        exit(2);
    }
    first = atoi(argv[2]);
    second = atoi(argv[3]);
    printf("\nResult of the operation is:\n");
    switch (i)
    {
        case 0:
            result = first + second;
            printf("%d\n", result);
            break;
        case 1:
            result = first - second;
            printf("%d\n", result);
            break;
        case 2:
            result = first * second;
            printf("%d\n", result);
            break;
        case 3:
            result = first / second;
            printf("%d\n", result);
            break;
        case 4:
            result = first % second;
            printf("%d\n", result);
            break;
        case 5:
            result = first < second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
        case 6:
            result = first > second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
        case 7:
            result = first <= second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
        case 8:
            result = first >= second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
        case 9:
            result = first == second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
        case 10:
            result = first != second;
            result == 0 ? printf("False\n") : printf("True\n");
            break;
    }
    return 0;
}
```

## 第二十一章

### 位运算

### [A] 尝试回答以下问题：

(a) 在一项校际竞赛中，不同学院之间进行板球、篮球、足球、曲棍球、草地网球、乒乓球、搏击棋和国际象棋等多种体育项目。特定学院赢得的比赛信息存储在整数变量game的位号0、1、2、3、4、5、6、7和8中。在5场或更多比赛中获胜的学院将获得“全能冠军”奖杯。如果通过键盘输入一个表示上述位模式的数字，请编写一个程序，找出该学院是否获得了“全能冠军”奖杯，以及学院赢得的比赛名称。

程序：

```
#include <stdio.h>
int main()
{
    int game;
    int cnt, count = 0;
    printf("\nEnter any number. ");
    scanf("%d", &game);
    /* count the no of games won */
    for (cnt = 1; cnt <= 256; cnt *= 2)
    {
        if ((game & cnt) == cnt) /* bits 0 to 7 */
            count++;
    }
    printf("Matches won by the college are: %d\n", count);
    if (count >= 5)
    {
        printf("College won Champion of Champions trophy\n");
        printf("The games won by the college are:\n");
        if ((game & 1) == 1) /* bit 0 */
            printf("Cricket\n");
        if ((game & 2) == 2) /* bit 1 */
            printf("Basketball\n");
        if ((game & 4) == 4) /* bit 2 */
            printf("Football\n");
        if ((game & 8) == 8) /* bit 3 */
            printf("Hockey\n");
        if ((game & 16) == 16) /* bit 4 */
            printf("Lawn tennis\n");
        if ((game & 32) == 32) /* bit 5 */
            printf("Table tennis\n");
        if ((game & 64) == 64) /* bit 6 */
            printf("Carrom\n");
        if ((game & 128) == 128) /* bit 7 */
            printf("Chess\n");
    }
    return 0;
}
```

(b) 动物可能是犬科（狗、狼、狐狸等）、猫科（猫、猞猁、美洲豹等）、鲸目（鲸鱼、独角鲸等）或有袋类（考拉、袋熊等）。特定动物是否为犬科、猫科、鲸目或有袋类的信息分别存储在整数变量type的位号0、1、2和3中。变量type的位号4存储动物是食肉动物还是食草动物的信息。

对于以下动物，完成程序以确定该动物是食草动物还是食肉动物。还要确定该动物是犬科、猫科、鲸目还是有袋类。

```
struct animal
{
    char name[30];
    int type;
}
```

```
struct animal a = { "OCELOT", 18 };
```

程序：

```
#include <stdio.h>
int main()
{
    struct animal
    {
        char name[30];
        int type;
    };
    static struct animal a = { "OCELOT", 18 };
    int ani;
    printf("\nAnimal is.");
    ani = a.type;
    if ((ani & 1) == 1) /* bit 0 */
        printf("Canine\n");
    if ((ani & 2) == 2) /* bit 1 */
        printf("Feline\n");
    if ((ani & 4) == 4) /* bit 2 */
        printf("Cetacean\n");
    if ((ani & 8) == 8) /* bit 3 */
        printf("Marsupial\n");
    printf("Animal is also a ");
    if ((ani & 16) == 16) /* bit 4 */
        printf("Carnivore\n");
    else
        printf("Herbivore\n");
    return 0;
}
```

(c) 为了节省磁盘空间，学生信息存储在一个整数变量中。位号0到3分别指示学生是一年级、二年级、三年级还是四年级学生。位号4到7指示学生的专业是机械、化学、电子还是计算机科学。其余位存储房间号。4名学生的此类数据存储在以下数组中：

```
int data[] = { 273, 548, 786, 1096 };
```



编写一个程序，使用这些数据并显示学生的相关信息。

### 程序：

```c
/* Determine the year, branch and room number */
#include <stdio.h>
#define _BV(x) (1 << x)
int main()
{
    int i, num, roomnum;
    unsigned short int data[] = { 273, 548, 786, 1096 };
    for (i = 0; i < 4; ++i)
    {
        num = data[i];
        if ((num & _BV(0)) == _BV(0))
            printf("Year: First year\n");
        if ((num & _BV(1)) == _BV(1))
            printf("Year: Second year\n");
        if ((num & _BV(2)) == _BV(2))
            printf("Year: Third year\n");
        if ((num & _BV(3)) == _BV(3))
            printf("Year: Fourth year\n");
        if ((num & _BV(4)) == _BV(4))
            printf("Branch: Mechanical\n");
        if ((num & _BV(5)) == _BV(5))
            printf("Branch: Chemical\n");
        if ((num & _BV(6)) == _BV(6))
            printf("Branch: Electronics\n");
        if ((num & _BV(7)) == _BV(7))
            printf("Branch: CS\n");
        roomnum = num >> 8;
        printf("Room number: %d\n", roomnum);
    }
    return 0;
}
```

### (d) 以下程序的输出将是什么？

```c
#include <stdio.h>
int main()
{
    int i = 32, j = 65, k, l, m, n, o, p;
    k = i | 35;
    l = ~k;
    m = i & j;
    n = j ^ 32;
    o = j << 2;
    p = i >> 5;
    printf("k = %d l = %d m = %d\n", k, l, m);
    printf("n = %d o = %d p = %d\n", n, o, p);
    return 0;
}
```

输出：
k = 35 l = -36 m = 0
n = 97 o = 260 p = 1

## [B] 回答以下问题：

### (a) 以下每个二进制数的十六进制等效值是什么？

```
01011010           11000011
10101010011110101  1111000001011010
```

- 5A
- C3
- AA75
- F05A

### (b) 使用按位复合赋值运算符重写以下表达式：

```
a = a | 3
a = a & 0x48
b = b ^ 0x22
c = c << 2
```

```
a |= 3;
a &= 0x48;
b ^= 0x22;
c <<= 2;
```

### (c) 考虑一个无符号整数，其中最右边的位编号为 0。编写一个函数 checkbits(x, p, n)，如果从位置 p 开始的所有 n 位都置位，则返回 true。例如，checkbits(x, 4, 3) 如果数字 x 中的位 4、3 和 2 都是 1，则返回 true。

### 程序：

```c
#include <stdio.h>
#include <math.h>
#define _BV(x) (1 << x)
void showbits(unsigned int);
int checkbits(unsigned int, int, int);
int main()
{
    unsigned int x = 0xF0FF;
    int n, p;
    int flag;
    printf("Value of x = ");
    showbits(x);
    printf("\n");
    printf("Enter position and number of bits:\n");
    scanf("%d %d", &p, &n);
    flag = checkbits(x, p, n);
    if (flag == 1)
        printf("%d bits from pos %d are turned on\n", n, p);
    else
        printf("%d bits from pos %d are not turned on\n", n, p);
    return 0;
}
void showbits(unsigned int n)
{
    int i;
    unsigned int j, k, andmask;
    for (i = 15; i >= 0; i--)
    {
        j = i;
        k = n & _BV(j);
        k = 0 ? printf("0") : printf("1");
    }
}
int checkbits(unsigned int x, int p, int n)
{
    int i;
    for (i = 0; i < n; i++)
    {
        if (x & _BV(p) != _BV(p))
            return 0;
        p--;
    }
    return 1;
}
```

### (d) 编写一个程序，将一个 8 位数读入变量中，并检查其第 3、6 和 7 位是否置位。

### 程序：

```c
/* Program to check if 3rd, 6th and 7th bit of a number is on */
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char);
int main()
{
    unsigned char a;
    unsigned int num;
    printf("\nEnter a number: ");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    showbits(num);
    printf("\n");
    if ((a & _BV(3)) == _BV(3))
        printf("Its third bit is on\n");
    else
        printf("Its third bit is off\n");
    if ((a & _BV(6)) == _BV(6))
        printf("Its sixth bit is on\n");
    else
        printf("Its sixth bit is off\n");
    if ((a & _BV(7)) == _BV(7))
        printf("Its seventh bit is on\n");
    else
        printf("Its seventh bit is off\n");
    return 0;
}
void showbits(unsigned char n)
{
    int i;
    unsigned char k, andmask;
    for (i = 7; i >= 0; i--)
    {
        andmask = 1 << i;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (e) 编写一个程序，接收一个无符号 16 位整数，然后使用按位运算符交换其两个字节的内容。

程序：

```c
/* Program to exchange the contents of numbers two bytes */
#include <stdio.h>
void showbits(unsigned int);
int main()
{
    unsigned short int num, leftbyte, rightbyte, newnum;
    printf("Enter a number : ");
    scanf("%hu", &num);
    showbits(num);
    printf("\n");
    leftbyte = (num & 0xFF00) >> 8;
    rightbyte = num & 0x00FF;
    newnum = (rightbyte << 8) | leftbyte;
    printf("New number after exchanging bytes : ");
    showbits(newnum);
    printf("\n");
    return 0;
}
void showbits(unsigned int n)
{
    int i;
    unsigned int j, k, andmask;
    for (i = 15; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (f) 编写一个程序，将一个 8 位数读入变量中，然后交换其高 4 位和低 4 位。

### 程序：

```c
/* Program to exchange the contents of numbers two bytes */
#include <stdio.h>
void showbits(unsigned int);
int main()
{
    unsigned short int num;
    unsigned char a, leftnibble, rightnibble, newnum;
    printf("Enter a number : ");
    scanf("%hu", &num);
    a = num & 0x00FF;
    showbits(num);
    printf("\n");
    leftnibble = (a & 0xF0) >> 4;
    rightnibble = a & 0x0F;
    newnum = (rightnibble << 4) | leftnibble;
    printf("New number after exchanging nibbles: ");
    showbits(newnum);
    printf("\n");
    return 0;
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k = 0 ? printf("0") : printf("1");
    }
}
```

### (g) 编写一个程序，将一个 8 位数读入变量中，然后将其奇数位设置为 1。

### 程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, b, c;
    unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    b = _BV(1) | _BV(3) | _BV(5) | _BV(7);
    a = a | b; showbits(a);
    printf("\n");
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k = 0 ? printf("0") : printf("1");
    }
}
```

### (h) 编写一个程序，将一个 8 位数读入变量中，然后检查其第 3 位和第 5 位是否置位。如果发现这些位已置位，则将其清零。

程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, mask;
    short unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    printf("a = ");
    showbits(a);
    printf("\n");
    mask = _BV(3);
    if ((a & mask) == mask)
    {
        printf("3rd bit is on... will put it off\n");
        a = a & ~mask;
        printf("a = ");
        showbits(a);
        printf("\n");
    }
    else
        printf("3rd bit is on\n");
    mask = _BV(5);
    if ((a & mask) == mask)
    {
        printf("5th bit is on... will put it off\n");
        a = a & ~mask;
        printf("a = ");
        showbits(a);
        printf("\n");
    }
    else
        printf("5th bit is off\n");
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (i) 编写一个程序，将一个 8 位数读入变量中，然后检查其第 3 位和第 5 位是否清零。如果发现这些位已清零，则将其置位。

### 程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, mask;
    short unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    printf("a = ");
    showbits(a);
    printf("\n");
    mask = _BV(3);
    if ((a & mask) == mask)
        printf("3rd bit is on\n");
    else
```





```
printf ( "3rd bit is off... will put it on\n" ) ;
a = a | mask ;
printf ( "a = " ) ;
showbits ( a ) ;
printf ( "\n" ) ;
}
mask = _BV( 5 ) ;
if ( ( a & mask ) == mask )
{
printf ( "5th bit is on\n" ) ;
}
else
{
printf ( "5th bit is off... will put it on\n" ) ;
a = a | mask ;
printf ( "a = " ) ;
showbits ( a ) ;
printf ( "\n" ) ;
}
}
void showbits ( unsigned char n )
{
int i ;
unsigned char j, k, andmask ;
for ( i = 7 ; i >= 0 ; i-- )
{
j = i ;
andmask = 1 << j ;
k = n & andmask ;
k == 0 ? printf ( "0" ) : printf ( "1" ) ;
}
}
```

(j) 使用本章中的 BV 宏重写 showbits() 函数。

Program:

```
# define _BV(x) ( 1 << x )
void showbits ( unsigned char n )
{
int i ;
unsigned char j, k ;
for (i = 7 ; i >= 0 ; i -- )
{
    j = i ;
    k = n & _BV(j) ;
    k == 0 ? printf ( "0" ) : printf ( "1" ) ;
}
}
```

## 第二十二章

### 杂项特性

### [A] 以下程序的输出将是什么？

```
(a) # include <stdio.h>
int main()
{
    enum status { pass, fail, atkt } ;
    enum status stud1, stud2, stud3 ;
    stud1 = pass ;
    stud2 = fail ;
    stud3 = atkt ;
    printf ( "%d %d %d\n", stud1, stud2, stud3 ) ;
    return 0 ;
}
```

输出：
0 1 2

```
(b) # include <stdio.h>
int main()
{
    printf ( "%f\n", ( float ) ( ( int ) 3.5 / 2 ) ) ;
    printf ( "%d\n", ( int ) ( ( float ) 3 / 2 * 3 ) ) ;
    return 0 ;
}
```

输出：
1.000000
4

### [B] 指出以下程序中的错误（如果有）：

```
# include <stdio.h>
int main( )
{
    typedef struct patient
    {
        char name[ 20 ] ; int age ;
        int systolic_bp ; int diastolic_bp ;
    } ptt ;
    ptt p1 = { "anil", 23, 110, 220 } ;
    printf ( "%s %d\n", p1.name, p1.age ) ;
    printf ( "%d %d\n", p1.systolic_bp, p1.diastolic_bp ) ;
    return 0 ;
}
```

无错误

```
# include <stdio.h>
void show( ) ;
int main( )
{
    void ( *s )( ) ;
    s = show ;
    ( *s )( ) ;
    s( ) ;
    return 0 ;
}
void show( )
{
    printf ( "don't show off. It won't pay in the long run\n" ) ;
}
```

无错误

```
# include <stdio.h>
void show( int, float ) ;
int main( )
{
    void ( *s )( int, float ) ;
    s = show ;
    ( *s )( 10, 3.14 ) ;
    return 0 ;
}
void show ( int i, float f )
{
printf ( " %d %f \n", i, f ) ;
}
```

无错误

### [C] 尝试以下问题：

(a) 编写一个程序，将日期信息存储在包含三个成员（day、month 和 year）的结构体中。使用位字段，day 号应存储在 day 的前 5 位中，month 号存储在 month 的 4 位中，year 存储在 year 的 12 位中。编写一个程序，读取 10 名员工的入职日期，并按年份升序显示它们。

Program:

```
/* To store joining dates using bit fields */
# include <stdio.h>
int main ( )
{
struct date
{
unsigned day : 5 ;
unsigned month : 4 ;
unsigned year : 12 ;
} ;
struct date dt [ 10 ], temp ;
int i, j, d, m, y ;
printf ( "Enter joining dates (dd-mm-yyyy) of 10 employees\n" ) ;
for ( i = 0 ; i < 10 ; i++ )
{
scanf ( " %d %d %d", &d, &m, &y ) ;
if ( d < 1 || d > 31 || m < 1 || m > 12 )
{
printf ( "Invalid date, enter new date\n" ) ;
i-- ;
continue ;
}
dt [ i ].day = d ;
dt[i].month = m ;
dt[i].year = y ;
}
for ( i = 0 ; i < 9 ; i++ )
{
    for ( j = i + 1 ; j < 10 ; j++ )
    {
        if ( dt[j].year < dt[i].year )
        {
            temp = dt[i] ;
            dt[i] = dt[j] ;
            dt[j] = temp ;
        }
    }
}
for ( i = 0 ; i < 10 ; i++ )
    printf ( "%d %d %d\n", dt[i].day, dt[i].month, dt[i].year ) ;
return 0 ;
}
```

(b) 编写一个程序，读取并存储保单持有人的信息。信息包含性别、持有人是否为未成年人/成年人、保单名称和保单期限等详细信息。使用位字段存储这些信息。

Program:

```c
/* To store information about insurance policy holder */
#include <stdio.h>
# include <string.h>
int main()
{
    struct policy_holder
    {
        unsigned gender : 1 ; // 0-Male, 1-Female
        unsigned status : 1 ; // 0-Minor, 1-Major
        char name[ 20 ] ;
        unsigned dr : 5 ;
    };
    struct policy_holder h ;
    int g, s, d ;
    char n[ 20 ] ;
    printf ( "\nEnter gender (0-Male, 1-Female): " ) ;
    scanf ( "%d", &g ) ;
    printf ( "\nEnter status (0-Minor, 1-Major): " ) ;
    scanf ( "%d", &s ) ;
    printf ( "\nEnter name of the policy holder: " ) ;
    scanf ( "%s", n ) ;
    printf ( "\nEnter duration (1 to 25 yrs) of the policy: " ) ;
    scanf ( "%d", &d ) ;
    h.gender = g ;
    h.status = s ;
    strcpy ( h.name, n ) ;
    h.dr = d ;
    printf ( "Name: %s\n", h.name ) ;
    printf ( "Gender: %s\n", h.gender == 0 ? "Male" : "Female" ) ;
    printf ( "Status: %s\n", h.status == 0 ? "Minor" : "Major" ) ;
    printf ( "Duration %d\n", h.dr ) ;
    return 0 ;
}
```

## 第二十三章

### 周期测试 课程测试

### 周期测试 I

### [A] 填空：[5 分，每空 1 分]

- (1) 表达式 i++ 与 ++i 相同。
- (2) Real / float / double 类型的值不能使用 switch-case 检查。
- (3) C 程序中的每条指令必须以 ; 结尾。
- (4) int 数据类型的大小为 4 字节。
- (5) 即使条件为假，do-while 循环中编写的语句也至少会执行一次。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 语句 for ( ; ; ) 是一个有效语句。正确
- (2) 在 if – else if – else 语句中，else 子句在所有 if 都失败时生效。正确
- (3) ^ 运算符用于在 C 中执行幂运算。错误
- (4) C 只允许 = 运算符左侧有一个变量。正确
- (5) 条件运算符不能嵌套。错误

### [C] 以下程序的输出将是什么？[5 分，每题 1 分]

- 5 5 6
- 65 A
- 2 1
- 21 525
- 0 1

### [D] 指出以下程序中的错误（如果有）：[5 分，每题 1 分]

- 应使用 == 而不是 =
- 'then'：未声明的标识符
- 语法错误：'.' 前缺少 ';'。
- 无错误。
- 无错误。

### [E] 尝试以下问题：[20 分，每题 5 分]

(1) 编写一个程序，计算以下级数的和：

1! 2! + 2! 3! + 3! 4! + 4! 5! + ...... + 9! 10!

```
#include <stdio.h>
int main( )
{
    int i, j ;
    float prod1, prod2, term, s ;
    s = 0 ;
    for ( i = 1 ; i <= 10 ; i++ )
    {
        prod1 = 1 ;
        for ( j = 1 ; j <= i ; j++ )
            prod1 = prod1 * j ;
        prod2 = prod1 * j ;
        term = prod1 * prod2 ;
        s = s + term ;
    }
    printf ( "sum of series = %f\n", s ) ;
    return 0 ;
}
```

(2) 编写一个程序，输入数字直到用户不想继续，最后显示输入的正数、负数和零的计数。

```c
#include <stdio.h>
int main( )
{
    int neg, pos, zero, n ;
    char ch = 'y' ;
    pos = neg = zero = 0 ;
    while ( ch == 'y' || ch == 'Y' )
    {
        printf ( "Enter a number: \n" ) ;
        scanf ( "%d", &n ) ;
        if ( n > 0 )
            pos++ ;
        if ( n < 0 )
            neg++ ;
        if ( n == 0 )
            zero++ ;
        printf ( "Do you want to continue y/n" ) ;
        fflush ( stdin ) ;
        scanf ( "%c", &ch ) ;
    }
    printf ( "Positive = %d\n", pos ) ;
    printf ( "Negative = %d\n", neg ) ;
    printf ( "Zeros = %d\n", zero ) ;
    return 0 ;
}
```

(3) 编写一个程序，查找通过键盘输入的一组数字的范围。范围是列表中最小数和最大数之间的差。

```c
#include<stdio.h>
int main()
{
    int n, no, flag, small, big ;
    flag = 0 ;
    printf ( "Enter the number of elements in the range:\n" ) ;
    scanf ( "%d", &n ) ;
    while ( n > 0 )
    {
        printf ( "Enter a number:\n" ) ;
        scanf ( "%d", &no ) ;
        if ( flag == 0 )
        {
            small = big = no ;
            flag = 1 ;
        }
        else
        {
        if ( no > big )
        big = no ;
        if ( no < small )
        small = no ;
        }
        n-- ;
    }
    printf ( "Range: %d", big - small ) ;
    return 0 ;
}
```

(4) 如果通过键盘输入三个整数，编写一个程序来确定它们是否构成勾股三元组。

```c
#include<stdio.h>
int main()
{
int i, j, k;
printf ( "Enter three integers: \n" ) ;
scanf ( "%d%d%d", &i, &j, &k ) ;
if ( ( i * i + j * j == k * k ) || ( j * j + k * k == i * i ) ||
( k * k + i * i == j * j ) )
printf ( "\nNumbers form pythagorean triplet \n" ) ;
else
printf ( "Numbers do not form pythagorean triplet \n" ) ;
return 0 ;
}
```





## 周期测试 II

### [A] 填空题：[5分，每题1分]

- (1) & 和 * 是指针运算符。
- (2) 指针是变量，用于存储其他变量的地址。
- (3) & 被称为“取地址”运算符。
- (4) 用于为复杂公式赋予便捷名称的预处理指令称为宏展开。
- (5) 对于引用调用，应将变量的地址传递给被调用函数。

### [B] 判断正误：[5分，每题1分]

- (1) 一个函数一次可以返回多个值。错误
- (2) 每次调用函数时都会创建一组新的变量。正确
- (3) 所有类型的指针长度均为4字节。正确
- (4) 任何函数都可以变成递归函数。错误
- (5) 正确的构建顺序是预处理 – 编译 – 汇编 – 链接。正确

### [C] 回答以下问题：[10分，每题2分]

- (1) 为什么要将函数地址存储在栈中？
  为了在被调用函数执行完毕后，能够返回到函数被调用的同一位置。

- (2) 如何决定变量应按值传递还是按引用传递？
  如果希望传递的变量的值在被调用函数中不发生变化，则使用按值传递。
  如果希望传递的变量的值在被调用函数中发生变化，则使用按引用传递。

- (3) 指针的大小不取决于其中存储的是谁的地址。请证明。
  指针包含地址。任何地址长度均为4字节。因此，指针中保存的是谁的地址并不重要，指针始终保持4字节长。

- (4) 在C语言中可以创建哪些不同类型的整型变量？在printf()中每种类型使用哪个格式说明符？
  - signed short int - %hd
  - unsigned short int - %hu
  - signed int - %d
  - unsigned - %u
  - signed long int - %ld
  - unsigned long int - %lu
  - signed long long int - %ld
  - unsigned long long int - %llu

- (5) 递归调用应始终受if语句控制。为什么？请用示例说明。
  如果递归调用未受if语句控制，函数将陷入无限循环。
  ```c
  void fun()
  {
      static int count = 0 ;
      count++ ;
      if ( count <= 5 )
      {
          printf ( "%d\n", count ) ;
          fun() ;
      }
      else
      return ;
  }
  ```

### [D] 回答以下问题：[20分，每题5分]

- (1) 定义一个函数，接收4个整数并返回这些整数的和、积和平均值。
  ```c
  #include <stdio.h>
  void calc ( int *, int *, float * ) ;
  int main( )
  {
      int sum, prod ;
      float avg ;
      calc ( &sum, &prod, &avg ) ;
      printf ( "%d %d %f\n", sum, prod, avg ) ;
      return 0 ;
  }
  void calc ( int *sum, int *prod, float *avg )
  {
      int n1, n2, n3, n4 ;
      printf ( "\n Enter four numbers : " ) ;
      scanf ( "%d%d%d%d", &n1, &n2, &n3, &n4 ) ;
      *sum = n1 + n2 + n3 + n4 ;
      *prod = n1 * n2 * n3 * n4 ;
      *avg = *sum / 4.0f ;
  }
  ```

- (2) 定义一个递归函数，打印从main()调用时接收到的数字的质因数。
  ```c
  #include <stdio.h>
  void factor ( int ) ;
  int main( )
  {
      int num ;
      printf ( "\n Enter a number : " ) ;
      scanf ( "%d", &num ) ;
      printf ( "\n Prime Factors are : " ) ;
      factor ( num ) ;
      return 0 ;
  }
  void factor( int n )
  {
      static int i = 2 ;
      if ( i <= n )
      {
          if ( n % i == 0 )
          {
              printf( "%d ", i ) ;
              n = n / i ;
          }
          else
          i++ ;
          factor ( n ) ;
      }
      return ;
  }
  ```

- (3) 定义用于计算圆面积、圆周长、圆锥体积和球体积的宏。
  ```c
  #include <stdio.h>
  #define PI 3.14f
  #define ACI( r ) ( PI * r * r )
  #define CCI( r ) ( 2 * PI * r )
  #define VCO( r ) ( ( 1.0f / 3 ) * PI * r * r * r )
  #define VCYL( r ) ( ( 4.0f / 3 ) * PI * r * r * r )
  int main( )
  {
      float r, a_ci, c_ci, v_co, v_cyl ;
      printf( "\n Enter the value of r :\n" ) ;
      scanf( "%f", &r ) ;
      a_ci = ACI ( r ) ;
      c_ci = CCI ( r ) ;
      printf( "\n Area of circle : %f", a_ci ) ;
      printf ( "\n Circumference of circle : %f", c_ci ) ;
      v_co = VCO ( r ) ;
      v_cyl = VCYL ( r ) ;
      printf ( "\n Volume of cone : %f", v_co ) ;
      printf ( "\n Volume of cylinder : %f", v_cyl ) ;
      return 0 ;
  }
  ```

- (4) 编写一个程序，打印所有字符型、整型和实型的大小。
  ```c
  #include <stdio.h>
  int main( )
  {
      char ch ;
      unsigned char dh ;
      printf ( "character = %d\n", sizeof ( ch ) ) ;
      printf ( "unsigned character = %d\n", sizeof ( dh ) ) ;
      short int a ;
      short unsigned int b ;
      int c ;
      long int d ;
      long unsigned int e ;
      printf ( "short signed integer = %d\n", sizeof ( a ) ) ;
      printf ( "short unsigned integer = %d\n", sizeof ( b ) ) ;
      printf ( "integer = %d\n", sizeof ( c ) ) ;
      printf ( "long signed integer = %d\n", sizeof ( d ) ) ;
      printf ( "long unsigned integer = %d\n", sizeof ( e ) ) ;
      float f ;
      double g ;
      long double h ;
      printf ( "float = %d\n", sizeof ( f ) ) ;
      printf ( "double = %d\n", sizeof ( g ) ) ;
      printf ( "long double = %d\n", sizeof ( h ) ) ;
      return 0 ;
  }
  ```

## 周期测试 III

### [A] 填空题：[5分，每题1分]

- (1) 提及数组名会产生数组的基地址。
- (2) C语言允许越过数组的下界和上界。
- (3) 数组的大小是数组中各个元素大小之和。
- (4) 数组元素始终从零开始计数。
- (5) 结构体通常是一组不同类型元素的集合。

### [B] 判断正误：[5分，每题1分]

- (1) 如果数组很大，其元素可能存储在非相邻位置。错误
- (2) 所有字符串都以'\0'结尾。正确
- (3) 使用#pragma pack可以控制结构体元素在内存中的布局。正确
- (4) 二维数组的元素在内存中以行和列的形式存储。错误
- (5) 三维数组是多个一维数组的集合。错误

### [C] 回答以下问题：[10分，每题2分]

- (1) 如果越界访问数组，可能会发生什么情况？
  在读取时越界访问数组，不会出错。但是，在向数组写入时越界访问，边界之外已存在的某些重要内容可能会被覆盖。有时这甚至会导致程序挂起。如果越界访问数组，编译器不会报错“下标越界”。边界检查始终是程序员的责任。

- (2) 何时倾向于使用结构体而非数组来存储相似元素？请用示例说明。
  当需要从函数返回一组相似元素时，倾向于使用结构体而非数组，因为尝试返回数组时只会返回其基地址。
  例如，如果要返回一个包含实部和虚部（均为浮点数）的复数，将它们放入结构体比放入数组更方便。

- (3) 字符串指针数组的局限性是什么？如何克服？
  如果要通过从键盘读取字符串并将其存入此数组，字符串指针数组并不十分方便。可以先使用malloc( )为字符串分配空间，然后将字符串的地址存入指针数组来克服。

- (4) 在二维数组a[4][4]中，为什么表达式a和*a会产生相同的基地址？
  数组名a本应给出基地址，因为a作为指向数组第0个元素的指针。二维数组是多个一维数组的集合。因此，当使用*a时，我们指的是第0个一维数组。而引用一维数组总是会产生其基地址，因此*a也给出基地址。

- (5) 如何为从键盘接收大小的浮点数组分配空间？
  ```c
  /* Method I */
  #include <stdio.h>
  #include <stdlib.h>
  int main( )
  {
      int sz ;
      float *fptr ;
      printf( "Enter size of the array : " ) ;
      scanf ( "%d", &sz ) ;
  ```





```c
fptr = ( float * ) malloc ( sz * sizeof ( float ) );
}
```

```c
/* Method II */
#include <stdio.h>
int main()
{
int sz ;
printf ( "Enter size of the array : " );
scanf ( "%d", &sz ) ;
float arr[ sz ] ;
}
```

### [D] 尝试以下问题：[20 分，每题 5 分]

### (1) 编写一个函数，接收一维数组、其大小和一个整数作为参数，并返回该整数在数组中出现的次数。

```c
#include <stdio.h>
int countnum ( int* , int, int );
int main()
{
int arr[ 100 ], size, num, i, count ;
printf ( "Enter the size of array:\n" );
scanf ( "%d", &size ) ;
printf ( "Enter the elements of an array:\n" );
for ( i = 0 ; i < size ; i++ )
scanf ( "%d", &arr[ i ] ) ;
printf ( "Enter the number you want to count:\n" );
scanf ( "%d", &num ) ;
count = countnum ( arr, size, num ) ;
printf ( "count = %d", count ) ;
return 0 ;
}
```

```c
int countnum ( int *a, int sz, int n )
{
int j, cnt = 0 ;
for ( j = 0 ; j < sz ; j++ )
{
if ( *a == n )
cnt++ ;
a++;
}
return cnt ;
}
```

### (2) 创建一个包含 10 个城市名称的指针数组。编写一个程序，将城市按逆字母顺序排序并打印此反转列表。

```c
#include <stdio.h>
#include <string.h>
int main()
{
 char *cities[] = {
 "Nagpur", "Kanpur" ,"Delhi",
 "Sikandarabad", "Akola", "Ghatanji",
 "Jabalpur", "Ziri", "Shegaon", "Bombay"
 };
 char *t ;
 int i, j ;
 for ( i = 0 ; i < 9 ; i++ )
 {
 for ( j = i + 1 ; j < 10 ; j++ )
 {
 if ( strcmp( cities[i], cities[j] ) < 0 )
 {
 t = cities[i] ;
 cities[i] = cities[j] ;
 cities[j] = t ;
 }
 }
 }
 for ( i = 0 ; i < 10 ; i++ )
 printf( "%s\n", cities[i] ) ;
 return 0 ;
}
```

### (3) 声明一个名为 student 的结构体，包含姓名、年龄和地址。创建并初始化三个结构体变量。定义一个函数，将这些变量作为参数传递。该函数应将名称转换为大写。打印结果结构体变量。

```c
#include <stdio.h>
#include <string.h>
void upper ( struct stud * );
struct stud
{
    char name[ 20 ] ;
    int age ;
    char addr[ 40 ] ;
};
struct stud s1 = { "akshay", 20, "Ravinagar" } ;
struct stud s2 = { "shubham", 21, "Civil Lines" } ;
struct stud s3 = { "nilesh", 22, "Khamla" } ;
int main( )
{
    upper( &s1 ) ;
    upper( &s2 ) ;
    upper( &s3 ) ;
    return 0 ;
}
void upper ( struct stud *s )
{
    printf( "Before conversion:\n" ) ;
    printf( "%s %d %s\n", s->name, s->age, s->addr ) ;
    strupr( s->name ) ;
    printf( "After conversion:\n" ) ;
    printf( "%s %d %s\n", s->name, s->age, s->addr ) ;
}
```

### (4) 编写一个程序，检查并报告 5×5 数组中第 i 行元素之和是否等于第 i 列元素之和。

```c
#include <stdio.h>
int main( )
{
    int a[ 5 ][ 5 ], i, j, sumr = 0, sumc = 0 ;
    printf( "Enter elements of a 5 x 5 array\n" ) ;
    for (i = 0; i < 5 ; i++ )
        for (j = 0; j < 5 ; j++ )
            scanf ( "%d", &a [ i ] [ j ] ) ;
    printf ( "Enter row and column you wish to check\n" ) ;
    scanf ( "%d", &i ) ;
    for ( j = 0 ; j < 5 ; j++ )
        sumr = sumr + a [ i - 1 ] [ j ] ;
    for ( j = 0 ; j < 5 ; j++ )
        sumc = sumc + a [ j ] [ i - 1 ] ;
    if ( sumr == sumc )
        printf ( "Sums are equal" ) ;
    else
        printf ( "Sums are not equal" ) ;
    return 0 ;
}
```

## 周期测试 IV

### [A] 填空题：[5 分，每题 1 分]

- (1) 0xAAAB | 0xBBAA 的求值结果为 0xBBBB。
- (2) 枚举的值存储为整数。
- (3) 可以使用 typedef 关键字为现有数据类型赋予新名称。
- (4) >> 运算符可用于消除字符的 3 个最低有效位。
- (5) ~ 运算符用于反转字节中的位。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 若要检查字节中某个特定位是开启还是关闭，按位 | 运算符很有用。错误
- (2) 可以创建结构体的联合。正确
- (3) 回调机制可以使用函数指针实现。正确
- (4) 求值表达式 a ^ 5 会改变 a 的值。错误
- (5) 按位运算符可用于 float 和 double。错误

### [C] 回答以下问题：[10 分，每题 2 分]

#### (1) <<、>>、& 和 | 按位运算符的用途是什么？

<<、>> 运算符用于将数字中的位向左或向右移出。& 用于检查某位是开启还是关闭，并将特定位设置为 0。| 运算符用于开启某位。

#### (2) 定义 _BV 宏。涉及 _BV 宏的以下表达式将由预处理器如何展开？

```c
#define _BV( x ) 1 << x
int a = _BV( 5 ) is expanded to int a = 1 << 5
int b = ~_BV( 5 ) is expanded to int b = ~ ( 1 << 5 )
```

#### (3) 在以下表达式中，p 表示什么？

```c
long ( *p [ 3 ] ) ( int, float ) ;
```

在此声明中，p 是一个包含三个函数指针的数组，每个指针指向一个接收 int 和 float 并返回 long int 的函数。

#### (4) 建议一个合适的 printf()，可用于按以下格式打印杂货项目及其价格：

| 项目 | 价格 |
|------|-------|
| 番茄酱 | : Rs. 225.50 |
| 莉丽香皂 | : Rs. 55.45 |
| 笔芯 | : Rs. 8.95 |

```c
printf ( "\n%25s: Rs. %8.2f\n", item, price ) ;
```

#### (5) 何时适合使用联合体？联合体变量的大小是多少？如何访问联合体变量的元素？

当我们希望以多种方式访问同一内存位置时，应使用联合体。联合体变量的大小等于联合体中最大元素的大小。联合体变量的元素可以使用 . 和 -> 运算符访问。

### [D] 尝试以下问题：[20 分，每题 5 分]

#### (1) 编写一个程序，使用按位运算符将两个整数相乘。

```c
#include <stdio.h>
int add ( int, int ) ;
int main( )
{
    int a, b, result ;
    printf ( "\nEnter the numbers to be multiplied : " ) ;
    scanf ( "%d%d", &a, &b ) ;
    result = 0 ;
    while ( b != 0 )
    {
    if ( b & 1 )
    result = add ( result, a ) ;
    a <<= 1 ;
    b >>= 1 ;
    }
    printf ( "Result:%d", result ) ;
}
int add ( int x, int y )
{
while ( y != 0 )
{
int carry = x & y ;
x = x ^ y ;
y = carry << 1 ;
}
return x ;
}
```

#### (2) 编写一个程序，统计给定文本文件中的单词数量。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
char ch ; FILE *fp ;
char fname[ 67 ] ;
int count = 0 ;
printf ( "Enter File name : " ) ;
gets ( fname ) ;
fp = fopen ( fname, "r" ) ;
if ( fp == NULL )
{
printf ( "Unable to open file\n" ) ;
exit ( 1 ) ;
}
while ( ( ch = getc ( fp ) ) != EOF )
{
    if ( ch == ' ' )
        count++;
}
printf ( "No of words = %d", count + 1 );
fclose ( fp ) ;
}
```

#### (3) 编写一个程序，接收一组作为命令行参数的数字并打印它们的平均值。

```c
#include <stdio.h>
#include <stdlib.h>
int main ( int argc, char* argv[] )
{
    int sum, i, avg ;
    sum = 0 ;
    for ( i = 1 ; i < argc ; i++ )
        sum = sum + atoi ( argv[ i ] ) ;
    avg = sum / ( argc - 1 ) ;
    printf ( "Average = %d", avg ) ;
    return 0 ;
}
```

#### (4) 编写一个程序，通过按字节比较来检查两个文件的内容是否相同。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    char ch1,ch2 ;
    FILE *fp,*fq ;
    char fname1[ 67 ], fname2[ 67 ] ;
    printf ( "Enter File1 name : " ) ;
    gets ( fname1 ) ;
    printf ( "Enter File2 name : " ) ;
    gets ( fname2 ) ;
    fp = fopen ( fname1, "rb" ) ;
    if ( fp == NULL )
    {
    printf("Unable to open file1\n");
    exit(1);
    }
    fq = fopen(fname2, "rb");
    if (fq == NULL)
    {
    printf("Unable to open file2\n");
    exit(1);
    }
    while(1)
    {
    ch1 = getc(fp);
    ch2 = getc(fq);
    if(ch1 == EOF && ch2 == EOF)
    {
    printf("File contents match");
    break;
    }

    if(ch1 != ch2 || ch1 == EOF && ch2 != EOF ||
       ch1 != EOF && ch2 == EOF)
    {
    printf("File contents do not match");
    break;
    }
    }
    fclose(fp);
    fclose(fq);
}
```




## 课程测试 I

### [A] 填空题：[5 分，每题 1 分]

- (1) 调用自身的函数称为递归函数。
- (2) 预处理指令始终以 # 开头。
- (3) 指针表示法中表达式 a[i][j][j] 为 *( *( *(a+i) + j) + j)。
- (4) 字符串始终以字符 '\0' 结尾。
- (5) 用于实现分支控制指令的关键字是 switch、case 和 default。

### [B] 判断正误：[5 分，每题 1 分]

| 描述 | 符号 |
| :--- | :--- |
| 将位左移 | << |
| 将某位转换为 0 & | & |
| 复合赋值运算符 | *= |
| 将某位置 1 | \| |
| 类型转换运算符 | a = ( int ) b |
| 切换位 | ^ |
| 前递增运算符 | ++j |
| 比较运算符 | == |
| 取模运算符 | % |
| 条件运算符 | ? : |

### [C] 回答以下问题：[5 分，每题 1 分]

- (1) 为 3 x 5 x 4 维的三维数组动态分配空间。将该数组的每个元素设置为值 10。如果可用内存空间不足，则报告错误。

```c
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    int i, j, k ;
    int *a ;
    a = (int *) malloc( 3 * 5 * 4 * sizeof( int ) );
    if ( a == NULL )
    printf( "Insufficient space\n" );
    for ( i = 0; i < 3; i++ )
    {
    for ( j = 0; j < 5; j++ )
    {
    for ( k = 0; k < 4; k++ )
    {
    * ( a + i * 5 * 4 + j * 4 + k ) = 10 ;
    printf( "%d ", *( a + i * 5 * 4 + j * 4 + k ) = 10 );
    }
    printf( "\n" );
    }
    printf( "\n\n" );
    }
}
```

- (2) 创建一个指向字符串的指针数组，用于存储 5 个人的姓名。该数组的局限性是什么？

```c
int *names[ 5 ] ;
```

当我们使用指向字符串的指针数组时，可以在声明数组的位置初始化字符串，但不能使用 scanf() 从键盘接收字符串。

- (3) 创建一个数据结构来存储以下数据：

- 水果名称
- 水果颜色
- 水果直径
- 水果价格
- 水果重量

```c
struct fruit
{
char name, color ;
float dia, price, weight ;
} ;
struct fruit f1, f2, f3, f4, f5 ;
```

- (4) 如果要调用一个函数，是否需要提及其原型声明？如果是，为什么？

是的，在调用函数之前有必要提及其原型声明。这是因为在编译期间，会检查被调用函数的名称、参数和返回类型是否与原型声明匹配。

- (5) 对于由 FILE **fp 指向的文件，编写函数调用以执行以下操作？

- 将指针设置在距文件开头第 5 个位置。
- 将指针设置在距当前位置第 20 个位置。
- 将指针设置在距文件末尾前第 15 个位置。

```c
fseek ( fp, 5L, SEEK_SET );
fseek ( fp, 20L, SEEK_CUR );
fseek ( fp, -15L, SEEK_END );
```

- (6) 假设存在一个名为 ‘myfunctions.h’ 的用户定义文件。

- 编写一条语句以在程序中包含此文件？
- 你将在 ‘myfunctions.h’ 中做出什么规定以防止它被包含两次？

```c
# include "myfunctions.h"
```

应在 ‘myfunctions.h’ 中做出以下规定以防止它被包含两次：

```c
/* myfunctions.h */
#ifndef __myfunctions_h
# define __myfunctions_h
/* some declarations */
#endif
```

- (7) argc 和 argv 与命令行参数有关，分别代表什么？

argc 包含在命令行执行程序时传递给程序的参数个数。

argv 是指向字符串的指针数组。这些指针指向在命令行提供的字符串。因此，第 n 个字符串的地址存储在 argv[n] 中。

- (8) 你将如何将类型 **unsigned long int** 重定义为 **ULI**，将 **int \*\*** 重定义为 **DOUBLEPTR**？**typedef** 语句的作用域是什么？

```c
typedef unsigned long int ULI ;
typedef int** DOUBLEPTR ;
```

如果 **typedef** 在函数内部声明，其作用域是局部的。如果在所有函数外部声明，其作用域是全局的。

- (9) 指出以下代码片段中的任何错误：

```c
int a ;
float b ;
char ch ;
scanf ( "%d %f %c", a, b, ch ) ;
printf ( "%d %f %c", &a, &b, &ch ) ;
```

错误：在 **scanf( )** 中，每个变量前都应使用 “&”。

- (10) 以下代码片段的输出是什么？

```c
int a = 10 , b = 20 , c = 0 ;
if ( a && b | c )
printf( "Hello" ) ;
else
printf( "Hi" ) ;

if ( la && lb )
printf ( "Good Morning!!" ) ;
else
printf( "Good Evening" ) ;
```

Hello
Good Evening

### [D] 尝试回答以下问题：[20 分，每题 5 分]

- (1) 编写一个程序，定义一个名为 **isalnum( )** 的函数。该函数应接收一个字符串并检查其中所有字符是否为字母或数字。如果是，则返回真，否则返回假。为以下字符串调用此函数：
"ABCD1234"
"Nagpur – 440010"

```c
#include <stdio.h>
#define TRUE 1
#define FALSE 0
int isalnum ( char * ) ;
int main( )
{
    char str1[] = "ABCD1234" ;
    char str2[] = "Nagpur – 440010" ;
    int ret ;
    ret = isalnum( str1 ) ;
    printf ( "%d\n", ret ) ;
    ret = isalnum( str2 ) ;
    printf ( "%d\n", ret ) ;
}
int isalnum ( char *p )
{
    while ( *p )
    {
        if ( *p >= '0' && *p <= '9' || *p >= 'a' && *p <= 'z' ||
             *p >= 'A' && *p <= 'Z' )
            p++ ;
        else
            return FALSE ;
    }
    return TRUE ;
}
```

- (2) 定义一个枚举来表示颜色 red、green、yellow、magenta 和 brown。创建两个 **enum** 类型的变量 **Apple** 和 **Banana**，并分别为它们赋予颜色 red 和 yellow。打印这些颜色值，并说明它们将产生什么输出。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
 enum fruits { red, green, yellow, magenta, brown };
 enum fruits Apple, Banana ;
 Apple = red ;
 Banana = yellow ;
 printf ( "%d %d\n", Apple, Banana ) ;
 return 0;
}
```

输出
0 2

- (3) 定义一个名为 **showbits()** 的函数，用于显示其接收的 **unsigned char** 的所有位。为值 45 和 30 调用此函数。说明 **showbits()** 对这些值将产生什么输出？

```c
# include <stdio.h>
void showbits ( unsigned char ) ;
int main()
{
 unsigned char num1 = 45, num2 = 30 ;
 showbits ( num1 ) ;
 showbits ( num2 ) ;
 return 0 ;
}
```

```c
void showbits ( unsigned char n )
{
 int i ;
 unsigned char j, k, andmask ;
 for ( i = 7 ; i >= 0 ; i-- )
 {
 j = i ;
 andmask = 1 << j ;
 k = n & andmask ;
 k == 0 ? printf ( "0" ) : printf ( "1" ) ;
 }
 printf ( "\n" ) ;
}
```

- (4) 编写一个程序，生成并打印数字 1、2、3 和 4 的所有唯一组合。

```c
#include <stdio.h>
int main()
{
    int i, j, k, l;
    for ( i = 1 ; i <= 4 ; i++ )
    {
        for ( j = 1 ; j <= 4 ; j++ )
        {
            for ( k = 1 ; k <= 4 ; k++ )
            {
                for ( l = 1 ; l <= 4 ; l++ )
                {
                    if ( i != j && i != k && i != l && j != k && j != l && k != l )
                        printf ( "%d%d %d %d\n", i, j, k, l );
                }
            }
        }
    }
    return 0 ;
}
```

- (5) 定义一个迭代函数和一个递归函数，以打印斐波那契数列的前十个项。这两个函数中哪个运行速度更快，为什么？

```c
/*Iterative Function*/
# include <stdio.h>
void ifibo ( int, int, int ) ;
void rfibo ( int, int, int, int ) ;
int main()
{
    int first = 0, second = 1 ;
    printf ( "First 10 terms of Fibonacci series are:\n" ) ;
    ifibo ( first, second, 10 ) ;
    printf ( "\n" ) ;
    rfibo ( first, second, 0, 10 );
    return 0;
}
```

```c
void ifibo ( int old, int current, int terms )
{
    int newterm, i ;
    for ( i = 0 ; i < terms ; i++ )
    {
        if ( i <= 1 )
            newterm = i ;
        else
        {
            newterm = old + current ;
            old = current ;
            current = newterm ;
        }
        printf ( "%d\t", newterm ) ;
    }
}
```

```c
void rfibo ( int old, int current, int count, int terms )
{
    int newterm ;
    if ( count == 0 || count == 1 )
    {
        printf ( "%d\t", count ) ;
        count++ ;
        terms-- ;
        rfibo ( old, current, count, terms ) ;
    }
    else if ( terms >= 1 )
    {
        newterm = old + current ;
        printf ( "%d\t", newterm ) ;
        terms = terms - 1 ;
        old = current ;
        current = newterm ;
        rfibo ( old, current, count, terms ) ;
    }
}
```



迭代方法运行速度更快，因为它只涉及一次函数调用。

## 课程测试 II

### [A] 判断正误：[5 分，每题 1 分]

- 1. 任何函数都可以改写为递归函数。错误
- 2. 宏展开指令可用于用方便的模板替换复杂的公式。正确
- 3. 在表达式 * ( * { a + i } + j ) 中，变量 a 必须是二维数组。正确
- 4. 字符数组不一定以 '\0' 结尾，但字符串必须以 '\0' 结尾。正确
- 5. 在表达式，
  b = ( int * ) a ;
  ( int * ) 表示类型转换操作。正确

### [B] 匹配以下各对：[5 分，每题 1 分]

| 项目 | 符号 |
|---|---|
| 将位右移 | >> |
| 商 | / |
| 余数 | % |
| 检查位为 1 或 0 | 按位与 & |
| 后自增 | j++ |
| 三元运算符 | ?: |
| 地址上的值 | * |
| 地址 | & |
| 成员访问 | -> |
| 一元运算符 | sizeof |

### [C] 回答以下问题：[5 分，每题 1 分]

### (1) 创建一个用于存储以下数据的数据结构：

- 文档名称 – 传单 / 宣传单 / 小册子
- 颜色数 – 1 / 2 / 4 / 5
- 尺寸 – 小 / 中 / 大
- 纸张类型 – Maplitho / Bond / Artcard
- 副本数量
- 印刷类型 – 正片 / 负片

```c
struct doc
{
    char name[20];
    int numcolors;
    int size;
    char papertype;
    int numcopies;
};
struct doc d1, d2, d3;
```

### (2) 存储一年中月份名称时，字符串数组和指向字符串的指针数组哪种更可取，为什么？

指向字符串的指针数组更可取，因为它占用空间更小，且便于操作字符串。

### (3) 考虑以下结构：

```c
struct Flower
{
    char name[20];
    int color;
    int no_of_petals;
};
struct Flower f[3];
```

编写语句，向数组 f[] 中输入值并将其打印到屏幕上。

```c
#include <stdio.h>
#include <stdlib.h>

struct Flower
{
    char name[20];
    int color;
    int no_of_petals;
};
struct Flower f[3];
int main()
{
    int i;
    for (i = 1; i <= 3; i++)
    {
        printf("Enter %d flower name, color and no of petals: ", i);
        scanf("%s", f[i].name);
        scanf("%d", &f[i].color);
        scanf("%d", &f[i].no_of_petals);
    }
    for (i = 1; i <= 3; i++)
        printf("%s %d %d\n", f[i].name, f[i].color, f[i].no_of_petals);
    return 0;
}
```

### (4) 给定两个 A3×3 和 B3×3 矩阵，定义一个函数来检查矩阵 A 是否是矩阵 B 的转置。

```c
#include <stdio.h>
#define N 3
int intranspose(int B[][N], int A[][N]);
int main()
{
    int B[N][N] = {{1, 2, 1}, {2, 1, 2}, {1, 2, 1}};
    int A[N][N] = {{1, 2, 1}, {2, 1, 2}, {1, 2, 1}};
    int flag;
    flag = intranspose(B, A);
    if (flag == 1)
        printf("Matrix A is transpose of Matrix B\n");
    else
        printf("Matrix A is not a transpose of Matrix B\n");
    return 0;
}
int intranspose(int B[][N], int A[][N])
{
    int i, j, flag;
    flag = 1;
    for (i = 0; i < N; i++)
    {
        for (j = 0; j < N; j++)
        {
            if (B[i][j] != A[j][i])
                return 0;
        }
    }
    return 1;
}
```

### (5) 函数声明和函数定义有什么区别？函数重定义和函数重声明中哪一个是错误，为什么？

函数声明指定函数名、返回类型和参数，但不包含函数体。

函数定义是指实际的函数，它指定函数名、返回类型和参数，并包含函数体。

函数重定义是错误的，而函数重声明不是错误。这是因为重声明是一种承诺，即编译器稍后会遇到具有给定名称、参数和返回类型的函数。这种承诺可以做任意多次。与此不同，如果同一个函数被定义多次，则在调用时将不知道控制应转移到哪个定义。

### (6) 编写一段代码片段以执行以下操作：

- 以只读二进制模式打开文件 'records.dat'。
- 从文件开头跳过前 200 个字节。
- 将接下来的 20 个字节读入数组 arr[] 中。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *fp;
    char arr[25];
    fp = fopen("records.dat", "rb");
    if (fp == NULL)
    {
        puts("Cannot open file\n");
        exit(1);
    }
    fseek(fp, 200L, SEEK_SET);
    fread(arr, 20, 1, fp);
    fclose(fp);
    return 0;
}
```

### (7) 使用命令行参数时，是否必须使用变量 argc 和 argv？编写语句以打印可执行文件的名称以及传递给程序的第一个和第二个参数？

不可以。可以使用 argc 和 argv 以外的任何其他变量。

```c
#include <stdio.h>
#include <stdlib.h>
int main(int ac, char *av[])
{
    printf("%s %s %s", av[0], av[1], av[2]);
    return 0;
}
```

### (8) 一旦使用 typedef 为类型赋予新名称，还能使用之前的类型吗？typedef 的效果能否也通过宏获得？如果可以，如何实现？

可以，之前的类型仍然可以使用，如下所示：

```c
typedef unsigned long int ULLI;
ULLI i;
unsigned long int j;
```

宏不能替代 typedef。因此，以下程序无法工作。

```c
#define ULLI unsigned long int;
int main()
{
    ULL i, j, k;
}
```

### (9) 以下声明有什么区别？

```c
int *p[4];
```

```c
int (*q)[4];
```

int *p[4] - p 是一个包含 4 个整型指针的数组。

int (*q)[4] - q 是指向包含 4 个整数的数组的指针。

### (10) 结构体和联合体在以下方面有什么区别：

- 内存位置共享
- 大小
- 元素访问

内存位置共享 - 结构体中的每个成员都被分配一个唯一的位置。与此相反，联合体的元素共享为联合体变量保留的位置。

大小 - 结构体的大小是其成员大小之和。联合体的大小是联合体中最长元素的大小。

元素访问 - 结构体的各个成员可以一次访问一个。联合体一次只能访问一个成员。

### [D] 尝试回答以下问题：[20 分，每题 5 分]

### (1) 考虑以下语句：

```c
int a = 20;
int *p;
p = &a;
```

仅使用 p 编写语句，以：

- 在 a 中设置值 45。
- 将 a 乘以 40 并将结果存储在 a 中
- 打印 a 的当前值

```c
*p = 45;
*p = *p * 40;
printf("%d\n", a);
```

还要编写语句以执行以下操作：

- 自增 p
- 自增后，如果变量 a 位于地址 4004，p 中将包含什么？
- 自增 p 会导致内存泄漏吗？

```c
p++;
```

自增后，p 将包含 4008。

不会，自增 p 不会导致内存泄漏。

### (2) 编写一个程序，定义一个名为 isalpha() 的函数。该函数应接收一个字符串并检查其中所有字符是否都是字母。如果是，则返回 true，否则返回 false。为以下字符串调用此函数：

"NambyPamby"

"Mumbai - 400010"

```c
#include <stdio.h>
#define TRUE 1
#define FALSE 0
int isalpha(char *);
int main()
{
    char str[] = "NambyPamby";
    int ret;
    ret = isalpha(str);
    printf("%d\n", ret);
}
int isalpha(char *p)
{
    while (*p)
    {
        if (*p >= 'a' && *p <= 'z' || *p >= 'A' && *p <= 'Z')
            p++;
        else
            return FALSE;
    }
    return TRUE;
}
```

### (3) 定义一个枚举来表示人的婚姻状态——单身、已婚、离婚。创建两个该枚举类型的变量 he 和 she，并分别为它们赋值 single 和 married。打印这些值，并说明它们将产生什么输出。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    enum mar_status { single, married, divorced, widowed };
    enum mar_status he, she;
    he = single;
    she = married;
    printf("%d %d\n", he, she);
    return 0;
}
```

输出
0 1

### (4) 定义函数 countzeros() 和 countones()，用于计算它们接收的 unsigned char 中 0 和 1 的数量。为值 101 和 111 调用这两个函数。说明这些函数将返回什么值？

```c
#include <stdio.h>
#define BV(x) (1 << x)
unsigned char countones(unsigned char);
unsigned char countzeros(unsigned char);
int main()
{
    int num, zeros, ones;
    zeros = countzeros(101);
    ones = countones(101);
    printf("0's = %d 1s = %d\n", zeros, ones);
    zeros = countzeros(111);
    ones = countones(111);
    printf("0's = %d 1s = %d\n", zeros, ones);
    return 0;
}
```





```
}
unsigned char countones(unsigned char n)
{
int ones = 0;
int i;
unsigned char j, k, andmask;
for (i = 7; i >= 0; i--)
{
j = i;
andmask = _BV(j);
k = n & andmask;
if (k == andmask)
ones++;
}
return (ones);
}
```

```
unsigned char countzeros(unsigned char n)
{
int zeros = 0;
int i;
unsigned char j, k, andmask;
for (i = 7; i >= 0; i--)
{
j = i;
andmask = _BV(j);
k = n & andmask;
if (k == andmask)
zeros++;
}
return (zeros);
}
```

- (5) 编写一个程序，在单条语句中找出三个给定数中的最大值。使用该语句的优缺点是什么？

```
#include <stdio.h>
int main()
{
int a, b, c, largest;
printf("Enter three numbers: ");
scanf("%d %d %d", &a, &b, &c);
largest = a > b ? (a > c ? a : c) : (b > c ? b : c);
printf("%d is the largest number.", largest);
return 0;
}
```

- Pro - 程序变得紧凑
- Con - 嵌套条件运算符难以理解和调试。

