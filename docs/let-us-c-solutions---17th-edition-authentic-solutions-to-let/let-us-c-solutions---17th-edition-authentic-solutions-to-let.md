# Let Us C 解答（第17版）：Let Us C 练习的正宗解答





# 献给

Nalinee 和 Prabhakar Kanetkar

# 关于作者

通过他关于 C、C++、数据结构、VC++、.NET、嵌入式系统等的书籍和在线 Quest 视频课程，Yashavant Kanetkar 在过去二十五年中创造、塑造和培养了大批 IT 职业生涯。Yashavant 的书籍和在线课程在印度和国外培养顶尖 IT 人才方面做出了重大贡献。

Yashavant 的书籍在全球得到认可，数百万学生/专业人士从中受益。他的书籍已被翻译成印地语、古吉拉特语、日语、韩语和中文。他的许多书籍在印度、美国、日本、新加坡、韩国和中国出版。

Yashavant 是 IT 界备受追捧的演讲者，并在 TEDx、IIT、NIT、IIIT 及全球软件公司举办过研讨会/工作坊。

Yashavant 因其创业、专业和学术卓越，荣获 IIT Kanpur 颁发的享有盛誉的“杰出校友奖”。该奖项授予过去 50 年中在其职业和社会改善方面做出重大贡献的 IIT Kanpur 前 50 名校友。

为表彰他对印度 IT 教育的巨大贡献，他连续 5 年获得微软颁发的“最佳 .NET 技术贡献者”和“最有价值专业人士”奖项。

Yashavant 拥有 VJTI Mumbai 的 BE 学位和 IIT Kanpur 的 M.Tech. 学位。他目前的职务包括担任 KICIT Pvt. Ltd. 董事。可以通过 kanetkar@kicit.com 或 http://www.kicit.com 联系他。


# 引言

当《C 语言入门经典》第三版发布时，人们开始第一次提出对像《C 语言入门经典 习题解答》这样的书的需求。我通过编写这本书来回应他们。从那以后，我遇到了许多读者，他们说《C 语言入门经典》的每个新版本都应该配两本书——一个新版本的《C 语言入门经典 习题解答》和一个新版本的《C 语言入门经典 习题册》。我决定满足这一要求，并从第五版开始同时发布这三本书。

过去 13 版本书的成功验证了我的信念：如果你有一本书可以让读者交叉核对他创建的解答/程序，那么这将增强他的信心并改善整体语言学习过程。

在本书的所有版本中，有一个人从未厌倦帮助我，那就是 BPB 的 Manish Jain。无论我提出什么请求，他都同意了。

Amol Tambat、Ajay Daga、Prachi Garaye、Amit Mendhe、Vikrant Sahoo、Shoeb Parvez、Monali Nikhare 和 Devshree Satpute 在检查本书多个版本的所有解答方面起了关键作用。感谢他们所有人！我重新组织并合理化了《C 语言入门经典》第 17 版的习题。所有这些习题的解答都已包含在本版《C 语言入门经典 习题解答》中。

# 第零章

## 开始之前

要理解 C 语言并增强使用它的信心，你需要输入本书中的程序，然后指示机器执行它们。要输入任何程序，你需要一个称为编辑器（Editor）的程序。程序输入后，需要在机器执行之前将其转换为机器语言（0 和 1）。要进行此转换，我们需要一个称为编译器（Compiler）的程序。编译器供应商提供集成开发环境（IDE），它由编辑器和编译器组成。本附录讨论了这些 IDE。

## IDE

有多种此类 IDE 可用，每种针对不同的处理器和操作系统组合。下面简要介绍了流行的 IDE 及其下载链接。

### Windows 下的 Turbo C/C++

如果你想使用 Turbo C/C++，它可在此处下载：

https://www.developerinsider.in/download-turbo-c-for-windows-7-8-8-1-and-windows-10-32-64-bit-full-screen/

安装非常简便，适用于 Windows 7、8、8.1 和 Windows 10（32 位或 64 位），支持全屏/窗口模式。

### Windows 下的 NetBeans

NetBeans 不是编译器。它只是一个 IDE。其 Windows 版本可从以下网址下载：

http://www.netbeans.org

在 Windows 下使用 NetBeans 开发 C 程序时，你还需要安装 Cygwin 软件。Cygwin 自带 GCC 编译器。它可从此处下载：

https://www.cygwin.com/

如果在设置 Cygwin 和 NetBeans 时遇到困难，以下链接提供了很好的教程：

https://netbeans.org/community/releases/80/cpp-setup-instructions.html

https://www.wikihow.com/Run-C-C%2B%2B-Program-in-Netbeans-on-Windows

### Linux 下的 NetBeans

如果你打算在 Linux 下使用 NetBeans，则不需要 Cygwin，因为大多数 Linux 安装（例如 Ubuntu）都预装了 GCC 编译器。因此，你只需下载并安装适用于 Linux 环境的 NetBeans 即可。

### Windows 下的 Visual Studio

如果你想使用 Visual Studio Express，可从此处下载：https://www.visualstudio.com/vs/express/

你可以自由使用上述任何 IDE 来编译本书中的程序。如果你想了解我的个人偏好，我会选择 NetBeans + Cygwin 或 Visual Studio Express 版。所有 IDE 都易于使用且免费。

### 编译和执行步骤

上一节提到的每个 IDE 的编译和执行过程略有不同。因此，为方便你，我将在下面列出每个 IDE 的步骤。




## 使用 Turbo C++ 进行编译和执行

使用 Turbo C++ 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | Turbo C++”启动 NetBeans。
- (b) 单击出现的对话框中的“启动 Turbo C++”。
- (c) 从菜单中选择“文件 | 新建”。
- (d) 输入程序。
- (e) 使用 F2 在适当名称下保存程序（例如 Program1.c）。
- (f) 使用 Ctrl + F9 编译并执行程序。
- (g) 使用 Alt + F5 查看输出。

## 使用 NetBeans 进行编译和执行

使用 NetBeans 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | NetBeans”启动 NetBeans。
- (b) 从“文件”菜单中选择“文件 | 新建项目...”。在弹出的对话框中，将项目类别选择为 C/C++，项目类型选择为 C/C++ 应用程序。单击“下一步”按钮。
- (c) 在“项目名称”文本框中输入合适的项目名称（例如 Program1）。单击“完成”。
- (d) 输入程序。
- (e) 使用 Ctrl + S 保存程序。
- (f) 使用 F6 编译并执行程序。

## 使用 Visual Studio Express 进行编译和执行

使用 Visual Studio Express 编译和执行程序，请执行以下步骤：

- (a) 从“开始 | 所有程序 | Microsoft Visual C++ Express”启动 Visual Studio Express。
- (b) 从“文件”菜单中选择“文件 | 新建项目...”。在弹出的对话框中，将项目类型选择为 Visual C++ | Win32 控制台应用程序。在“名称”文本框中输入合适的项目名称（例如 Program1）。单击“确定”和“完成”。
- (c) 输入程序。
- (d) 使用 Ctrl+S 保存程序。
- (e) 使用 Ctrl+F5 编译并执行程序。

当您使用 Visual Studio 为上述程序创建 Win32 控制台应用程序时，向导将默认插入以下代码：

```
#include "stdafx.h"

int _tmain (int argc, _TCHAR* argv[])
{
return 0;
}
```

您可以删除此代码，并在其位置输入您的程序。如果您现在使用 Ctrl+F5 编译程序，将会得到以下错误：

Fatal error C1010:
unexpected end of file while looking for precompiled header. Did you forget to add #include "stdafx.h" to your source?

如果在程序顶部添加 #include "stdafx.h"，则它将成功编译和运行。但是，包含此文件会使程序偏向 Visual Studio，无法与其他编译器一起编译。这不好，因为程序不再保持可移植性。要消除此错误，您需要在 Visual Studio 中进行设置。要进行此设置，请执行以下步骤：

- (a) 转到“解决方案资源管理器”。
- (b) 右键单击项目名称，从弹出的菜单中选择“属性”。这样做后，将出现名为“属性页”的对话框。
- (c) 从此对话框的左侧窗格中，首先选择“配置属性”，然后选择“C/C++”。
- (d) 选择“预编译头文件”。
- (e) 从此对话框的右侧窗格中单击“创建/使用预编译头文件”。这样做后，该选项的值中将出现一个三角形。
- (f) 单击此三角形，将出现一个下拉列表框。
- (g) 从列表框中选择“不使用预编译头文件”。
- (h) 单击“确定”按钮使设置生效。

除此之外，您还需要进行另一项设置。默认情况下，Visual Studio 认为您的程序是 C++ 程序而不是 C 程序。因此，通过进行设置，您需要告诉它您的程序是 C 程序而不是 C++ 程序。要进行此设置，请执行以下步骤：

- (a) 转到“解决方案资源管理器”窗口。
- (b) 右键单击项目名称，从弹出的菜单中选择“属性”。这样做后，将出现“属性页”对话框。
- (c) 从此对话框的左侧窗格中，首先选择“配置属性”，然后选择“C/C++”。
- (d) 在 C/C++ 选项中选择“高级”。
- (e) 将“编译为”选项更改为“作为 C 代码编译 (/TC)”。

完成此设置后，您现在可以使用 Ctrl+F5 编译程序。这次不会报告任何错误，程序将成功编译和执行。

## 在 Linux 命令行中进行编译和执行

C 程序甚至可以在命令行中编译和执行，即不使用任何 IDE。许多程序员偏好这种模式。在这种情况下，我们需要使用编辑器输入程序，并使用编译器对其进行编译。例如，如果您希望在 Linux 命令提示符下编译和执行程序，则可以使用 vi 或 Vim 等编辑器以及 GCC 等编译器。在这种情况下，您需要按照以下步骤编译和执行程序。

- (a) 输入程序，并使用合适的名称（例如 'hello.c'）保存它。
- (b) 在命令提示符下，使用 cd 命令切换到包含 'hello.c' 的目录。
- (c) 使用 GCC 编译器编译程序，如下所示。

```
$ gcc hello.c
```

- (d) 编译成功后，GCC 会生成一个名为 'a.out' 的文件。该文件包含程序的机器语言代码，现在可以执行。
- (e) 使用以下命令执行程序：

```
$ ./a.out
```

# 第一章

## 入门

### [A] 以下哪些是无效的 C 常量，为什么？

### [B] 以下哪些是无效的变量名，为什么？

### [C] 判断以下陈述是正确还是错误：

- (a) C 语言是由 Dennis Ritchie 开发的。

答案：正确

- (b) Windows、Unix、Linux 和 Android 等操作系统是用 C 编写的。

答案：正确

- (c) C 语言程序可以轻松与 PC/笔记本电脑的硬件交互。

答案：正确

- (d) C 中的实常量可以用分数形式和指数形式表示

答案：正确

- (e) 字符变量一次只能存储一个字符。

答案：正确

- (f) 整数常量可以具有的最大值因编译器而异。

答案：正确

- (g) 通常所有 C 语句都用小写字母输入。

答案：正确

- (h) 可以在 C 语句的两个单词之间插入空格。

答案：正确

- (i) 变量名中不能包含空格。

答案：正确

- (j) C 程序借助名为编辑器的程序转换为机器语言。

答案：错误

- (k) 大多数开发环境提供一个用于输入 C 程序的编辑器和一个用于将其转换为机器语言的编译器。

答案：正确

- (l) int、char、float、real、integer、character、char、main、printf 和 scanf 全都是关键字。

答案：错误

### [D] 匹配以下各对：

### [E] 指出以下程序中的错误（如果有）：

```
(a) int main()
{
int a; float b; int c;
a = 25; b = 3.24; c = a + b * - 35;
}
```

无错误。多个 C 语句可以写在同一行。

(b) #include <stdio.h> int main()

```
{
int a = 35, float b = 3.24;
printf ("%d %f %d", a, b + 1.5, 235);
}
```

无错误。printf() 中打印的列表可以包含变量、常量或表达式。

(c) #include <stdio.h> int main()

```
{
int a, b, c;
scanf ("%d %d %d", a, b, c);
}
```

错误。在 scanf() 中使用的每个变量前都应该使用 &。

(d) #include <stdio.h> int main()

```
{
int m1, m2, m3
printf ("Enter values of marks in 3 subjects:")
scanf ("%d %d %d", &m1, &m2, &m3)
printf ("You entered %d %d %d", m1, m2, m3)
}
```

错误。类型声明、printf() 和 scanf() 语句末尾应有分号。

### [F] 尝试回答以下问题：

(a) 通过键盘输入某城市的华氏温度。编写一个程序将此温度转换为摄氏温度。

程序：

```
/* Conversion of temperature from Fahrenheit to Centigrade */
#include <stdio.h>

int main()
{
float fr, cent;
printf("\nEnter the temperature (F):");
scanf("%f", &fr);
cent = 5.0 / 9.0 * (fr - 32);
printf("Temperature in centigrade = %f\n", cent);
return 0;
}
```

(b) 通过键盘输入矩形的长和宽以及圆的半径。编写一个程序计算矩形的面积和周长，以及圆的面积和周长。

程序：

```
/* Calculation of perimeter & area of rectangle and circle */
#include <stdio.h>

int main()
{
int l, b, r, area1, perimeter;
float area2, circum;
printf("\nEnter Length & Breadth of Rectangle:");
scanf("%d %d", &l, &b);
area1 = l * b; /* Area of a rectangle */
perimeter = 2 * l + 2 * b; /* Perimeter of a rectangle */
printf("Area of Rectangle = %d\n", area1);
printf("Perimeter of Rectangle = %d\n", perimeter);




```c
printf ("\nEnter Radius of circle.");
scanf ("%d", &r);
area2 = 3.14 * r * r; /* Area of Circle */
circum = 2 * 3.14 * r; /* Circumference of a circle */
printf ("Area of Circle = %f\n", area2);
printf ("Circumference of Circle = %f\n", circum);
return 0;
}
```

(c) A0 尺寸纸张的尺寸为 1189 mm × 841 mm。之后的每种尺寸 A(n) 定义为将 A(n-1) 沿其较短边平行方向对半切割。编写程序计算并打印纸张尺寸 A0、A1、A2，……A8。

程序：

```c
/* Calculation of Paper Sizes A0 to A8 */
#include <stdio.h>
int main()
{
int a0ht, a0wd;
int a1ht, a1wd, a2ht, a2wd, a3ht, a3wd, a4ht, a4wd;
int a5ht, a5wd, a6ht, a6wd, a7ht, a7wd, a8ht, a8wd;
a0ht = 1189; a0wd = 841;
printf ("Size of A0 paper Ht = %d Width = %d\n", a0ht, a0wd);
a1ht = a0wd; a1wd = a0ht / 2;
printf ("Size of A1 paper Ht = %d Width = %d\n", a1ht, a1wd);
a2ht = a1wd; a2wd = a1ht / 2;
printf ("Size of A2 paper Ht = %d Width = %d\n", a2ht, a2wd);
a3ht = a2wd; a3wd = a2ht / 2;
printf ("Size of A3 paper Ht = %d Width = %d\n", a3ht, a3wd);
a4ht = a3wd; a4wd = a3ht / 2;

printf ("Size of A4 paper Ht = %d Width = %d\n", a4ht, a4wd);

a5ht = a4wd; a5wd = a4ht / 2;

printf ("Size of A5 paper Ht = %d Width = %d\n", a5ht, a5wd);

a6ht = a5wd; a6wd = a5ht / 2;

printf ("Size of A6 paper Ht = %d Width = %d\n", a6ht, a6wd);

a7ht = a6wd; a7wd = a6ht / 2;

printf ("Size of A7 paper Ht = %d Width = %d\n", a7ht, a7wd);

a8ht = a7wd; a8wd = a7ht / 2;

printf ("Size of A8 paper Ht = %d Width = %d\n", a8ht, a8wd);

return 0;
}
```

# 第二章

## C 指令

### [A] 指出以下 C 语句中的错误（如有）：

- (a) x = (y + 3);
  无错误。

- (b) cir = 2 * 3.141593 * r;
  无错误。

- (c) char = '3';
  错误。关键字不能用作变量名。

- (d) 4 / 3 * 3.14 * r * r * r = volofsphere;
  错误。等号（=）左侧只能是变量。

- (e) volume = a ^ 3 ;
  错误。a ^ 3 不是有效语句。相反，我们可以使用 a * a * a。

- (f) area = 1 / 2 * base * height;

- (g) si = p * r * n / 100;
  无错误。

- (h) area of circle = 3.14 * r * r;
  错误。area of circle 是无效的变量名。

- (i) periOfTri = a + b + c;
  无错误。

- (j) slope = (y2 - y1) + (x2 - x1);
  错误。'+' 是无效运算符。

- (k) 3 = b = 4 = a;
  错误。'=' 运算符左侧必须存在变量名。

- (l) count = count + 1;
  无错误。

- (m) char ch = '25 Apr 12';
  错误。多个字符不能存储在 char 变量中。

### [B] 计算以下表达式并显示其优先级。

- (a) ans = 5 * b * b * x - 3 * a * a * y - 8 * b * b * x + 10 * a * y;
  (a = 3, b = 2, x = 5, y = 4，假设 ans 为 int 类型)
  答案：

- (b) res = 4 * a * y / c - a * y / c;
  (a = 4, y = 1, c = 3，假设 res 为 int 类型)
  答案：

- (c) s = c + a * y * y / b;
  (a = 2.2, b = 0.0, c = 4.1, y = 3.0，假设 s 为 float 类型)
  答案：

- (d) R = x*x + 2 * x + 1 / 2 * x * x + x + 1;
  (x = 3.5，假设 R 为 float 类型)
  答案：

### [C] 指示以下表达式的求值顺序。

- (a) g = 10 / 5 / 2 / 1;
  求值顺序如下：

- (b) b = 3 / 2 + 5 * 4 / 3;
  求值顺序如下：

- (c) a = b = c = 3 + 4;
  求值顺序如下：

- (d) x = 2 - 3 + 5 * 2 / 8 % 3;
  求值顺序如下：

- (e) z = 5 % 3 / 8 * 3 + 4;
  求值顺序如下：

- (f) y = z = -3 % -8 / 2 + 7;
  求值顺序如下：

### [D] 以下程序的输出将是什么：

- (a) #include <stdio.h>

  ```c
  int main()
  {
  int i = 2, j = 3, k, l;
  float a, b;
  k = i / j * j;
  l = j / i * i;
  a = i / j * j;
  b = j / i * i;
  printf("%d %d %f %f\n", k, l, a, b);
  return 0;
  }
  ```
  输出：
  0 2 0.000000 2.000000

- (b) #include <stdio.h>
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
  输出：
  a = 2 b = -2 c = 2 d = -2

- (c) #include <stdio.h>
  int main()
  {
  float a = 5, b = 2;
  int c, d;
  c = a % b;
  d = a / 2;
  printf("%d\n", d);
  return 0;
  }
  输出：
  错误。模（%）运算符不能用于浮点数

- (d) #include <stdio.h>
  int main()
  {
  printf( "nn \n/n nn\n");
  printf( "nn /n nn/n");
  return 0;
  }
  输出：
  nn
  nn
  nn /n n/n/n

- (e) #include <stdio.h>
  int main()
  {
  int a, b;
  printf( "Enter values of a and b");
  scanf( "%d %d ", &a, &b);
  printf( "a = %d b = %d", a, b); return 0;
  }
  输出：
  由于 scanf() 中双引号前后都有空格，我们必须先输入一个空格，然后是两个数字，再输入一个空格并回车。printf() 将输出您输入的两个数字。

### [E] 判断以下陈述是真还是假：

- (a) * 或 /，+ 或 - 表示 C 中算术运算符的正确优先级。
  答案：真

- (b) [] 和 {} 可用于算术指令。
  答案：假

- (c) 优先级决定先使用哪个运算符。
  答案：真

- (d) 在 C 中，算术指令不能在 = 左侧包含常量。
  答案：真

- (e) 在 C 中 ** 运算符用于幂运算。
  答案：假

- (f) % 运算符不能用于浮点数。
  答案：真

### [F] 填空：

- (a) 在 y = 10 * x / 2 + z; 中，10 * x 操作将首先执行。

- (b) 如果 a 是整型变量，a = 11 / 2; 将在 a 中存储 5。

- (c) 表达式 a = 22 / 7 * 5 / 3; 的求值结果为 5。

- (d) 表达式 x = -7 % 2 - 8 的求值结果为 -9。

- (e) 如果 d 是 float 类型，操作 d = 2 / 7.0 将在 d 中存储 0.285714。

### [G] 尝试回答以下问题：

- (a) 如果通过键盘输入一个五位数，编写程序计算其各位数字之和。（提示：使用模运算符 '%'）

程序：

```c
/* Obtain sum of digits of a 5 digit number */
#include <stdio.h>
int main()
{
int num, a, n;
int sum = 0;
printf("\nEnter a 5 digit number (less than 32767).");
scanf("%d", &num);
a = num % 10; /* 5th digit extracted as remainder */
n = num / 10; /* remaining digits */
sum = sum + a; /* sum updated by adding extracted digit */
a = n % 10; /* 4th digit */
n = n / 10;
sum = sum + a;
a = n % 10; /* 3rd digit */
n = n / 10;
sum = sum + a;
a = n % 10; /* 2nd digit */
n = n / 10;
sum = sum + a;
a = n % 10; /* 1st digit */
sum = sum + a;
printf("Sum of 5 digits of %d is %d\n", num, sum);
return 0;
}
```

- (b) 编写程序接收点的笛卡尔坐标 (x, y) 并将其转换为极坐标 (r,)。

程序：

```c
/* Convert Cartesian co-ordinates to Polar co-ordinates */
#include <stdio.h>
#include <math.h>

int main()
{
    float x, y, r, theta;
    printf("\nEnter x and y co-ordinates.");
    scanf("%f %f",&x,&y);
    r = sqrt(x * x + y * y);
    theta = atan2(y, x);
    theta = theta * 180 / 3.14; /* convert to degrees */
    printf("\n r = %f theta = %f\n", r, theta);
    return 0;
}
```

- (c) 编写程序接收地球上两地的纬度（L1、L2）和经度（G1、G2）的值（单位：度），并输出它们之间的距离（海里）。海里距离公式为：

D = 3963 acos (sin L1 sin L2 + cos L1 cos L2 * cos (G2 - G1))

/* Calculate distance between two places in Nautical Miles */

```c
#include <stdio.h>
#include <math.h>
int main()
{
    float lat1, lat2, lon1, lon2, d;
    printf("\nEnter Latitude and Longitude of Place 1:");
    scanf("%f %f",&lat1,&lon1);
    printf("Enter Latitude and Longitude of Place 2:");
    scanf("%f %f",&lat2,&lon2);
    lat1 = lat1 * 3.14 / 180;
    lat2 = lat2 * 3.14 / 180;
    lon1 = lon1 * 3.14 / 180;
    lon2 = lon2 * 3.14 / 180;
    d = 3963 * acos (sin (lat1) * sin (lat2) + cos (lat1) * cos (lat2) * cos (lon2 - lon1));
    printf ("Distance between Place 1 and Place 2: %f\n", d);
    return 0;
}
```

- (d) 风寒指数是由于风作用于裸露皮肤时感受到的空气温度。风寒温度始终低于空气温度，并按以下公式计算：

wcf = 35.74 + 0.6215t + (0.4275t - 35.75) * v ^ 0.16

其中 t 为温度，v 为风速。编写程序接收 t 和 v 的值并计算风寒指数。

# 程序：

```c
/* Calculation of wind chill factor */
#include <stdio.h>
#include <math.h>

int main()
{
float temp, vel, wcf;
printf ("\nEnter values of temp and velocity.");
scanf ("%f %f", &temp, &vel);
wcf = 35.74 + 0.6215 * temp + (0.4275 * temp - 35.75) * pow (vel, 0.16);
printf ("Wind Chill Factor = %f\n", wcf);
return 0;
}
```



return 0;
}

(e) 如果通过键盘输入一个角度的值，编写一个程序打印其所有三角函数比。

程序：

```
#include <stdio.h>
#include <math.h>
int main()
{
float angle, s, c, t;
printf("\nEnter an angle:");
scanf("%f", &angle);
/* convert angle to radians */
angle = angle * 3.14 / 180;
s = sin (angle);
c = cos (angle);
t = tan (angle);
printf("sin = %f cos = %f tan = %f\n", s, c, t);
return 0;
}
```

(f) 两个数通过键盘输入到两个位置 C 和 D 中。编写一个程序交换 C 和 D 的内容。

程序：

```
#include <stdio.h>
int main()
{
int c, d, e;
printf("\nEnter the number at location C:");
scanf("%d", &c);
printf("\nEnter the number at location D:");
scanf("%d", &d);
e = c;
c = d;
d = e;
printf("New Number at location C = %d\n", c);
printf("New Number at location D = %d\n", d);
return 0;
}
```

# 第三章

## 决策控制指令

### [A] 以下程序的输出将是什么：

(a) #include <stdio.h> int main()

```
{
int a = 300, b, c;
if (a >= 400)
b = 300;
c = 200;
printf("%d %d\n", b, c);
return 0;
}
```

输出：
b 将包含一些垃圾值，c 将等于 200

(b) #include <stdio.h> int main()

```
{
int x = 10, y = 20;
if (x == y);
printf ("%d %d\n", x, y);
return 0;
}
```

输出：
10 20

(c) #include <stdio.h>
int main()

```
{
int x = 3;
float y = 3.0;
if (x == y)
printf ("x and y are equal\n");
else
printf ("x and y are not equal\n");
return 0;
}
```

输出：
x and y are equal

(d) #include <stdio.h>
int main()

```
{
int x = 3, y, z;
y = x = 10;
z = x < 10;
printf("x = %d y = %d z = %d\n", x, y, z);
return 0;
}
```

输出：
x = 10 y = 10 z = 0

(e) #include <stdio.h>
int main()

```
{
int i = 65;
char j = 'A';
if (i == j)
printf("C is WOW\n");
else
printf("C is a headache\n");
return 0;
}
```

输出：
C is WOW

### [B] 指出以下程序中的错误（如果有）：

(a) #include <stdio.h>
int main()

```
{
float a = 12.25, b = 12.52;
if (a = b)
printf("a and b are equal\n");
return 0;
}
```

无错误。12.52 将被赋值给 a，条件将被评估为真，printf() 将被执行。

(b) #include <stdio.h>
int main()

```
{
int j = 10, k = 12;
if (k >= j)
{
{
k = j;
j = k;
}
}
return 0;
}
```

无错误。可以使用任意数量的花括号对。

(c) #include <stdio.h>
int main()

```
{
if ('X' < 'x')
printf("ascii value of X is smaller than that of x\n");
}
```

无错误。正在比较 x 和 X 的 ASCII 值。

(d) #include <stdio.h>

int main()

```
{
int x = 10;
if (x >= 2) then

printf ("%d\n", x);

return 0;
}
```

错误。C 语言中不能使用 'then'。

(e) #include <stdio.h>

int main()

```
{
int x = 10, y = 15;
if (x % 2 = y % 3)

printf ("Carpathians");

return 0;
}
```

错误。比较应使用 == 而不是 =。

(f) #include <stdio.h>

int main()

```
{
int a, b;
scanf ("%d %d", a, b);

if (a > b);

printf ("This is a game\n");
else
printf ("You have to play it\n");
return 0;
}
```

### [C] 判断以下陈述是真还是假：

- (a); 是一个有效的语句。
  答案：真

- (b) if 语句可以嵌套。
  答案：真

- (c) 如果 if 或 else 块中有多个语句，它们应该包含在一对 {} 中。
  答案：真

- (d) if 可以出现在 if 块中，但不能出现在 else 块中。
  答案：假

- (e) 默认情况下，if 块中只有一条语句，else 块中也只有一条语句。
  答案：真

- (f) 执行空语句时什么都不会发生。
  答案：真

### [D] 匹配以下各对：

### [E] 以下哪些是有效的 if：

- (a) if (-25)
- (b) if (3.14)
- (c) if (a)
- (d) if (a + b)
- (e) if (a >= b)

答案：(a), (b), (c), (d), (e)

### [F] 尝试回答以下问题：

(a) 通过键盘输入一个五位数。编写一个程序来获取反转后的数字，并确定原始数字和反转后的数字是否相等。

程序：

```
#include <stdio.h>
int main()
{
int n, a, b, num;
long int revnum = 0;
printf("\nEnter a 5-digit number <= 32767):");
scanf("%d", &n);
num = n;
a = n % 10; /* last digit */
n = n / 10; /* remaining digits */
revnum = revnum + a * 10000L;
a = n % 10; /* 4 th digit */
n = n / 10; /* remaining digits */
revnum = revnum + a * 1000;
a = n % 10; /* 3 rd digit */
n = n / 10; /* remaining digits */
revnum = revnum + a * 100;
a = n % 10; /* 2 nd digit */
n = n / 10; /* remaining digits */
revnum = revnum + a * 10;
a = n % 10; /* 1 st digit */
revnum = revnum + a;
if (revnum == num)
printf("Given no. & its reversed number are equal\n");
else
printf("Given no. & its reversed number are not equal\n");
return 0;
}
```

(b) 如果通过键盘输入 Ram、Shyam 和 Ajay 的年龄，编写一个程序来确定三人中最年轻的。
程序：

```
#include <stdio.h>
int main()
{
int r, s, a, young;
printf("\nEnter age of Ram, Shyam and Ajay:");
scanf("%d %d %d", &r, &s, &a);
if (r < s)
{
if (r < a)
young = r;
else
young = a;
}
else
{
if (s < a)
young = s;
else
young = a;
}
printf("The youngest of Ram(%d), Shyam(%d) and Ajay(%d) is %d\n", r, s, a, young);
return 0;
}
```

(c) 编写一个程序，当通过键盘输入三角形的三个角时，检查三角形是否有效。如果所有三个角的和等于 180 度，则三角形有效。

程序：

```
#include <stdio.h>
int main()
{
float angle1, angle2, angle3;
printf("\nEnter three angles of the triangle.");
scanf("%f %f %f", &angle1, &angle2, &angle3);
if ((angle1 + angle2 + angle3) == 180)
printf("The triangle is a valid triangle\n");
else
printf("The triangle is an invalid triangle\n");
return 0;
}
```

(d) 编写一个程序来查找通过键盘输入的数字的绝对值。

程序：

```
#include <stdio.h>
int main()
{
int no;
printf ("\nEnter any number:");
scanf ("%d", &no);
if (no < 0)
no = no * -1;
printf ("The absolute value of given number is %d\n", no);
return 0;
}
```

(e) 给定矩形的长和宽，编写一个程序来判断矩形的面积是否大于其周长。例如，长 = 5 且宽 = 4 的矩形的面积大于其周长。

程序：

```
#include <stdio.h>
int main()
{
int l, b, area, peri;
printf ("\nEnter length and breadth of the rectangle:");
scanf ("%d %d", &l, &b);
area = l * b;
peri = 2 * (l + b);
if (area > peri)
printf ("area is greater than perimeter\n");
else
printf("area is lesser than perimeter\n");
return 0;
}
```

(f) 给定三个点 (x1, y1)、(x2, y2) 和 (x3, y3)，编写一个程序来检查这三个点是否都在一条直线上。

程序：

```
#include <stdio.h>
#include <math.h>
int main()
{
int x1, y1, x2, y2, x3, y3;
int s1, s2, s3;
printf("\nEnter the values of x1 and y1 coord. of first point:");
scanf("%d%d",&x1,&y1);
printf("\nEnter the values of x2 and y2 coord. of first point:");
scanf("%d%d",&x2, &y2);
printf("\nEnter the values of x3 and y3 coord. of first point:");
scanf("%d%d",&x3, &y3);
/* Calculate Slope of line between each pair of points */
s1 = abs(x2 - x1) / abs(y2 - y1);
s2 = abs(x3 - x1) / abs(y3 - y1);
s3 = abs(x3 - x2) / abs(y3 - y2);
if ((s1 == s2) && (s1 == s3))
printf ("Points are Co-linear\n");
else
printf ("Points are NOT Co-linear\n");
return 0;
}
```

(g) 给定圆心坐标 (x, y) 和半径，编写一个程序来确定一个点是位于圆内、圆上还是圆外。（提示：使用 sqrt() 和 pow() 函数）

程序：

```
#include <stdio.h>
int main()
{
int x, y, r;
int dis, d;
printf ("\nEnter radius of circle& coordinates of point (x, y).");
scanf ("%d %d %d", &r, &x, &y);
dis = x * x + y * y; /* or use pow() function*/
d = r * r;
if (dis == d)
printf ("Point is on the circle\n");
else
{
if (dis > d)
printf ("Point is outside the circle\n");
else


```
printf("Point is inside the circle\n");
}
return 0;
}
```

(h) 给定一个点 (x, y)，编写一个程序来判断该点是否位于 x 轴、y 轴或原点上。

程序：

```
/* Determine position of a point with respect to X and Y axes */
#include <stdio.h>
int main()
{
int x, y;
printf("\nEnter the x and y coordinates of a point:");
scanf("%d%d", &x, &y);
if (x == 0 && y == 0)
printf("Point lies on origin\n");
else
if (x == 0 && y != 0)
printf("Point lies on Y axis\n");
else
if (x != 0 && y == 0)
printf("Point lies on X axis\n");
else
printf("Point neither lies on any axis, nor origin\n");
return 0;
}
```

(i) 根据公历，01/01/01 是星期一。如果从键盘输入任意年份，编写一个程序来找出该年 1 月 1 日是星期几。

程序：

```
/* Calculate the day on 1st January of any year */
#include <stdio.h>
int main()
{
int leapdays, firstday, yr;
long int normaldays, totaldays;
printf("Enter year:");
scanf("%d", &yr);
normaldays = (yr - 1) * 365L;
leapdays = (yr - 1) / 4 - (yr - 1) / 100 + (yr - 1) / 400;
totaldays = normaldays + leapdays;
firstday = totaldays % 7;
if (firstday == 0)
printf("Monday\n");
if (firstday == 1)
printf("Tuesday\n");
if (firstday == 2)
printf("Wednesday\n");
if (firstday == 3)
printf("Thursday\n");
if (firstday == 4)
printf("Friday\n");
if (firstday == 5)
printf ("Saturday\n");
if (firstday == 6)
printf ("Sunday\n");
return 0;
}
```

# 第四章

## 更复杂的决策

### [A] 如果 a = 10, b = 12, c = 0，求下表中表达式的值：

| 表达式 | 值 |
| :--- | :--- |
| a != 6 && b > 5 | 1 |
| a == 9 || b < 3 | 0 |
| ! (a < 10) | 1 |
| ! (a > 5 && c) | 1 |
| 5 && c -= 8 || !c | 1 |

### [B] 以下程序的输出将是什么：

- (a)

```
#include <stdio.h>
int main()
{
int i = 4, z = 12;
if (i = 5 || z > 50)
printf ("Dean of students affairs\n");
else
printf ("Dosa\n");
return 0;
}
```

输出：

学生事务院长

- (b)

```
#include <stdio.h>
int main()
{
int i = 4, j = -1, k = 0, w, x, y, z;
w = i || j || k;
x = i && j && k;
y = i || j && k;
z = i && j || k;
printf("w = %d x = %d y = %d z = %d\n", w, x, y, z);
return 0;
}
```

输出：

w = 1 x = 0 y = 1 z = 1

- (c)

```
#include <stdio.h>
int main()
{
int x = 20, y = 40, z = 45;
if (x > y && x > z)
printf("biggest = %d\n", x);
else if (y > x && y > z)
printf("biggest = %d\n", y);
else if (z > x && z > y)
printf("biggest = %d\n", z);
return 0;
}
```

输出：

biggest = 45

- (d)

```
#include <stdio.h>
int main()
{
int i = -4, j, num;
j = (num < 0 ? 0 : num * num);
printf("%d\n", j);
return 0;
}
```

输出：

不可预测。num 未初始化

- (e)

```
#include <stdio.h>
int main()
{
int k, num = 30;
k = (num > 5 ? (num <= 10 ? 100 : 200) : 500);
printf("%d\n", num);
return 0;
}
```

输出：

30

### [C] 指出以下程序中的错误（如有）：

- (a)

```
#include <stdio.h>
int main()
{
char spy = 'a', password = 'z';
if (spy == 'a' or password == 'z')
    printf("All the birds are safe in the nest\n");
    return 0;
}
```

错误。'or' 不能用于组合条件。使用 ||。

- (b)

```
#include <stdio.h>
int main()
{
    int i = 10, j = 20;
    if (i = 5) & if (j = 10)
        printf("Have a nice day\n");
        return 0;
}
```

错误。条件应为 if (i == 5 && j == 10)。

- (c)

```
#include <stdio.h>
int main()
{
    int x = 10, y = 20;
    if (x >= 2 and y <= 50);
        printf("%d\n", x);
        return 0;
}
```

错误。将 and 替换为 && 以组合条件。

- (d)

```
#include <stdio.h>
int main()
{
int x = 2;
if (x == 2 && x != 0);
printf("Hello\n");
else
printf("Bye\n");
return 0;
}
```

错误。if 语句不应以分号结尾。

- (e)

```
#include <stdio.h>
int main()
{
int j = 65;
printf("j >= 65 ? %d : %c\n", j);
return 0;
}
```

无错误。

- (f)

```
#include <stdio.h>
int main()
{
int i = 10, j;
i >= 5 ? j = 10 : j = 15;
printf("%d %d\n", i, j);
return 0;
}
```

错误。需要 lvalue。加括号将 j = 10 和 j = 15 括起来以消除错误。

- (g)

```
#include <stdio.h>
int main()
{
int a = 5, b = 6;
(a == b ? printf("%d\n", a));
return 0;
}
```

错误。? 运算符必须有匹配的 : 运算符。

- (h)

```
#include <stdio.h>
int main()
{
int n = 9;
(n == 9 ? printf("Correct\n") : printf("Wrong\n"));
return 0;
}
```

错误。删除每个 printf() 后面的分号。

### [D] 尝试以下问题：

- (a) 如果通过键盘输入三角形的三条边，编写一个程序来检查三角形是等腰三角形、等边三角形、不等边三角形还是直角三角形。

程序：

/* 确定三角形类型 */

```
#include <stdio.h>
int main()
{
int s1, s2, s3, a, b, c;
printf("\nEnter three sides of a triangle:");
scanf("%d %d %d", &s1, &s2, &s3);
if (s1 != s2 && s2 != s3 && s3 != s1)
    printf ("Scalene triangle\n");
if ((s1 == s2) && (s2 != s3))
    printf ("Isosceles triangle\n");
if ((s2 == s3) && (s3 != s1))
    printf ("Isosceles triangle\n");
if ((s1 == s3) && (s3 != s2))
    printf ("Isosceles triangle\n");
if (s1 == s2 && s2 == s3)
    printf ("Equilateral triangle\n");
a = (s1 * s1) == (s2 * s2) + (s3 * s3);
b = (s2 * s2) == (s1 * s1) + (s3 * s3);
c = (s3 * s3) == (s1 * s1) + (s2 * s2); if (a || b || c)
    printf ("Right-angled triangle\n"); return 0;
}
```

- (b) 在数字世界中，颜色以红绿蓝（RGB）格式指定，R、G、B 的值在 0 到 255 的整数范围内变化。在印刷出版中，颜色以青品红黄黑（CMYK）格式提及，C、M、Y、K 的值在 0.0 到 1.0 的实数范围内变化。编写一个程序，根据以下公式将 RGB 颜色转换为 CMYK 颜色：

```
White = Max(Red / 255,Green / 255,Blue / 255)
```

```
Cyan = (White - Red / 255) / White
```

```
Magenta = (White - Green / 255) / White
```

```
Yellow = (White - Blue / 255) / White
```

```
Black = 1 - White
```

注意：如果 RGB 值均为 0，则 CMY 值均为 0，K 值为 1。

程序：

/* RGB 到 CMYK 格式的颜色转换 */
#include <stdio.h>

int main()
{
float red, green, blue;
float white, cyan, magenta, yellow, black;
float max;

printf("\nEnter Red, Green, Blue values (0 to 255):");
scanf("%f %f %f",&red,&green,&blue);
if (red == 0 && green == 0 && blue == 0)
{
cyan = magenta = yellow = 0;
black = 1;
}
else
{
red = red / 255;
green = green / 255;
blue = blue / 255;
max = red;
if (green > max)
max = green;
if (blue > max)
max = blue;
white = max;
cyan = (white - red) / white;
magenta = (white - green) / white;
yellow = (white - blue) / white;
black = 1 - white;
}
printf("CMYK = %f %f %f %f\n", cyan, magenta, yellow, black);
return 0;
}

- (c) 某种等级的钢材根据以下条件进行分级：

- (i) 硬度必须大于 50
- (ii) 碳含量必须小于 0.7
- (iii) 抗拉强度必须大于 5600

分级如下：

- 如果满足所有三个条件，等级为 10
- 如果满足条件 (i) 和 (ii)，等级为 9
- 如果满足条件 (ii) 和 (iii)，等级为 8
- 如果满足条件 (i) 和 (iii)，等级为 7
- 如果只满足一个条件，等级为 6
- 如果没有满足任何条件，等级为 5

编写一个程序，要求用户输入所考虑的钢材的硬度、碳含量和抗拉强度值，并输出钢材的等级。

程序：

/* 检查钢材等级 */
#include <stdio.h>
#include <stdlib.h>

int main()
{
    float hard, carbon, tensile;
    printf("\nEnter Hardness of steel.");
    scanf("%f", &hard);
    printf("\nEnter Carbon content.");
    scanf("%f", &carbon);
    printf("\nEnter Tensile strength:");
    scanf("%f", &tensile);
    if (hard > 50 && carbon < 0.7 && tensile > 5600)
    {
        printf("Grade 10\n");
        exit(0); /* Terminates the execution */
    }
    if (hard > 50 && carbon < 0.7 && tensile <= 5600)
    {
        printf("Grade 9\n");
        exit(0);
    }
    if (hard <= 50 && carbon < 0.7 && tensile > 5600)
    {
        printf("Grade 8\n");
        exit(0);
    }
    if (hard > 50 && carbon >= 0.7 && tensile > 5600)
    {




```c
printf("Grade 7\n");

exit(0);
}
if (hard > 50 || carbon < 0.7 || tensile > 5600)
{
printf("Grade 6\n");
exit(0);
}
printf("Grade 5\n");
return 0;
}
```

(d) 身体质量指数（BMI）定义为人的体重（千克）与身高（米）的平方之比。编写一个程序，接收体重和身高，计算BMI，并根据以下表格报告BMI类别：

| BMI类别 | BMI |
| :--- | :--- |
| 饥饿 | < 15 |
| 厌食症 | 15.1 到 17.5 |
| 体重不足 | 17.6 到 18.5 |
| 理想 | 18.6 到 24.9 |
| 超重 | 25 到 29.9 |
| 肥胖 | 30 到 39.9 |
| 病态肥胖 | >= 40 |

```c
/* Determine BMI category */
#include <stdio.h>
#include <math.h>
int main()
{
float wt, ht, bmi;
printf ("Enter weight in kg and height in meters:");
scanf ("%f %f", &wt, &ht);
bmi = wt / (ht * ht);
printf ("Body Mass Index = %f\n", bmi);
if (bmi < 15)
printf ("BMI Category: Starvation\n");
else if (bmi < 17.5)
printf ("BMI Category: Anorexic\n");
else if (bmi < 18.5)
printf ("BMI Category: Underweight\n");
else if (bmi < 25)
printf ("BMI Category: Ideal\n");
else if (bmi < 30)
printf ("BMI Category: Overweight\n");
else if (bmi < 40)
printf ("BMI Category: Obese\n");
else
printf ("BMI Category: Morbidly Obese\n");
return 0;
}
```

[E] 尝试以下问题：

- (a) 使用条件运算符确定：

  (1) 通过键盘输入的字符是否为小写字母。

  程序：

  ```c
  /* Determine character case using conditional operators */
  #include <stdio.h>
  int main()
  {
  char ch;
  printf("Enter character");
  scanf("%c",&ch);
  ch >= 97 && ch <= 122 ? printf("Character is lower case\n") : printf("Character is not lower case\n");
  return 0;
  }
  ```

  (2) 通过键盘输入的字符是否为特殊符号。

  程序：

  ```c
  /* Determine whether a character is a special symbol */
  #include <stdio.h>
  int main()
  {
  char ch;
  printf("Enter character.");
  scanf("%c",&ch);
  ((ch >= 0 && ch <= 47) || (ch >= 58 && ch <= 64) || (ch >= 91 && ch <= 96) || (ch >= 123)) ?
  printf("Character entered is a special symbol\n") :
  printf("Character entered is not a special symbol\n");
  return 0;
  }
  ```

- (b) 编写一个使用条件运算符的程序，以确定通过键盘输入的年份是否为闰年。

  程序：

  ```c
  /* Determine whether a year is leap or not */
  #include <stdio.h>
  int main()
  {
  int year;
  printf("Enter Year:");
  scanf("%d", &year);
  year % 100 == 0 ? (year % 400 == 0 ? printf("Leap Year\n")
  : printf("Not a Leap Year\n")) : (year % 4 == 0 ?
  printf("Leap Year\n") : printf("Not a Leap Year\n"));
  return 0;
  }
  ```

- (c) 编写一个程序，找出通过键盘输入的三个数中的最大数。使用条件运算符。

  程序：

  ```c
  /* Determine greatest of 3 numbers using conditional operators */
  #include <stdio.h>
  int main()
  {
  int n1, n2, n3, great;
  printf("\nEnter three numbers:");
  scanf("%d %d %d", &n1, &n2, &n3);
  great = n1 > n2 ? (n1 > n3 ? n1 : n3) : (n2 > n3 ? n2 : n3);
  printf("Greatest number is: %d\n", great);
  return 0;
  }
  ```

- (d) 编写一个程序，接收以度为单位的角度值，并检查该角度正弦和余弦的平方和是否等于1。

  程序：

  ```c
  /* Determine whether sum of squares of sine and cosine of an angle is equal to 1 */
  #include <stdio.h>
  #include <math.h>
  int main()
  {
  int n1, n2, n3;
  float angle, sum;
  printf ("\nEnter angle in degrees:");
  scanf ("%f", &angle);
  angle = angle * 3.14 / 180;
  sum = pow (sin (angle), 2) + pow (cos (angle), 2);
  if (sum == 1)
  printf ("sum of squares of sin & cos is equal to 1\n");
  else
  printf ("sum of squares of sin & cos is not equal to 1\n");
  return 0;
  }
  ```

- (e) 使用条件运算符重写以下程序。

  ```c
  #include <stdio.h>
  int main()
  {
  float sal;
  printf ("Enter the salary");
  scanf ("%f", &sal);
  if (sal >= 25000 && sal <= 40000)
  printf ("Manager\n");
  else
  if (sal >= 15000 && sal < 25000)
  printf ("Accountant\n");
  else
  printf ("Clerk\n");
  return 0;
  }
  ```

  程序：

  ```c
  #include <stdio.h>
  int main()
  {
  float sal;
  printf ("Enter the salary");
  scanf ("%f", &sal);
  (sal >= 25000 && sal <= 40000 ? printf ("Manager\n") :
  (sal >= 15000 && sal < 25000 ? printf ("Accountant\n") :
  printf ("Clerk\n")));
  return 0;
  }
  ```

# 第五章

## 循环控制指令

### [A] 以下程序的输出将是什么：

- (a)

  ```c
  #include <stdio.h>
  int main()
  {
  int i = 1;
  while (i <= 10);
  {
  printf ("%d\n", i);
  i++;
  }
  return 0;
  }
  ```

  输出：
  无输出。由于while末尾有分号，导致无限while循环

- (b)

  ```c
  #include <stdio.h>
  int main()
  {
  int x = 4, y, z;
  y = -x;
  z = x--;
  printf ("%d %d %d\n", x, y, z);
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
  printf("malayalam is a palindrome\n");
  return 0;
  }
  ```

  输出：
  'malayalam is a palindrome' 将被无限打印

- (e)

  ```c
  #include <stdio.h>
  int main()
  {
  int i;
  while (i = 10)
  {
  printf ("%d\n", i);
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
  printf ("%f\n", x);
  x = x - 0.1;
  }
  return 0;
  }
  ```

  输出：
  无输出。由于浮点变量与双精度常量比较，条件不会满足。

### [B] 尝试以下问题：

- (a) 编写一个程序，使用while循环打印所有ASCII值及其对应的字符。ASCII值范围为0到255。

  程序：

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

- (b) 编写一个程序，打印1到500之间的所有阿姆斯特朗数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯特朗数。例如，153 = (1 * 1 * 1) + (5 * 5 * 5) + (3 * 3 * 3)

  程序：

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

- (c) 编写一个计算机与用户之间进行的火柴棋游戏程序。你的程序应确保计算机始终获胜。游戏规则如下：

  - 共有21根火柴。
  - 计算机要求玩家拿1、2、3或4根火柴。
  - 人拿完后，计算机进行拿取。
  - 谁被迫拿走最后一根火柴，谁就输掉游戏。

  程序：

  ```c
  /* Match stick game */
  #include <stdio.h>
  int main()
  {
  int m = 21, p, c;
  while (1)
  {
  printf("\n\nNo. of matches left = %d\n", m);
  printf("Pick up 1, 2, 3 or 4 matches:");
  scanf ("%d", &p);
  if (p > 4 || p < 1)
  continue;
  m = m - p;
  printf ("No. of matches left = %d\n", m);
  c = 5 - p;
  printf ("Out of which computer picked up %d\n", c);
  m = m - c;
  if (m == 1)
  {
  printf("Number of matches left %d\n", m);
  printf("You lost the game !!\n");
  break;
  }
  }
  return 0;
  }
  ```

- (d) 编写一个程序，一直输入数字直到用户不想输入为止。最后应显示输入的正数、负数和零的个数。

  程序：

  ```c
  /* Count number of positives, negatives and zeros */
  #include <stdio.h>
  int main()
  {
  int pos, neg, zero, num;
  char ans = 'y';
  pos = neg = zero = 0;
  while (ans == 'y' || ans == 'Y')
  {
  printf("\nEnter a number:");
  scanf("%d", &num);
  if (num == 0)
  zero++;
  if (num > 0)
  ```



pos++;
if (num < 0)
    neg++;
fflush(stdin); // clears standard input stream
printf("\nDo you want to continue?");
scanf("%c", &ans);
}
printf("You entered %d positive number(s)\n", pos);
printf("You entered %d negative number(s)\n", neg);
printf("You entered %d zero(s)\n", zero);
return 0;
}

(e) 编写一个程序，接收一个整数并找到其八进制等效数。提示：要获得整数的八进制等效数，不断将其除以 8，直到被除数不再为零，然后将获得的余数按逆序写出。

Program:

```c
/* Find octal equivalent of a number */
#include <stdio.h>
#include <math.h>
int main()
{
    int n1, n2, rem, oct, p;
    printf("\nEnter any number.");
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

(f) 编写一个程序，找出一组数字的范围。范围是列表中最小数和最大数之间的差值。

Program:

```c
/* Program to find the range of a set of numbers */
#include <stdio.h>

int main()
{
    int n, no, flag, small, big, range;
    flag = 0;
    printf("\nHow many numbers are there in a set?");
    scanf("%d", &n);
    while (n > 0)
    {
        printf("\nEnter no.");
        scanf("%d", &no);
        if (flag == 0)
        {
            small = big = no;
            flag = 1;
        }
        else
        {
            if (no > big)
                big = no;
            if (no < small)
                small = no;
        }
        n--;
    }
    if (small < 0)
        range = small + big;
    else
        range = big - small;
    if (range < 0)
        range = range * -1;
    printf("\nThe range of given set of numbers is %d\n", range);
    return 0;
}
```

# 第九章

## 更复杂的重复

### [A] 回答以下问题：

- (a) break 语句用于退出：
  - 1. if 语句
  - 2. for 循环
  - 3. 程序
  - 4. main() 函数

答案：

(2) for 循环

- (b) 当我们希望循环内的语句必须被执行时，do-while 循环很有用：
  - 1. 仅执行一次
  - 2. 至少执行一次
  - 3. 执行多次
  - 4. 以上都不是

答案：

(2) 至少执行一次

- (c) 在 do-while 循环中，初始化、测试和循环体执行的顺序是什么？
  - 1. 初始化，循环体执行，测试
  - 2. 循环体执行，初始化，测试
  - 3. 初始化，测试，循环体执行
  - 4. 以上都不是

答案：

- 1. 初始化，循环体执行，测试

- (d) 以下哪项不是无限循环？

```c
int i = 1;
while (1)
{
    i++;
}
```

  - 1. for (;;);
  - 2. int True = 0, false;

```c
while (True)
{
    False = 1;
}
```

  - 3. int y, x = 0;

```c
do
{
    y = x;
} while (x == 0);
```

答案：
3

- (e) 以下哪些陈述对于下面的程序是正确的？

```c
#include <stdio.h>
int main()
{
    int x = 10, y = 100 % 90;
    for (i = 1; i <= 10; i++);
    if (x != y)
        printf("x = %d y = %d\n", x, y);
    return 0;
}
```

  - (1) printf() 函数被调用 10 次。
  - (2) 程序将输出 x = 10 y = 10。
  - (3) if (x != y) 后面的分号不会产生错误。
  - (4) 程序不会产生任何输出。
  - (5) printf() 函数被无限次调用。

答案：

- (2) 程序将输出 x = 10 y = 10。

- (f) 关于 C 程序中使用的 for 循环，以下哪项陈述是正确的？
  - (1) for 循环比 while 循环执行得更快。
  - (2) 使用 for 循环能做的所有事情，也可以使用 while 循环来完成。
  - (3) for (;;) 实现一个无限循环。
  - (4) 如果希望循环中的语句至少执行一次，可以使用 for 循环。
  - (5) for 循环比 do-while 循环执行得更快。

答案：

(2), (3), (4).

### [B] 尝试以下问题：

- (a) 编写一个程序，打印用户输入数字的乘法表。乘法表应以以下形式显示：

29 * 1 = 29

29 * 2 = 58

...

程序：

```c
/* Generate and print table of a given number */
#include <stdio.h>
int main()
{
    int i, num;
    printf("\nEnter the number:");
    scanf("%d", &num);
    for (i = 1; i <= 10; i++)
        printf("%d * %d = %d\n", num, i, num * i);

    return 0;
}
```

- (b) 根据一项研究，一个人的近似智力水平可以使用以下公式计算：

i = 2 + (y + 0.5 * x)

编写一个程序，生成 i、y 和 x 值的表格，其中 y 从 1 变化到 6，对于每个 y 值，x 从 5.5 变化到 12.5，步长为 0.5。

程序：

```c
/* Generate and print intelligence table */

#include <stdio.h>

int main()
{
    int y;
    float i, x;

    for (y = 1; y <= 6; y++)
    {
        for (x = 5.5; x <= 12.5; x += 0.5)
        {
            i = 2 + (y + 0.5 * x);
            printf("y = %d, x = %f, i = %f\n", y, x, i);
        }
    }

    return 0;
}
```

- (c) 当年利率为 r %、每年复利 q 次、持续 n 年时，本金 p 将按以下公式复利为金额 a：

a = p (1 + r / q)^(nq)

编写一个程序，读取 10 组 p、r、n 和 q，并计算相应的 a 值。

程序：

```c
/* Compound interest calculation */

#include <stdio.h>

#include <math.h>

int main()
{
    float q, r, n, p, a;
    int i;
    for (i = 1; i <= 10; i++)
    {
        printf("\nEnter the principal amount:");
        scanf("%f", &p);
        printf("\nEnter the rate of interest:");
        scanf("%f", &r);
        printf("\nEnter the number of years:");
        scanf("%f", &n);
        printf("\nEnter the compounding period:");
        scanf("%f", &q);
        a = p * pow((1 + (r / q)), (n * q));
        printf("\n\nTotal amount = %f\n", a);
    }
    return 0;
}
```

- (d) 自然对数可以通过以下级数近似。

\frac{x-1}{x} + \frac{1}{2}\left(\frac{x-1}{x}\right)^2 + \frac{1}{2}\left(\frac{x-1}{x}\right)^3 + \frac{1}{2}\left(\frac{x-1}{x}\right)^4 + .....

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
    printf("\nEnter the value of x:");
    scanf("%d", &x);
    for (i = 1; i <= 7; i++)
    {
        if (i == 1)
            result = result + pow((x - 1.0) / x, i);
        else
            result = result + (1.0 / 2) * pow((x - 1.0) / x, i);
    }
    printf("\nLog (%d) = %f\n", x, result);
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
    int i, j, k;
    for (i = 1; i <= 30; i++)
    {
        for (j = 1; j <= 30; j++)
        {
            for (k = 1; k <= 30; k++)
            {
                if (i * i + j * j == k * k)
                    printf("%d %d %d\n", i, j, k);
            }
        }
    }
    return 0;
}
```

- (f) 一个城镇今天的人口是 100000。过去 10 年里，人口以每年 10% 的稳定速率增长。编写一个程序，确定过去十年中每年年底的人口。

程序：

```c
/* Determine population growth over last decade */
#include <stdio.h>
#include <math.h>

int main()
{
    int pop, n;
    float p, r;
    r = 10;
    p = 100000;
    for (n = 1; n <= 10; n++)
    {
        pop = p / pow((1 + r / 100), n);
        printf("Population %d years ago = %d\n", n, pop);
    }
    return 0;
}
```

- (g) 拉马努扣数是可以表示为两个立方数之和的两种不同方式的最小数。编写一个程序，打印所有此类数字，直到一个合理的限制。

程序：

```c
/* Generate Ramanujan numbers */
#include <stdio.h>

int main()
{
    int i, j, k, l;
    for (i = 1; i <= 30; i++)
    {
        for (j = 1; j <= 30; j++)
        {
            for (k = 1; k <= 30; k++)
            {
                for (l = 1; l <= 30; l++)
                {
                    if ((i != j && i != k && i != l) &&
                        (j != i && j != k && j != l) &&
                        (k != i && k != j && k != l) &&
                        (l != i && l != j && l != k))
                    {
                        if (i * i * i + j * j * j == k * k * k + l * l * l)
                            printf("%d %d %d %d\n", i, j, k, l);
                    }
                }
            }
        }
    }
    return 0;
}
```

- (h) 编写一个程序，打印一天 24 小时，并加上适当的后缀，如 AM、PM、正午和午夜。

程序：

```c
/* Print hours of the day with suitable suffixes */
#include <stdio.h>
int main()
{
```





int hour;
for (hour = 0; hour <= 23; hour++)
{
if (hour == 0)
{
printf("12 Midnight\n");
continue;
}
if (hour < 12)
printf("%d AM\n", hour);
if (hour == 12)
printf("12 Noon\n");
if (hour > 12)
printf("%d PM\n", hour % 12);
}
return 0;
}

(i) 编写一个程序以产生以下输出：

```
   1
  2   3
 4   5   6
7   8   9   10
```

程序：

```c
/* Produce the given pattern */
#include <stdio.h>
int main()
{
int i, j, k, l, sp;
sp = 20;
for (i = 1, k = 1; i < 5; i++)
{
for (l = 1; l <= sp; l++)
printf(" ");
sp -= 2;
for (j = 1; j <= i; j++, k++)
printf("%d", k);
printf("\n");
}
return 0;
}
```

# 第七章

## 分支控制指令

### [A] 以下程序的输出将是什么：

#### (a)

```c
#include <stdio.h>
int main()
{
char suite = 3;
switch (suite)
{
case 1 :
printf ("Diamond\n");
case 2 :
printf ("Spade\n");
default :
printf ("Heart\n");
}
printf ("I thought one wears a suite\n");
return 0;
}
```

输出：
Heart
I thought one wears a suite

#### (b)

```c
#include <stdio.h>
int main()
{
int c = 3;
switch (c)
{
case '3' :
printf ("You never win the silver prize\n");
break;
case 3 :
printf ("You always lose the gold prize\n");
break;
default :
printf ("Of course provided you win a prize\n");
}
return 0;
}
```

输出：
You always lose the gold prize

#### (c)

```c
#include <stdio.h>
int main()
{
int i = 3;
switch (i)
{
case 0 :
printf ("Customers are dicey\n");
case 1 + 0 :
printf ("Markets are pricey\n");
case 4 / 2 :
printf ("Investors are moody\n");
case 8 % 5 :
printf ("At least employees are good\n");
}
return 0;
}
```

输出：
At least employees are good

#### (d)

```c
#include <stdio.h>
int main()
{
int k;
float j = 2.0;
switch (k = j + 1)
{
case 3 :
printf ("Trapped\n");
break;
default :
printf ("Caught!\n");
}
return 0;
}
```

输出：
Trapped

#### (e)

```c
#include <stdio.h>
int main()
{
int ch = 'a' + 'b';
switch (ch)
{
case 'a' :
case 'b' :
printf ("You entered b\n");
case 'A' :
printf ("a as in ashar\n");
case 'b' + 'a' :
printf ("You entered a and b\n");
}
return 0;
}
```

输出：
You entered a and b

### [B] 指出以下程序中的错误（如有）：

#### (a)

```c
#include <stdio.h>
int main()
{
int suite = 1;
switch (suite);
{
case 0;
printf ("Club\n");
case 1;
printf ("Diamond\n");
}
return 0;
}
```

错误。switch语句后以及case 0和case 1后都有分号。

#### (b)

```c
#include <stdio.h>
int main()
{
int temp;
scanf ("%d", &temp);
switch (temp)
{
case (temp <= 20) :
printf("Oooooohhhh! Damn cool! \n");
case (temp > 20 && temp <= 30) :
printf ("Rain rain here again! \n");
case (temp > 30 && temp <= 40) :
printf ("Wish I am on Everest\n");
default :
printf ("Good old Nagpur weather\n");
}
return 0;
}
```

错误。case中不能使用关系运算符。

#### (c)

```c
#include <stdio.h>
int main()
{
float a = 3.5;
switch (a)
{
case 0.5 :
printf("The art of C");
break;
case 1.5 :
printf("The spirit of C\n");
break;
case 2.5 :
printf ("See through C\n");
break;
case 3.5 :
printf ("Simply C\n");
}
return 0;
}
```

错误。case中不能使用浮点数。

#### (d)

```c
#include <stdio.h>
int main()
{
int a = 3, b = 4, c;
c = b - a;
switch (c)
{
case 1 || 2 :
printf ("God give me a chance to change things\n");
break;
case a || b :
printf ("God give me chance to run my show\n");
break;
}
return 0;
}
```

错误。case需要常量表达式。case中不能使用逻辑运算符。

### [C] 编写一个程序，使用switch为学生查找及格分数。用户应输入学生获得的班级以及他不及格的科目数量。使用以下逻辑：

- 如果学生获得一等班级，且不及格科目数量大于3，则不获得任何宽恕分数。否则，每科宽恕5分。
- 如果学生获得二等班级，且不及格科目数量大于2，则不获得任何宽恕分数。否则，每科宽恕4分。
- 如果学生获得三等班级，且不及格科目数量大于1，则不获得任何宽恕分数。否则，宽恕5分。

Program:

/* Determine the grace marks obtained by student */

```c
#include <stdio.h>
int main()
{
int c, sub;
printf("\nEnter the class and number of subjects failed.");
scanf("%d %d", &c, &sub);
switch (c)
{
case 1 :
if (sub <= 3)
printf("Student gets total of %d grace marks\n", 5 * sub);
else
printf("No grace marks\n"); break;
case 2 :
if (sub <= 2)
printf("Student gets total of %d grace marks\n", 4 * sub);
else
printf("No grace marks\n");
break;
case 3 :
if (sub == 1)
printf("Student gets 5 grace marks\n");
else
printf("No grace marks\n");
break;
default :
printf("Wrong class entered\n");
}
return 0;
}
```

# 第八章

## 函数

### [A] 指出以下程序中的错误（如有）：

#### (a)

```c
#include <stdio.h>
int addmult (int, int)
int main()
{
int i = 3, j = 4, k, l;
k = addmult (i, j);
l = addmult (i, j);
printf ("%d %d\n", k, l);
return 0;
}
int addmult (int ii, int jj)
{
int kk, ll;
kk = ii + jj;
ll = ii * jj;
return (kk, ll);
}
```

错误。缺少：addmult()的原型声明。另外，函数一次不能返回两个值。

#### (b)

```c
#include <stdio.h>
int main()
{
int a;
a = message();
return 0;
}
void message()
{
printf("Viruses are written in C\n");
return;
}
```

错误。缺少message()的原型。

#### (c)

```c
#include <stdio.h>
int main()
{
float a = 15.5;
char ch = 'C';
printf(a, ch);
return 0;
}
printfit (a, ch)
{
printf ("%f %c\n", a, ch);
}
```

错误。在函数printfit()中，a和ch应分别声明为float和char。

#### (d)

```c
#include <stdio.h>
int main()
{
letusc()
{
printf ("C is a Simple minded language \n");
printf ("Others are of course no match \n");
}
return 0;
}
```

错误。一个函数不能定义在另一个函数内部。

### [B] 判断以下陈述是否正确：

- (a) C函数中常用的变量可用于程序中的所有函数。
  答案：错误

- (b) 要将控制权返回给调用函数，必须使用关键字return。
  答案：错误

- (c) 相同的变量名可以在不同函数中使用而不会发生冲突。
  答案：正确

- (d) 每个被调用的函数都必须包含return语句。
  答案：错误

- (e) 一个函数可以包含多个return语句。
  答案：正确

- (f) 函数中的每个return语句可以返回不同的值。
  答案：正确

- (g) 即使不向函数传递任何参数且函数不返回任何值，函数仍然有用。
  答案：正确

- (h) 相同的名称可以用于不同函数而不会发生冲突。
  答案：错误

- (i) 一个函数可以从任何其他函数中被调用多次。
  答案：正确

### [C] 回答以下问题：

#### (a) 通过键盘输入任意年份。编写一个函数来判断该年份是否为闰年。

Program:

/* Using a function, determine whether a year is leap year or not */

```c
#include <stdio.h>

void leapyear (int);
int main()
{
int year;
printf ("\nEnter year:");
scanf ("%d", &year);
leapyear (year); /* Function call */
return 0;
}

void leapyear (int year)
{
if (year % 4 == 0 && year % 100 != 0 || year % 400 == 0)
printf("%d is leap year\n", year);
else
printf ("%d is not a leap year\n", year);
}
```

#### (b) 通过键盘输入一个正整数。编写一个函数来获取该数的质因数。例如，24的质因数是2、2、2和3，而35的质因数是5和7。程序：/* 获取一个数的质因数 */

```c
#include <stdio.h>
void prime (int);
int main()
{
int num;
printf ("Enter number:");
scanf ("%d",&num);
prime (num); /* Function call */
return 0;
}
void prime (int num)
{
int i = 2;
printf ("Prime factors of %d are", num);
while (num != 1)
{
```





```
if (num % i == 0)
printf("%d", i);
else
{
i++;
continue;
}
num = num / i;
}
}
```

# 第九章

## 指针

### [A] 下列程序的输出结果是什么：

```
(a) #include <stdio.h>
void fun (int, int);
int main()
{
int i = 5, j = 2;
fun (i, j);
printf ("%d %d\n", i, j);
return 0;
}
void fun (int i, int j)
{
i = i * i;
j = j * j;
}
```
输出：
5 2

```
(b) #include <stdio.h>
void fun (int *, int *);
int main()
{
int i = 5, j = 2;
fun (&i, &j);
printf ("%d %d\n", i, j);
return 0;
}
void fun (int *i, int *j)
{
*i = *i * *i;
*j = *j * *j;
}
```
输出：
25 4

```
(c) #include <stdio.h>
int main()
{
float a = 13.5;
float *b, *c;
b = &a; /* suppose address of a is 1006 */
c = b;
printf("%u %u %u\n", &a, b, c);
printf("%f %f %f %f %f\n", a, *(&a), *&a, *b, *c);
return 0;
}
```
输出：
1006 1006 1006
13.500000 13.500000 13.50000 13.50000 13.50000
注意：而不是 1006，你可能会得到其他数字

### [B] 指出下列程序中的错误（如有）：

```
(a) #include <stdio.h>
void jiaayjo (int, int);
int main()
{
int p = 23, f = 24;
jiaayjo (&p, &f);
printf ("%d %d\n", p, f);
return 0;
}
void jiaayjo (int q, int g)
{
q = q + q;
g = g + g;
}
```
错误。q 和 g 应该声明为整型指针，并对 jiaayjo() 的原型声明做相应更改。

```
(b) #include <stdio.h>
void check (int);
int main()
{
int k = 35, z;
z = check (k);
printf ("%d\n", z);
return 0;
}
void check (m)
{
int m;
if (m > 40)
return (1);
else
return (0);
}
```
错误。声明 int m 应该在左花括号之前。

```
(c) #include <stdio.h>
void function (int *);
int main()
{
int i = 35, *z;
z = function (&i);
printf ("%d\n", z);
return 0;
}
void function (int *m)
{
return (m + 2);
}
```
错误。不允许的类型。

### [C] 尝试以下问题：

(a) 给定三个变量 x、y、z，编写一个函数将它们的值向右循环移位。换句话说，如果 x = 5, y = 8, z = 10，循环移位后 y = 5, z = 8, x = 10。使用变量 a、b、c 调用该函数以循环移位值。

程序：

```
/* Circular shifting of values */

#include <stdio.h>

void fun (int, int, int);

int main()
{

int x, y, z;

printf ("Enter the values x, y, z\n");

scanf ("%d%d%d", &x, &y, &z);

printf ("\nValues of x, y & z as entered.");

printf ("\nx = %d\ty = %d\tz = %d\n", x, y, z);

fun (x, y, z);

return 0;
}

/* Function to shift values of x, y & z */

void fun (int x, int y, int z)
{

int i, t;

for (i = 0; i <= 2; i++)
{
t = z;
z = y;
y = x;
x = t;
printf ("\nAfter right shifting %d time(s)\n", i + 1);
printf ("x = %d\ty = %d\tz = %d", x, y, z);
}
}
```

(b) 如果三角形三边长分别用 a、b、c 表示，则三角形面积由 \(area = \sqrt{S(S-a)(S-b)(S-c)}\) 给出，其中 S = (a + b + c) / 2。编写一个函数来计算三角形的面积。

程序：

```
/* Area of triangle with sides a, b & c */

#include <stdio.h>
#include <math.h>

float area (float a, float b, float c);
int main()
{
float a, b, c, z;
printf ("\nEnter three sides of the triangle");
scanf ("%f%f%f", &a, &b, &c);
z = area (a, b, c);
printf ("\n\nArea of the triangle = %.3f\n", z);
return 0;
}

/* Function to calculate area from a formula */
float area (float a, float b, float c)
{
float s, m, x;
s = (a + b + c) / 2;
m = s * (s - a) * (s - b) * (s - c);
x = sqrt (m);
return (x);
}
```

(c) 编写一个函数来计算两点之间的距离，并使用它来开发另一个函数，该函数将计算顶点为 A(x1, y1)、B(x2, y2) 和 C(x3, y3) 的三角形的面积。使用这些函数来开发一个函数，如果点 (x, y) 位于三角形 ABC 内部，则返回值 1，否则返回值 0。

程序：

```
/* Calculate distance between two points and use the function to calculate area of triangle given its three vertices */
/* */
#include <stdio.h>
#include <math.h>
float distance (int x1, int y1, int x2, int y2);
float area();
int main()
{
int x1, x2, y1, y2;
float z, x;
printf ("\nEnter the co-ordinates of two points:");
scanf ("%d%d%d%d", &x1, &y1, &x2, &y2);
z = distance (x1, y1, x2, y2);

printf ("\nDistance between Two points = %f\n", z);

x = area();
printf ("\nArea of the triangle = %f\n", x);

return 0;
}

/* Function to calculate distance */
float distance (int x1, int y1, int x2, int y2)
{
float m, d;
m = pow ((x2 - x1), 2) + pow ((y2 - y1), 2);
d = sqrt (m);
return d;
}

/* Get vertices of triangle */
float area()
{
float triarea (float, float, float);
float a, b, c, d;
int x1, x2, x3, x4, y1, y2, y3, y4;
float area1, area2, area3, totarea;
float a1, b1, c1;
printf ("\nEnter the co-ordinates of three points:");
scanf ("%d%d%d%d%d%d", &x1, &y1, &x2, &y2, &x3, &y3);
printf ("\nEnter the co-ordinates of one more point:");
scanf ("%d%d", &x4, &y4);
a = distance (x1, y1, x2, y2);
b = distance (x1, y1, x3, y3);
c = distance (x2, y2, x3, y3);
d = triarea (a, b, c);
a1 = distance (x1, y1, x4, y4);
b1 = distance (x2, y2, x4, y4);
c1 = distance (x3, y3, x4, y4);
area1 = triarea (a, a1, b1);
area2 = triarea (b, a1, c1);
area3 = triarea (c, b1, c1);
totalarea = area1 + area2 + area3;
if ((totalarea - d) <= 0.0009)
printf ("\nPoint (%d, %d) is inside Triangle\n", x4, y4);
else
printf ("\nPoint (%d, %d) lies outside Triangle\n", x4, y4);
return d;
}
/* Function to calculate area from a formula */
float triarea (float a, float b, float c)
{
float s, m, x;
s = (a + b + c) / 2;
m = s * (s - a) * (s - b) * (s - c);
x = sqrt (m);
return (x);
}
```

(d) 编写一个函数，根据欧几里得算法计算最大公约数，示例如下，J = 1980，K = 1617：
1980 / 1617 = 1   1980 - 1 * 1617 = 363
1617 / 363 = 4   1617 - 4 * 363 = 165
363 / 165 = 2   363 - 2 * 165 = 33
5 / 33 = 5   165 - 5 * 33 = 0

因此，最大公约数是 33。

程序：

```
/* Compute Greatest common divisor - Euclid's Algorithm */
#include <stdio.h>
int fun (int, int);
int main()
{
int j, k, z;
printf ("\nEnter two numbers:");
scanf ("%d%d", &j, &k);
z = fun (j, k);
printf ("GCD of two numbers is %d\n", z);
return 0;
}
/* Function to calculate GCD */
int fun (int j, int k)
{
int r = 1, m, n = 0, t;
if (k > j) /* Interchange values */
{
t = j;
j = k;
k = t;
}
else
{
if (j == k)
return j;
}

while (1)
{
r = j / k;
m = j - (r * k);
if (! (j % k)) /* j is exact multiple of k */
n = k;
if (m == 0)
break; j = k;
k = m;
n = m;
}
return n;
}
```

# 第十章

## 递归

### [A] 下列程序的输出结果是什么：

```
(a) #include <stdio.h>
int main()
{
printf("C to it that C survives\n");
main();
return 0;
}
```
输出：
该消息将无限期打印。

```
(b) #include <stdio.h>
#include <stdlib.h>
int main()
{
int i = 0;
i++;
if (i <= 5)
{
printf("C adds wings to your thoughts\n");
exit(0);
main();
}
return 0;
}
```
输出：
C 为你的思想添上翅膀

### [B] 尝试以下问题：

(a) 通过键盘输入一个正整数，编写一个函数来查找该数字的二进制等效值：

- (1) 不使用递归
- (2) 使用递归

程序：

```
/* Binary equivalent of a decimal number */

#include <stdio.h>

int binary (int);
int main()
{
    int num;
    printf ("\nEnter the number:");
    scanf ("%d", &num);
    binary (num); /* Function call */
    return 0;
}

/* function to convert decimal to binary */
int binary (int n)
{
    int r;
    r = n % 2;
    n = n / 2;
    if (n == 0)
    {
    printf ("\nThe binary equivalent is %d", r);
    return (r);
    }
    else
    binary (n); /* Recursive call */
    printf ("%d", r);
}
```

(b) 编写一个递归函数来获取前 25 个自然数的累加和。

程序：

```
/* Program to obtain running sum of natural numbers */

#include <stdio.h>

int getsum (int);
int main()
{
int s;
s = getsum (0);
printf ("The sum of first 25 natural numbers is %d\n", s);
return 0;
}

int getsum (int n)
{
int sum = 0;
if (n == 25)
return sum;
sum = n + getsum (++n);
return (sum);
}
```



(c) 有三个标记为 A、B 和 C 的柱子。四个盘子放在柱子 A 上。最底部的盘子最大，盘子大小依次递减，最顶部的盘子最小。游戏的目标是将盘子从柱子 A 移动到柱子 C，使用柱子 B 作为辅助柱。游戏规则如下：

- (1) 每次只能移动一个盘子，且必须是某个柱子上的顶部盘子。
- (2) 不得将较大的盘子放在较小的盘子之上。

编写一个程序，打印出盘子应移动的顺序，使得柱子 A 上的所有盘子最终都转移到柱子 C。

程序：

```c
#include <stdio.h>
void move (int, char, char, char);
int main()
{
int n = 4;
move (n, 'A', 'B', 'C');
return 0;
}
void move (int n, char sp, char ap, char ep)
{
if (n == 1)
printf("Move from %c to %c\n", sp, ep);
else
{
move (n - 1, sp, ep, ap);
move (1, sp, ap, ep);
move (n - 1, ap, sp, ep);
}
}
```

# 第十一章

## 数据类型再探

### [A] 以下程序的输出将是什么：

```c
(a) #include <stdio.h>
int i = 0;
void val();
int main()
{
printf ("main's i = %d\n", i);
i++;
val();
printf ("main's i = %d\n", i);
val();
return 0;
}
void val()
{
i = 100;
printf ("val's i = %d\n", i);
i++;
}
```

输出：

main's i = 0
val's i = 100
main's i = 101
val's i = 100

```c
(b) #include <stdio.h>
int main()
{
static int count = 5;
printf("count = %d\n", count--);
if (count != 0)
main();
return 0;
}
```

输出：
count = 5
count = 4
count = 3
count = 2
count = 1

```c
(c) #include <stdio.h>
void func();
int main()
{
func();
func();
return 0;
}
void func()
{
auto int i = 0;
register int j = 0;
static int k = 0;
i++; j++; k++;
printf("%d %d %d\n", i, j, k);
}
```

输出：
1 1 1
1 1 2

```c
(d) #include <stdio.h>
int x = 10;
int main()
{
int x = 20;
{
int x = 30;
printf ("%d\n", x);
}
printf ("%d\n", x);
return 0;
}
```

输出：
30
20

### [B] 指出以下程序中的错误（如有）：

(a) #include <stdio.h>
int main()

```c
{
long num;
num = 2;
printf("%d\n", num);
return 0;
}
```

无错误

(b) #include <stdio.h>
int main()
{
char ch = 200;
printf("%d\n", ch);
return 0;
}
```

无错误

(c) #include <stdio.h>
int main()
{
unsigned a = 25;
long unsigned b = 25;
printf("%lu %u\n", a, b);
return 0;
}
```

错误。b 应使用格式 %lu，a 应使用格式 %u。

(d) #include <stdio.h>
int main()

```c
{
   long float a = 25.345e454;
   unsigned double b = 25;
   printf("%lf %d\n", a, b);
   return 0;
}
```

错误。b 应使用格式 %lf。

### [C] 判断以下陈述是否正确：

- (a) 自动存储类变量的值在各次函数调用之间保持不变。
  答案：错误
- (b) 如果 CPU 寄存器不可用，寄存器存储类变量将被视为静态存储类变量。
  答案：错误
- (c) 寄存器存储类变量不能保存浮点值。
  答案：正确
- (d) 如果尝试对浮点变量使用寄存器存储类，编译器将报告错误消息。
  答案：错误
- (e) 自动变量的默认值为零。
  答案：错误
- (f) 静态变量的生命周期持续到控制权留在其定义所在的块内。
  答案：错误
- (g) 如果要定义全局变量，则其声明中需要 extern 关键字。
  答案：错误
- (h) 寄存器变量的地址不可访问。
  答案：正确

# 第十二章

## C 预处理器

### [A] 回答以下问题：

- (a) 预处理器指令是：
  1. 编译器向程序员发送的消息
  2. 编译器向链接器发送的消息
  3. 程序员向预处理器发送的消息
  4. 程序员向微处理器发送的消息

  答案：
  (3) 程序员向预处理器发送的消息

- (b) 以下哪些是正确形成的 #define 语句：
  - #define INCH PER FEET 12
  - #define SQR (X) (X * X)
  - #define SQR(X) X * X
  - #define SQR(X) (X * X)

  答案：
  #define SQR(X) (X * X)

- (c) 判断正误：
  - (1) 宏必须始终用大写字母编写。
    答案：错误
  - (2) 宏应始终容纳在单行中。
    答案：通常正确。某些编译器允许多行宏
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
  2. 包含定义和宏的文件
  3. 包含用户定义函数的文件
  4. 位于当前工作目录中的文件
  答案：
  2. 包含定义和宏的文件

- (e) 程序中所有宏替换都在
  1. 程序编译之前完成
  2. 编译之后完成
  3. 执行期间完成
  4. 以上都不是
  答案：
  1. 程序编译之前完成

### [B] 以下程序的输出将是什么：

```c
(a) #include <stdio.h>
int main()
{
int i = 2;
#ifdef DEF
i *= i;
#else
printf ("%d\n", i);
#endif
return 0;
}
```

输出：

2

```c
(b) #include <stdio.h>
#define PRODUCT(x) (x * x)

int main()
{
int i = 3, j, k, l;
j = PRODUCT(i + 1);
k = PRODUCT(i++);
l = PRODUCT (++i);
printf ("%d %d %d %d\n", i, j, k, l);
return 0;
}
```

输出：

7 7 9 49

```c
(c) #include <stdio.h>
#define PI 3.14
#define AREA(x, y, z) (PI * x * x + y * z);

int main()
{
float a = AREA (1, 5, 8);
float b = AREA (AREA (1, 5, 8), 4, 5);
printf ("a = %f\n", a);
printf ("b = %f\n", b);
return 0;
}
```

输出：

错误。因为 AREA 的宏定义中有分号。如果去掉分号，程序将成功编译。允许嵌套宏。

### [C] 尝试回答以下问题：

(a) 如果宏没有按预期展开，你将如何发现预处理器是如何展开它的。

答案：

在这种情况下，我们应该预处理程序并查看展开后的源代码。假设你的程序存储在名为 PR1.C 的文件中，在 Turbo C++ 环境中，可以按如下所示完成：

```c
C:> CPP PR1.C
```

这里 CPP 代表 C 预处理器。在 PR1.C 上运行此预处理器后，将创建一个名为 PR1.I 的文件。该文件包含展开后的源代码。可以在 Turbo C++ 编辑器（或任何其他编辑器）中打开此文件并查看其内容，以了解预处理器是如何展开宏的。

(b) 为以下内容编写宏定义：

1. 计算两个数的算术平均值。
2. 计算一个数的绝对值。
3. 将大写字母转换为小写。
4. 获取两个数中的较大值。

程序：

```c
#include <stdio.h>
/* Macros Defined Below */
#define MEAN(x,y) ((x + y) / 2)
#define ABS(x) (x < 0 ? x * - 1 : x)
#define TOLOWER(x) (x + 32)
#define BIG(x,y,z) (x > y && x > z ? x : y > x && y > z ?
y : z)
int main()
{
char ch;
int d, a, b, c;
printf("\nEnter any two numbers.");
scanf("%d %d", &a, &b);
d = MEAN (a, b); /* Macro substitution */
printf("Mean is %d\n", d);
printf("\nEnter any number:"); scanf("%d", &a);
d = ABS (a);
printf("Absolute value is %d\n", d);
fflush (stdin);
printf("\nEnter any upper case character:");
scanf("%c", &ch);
ch = TOLOWER (ch);
printf("Lower case character is %c\n", ch);
printf("\nEnter any three numbers:");

scanf("%d %d %d", &a, &b, &c);

d = BIG (a, b, c);

printf("Big number is: %d\n", d);

return 0;
}
```

(c) 为计算单利和本息和编写带参数的宏定义。将这些宏定义存储在名为 "interest.h" 的文件中。在程序中包含此文件，并使用宏定义计算单利和本息和。

# 程序：

```c
/* interest.h */

/* 将单利和本息和的宏定义存储在 "interest.h" 头文件中 */
#define SI(p, n, r) (p * n * r / 100)
#define AMT(p, SI) (p + SI)

/* 主程序，通过包含 "interest.h" 头文件来计算单利和本息和*/
#include <stdio.h>
#include "interest.h"

int main()
{
int p, n;
float si, amt, r;
printf("\nEnter Principal, no. of years and rate of interest:");
scanf("%d %d %f", &p, &n, &r);
si = SI (p, n, r);
amt = AMT (si, p);
```





```c
printf ("Simple interest is: %f\nAmount is: %f\n", si, amt);

return 0;

}
```

# 第十三章

## 数组

### [A] 回答以下问题：

- (a) 以下数组声明是否正确？

```c
int a[25];

int size = 10, b[size];
```

答：

不。所有声明均错误。

- (b) 该表达式引用数组的哪个元素？

```c
num[4]
```

答：

第五个元素。

- (c) 这两个表达式中的 5 有什么区别？

(选择正确答案)

```c
int num[5];

num[5] = 11;
```

答：

第一个 5 是数组大小，第二个 5 指数组中的第 5 个元素。

- (d) 如果在初始化数组时尝试放入的值超过了数组大小，会发生什么？

答：

可能导致系统故障

- (e) 如果在初始化数组时放入的元素太少，会发生什么？

答：

未使用的元素将填充为 0 或垃圾值

- (f) 如果给下标超过数组大小的数组元素赋值，会发生什么？

答：

其他数据可能会被覆盖

- (g) 将数组作为参数传递给函数时，实际传递的是什么？

答：

数组的地址

- (h) 如果不初始化静态数组，元素将被设置为什么？

答：

0

- (i) 如果 int s[5] 是一个一维整数数组，以下哪项使用指针表示法引用数组中的第三个元素？

答：

- * (s + 2)

### [B] 尝试以下问题：

- (a) 从键盘输入二十五个数字到数组中。编写一个程序，找出其中有多少个正数、多少个负数、多少个偶数和多少个奇数。

程序：

```c
/* Program to count positive, negative, odd & even nos in an array
*/
#include <stdio.h>
int main()
{
int num[25], i, neg = 0, pos = 0, odd = 0, even = 0;
printf ("Enter 25 elements of array");
for (i = 0; i <= 24; i++)
scanf("%d", &num[i]); /* Array Elements */
for (i = 0; i <= 24; i++)
{
    num[i] < 0 ? neg++ : (pos++); /* conditional operators */
    num[i] % 2 ? odd++ : (even++);
}

printf("Negative elements = %d\n", neg);
printf("Positive elements = %d\n", pos);
printf("Even elements = %d\n", even);
printf("Odd elements = %d\n", odd);
return 0;
}
```

- (b) 如果数组 arr 包含 n 个元素，则编写一个程序来检查 arr[0] = arr[n - 1]、arr[1] = arr[n - 2] 等等。

程序：

```c
/* Program to check if arr[0] = arr[n - 1] and so on */

#include <stdio.h>
int main()
{
int arr[10], i, j;
printf("\nEnter 10 elements of array.\n");
for (i = 0; i <= 9; i++)
scanf ("%d", &arr[i]);
for (i = 0; i <= 4; i++)
{
printf ("arr[%d] and arr[%d] are", i, 10 - (i + 1));

if (arr[i] == arr[10 - (i + 1)])
printf("equal\n");
else
printf("unequal\n");
}
return 0;
}
```

- (c) 编写一个使用指针的程序，在 25 个整数的数组中找到最小的数字。

程序：

```c
/* Program to find smallest element using pointer */
#include <stdio.h>
int main()
{
int arr[25], i, n;
printf("\nEnter 25 elements of array:\n");
for (i = 0; i <= 24; i++)
scanf("%d", &arr[i]);
n = *arr;
for (i = 0; i <= 24; i++)
{
if (* (arr + i) < n)
n = * (arr + i);
}
printf("Smallest number in array is %d\n", n); return 0;
}
```

- (d) 对一组 25 个数字实现图 13.3 中所示的插入排序算法。

![](img/6abeee0f35d3b0591c2a36d9974b1bfa_115_0.png)

```c
/* Insertion Sort */

#include <stdio.h>

int main()
{
int a[25], i, j, k, t;
printf ("\nEnter 25 Numbers:\n");
for (i = 0; i <= 24; i++)
scanf ("%d", &a[i]);
for (i = 1; i <= 24; i++) /* number of passes */
{
t = a[i];
for (j = 0; j < i; j++)
{
if (t < a[j])
{
for (k = i; k >= j; k--)
a[k] = a[k - 1]; /* shift elements to left */
a[j] = t;
break;
}
}
}
printf("\nSorted Numbers are:\n");
for (i = 0; i <= 24; i++)
printf ("%d\n", a[i]);
return 0;
}
```

- (e) 编写一个程序，执行以下任务：

  - 在 main() 中初始化一个包含 10 个元素的整数数组
  - 将整个数组传递给函数 modify()
  - 在 modify() 中将数组的每个元素乘以 3
  - 将控制权返回 main() 并在 main() 中打印新的数组元素

程序：

```c
/* Program to pass the entire array & multiply each element by 3 */
#include <stdio.h>
void modify (int *arr, int n);
int main()
{
int i;
static int array[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
printf ("\nOriginal Array is:\n");
for (i = 0; i < 10; i++)
printf ("%d", array[i]);
modify (array, 10);

printf("\n\nModified Array is: \n");
for (i = 0; i < 10; i++)
printf("%d", array[i]);
return 0;
}
void modify (int *arr, int n)
{
int i;
for (i = 0; i < n; i++)
{
*arr = *arr * 3;
arr++;
}
}
```

- (f) 对以下样本数据集，计算标准差和均值。

  - -6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2

标准差的公式为

![](img/6abeee0f35d3b0591c2a36d9974b1bfa_117_0.png)

其中 x_i 是数据项，x̄ 是均值。

程序：

```c
/* Computation of standard deviation */

#include <stdio.h>

#include <math.h>

int main()
{
int data[] = {-6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2};
float sum, xi, std, mean = 0;
int i, n = 15;
sum = 0;
for (i = 0; i <= 14; i++)
sum = sum + data[i];
mean = sum / n;
/* Calculate standard deviation */
sum = 0;
for (i = 0; i <= 14; i++)
sum = sum + pow ((data[i] - mean), 2);
std = sqrt (sum) / n;
for (i = 0; i <= 14; i++)
printf ("%d\t", data[i]);
printf ("\nMean = %f\n", mean);
printf ("Standard Deviation = %f\n", std);
return 0;
}
```

- (g) 当已知三角形的两边及其夹角时，可以使用正弦定理计算三角形的面积。

Area = (1 / 2) ab sin (angle)

给定以下 6 块三角形土地，编写一个程序来计算它们的面积并确定哪块最大。

| 地块编号 | a | b | 角度 |
|---|---|---|---|
| 1 | 137.4 | 80.9 | 0.78 |
| 2 | 155.2 | 92.62 | 0.89 |
| 3 | 149.3 | 97.93 | 1.35 |
| 4 | 160.0 | 100.25 | 9.00 |
| 5 | 155.6 | 68.95 | 1.25 |
| 6 | 149.7 | 120.0 | 1.75 |

程序：

```c
/* Calculate Area = (1 / 2) ab sin (angle) */

#include <stdio.h>

#include <math.h>

int main()
{
float a[6], b[6], angle[6], area[6], largest = 0.0;
int i, plot;
for (i = 0; i <= 5; i++)
{
printf("\nEnter the values of the following data:");
printf("\na%d = ", i + 1);
scanf("%f", &a[i]);
printf("\nb%d = ", i + 1);
scanf("%f", &b[i]);
printf("\nangle%d = ", i + 1);
scanf("%f", &angle[i]);

/* Calculate area */
area[i] = (1.0 / 2) * a[i] * b[i] * sin (angle[i]);

/* Note the largest value of area */
if (area[i] > largest)
{
largest = area[i];
plot = i; /* note the element with largest area */
}
}
/* Print area of all plots */
printf("\n\nEntered Plot dimensions and Area is:\n");
printf("\nPlot No.\t\t a\t\t b\t\t Angle\t\t Area");
for (i = 0; i <= 5; i++)
{
printf("\n%d\t\t\t%.2f\t%.2f\t%.2f\t%.3f", i+1, a[i], b[i], angle[i], area[i]);
}
printf("\nLargest Triangular Area = %.3f", largest);
printf("\na = %.2f\t b = %.2f\t angle = %.2f", a[plot], b[plot], angle[plot]);
return 0;
}
```

- (h) 对以下 n 个数据点 (x, y) 的集合，计算相关系数 r，公式为

r = \frac{\sum xy - \sum x \sum y}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}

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
/* Calculation corelation coefficient */
#include <stdio.h>
#include <math.h>
int main()
{
int n = 11, i, j;
float x[11] = {34.22, 39.87, 41.85, 43.23, 40.06, 53.29, 53.29, 54.14, 49.12, 40.71, 55.15};
float y[11] = {102.43, 100.93, 97.43, 97.81, 98.32, 98.32, 100.07, 97.08, 91.59, 94.85, 94.65};
float r;
float sx = 0.0, sxy = 0.0, sy = 0.0, sxs = 0.0, sys = 0.0;
float r1, r2;
for (i = 0; i <= 10; i++)
{
sx = sx + x[i]; /* Summation of X */
sxy = sxy + x[i] * y[i]; /* Summation of XY */
```



```c
sy = sy + y[i]; /* Summation of Y */
sxs = sxs + x[i] * x[i]; /* Summation of square of X */
sys = sys + y[i] * y[i]; /* Summation of square of Y */
}
```

```c
printf("\n\n%c X = %.2f\n", 228, sx);
printf("%c Y = %.2f\n", 228, sy);
printf("%c XY = %.2f\n", 228, sxy);
printf("%c X*X = %.2f\n", 228, sxs);
printf("%c Y*Y = %.2f\n", 228, sys);
```

```c
r1 = (sxy - sx * sy);
r2 = (sqrt ((n * sxs - sx * sx) * (n * sys - sy * sy)));
r = r1 / r2;
```

```c
printf("\n\n(Numerator) r1 = %f\n", r1);
printf("((Denominator) r2 = %f\n", r2);
printf("Correlation coefficient r1/r2 = %f\n", r);
return 0;
}
```

(i) 对于以下给定的点集 (x, y)，拟合直线 y = a + bx
其中，

\( a = \bar{y} - b\bar{x} \quad 且 \)

\( b = \frac{n\sum yx - \sum x \sum y}{[n\sum x^2 - (\sum x)^2]} \)

| x | Y |
|---|---|
| 3.0 | 1.5 |
| 4.5 | 2.0 |
| 5.5 | 3.5 |
| 6.5 | 5.0 |
| 7.5 | 6.0 |
| 8.5 | 7.5 |
| 8.0 | 9.0 |
| 9.0 | 10.5 |
| 9.5 | 12.0 |
| 10.0 | 14.0 |

程序：

```c
/* Equation of a straight line */
#include <stdio.h>
#include <math.h>
int main()
{
int n = 10, i;
float x[10] = {3.0, 4.5, 5.5, 6.5, 7.5, 8.5, 8.0, 9.0, 9.5, 10.0};
float y[10] = {1.5, 2.0, 3.5, 5.0, 6.0, 7.5, 9.0, 10.5, 12.0, 14.0};
float a, b;
float sx = 0.0, sxy = 0.0, sy = 0.0, sxs = 0.0;
float r1, r2, mx = 0.0, my = 0.0, yy;
for (i = 0; i <= 9; i++)
{
sx = sx + x[i]; /* Summation of X */
sxy = sxy + x[i] * y[i]; /* Summation of X Y */
sy = sy + y[i]; /* Summation of Y */
sxs = sxs + x[i] * x[i]; /* Summation of square X */
}
```

```c
printf("\n\n%c X = %.2f\n", 228, sx);
printf("%c Y = %.2f\n", 228, sy);
printf("%c XY = %.2f\n", 228, sxy);
printf("%c X*X = %.2f\n", 228, sxs);
```

```c
r1 = (n * sxy - sx * sy);
r2 = ((n * sxs) - (sx * sx));
b = r1 / r2;
```

```c
printf("\n\nr1 = %f\n", r1);
printf("r2 = %f\n", r2);
printf("Value of b = %f\n", b);
```

```c
mx = sx / n; /* mean of x */
my = sy / n; /* mean of y */
a = my - b * mx;
```

```c
printf("Value of a = %f\n", a);
printf("Equation of the line is : Y = %.2f* X %+.2f \n", b, a);
return 0;
}
```

(j) 通过键盘输入 10 个不同点的 X 和 Y 坐标。编写一个程序，求最后一个点到第一个点的距离（相邻点之间距离之和）。

程序：

```c
/* Distance between two points */
#include <stdio.h>
#include <math.h>

int main()
{
int i, x[10], y[10];
float sum = 0;
printf ("\nEnter the coordinates for the points:");
for (i = 0; i <= 9; i++)
{
printf ("\nX[%d] = ", i + 1);
scanf ("%d", &x[i]);
printf ("Y[%d] = ", i + 1);
scanf ("%d", &y[i]);
}

for (i = 0; i <= 8; i++)
sum = sum + sqrt (pow ((x[i + 1] - x[i]), 2) + pow ((y[i + 1] - y[i]), 2));
printf ("\nDistance of the last point from the first point = %.2f\n", sum);
return 0;
}
```

(k) 双端队列（Dequeue）是一个有序元素集合，元素可以从任一端插入或检索。使用数组模拟一个字符双端队列及其操作：从左端检索、从右端检索、从左端插入、从右端插入。应指示双端队列已满或为空等异常情况。此模拟需要两个指针（即 left 和 right）。

程序：

```c
/* Implementation of a deque using an array */
#include <stdio.h>

void add_front (int);

void add_rear (int);

int retrieve_front (void);
int retrieve_rear (void);
void display (void);
int *front, *rear;
int a[26];
int main()
{
int item;
front = NULL;
rear = NULL;
printf ("\nAdding elements at front of a deque:");
add_front (10);
add_front (40);
add_front (30);
display();
printf ("\nAdding an element at rear of a deque:");
add_rear (50);
display();
printf ("\nRetrieving an element from front of a deque:");
item = retrieve_front();
if (item == -1)
printf ("\nDequeue Empty");
else
printf ("\nFront Item = %d", item);
display();
printf ("\nRetrieving an element from rear of a deque:");
item = retrieve_rear();
if (item == -1)
printf ("\nDeQueue Empty");
else
printf ("\nRear Item = %d", item);
display();
return 0;
}
/* Function to retrieve item from rear */
int retrieve_rear (void)
{
int item, i, j;
if (rear == NULL)
{
printf ("\n DeQueue Empty");
return -1;
}
else
{
item = *rear;
i = rear - front;
if (i == 0)
{
front = NULL;
rear = NULL;
}
else
{
    *rear = 0;
    rear--;
}
}
return item;
}

/* Function to retrieve item from front */
int retrieve_front (void)
{
    int item, i, j;
if (front == NULL)
{
    printf ("\n DeQueue Empty");
    return -1;
}
else
{
    item = *front;
    i = rear - front;
    if (i == 0)
{
        front = NULL;
        rear = NULL;
}
else
{
for (j = 0; j <= i - 1; j ++)
front [j] = front [j + 1];
*rear = 0;
rear--;
}
}
return item;
}
/* Function to add item to rear */
void add_rear (int item)
{
int i, j;
if (front == NULL)
{
front = a;
*front = item;
rear = a;
}
else
{
i = rear - front;
if (i != 25)
{
rear++;
*rear = item;
}
else
printf ("\nDeQueue full");
}
}
/* Function to add item at front */
void add_front (int item)
{
int i, j;
if (front == NULL)
{
front = a;
*(front) = item;
rear = a;
}
else
{
front = a;
j = rear - front;
if (j != 25)
{
for (i = j + 1; i >= 0; i--)
front [i] = front [i - 1];
*(front + 0) = item;
rear++;
}
else
printf ("\n DeQueue Full");
}
}
```

```c
/* Function to display the deque */
void display (void)
{
int i;
int *p = front;
if (p == NULL)
{
printf ("\nDeQueue Empty");
}
else
{
printf ("\n");
for (i = 0; i <= (rear - front); i++)
printf ("\n a[%d] = %d", i, *p++);
}
}
```

# 第十四章

## 多维数组

### [A] 以下程序的输出结果是什么：

```c
(a) #include <stdio.h>
int main()
{
int n[3][3] = {
    {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
};
printf("%d %d %d\n", *n, n[3][3], n[2][2]);
return 0;
}
```

输出：
1

```c
(b) #include <stdio.h>
int main()
{
int n[3][3] = {
    {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
};
int i, *ptr;
ptr = &n[0][0];
for (i = 0; i <= 8; i++)
printf("%d\n", *(ptr + i));
return 0;
}
```

输出：
2
4
3
6
8
5
3
5
1

```c
(c) #include <stdio.h>
int main()
{
int n[3][3] = {
2, 4, 3, 6, 8, 5, 3, 5, 1
};
int i, j;
for (i = 0; i <= 2; i++)
for (j = 0; j <= 2; j++)
printf("%d %d\n", n[i][j], ((n + i) + j)); return 0;
}
```

输出：
2 2
4 4
3 3
6 6
.....
....
1 1

### [B] 指出以下程序中的错误（如有）：

```c
(a) #include <stdio.h>
int main()
{
    int twod[][] = {
        2, 4, 6, 8
    };
    printf("%d\n", twod);
    return 0;
}
```

错误。声明二维数组时必须指定列维度

```c
(b) #include <stdio.h>
int main()
{
    int three[3][] = {
        {2, 4, 3}, {6, 8, 2}, {2, 3, 1}
    };
    printf("%d\n", three[1][1]);
    return 0;
}
```

错误。声明二维数组时必须指定列维度

### [C] 尝试回答以下问题：

(a) 如何初始化三维数组 threed[3][2][3]？如何引用该数组中的第一个元素和最后一个元素？

答案：

```c
int arr[3][2][3] = {
    {
        {1, 2, 3},
        {4, 5, 6}
    },
    {
        {1, 2, 3},
        {4, 5, 6}
    },
    {
        {1, 2, 3},
        {4, 5, 6}
    }
};
```

数组的第一个元素是 arr[0][0][0] 或 ***arr。数组的最后一个元素是 arr[2][1][2] 或 (((arr + 2) + 1) + 2) 。

(b) 参照以下程序片段，进行匹配：

```c
int i, j = 25;
int *pi, *pj = & j;
......
...... /* more lines of program */
......
*pj = j + 5;
j = *pj + 5;
pj = pj;
*pi = i + j;
```

每个整数量占用 2 字节内存。i 的值从（十六进制）地址 F9C 开始，j 的值从地址 F9E 开始。将左侧量表示的值与右侧匹配。

- 1. &i       a. 30
- 2. &j       b. F9E
- 3. pj       c. 30
- 4. *pj      d. FA2
- 5. i        e. F9C
- 6. pi       f. 67
- 7. *pi      g. unspecified
- 8. ( pi + 2 ) h. 65
- 9. ( *pi + 2 ) i. F9E
- 10. *( pi + 2 ) j. F9E
- k. FAO
- l. F9D

- Answer:
- 1. &i       e. F9C
- 2. &j       b. F9E
- 3. pj       i. F9E
- 4. *pj      h. 65
- 5. i        c. 35
- 6. pi       j. F9E
- 7. *pi      h. 65
- 8. (pi + 2 ) d. FA2
- 9. (*pi + 2 ) f. 67
- 10. *(pi + 2 ) g. unspecified

(c) 参照以下程序片段，进行匹配：

```c
int x[3][5] = {
    { 1, 2, 3, 4, 5 },
    { 6, 7, 8, 9, 10 },
    { 11, 12, 13, 14, 15 }
}, *n = &x;
```

- 1. *(*((x+2)+1))   a. 9
- 2. *(*x+2)+5      b. 13
- 3. *((x+1))       c. 4
- 4. *((*x)+2)+1    d. 3
- 5. *((*(x+1)+3))  e. 2
- 6. *n             f. 12
- 7. *(n+2)         g. 14
- 8. (*(n+3)+1)     h. 7
- 9. *(n+5)+1       i. 1
- 10. ++*n          j. 8
- k. 5
- l. 10
- m. 6


答案：
1. `*(*(x + 2) + 1)` - f. 12
2. `*(*(x + 2) + 5)` - j. 8
3. `*(*(x + 1))` - m. 6
4. `*((x) + 2) + 1` - c. 4
5. `*(*(*(x + 1) + 3)` - a. 9
6. `*n` - i. 1
7. `*(n + 2)` - d. 3
8. `*((n + 3) + 1` - k. 5
9. `*(n + 5)+1` - h. 7
10. `++*n` - e. 2

### (d) 参照以下程序片段，匹配以下内容：

```c
unsigned int arr[3][3] = {
    2, 4, 6,
    9, 1, 10,
    16, 64, 5
};
```

1. `**arr` - a. 64
2. `**arr < *(*arr + 2)` - b. 18
3. `*(*arr + 2) / (*(*arr + 1) > **arr)` - c. 6
4. `*(arr[1] + 1) | arr[1][2]` - d. 3
5. `*(arr[0]) | *(arr[2])` - e. 0
6. `arr[1][1] < arr[0][1]` - f. 16
7. `arr[2][1][1] & arr[2][0][0]` - g. 1
8. `arr[2][2][1] | arr[0][1][1]` - h. 11
9. `arr[0][1] ^ arr[0][2]` - i. 20
10. `++**arr + --arr[1][1]` - j. 2
    - k. 5
    - l. 4

答案：
1. `**arr` - j. 2
2. `**arr < *(*arr + 2)` - g. 1
3. `*(*arr + 2) / (*(*arr + 1) > **arr)` - c. 6
4. `*(arr[1] + 1) | arr[1][2]` - h. 11
5. `*(arr[0]) | *(arr[2])` - b. 18
6. `arr[1][1] < arr[0][1]` - g. 1
7. `arr[2][1][1] & arr[2][0][0]` - e. 0
8. `arr[2][2][1] | arr[0][1][1]` - k. 5
9. `arr[0][1] ^ arr[0][2]` - j. 2
10. `++**arr + --arr[1][1]` - d. 3

### (e) 编写一个程序，判断方阵是否对称。

程序：

```c
/* To check if a square matrix is symmetric */

#include <stdio.h>

int main()
{
    int arr[3][3], i, j, count = 0;
    printf("\nEnter the elements of the Matrix:\n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &arr[i][j]);
    }
    printf("\nThe matrix formed is.... \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d", arr[i][j]);
        printf("\n");
    }
    /* Check for symmetry */
    for (i = 0; i <= 2; i++)
    {
        for (j = i; j <= 2; j++)
        {
            if (arr[i][j] == arr[j][i])
            {
                count++;
            }
        }
    }
    if (count == 6)
        printf("\n\nThe Matrix is symmetric\n");
    else
        printf("\n\nThe Matrix is not symmetric\n");
    return 0;
}
```

### (f) 编写一个程序，将两个 6 x 6 矩阵相加。

程序：

```c
/* Program to add two 6 x 6 matrices */
#include <stdio.h>
int main()
{
    int mat1[6][6], mat2[6][6], mat3[6][6], i, j;
    printf("\nEnter values for first 6 x 6 matrix.\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat1[i][j]); /* Enter 1st Matrix */
    }
    printf("\nEnter values for second 6 x 6 matrix.\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat2[i][j]); /* Enter 2nd Matrix */
    }

    /* print both matrices as entered */
    printf("\nMatrices entered by you are: \nMatrix 1:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            printf("%d\t", mat1[i][j]); /* print each row */
        printf("\n"); /* new row on new line */
    }

    printf("\nMatrix 2:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            printf("%d\t", mat2[i][j]); /* print each row */
        printf("\n"); /* new row on new line */
    }

    /* Calculate the sum of two matrices */
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            mat3[i][j] = mat1[i][j] + mat2[i][j];
    }

    /* print the matrix with the sum */
    printf("\nThe new matrix after addition of the above two matrices is:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            printf("%d\t", mat3[i][j]);
        printf("\n");
    }
    return 0;
}
```

### (g) 编写一个程序，相乘任意两个 3 x 3 矩阵。

程序：

```c
/* Program to multiply two 3 x 3 matrices */
#include <stdio.h>
int main()
{
    int mat1[3][3], mat2[3][3], mat3[3][3], i, j, k, sum;
    /* get values for first matrix */
    printf("\nEnter values for first 3 x 3 matrix:\n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat1[i][j]);
    }
    /* get values for second matrix */
    printf("\nEnter values for second 3 x 3 matrix:\n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat2[i][j]);
    }

    /* print the first matrix as entered */
    printf("\nThe first 3 x 3 matrix entered by you is:\n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat1[i][j]);
        printf("\n");
    }
    /* print the second matrix as entered */
    printf("\nThe second 3 x 3 matrix entered by you is:\n");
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
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat3[i][j]);
        printf("\n");
    }
    return 0;
}
```

### (h) 给定一个数组 p[5]，编写一个函数将其循环左移两位。因此，如果原始数组为 {15, 30, 28, 19, 61}，则移位后将变为 {28, 19, 61, 15, 30}。针对 4 x 5 矩阵调用此函数，使其各行左移。

程序：

```c
/* Circular rotation of array elements and its use in matrix */
#include <stdio.h>
void swap(int *);
int main()
{
    int p[4][5];
    int i, j;
    /* Enter data for a matrix */
    for (i = 0; i <= 3; i++)
    {
        printf("\nEnter the %d row elements.\n", i);
        for (j = 0; j <= 4; j++)
        {
            scanf("%d", &p[i][j]);
        }
    }
    /* Print matrix as entered */
    printf("\nMatrix elements as entered:");
    for (i = 0; i <= 3; i++)
    {
        printf("\nThe %d row elements.", i);
        for (j = 0; j <= 4; j++)
            printf("%d", p[i][j]);
    }
    printf("\n");
    /* Function call to left shift rows */
    swap(p); /* Base address of array passed to function */
    /* Print new matrix after left shifting */
    printf("\nMatrix after left shifting the row elements:");
    for (i = 0; i <= 3; i++)
    {
        printf("\nThe %d row elements.", i);
        for (j = 0; j <= 4; j++)
            printf("%d", p[i][j]);
    }
    return 0;
}

/* Function for left shifting of the rows */
void swap(int *p)
{
    int k, i, tt, t, j;
    for (k = 0; k <= 3; k++) /* 4 rows to be shifted */
    {
        for (i = 0; i <= 1; i++) /* shifting done twice */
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

# 第十五章

## 字符串

### [A] 以下程序的输出结果是什么：

#### (a)

```c
#include <stdio.h>
int main()
{
    char c[2] = "A";

    printf("%c\n", c[0]);

    printf("%s\n", c);

    return 0;
}
```

输出：
```
A
A
```

#### (b)

```c
#include <stdio.h>
int main()
{
    char s[] = "Get organised! learn C!!";
    printf("%s\n", &s[2]);
    printf("%s\n", s);
    printf("%s\n", &s);
    printf("%s\n", s[2]);
    return 0;
}
```

输出：
```
t organised! learn C!!
Get organised! learn C!!
Get organised! learn C!!
t
```

#### (c)

```c
#include <stdio.h>
int main()
{
    char s[] = "No two viruses work similarly";

    int i = 0;

    while (s[i] != 0)
    {
        printf("%c %c\n", s[i], *(s + i));
        printf("%c %c\n", s[i], *(i + s));
        i++;
    }
    return 0;
}
```

输出：
```
N N
N N
o o
o o
t t
t t
......
......
y y
y y
```

#### (d)

```c
#include <stdio.h>
int main()
{
    char str1[] = {'H', 'e', 'l', 'l', 'o', 0};
    char str2[] = "Hello";

    printf("%s\n", str1);
    printf("%s\n", str2);
    return 0;
}
```

输出：
```
Hello
Hello
```

#### (e)

```c
#include <stdio.h>
int main()
{
    printf(5 + "Good Morning");
    printf("%c\n", "abcdefgh"[4]);
    return 0;
}
```

输出：
```
Morning e
```

#### (f)

```c
#include <stdio.h>
int main()
{
    printf("%d %d %d\n", sizeof('3'), sizeof("3"), sizeof(3));
    return 0;
}
```

输出：
```
4 2 4
```

### [B] 填空：

- "A" 是字符串，而 'A' 是字符。
- 字符串以空字符终止，空字符写作 \0。
- 数组 char name[10] 最多可包含 9 个字符。
- 数组元素始终存储在连续的内存位置中。

### [C] 尝试回答以下问题：

#### (a)

如果将字符串 "Alice in wonder land" 输入到以下 scanf() 语句中，数组 str1、str2、str3 和 str4 的内容将是什么？

```c
char str1[20], str2[20], str3[20], str4[20];
scanf("%s%s%s%s", str1, str2, str3, str4);
```

答案：
- str1 - Alice
- str2 - in
- str3 - wonder
- str4 - land

#### (b)

为唯一标识一本书使用 10 位 ISBN 号。最右边的数字是校验位。该数字根据其他 9 位数字确定，条件是 d1 + 2d2 + 3d3 + ... + 10d10 必须是 11 的倍数（其中 di 表示从右数的第 i 位数字）。校验位 d1 可以是 0 到 10 之间的任何值：ISBN 约定是使用值 X 表示 10。编写一个程序，接收一个 10 位整数，计算校验和，并报告 ISBN 号是否正确。

程序：

```c
/* Check correctness of ISBN number */

#include <stdio.h>

#include <string.h>

int main()
{
    char str[11];

    int i, j, sum;

    printf("Enter 10 digit ISBN number");
```





```c
scanf("%s", str);
j = 2;
sum = 0;
for (i = 8; i >= 0; i--)
{
    sum = sum + (str[i] - '0') * j;
    j++;
}
for (i = 0; i <= 9; i++)
{
    if ((sum + i) % 11 == 0)
        break;
}
if (i == str[9] - '0')
    printf("ISBN Number is verified & found to be correct\n");
else
    printf("Checksum error in ISBN Number\n");
return 0;
}
```

(c) 信用卡号通常是一个16位数字。有效的信用卡号将满足下面解释的规则，以下面这个虚拟信用卡号为例—4567 1234 5678 9129。从最右边一位的前一位数字开始，每隔一位数字乘以2。

4 5 6 7 1 2 3 4 5 6 7 8 9 1 2 9

8 12 2 6 10 14 18 4

然后从任何大于10的数中减去9。这样我们得到：8 3 2 6 1 5 9 4

将它们全部相加得到38。

将所有其他数字相加得到42。

38和42的和是80。因为80能被10整除，所以信用卡号是有效的。

编写一个程序，接收一个信用卡号，并使用上述规则检查该信用卡号是否有效。

Program:

> /* 验证信用卡号的正确性 */

```c
#include <stdio.h>

#include <string.h>

int main()
{
int len, i, sum, digit, multiple;
char str[20];
printf ("Enter the Credit Card number:");
scanf ("%s", str);
len = strlen (str);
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

printf ("%d\n", sum);
if (sum % 10 == 0)
printf ("Valid credit card number\n");
else
printf ("Invalid credit card number\n");
return 0;
}
```

# 第十六章

## 处理多个字符串

### [A] 回答以下问题：

- (a) 以下字符串指针数组在内存中将占用多少字节？如果将相同的字符串存储在二维字符数组中，将需要多少字节？

```c
char *mess[] = {
"Hammer and tongs",
"Tooth and nail",
"Spit and polish",
"You and C"
};
```

答案：

- 使用指针数组存储字符串占用58字节

- 使用二维数组存储字符串占用68字节

- (b) 编写一个程序，从句子中删除所有元音。假设句子长度不超过80个字符。

Program:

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
*p++ = s++;
}
*p = '\0';
printf("\n\nSentence after removing all vowels is:\n");
puts(str1);
return 0;
}
```

- (c) 编写一个程序，读取一行并从中删除所有单词 'the' 的出现。

Program:

```c
/* Delete all occurrences of "the" from a sentence */
#include <stdio.h>
int main()
{
char str[80], str2[80];
char *s, *q, *p;
int i;
printf ("\nEnter a sentence not more than 80 chars long:\n");
gets (str);
s = str; /* Base address of the string */
p = str2; /* Base address of new string */
while (*s)
{
q = s;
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
*p++ = *q++; s--;
}
}
else
*p++ = *s;
s++;
}
*p = '\0';
printf("\nSentence after deleting all occurrences of 'the' is:\n");
puts(str2);
return 0;
}
```

- (d) 编写一个程序，接收一组个人姓名，并将除姓氏外的名、中间名和其他名称缩写为首字母。

Program:

```c
/* Convert a full name into initials & last name */
#include <stdio.h>
#include <string.h>
int main()
{
char str1[30], str2[30], target[30];
char lastname[20]; char *p, *token;
int count, i, j;

printf ("\nEnter name, middle name and surname:\n");
gets (str1);
strcpy (str2, str1);
count = 0;
token = strtok (str1, " ");
while (token != NULL)
{
count++;
token = strtok (NULL, " ");
}
j = 0;
i = 0;
p = strtok (str2, " ");
while (p != NULL)
{
if (i == count - 1)
{
strcpy (lastname, p);
target[j] = '\0';
}
else
{
target[j] = *p;
j++;
target[j] = ' ';
j++;
}
i++;
p = strtok (NULL, " ");
}
strcat (target, lastname);
printf ("%s\n", target);
return 0;
}
```

- (e) 编写一个程序，统计文本行中任何两个连续元音出现的次数。例如，在句子

> "请阅读此申请并给我报酬"

这样的出现有 ea、ea、ui。

Program:

```c
/* Check for 2 vowels in succession */

#include <stdio.h>
int main()
{
char str[80];
int count = 0;
char *s = str;
printf ("\nEnter the string:\n");
gets (str);
while (*s)
{

if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
{

s++;
if ( *s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u') count ++;
}
s++;
}
printf( "No. of occurrences: %d\n", count);
return 0;
}
```

- (f) 编写一个程序，接收一个整数（长度不超过九位数），并以单词形式打印出该数字。例如，如果输入的数字是12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

Program:
/* 将数字转换为单词 */

```c
#include<stdio.h>
void convert (long, char []);
char *one[] = {
 "", "One", "Two", "Three", "Four", "Five",
 "Six", "Seven", "Eight", "Nine", "Ten",
 "Eleven", "Twelve", "Thirteen", "Fourteen",
 "Fifteen", "Sixteen", "Seventeen", "Eighteen",
 "Nineteen"
};
char *ten[] = {
 "", "", "Twenty", "Thirty", "Forty", "Fifty",
 "Sixty", "Seventy", "Eighty", "Ninety"
};
int main()
{
long num;
printf("\nEnter any Number (max 9 digits):");
scanf("%ld",&num);
if (num <= 0)
printf("No negative numbers please...\n");
else
{
convert ((num / 1000000),"Crore");
convert (((num / 10000) % 100),"Lakh");
convert (((num / 1000) % 100),"Thousand");
convert (((num / 100) % 10),"Hundred");
convert ((num % 100),"");
}
}

void convert (long n, char *s)
{
if (n > 19)
printf ("%s %s",ten[n / 10],one[n % 10]);
else
printf ("%s",one[n]);
if (n)
printf ("%s", s);
}
```

# 第十七章

## 结构体

### [A] 回答以下问题：

(a) 给定语句，
maruti.engine.bolts = 25;
以下哪项是正确的？

- (1) 结构体 bolts 嵌套在结构体 engine 中
- (2) 结构体 engine 嵌套在结构体 maruti 中
- (3) 结构体 maruti 嵌套在结构体 engine 中
- (4) 结构体 maruti 嵌套在结构体 bolts 中

答案：
(1) 结构体 bolts 嵌套在结构体 engine 中

(b) struct time
{
int hours; int minutes; int seconds;
} t;
struct time *pt;
pt = &t;

参照上述声明，以下哪项正确引用 seconds：

- (1) pt.seconds
- (2) (*pt).seconds
- (3) time.seconds
- (4) pt -> seconds

答案：
(2) (*pt).seconds, (4) pt -> seconds

### [B] 尝试以下问题：

(a) 创建一个名为 student 的结构体，可包含以下数据：
学号、姓名、系所、课程、入学年份

假设学院中不超过450名学生。

- (1) 编写一个函数，打印在特定年份入学的所有学生的姓名。
- (2) 编写一个函数，打印函数接收到学号的学生数据。

Program:

```c
/* create structure to hold student data */
#include <stdio.h>
struct stud
{
int r_n; /* Roll Number */
char name[20]; /* Name */
char dep[15]; /* Department */
char course[10]; /* Course */
int yoj; /* Year Of Joining */
};
struct stud s[450]; /* array of structure */
void setstudentdata();
void display();
void nameaccyear (int);
void dataaccrollno (int);
int main()
{
int i, r;
int y;
printf ("\nEnter the data for each Student:\n");
/* Initialize the values for the students structure */
setstudentdata();

/* Display all the elements of the student structure */
display();

/* Search data on year of Joining */
printf ("\nEnter the Year of Joining of the Student");
scanf ("%d", &y);
nameaccyear (y);

/* Search data based on roll number */
printf ("\nEnter the Roll Number of the Student");
scanf ("%d", &r);
dataaccrollno (r); /* roll number passed to function */
return 0;
}

void setstudentdata() /* Enter student data */
{
int i;
for (i = 0; i < 450; i++)
{
fflush (stdin); /* Flush the input buffer */
printf ("\nEnter the Roll Number of the student\n");
scanf ("%d", &s[i].r_n);
fflush (stdin);
printf ("Enter the name of the student\n");
scanf ("%s", s[i].name);
fflush (stdin);
printf ("Enter the name of the Department\n");
scanf ("%s", s[i].dep);
```






```c
fflush(stdin);
printf("Enter the name of the Course\n");
scanf("%s", s[i].course);
fflush(stdin);
printf("Enter the Year of Joining of the student\n");
scanf("%d", &s[i].yoj);
}
/* function to display data */
void display()
{
    int i;
    for (i = 0; i < 450; i++)
    {
        printf("\nRoll Number %d = %d \n", i + 1, s[i].r_no);
        printf("\nName of student %d = %s \n", i + 1, s[i].name);
        printf("\nName of the Department = %s \n", s[i].dep);
        printf("\nName of the Course = %s \n", s[i].course);
        printf("\nYear of Joining %d = %d \n", i + 1, s[i].yoj);
    }
}
/* function to get name based on year of joining */
void nameaccyear(int y)
{
    int i, j = 0;
    for (i = 0; i < 450; i++)
    {
        if (y == s[i].yoj)
        {
            printf("%s joined in the year %d\n", s[i].name, s[i].yoj);
            j = 1;
        }
    }

    if (j == 0)
        printf("\nNo student joined in the year %d", y);
}

/* function to get student data based on roll number */
void dataaccrollno(int r)
{
    int i, j = 0;
    for (i = 0; i < 450; i++)
    {
        if (s[i].r_no == r)
        {
            printf("\n\tRoll Number of student = %d \n", s[i].r_no);
            printf("\n\tName of student = %s \n", s[i].name);
            printf("\n\tDepartment = %s \n", s[i].dep);
            printf("\n\tName of the Course = %s \n", s[i].course);
            printf("\n\tYear of Joining = %d \n\n", s[i].yoj);
            j = 1;
        }
    }
    if (j == 0)
        printf("\nNo such Roll Number present.");
}
```

### (b) 创建一个可以包含银行客户数据的结构体。需要存储的数据为账号、姓名、账户余额。假设银行最多有200名客户。

- (1) 编写一个函数，打印余额低于100卢比的每位客户的账号和姓名。

- (2) 如果客户请求取款或存款，其格式为：

账号，金额，代码（1表示存款，0表示取款）

编写一个程序，如果取款后余额低于100卢比，则输出消息“余额不足，无法进行指定的取款”。

## 程序：

```c
/* Create structure of 200 customer's banks data */
#include <stdio.h>
/* function to link the floating point formats */
void fun()
{
    float f, *ff = &f;
}
/* structure for customer */
struct customer
{
    int acc_no;
    char name[20];
    float bal;
};
struct customer cust[200];
/* function prototypes */
void with_dep(int ano, float amount);
void deposit(int ano, float amount);
void withdrawal(int ano, float amount);
void low_bal();
void display();
void setcustdata();
int main()
{
    int i, ano, choice;
    float amount;
    /* initialise Customer record */
    setcustdata();
    /* display record of all the customers */
    display();
    /* print name and account number of the customer whose balance is less than 100 */
    low_bal();
    /* withdraw or deposit the amount in account */
    printf("\nEnter account number and amount:");
    scanf("%d%f", &ano, &amount);
    with_dep(ano, amount);
    /* display all the records of the customers */
    display();
    return 0;
}
void with_dep(int ano, float amount)
{
    int choice;
    printf("Enter 1 for Deposit\tEnter 0 for Withdrawal");
    scanf("%d", &choice);
    switch (choice)
    {
    case 1:
        deposit(ano, amount);
        break;
    case 0:
        withdrawal(ano, amount);
        break;
    default:
        printf("You entered wrong choice\n");
    }
}
void deposit(int ano, float amount)
{
    int i, j = 0;
    for (i = 0; i < 200; i++)
    {
        if (cust[i].acc_no == ano)
        {
            cust[i].bal += amount;
            j = 1;
        }
    }
    if (j == 0)
        printf("\n\tWrong Account Number\n");
}
void withdrawal(int ano, float amount)
{
    int i, j = 0;
    for (i = 0; i < 200; i++)
    {
        if (cust[i].acc_no == ano)
        {
            j = 1;
            if (cust[i].bal < 100)
            {
                printf("\n\tThe Balance is insufficient for the specified Withdrawal\n");
            }
            else if (cust[i].bal - 100 >= amount)
                cust[i].bal -= amount;
            else
                printf("\nwithdrawal amount should be <= %f Rs.\n", cust[i].bal - 100);
        }
    }
    if (j == 0)
        printf("\n\tWrong Account Number\n");
}
void low_bal()
{
    int i, j = 0;
    printf("\n\nName and Account no. with balance < 100\n");
    for (i = 0; i < 200; i++)
    {
        if (cust[i].bal < 100)
        {
            j = 1;
            printf("\tCustomer Number = %d\n", i + 1);
            printf("\tAccount Number of Customer = %d\n", cust[i].acc_no);
            printf("\tName of Customer = %s\n", cust[i].name);
        }
    }
    if (j == 0)
        printf("\n\tAll customers have sufficient balance\n");
}
void display()
{
    int i;
    for (i = 0; i < 200; i++)
    {
        printf("\n\n\tCustomer Number = %d\n", i + 1);
        printf("\tAccount Number of Customer = %d\n", cust[i].acc_no);
        printf("\tName of Customer = %s\n", cust[i].name);
        printf("\tBalance Amount of Customer = %.3f\n", cust[i].bal);
    }
}
void setcustdata()
{
    int i;
    for (i = 0; i < 200; i++)
    {
        printf("\n\nEnter Account number of the Customer\n\n");
        scanf("%d", &cust[i].acc_no);
        fflush(stdin);
        printf("\nEnter the name of the Customer\n\n");
        scanf("%s", cust[i].name);
        fflush(stdin);
        printf("\nEnter balance amount in account\n\n");
        scanf("%f", &cust[i].bal);
    }
}
```

### (c) 一家汽车公司为发动机零件设有序列号，范围从AA0到FF9。零件的其他特征包括制造年份、材料和制造数量。

- (1) 指定一个结构体以存储与零件对应的信息。

- (2) 编写一个程序，检索序列号在BB1到CC6之间的零件信息。

程序：

```c
/* Create structure to store engine parts data */
#include <stdio.h>

struct automobile
{
    int s_no;
    int yearofmanu;
    char material[20];
    int quantity;
};
struct automobile part[2];
void retrieve();
void display();
void setautodata();
int main()
{
    int i;
    /* set the values for the records*/
    setautodata();
    /* list all the records*/
    display();
    /* retrieve info on parts from BB1 to CC6*/
    retrieve();
    return 0;
}
void retrieve()
{
    int i, j = 0;
    printf("\nList of parts between BB1 & CC6.");
    for (i = 0; i < 2; i++)
    {
        if ((part[i].s_no >= 0xbb1) && (part[i].s_no <= 0xcc6))
        {
            j = 1;
            printf("\n\n\tPart Number = %d", i);
            printf("\nSerial Number = %x", part[i].s_no);
            printf("\nYear of manufacturing = %d", part[i].yearofmanu);
            printf("\nMaterial used : %s", part[i].material);
            printf("\nMfg Quantity = %d", part[i].quantity);
        }
    }
    if (j == 0)
        printf("\nNo such record present");
}
void display()
{
    int i;
    for (i = 0; i < 2; i++)
    {
        printf("\n\n\tPart Number = %d", i);
        printf("\nSerial Number = %x", part[i].s_no);
        printf("\nYear of mfg = %d", part[i].yearofmanu);
        printf("\nMaterial used : %s", part[i].material);
        printf("\nManufacture Quantity = %d", part[i].quantity);
    }
}
void setautodata()
{
    int i;

    for (i = 0; i < 2; i++)
    {
        while (1)
        {
            printf("\nEnter the serial Number of the part");
            printf("\nNumber must be between AA0 and FF9");
            scanf("%x", &part[i].s_no);
            if (part[i].s_no >= 0xAA0 && part[i].s_no <= 0xff9)
                break;
        }
        printf("\nEnter the Year of manufacturing of the part");
        scanf("%d", &part[i].yearofmanu);
        printf("\nEnter the material of the part");
        scanf("%s", part[i].material);
        fflush(stdin);
        printf("\nEnter the quantity of the part");
        scanf("%d", &part[i].quantity);
    }
}
```

### (d) 一条记录包含板球运动员的姓名、年龄、他参加的测试赛场数以及他在每场测试赛中得分的平均得分。创建一个结构体数组以保存20名此类板球运动员的记录，然后编写一个程序来读取这些记录，并按平均得分升序排列它们。使用qsort()标准库函数。

程序：

```c
/* Create array of structures, sort and display */
#include <malloc.h>
#include <stdio.h>
#include <stdlib.h>

void fun();

int sort_fun(const void *, const void *);

void sortbyavg();

void display();

void setdata();

/* Function to link the floating point formats */
void fun()
{
    float f, *ff = &f;
}

struct cric_player
{
    char name[20];
    int age;
    int notest;
    float avgrun;
};

struct cric_player cp[20];

int main()
{
    /* set the values of the structure elements */
    setdata();
    /* display all the entries present in the structure */
    printf("\nData as entered : \n");
```


```c
display();
/* sort the array of structures */
sortbyavg();
printf ("\nData sorted on Average Runs :\n");
display();
return 0;
}
/* Function used for sorting the array of structures */
void sortbyavg()
{
int i, j;
struct cric_player t;
qsort ((struct cric_player *) cp, 3, sizeof (cp[0]), sort_fun);
}
int sort_fun (const void *f, const void *ff)
{
return (((struct cric_player *) f) -> avgrun - ((struct cric_player *) ff) -> avgrun);
}
/* Function to display all the entries present in the structure */
void display()
{
int i;
for (i = 0; i < 3; i++)
{
printf ("\n\n\tName : %s", cp[i].name);
printf ("\n\tAge : %d", cp[i].age);
printf ("\nNo of tests : %d", cp[i].notest);
printf ("\nAverage : %f", cp[i].avgrun);
}
}
/* Function to set the values of the structure */
void setdata()
{
int i;
for (i = 0; i < 3; i++)
{
printf ("\nEnter the name:");
scanf ("%s", cp[i].name);
fflush (stdin);
printf ("\nEnter the age:");
scanf ("%d", &cp[i].age);
fflush (stdin);
printf ("\nEnter the total number of test matches played:");
scanf ("%d", &cp[i].notest);
fflush (stdin);
printf ("\nEnter the avergage number of runs:\n");
scanf ("%f", &cp[i].avgrun);
fflush (stdin);
}
}
```

### (e) 有一个名为 employee 的结构体，用于保存员工代码、姓名和入职日期等信息。编写一个程序来创建结构体数组并向其中输入一些数据。然后要求用户输入当前日期。显示那些任期大于等于 3 年的员工姓名。

程序：

```c
/* To display the names of those employees whose tenure is greater than equal to 3 years */

#include <stdio.h>
#include <stdlib.h>

#define NOOFEMP 5
struct date
{
int day, month, year;
};
int check_date (struct date *dt);
int main()
{
struct employee
{
int code;
char emp_name [20];
struct date doj;
};
struct employee emp [NOOFEMP];
int i, chkdt;
struct date curr;
printf ("\nEnter current date:");
chkdt = check_date (&curr);
if (chkdt == 0)
{
printf ("\nImproper date entered");
exit (0);
}
printf ("\nEnter the info for %d employees ", NOOFEMP);
for (i = 0; i < NOOFEMP; i++)
{
fflush (stdin);
printf ("\nEmp %d \nCode ", i);
scanf ("%d", &emp[i].code);
printf ("\nName ");
scanf ("%s", emp[i].emp_name);
printf ("\nDate of Joining (dd-mm-yyyy) ");
chkdt = check_date (&emp[i].doj);
if (chkdt == 0)
{
printf ("\nImproper date entered");
exit (0);
}
}
/* print names of employees whose tenure is 3 years or more */
printf ("\nEmployees whose tenure is 3 years or more");
for (i = 0; i < NOOFEMP; i++)
{
if (curr.year > emp[i].doj.year + 3)
{
printf ("\n%s", emp[i].emp_name);
break;
}
else
{
if (curr.year == emp[i].doj.year + 3)
{
if (curr.month > emp[i].doj.month)
{
printf ("%s", emp[i].emp_name);
}
else
{
if ((curr.month == emp[i].doj.month) && (curr.day >= emp[i].doj.day))
printf ("%s", emp[i].emp_name);
}
}
}
}
return 0;
}
/* Function to check the date entered */
int check_date (struct date *dt)
{
printf ("\nEnter date (dd):");
scanf ("%d", &dt->day);
printf ("\nEnter month (mm):");
scanf ("%d", &dt->month);
printf ("\nEnter year (yyyy):");
scanf("%d", &dt->year);
if ((dt->day > 31 || dt->day < 0) ||
(dt->month > 12 || dt->month < 0) ||
(dt->year > 9999 || dt->year < 1000))
{
return (0);
}
else
return (1);
}
```

```c
void linkfloat()
{
float a = 0, *b;
b = &a;
a = *b;
}
```

### (f) 创建一个名为 library 的结构体，用于保存入馆号、图书标题、作者姓名、图书价格以及指示图书是否已借出的标志。编写一个菜单驱动程序来实现图书馆的工作。菜单选项应为：

- (1) 添加图书信息
- (2) 显示图书信息
- (3) 列出给定作者的所有图书
- (4) 列出指定图书的标题
- (5) 列出图书馆中的图书数量
- (6) 按入馆号顺序列出图书
- (7) 退出

程序：

```c
/* A menu driven program */

#include <stdio.h>

#include <string.h>

#include <stdlib.h>

void add_book();
void disp_book();
void disp_bookauth (int aut_ano);
void sortbyano();
int sort_function (const void *f, const void *ff);
void linkfloat();
struct library
{
char book_title [20];
char author_name [20];
int accno;
float price;
int flag;
};
int count;
struct library book [10];
int main()
{
int choice;
while (1)
{
printf ("\n1. Add book information");
printf ("\n2. Display book information");
printf ("\n3. List all books of given author");
printf ("\n4. List the title of specified book");
printf ("\n5. List the count of books in the library");
printf ("\n6. List the books in order of accession number");

printf ("\n7. Exit");

printf ("\nYour choice?");
scanf ("%d", &choice);
switch (choice)
{
case 1 :
/* add book information */
add_book();
break;
case 2 :
/* display book information */
disp_book();
break;
case 3 :
/* list all books of given author */
dispbookauth (0);
break;
case 4 :
/* list the title of specified book */
dispbookauth (1);
break;
case 5 :
/* list the count of books in the library */
printf ("\nTotal number of books = %d", count);
break;
case 6 :
/* list the books in the order of accession number */
sortbyano();
break;
case 7 :
exit (0);
}
}
return 0;
}

/* Function to add a new book */
void add_book()
{
if (count == 9)
{
printf ("\nNo more space");
return;
}
printf ("\nEnter the details of the book");
printf ("\nName of the book:");
scanf ("%s", book[count].book_title);
printf ("\nName of the author:");
scanf ("%s", book[count].author_name);
printf ("\nAccession number of the book:");
scanf ("%d", &book[count].accno);
printf ("\nPrice of the book:");
scanf("%f", &book[count].price);

printf("\nIssued / Not Issued (0/1) :");

scanf("%d", &book[count].flag);

if ((book[count].flag != 0) && (book[count].flag != 1))
{
    printf("\nImproper Status");

    return;
}

count++;
printf("\nBook details entered");
}

/* function to display books' info */
void disp_book()
{
    int i;
    printf("\nDetails of %d books in the library.", count);
    for (i = 0; i < count; i++)
    {
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession number: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book:");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
}

/* Function to display books' info for a given author */
void dispbookauth (int aut_ano)
{
char nm [20];
int accno;
int i = 0;
int dec = 0;
/* check if author name is given or accession no is given */
if (aut_ano == 0)
{
printf ("\nEnter the name of the author :");
scanf ("%s", nm);
printf ("\nDetails of books by author %s in library:", nm);
}
else
{
printf ("\nEnter the accession number of the book :");
scanf ("%d", &accno);
printf ("\nDetails of books with accession no %d", accno);
}
for (i = 0; i < count; i++)
{
if ((strcmp (nm, book[i].author_name) == 0) && (aut_ano == 0))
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
printf ("\nName of the book: %s", book[i].book_title);
printf ("\nName of author: %s", book[i].author_name);
printf ("\nAccession num of book: %d", book[i].accno);
printf ("\nPrice of the book: %f", book[i].price);
printf ("\nStatus of the book:");
book[i].flag == 0 ? printf ("Issued") : printf ("Available");
printf ("\n\n");
}
if (dec == 0)
printf ("\nNo such book");
}
/* Function to sot books by accession number */
void sortbyano()
{
qsort ((struct library *) book, count, sizeof (book[0]), sort_function);
printf("\nAfter sorting by accession number");
disp_book ();
}
int sort_function (const void *f, const void *ff)
{
return (((struct library *) f) -> accno - ((struct library *) ff) -> accno);
}
```

```c
void linkfloat()
{
float a = 0, *b;
b = &a;
a = *b;
}
```

### (g) 编写一个函数来比较两个给定的日期。存储日期时使用一个结构体，该结构体包含三个成员，分别是 day、month 和 year。如果日期相等，则该函数应返回 0，否则应返回 1。

程序：

```c
/* Create Date structure and compare the dates */
#include <stdio.h>
#include <stdlib.h>
struct date
{
int day, month, year;
};
int check_date (struct date *dt);
int main()
```



{
int chkdt;
struct date d1, d2;
/* input the dates to be compared */
printf("\nEnter the dates to be compared:");
chkdt = check_date (&d1);
if (chkdt == 0)
exit (0);
fflush (stdin);
chkdt = check_date (&d2);
if (chkdt == 0)
exit (0);
/*Compare the two structures*/
if ((d1.day == d2.day) && (d1.month == d2.month) && (d1.year == d2.year))
printf ("\nDates are Equal");
else
printf ("\nDates are Unequal");
return 0;
}
/* Function to check the date entered */
int check_date (struct date *dt)
{
printf ("\nEnter date (dd):");
scanf ("%d", &dt -> day);
printf ("\nEnter month (mm):");
scanf ("%d", &dt -> month);
printf ("\nEnter year (yyyy):");
scanf ("%d", &dt -> year);
if ((dt -> day > 31 || dt -> day < 0) ||
(dt -> month > 12 || dt -> month < 0) ||
(dt -> year > 9999 || dt -> year < 1000))
{
printf ("\nImproper date entered");
return (0);
}
else
return (1);
}

# 第十八章

## 控制台输入/输出

### [A] 以下程序的输出将是什么：

- (a) #include <stdio.h>

#include <ctype.h>

```c
int main()
{
char ch;
ch = getchar();
if (islower (ch))
putchar (toupper (ch));
else
putchar (tolower (ch));
return 0;
}
```

输入   输出：
a       A
Z       z

- (b) #include <stdio.h>

```c
int main()
{
int i = 2;
float f = 2.5367;
char str[] = "Life is like that";
printf("%4d\t%3.3f%s\n", i, f, str);
return 0;
}
```

输出：
2 2.537 Life is like that

- (c) #include <stdio.h>

```c
int main()
{
printf ("More often than \b\b not \rthe person who \b wins is the one who thinks he can!\n");
return 0;
}
```

输出：
the person who wins is the one who thinks he can!

- (d) #include <conio.h>

char p[] = "The sixth sick sheikh's sixth ship is sick";

```c
int main()
{
int i = 0;
while (p[i] != '\0')
{
putchar (p[i]);
i++;
}
return 0;
}
```

输出：

The sixth sick sheikh's sixth ship is sick

### [B] 指出以下程序中的错误（如果有）：

- (a) #include <stdio.h>

```c
int main()
{
int i;
char a[] = "Hello";
while (a != '\0')
{
printf ("%c", *a);
a++;
}
return 0;
}
```

错误。需要左值。后缀递增运算符不能用于数组名。

- (b) #include <stdio.h>

```c
int main()
{
    double dval;
    scanf( "%f", &dval);
    printf( "Double Value = %lf\n", dval);
    return 0;
}
```

无错误。但是 scanf() 中用于 double 的格式说明符应为 lf 而非 f 。

- (c) #include <stdio.h>

```c
int main()
{
    int ival;
    scanf( "%d\n", &n);
    printf( "Integer Value = %d\n", ival);
    return 0;
}
```

错误。未定义的符号 n 。

- (d) #include <stdio.h>

```c
int main()
{
    int dd, mm, yy;
    printf( "Enter day, month and year\n");
    scanf( "%d%*c%d%*c%d", &dd, &mm, &yy);
    printf( "The date is: %d - %d - %d\n", dd, mm, yy);
    return 0;
}
```

无错误。星号（*）充当抑制字符。在 scanf() 中给出 * 会跳过将下一个扫描值赋给指定地址。

- (e) #include <stdio.h>

```c
int main()
{
char text;

scanf ("%4d\t%2.2f\n%s", text);

printf ("%s\n", text);

return 0;
}
```

错误。text 必须是 char *。

- (f) #include <stdio.h>

```c
int main()
{

char buffer[50];

int no = 97;

double val = 2.34174;

char name[10] = "Shweta";

sprintf (buffer, "%%d %lf %s", no, val, name);

printf ("%s\n", buffer);

sscanf (buffer, "%4d %2.2lf %s", &no, &val, name);

printf ("%s\n", buffer);

printf ("%d %lf %s\n", no, val, name);

return 0;

}
```

无错误。

### [C] 回答以下问题：

- (a) 要将字符串 "We have got the guts, you get the glory!!" 接收到数组 char str[100] 中，应使用以下哪个函数？

- 1. scanf ("%s", str);
- 2. gets (str);
- 3. getche (str);
- 4. fgetchar (str);

答案：

- 1. gets()

- (b) 如果要通过键盘输入一个整数，应使用哪个函数？

- 1. scanf()
- 2. gets()
- 3. getche()
- 4. getchar()

答案：

- 1. scanf()

- (c) printf() 函数的格式字符串可以包含以下哪些内容：

- 1. 字符、格式说明和转义序列
- 2. 字符、整数和浮点数
- 3. 字符串、整数和转义序列
- 4. 反引号、百分号和反斜杠字符

答案：

- 1. 字符、转换说明和转义序列

- (d) printf() 函数中字段宽度说明符的目的是：

- 1. 控制程序清单的页边距
- 2. 指定数字的最大值
- 3. 控制打印数字所用字体的大小
- 4. 指定打印数字将使用多少列

答案：

- 1. 指定打印数字将使用多少列

- (e) 如果要正确对齐显示以下输出，应使用哪些格式说明符？

| 书名 | 作者 | 价格 |
|---|---|---|
| Discovery of India | Jawaharlal Nehru | 425.50 |
| My Experiments with Truth | Mahatma Gandhi | 375.50 |
| Sunny Days | Sunil Gavaskar | 95.50 |
| One More Over | Erapalli Prasanna | 85.00 |

程序：

```c
#include <stdio.h>

int main()
{
printf("%-30s%-20s%-10.2f\n","Discovery of India","Jawaharlal Nehru",425.50);
printf("%-30s%-20s%-10.2f\n","My Experiments with Truth","Mahatma Gandhi",375.50);
printf("%-30s%-20s%-10.2f\n","Sunny Days","Sunil Gavaskar",95.50);
printf("%-30s%-20s%-10.2f\n","One More Over","Erapalli Prasanna",85.00);
return 0;
}
```

# 第十九章

## 文件输入/输出

### [A] 回答以下问题：

- (a) FILE 结构在哪个文件中定义？

答案：

stdio.h

- (b) 如果文件包含行 "I am a boy\r\n"，则使用 fgets() 将此行读入数组 str[] 时，str[] 将包含什么？

答案：

I am a boy\r\n\0

- (c) 判断正误：

- 1. 高级文件 I/O 函数的缺点是程序员必须管理文件缓冲区。

答案：错误

- 1. 如果以读取方式打开文件，则文件必须存在。

答案：正确

- 1. 如果以写入方式打开的文件已存在，其内容将被覆盖。

答案：正确

- 1. 以追加模式打开文件时，文件必须存在。

答案：错误

- (d) 以读取方式打开文件时，执行以下哪些活动：

- 1. 磁盘上将搜索文件是否存在。
- 2. 文件将被载入内存。
- 3. 设置一个指针，指向文件中的第一个字符。
- 4. 以上全部。

答案：

- 1. 以上全部

- (e) 是否有必要以文本模式创建的文件在后续操作中始终以文本模式打开？

答案：

是

### [B] 尝试回答以下问题：

- (a) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序来读取这些记录并按姓名排序后显示。

程序：

```c
#include <stdio.h>
#include <string.h>
int main()
{
FILE *fp;
struct stud
{
char name[40];
int age;
};
struct stud s, stud[10], temp;
int n, j, k, ii;
fp = fopen ("STUDENT.DAT", "rb");
n = 0;
while (fread (&s, sizeof (s), 1, fp) == 1)
{
stud[n] = s;
n++;
}
for (j = 0; j < n - 1; j++)
{
for (k = j + 1; k < n; k++)
{
if (strcmp (stud[j].name, stud[k].name) > 0)
{
temp = stud[j];
stud[j] = stud[k];
stud[k] = temp;
}
}
}
}
fclose (fp);
for (j = 0; j < n; j++)
printf ("Name: %s age: %d\n", stud[j].name, stud[j].age);
return 0;
}
```

- (b) 编写一个程序，将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。

程序：

```c
/* Program to copy one text file to another and replace all lower case characters to upper case */

#include <stdio.h>

#include <stdlib.h>

#include <ctype.h> /* for prototypes of islower(),
toupper() */

int main()
{

FILE *fs, *ft;

char ch;

char source[67], target[67];

puts ("Enter source file name:");

gets (source);

puts ("Enter target file name.");

gets (target);

fs = fopen (source, "r");
```





```c
if (fs == NULL)
{
    puts ("Unable to open source file");
    exit (0);
}
ft = fopen (target, "w");
if (ft == NULL)
{
    fclose (fs);
    puts ("Unable to open target file");
    exit (0);
}
while ((ch = fgetc (fs)) != EOF)
{
    if (islower (ch))
        fputc (toupper (ch), ft);
    else
        fputc (ch, ft);
}
printf ("\nFile copied!!\n");
fclose (fs);
fclose (ft);
return 0;
}
```

- (c) 编写一个程序，从两个文件中交替合并行，并将结果写入新文件。如果一个文件的行数少于另一个文件，则较大文件的剩余行应简单地复制到目标文件中。

程序：

```c
/* Copy the contents of two files alternatively in a new text file */

#include <stdio.h>

#include <string.h>

int main()
{

FILE *fs1, *fs2, *ft;

char str1[80], str2[80];

char source1[67], source2[67], target[67];

char *ptrch, newl = '\n';

int flag = 0;

puts ("Enter source1 file name.");

gets (source1);

puts ("Enter source2 file name.");

gets (source2);

puts ("Enter target file name.");

gets (target);

fs1 = fopen (source1, "r");

if (fs1 == NULL)

{

puts ("Unable to open source1");

exit (0);

}

fs2 = fopen (source2, "r");

if (fs2 == NULL)
{

puts ("Unable to open source2");

fclose (fs2);

exit (0);

}

ft = fopen (target, "w+");

if (ft == NULL)
{

fclose (fs1);

fclose (fs2);

puts ("Unable to create target file");

exit (0);

}

/* read the source files and copy the strings alternately */
/* read till the eof of any one of the files is reached */

while (fgets (str1, 79, fs1) != NULL)

{

ptrch = strchr (str1, newl);

fputs (str1, ft);

if (ptrch)

fputs ("\n", ft);

if (fgets (str2, 79, fs2) != NULL)

{

fputs (str2, ft);

ptrch = strchr (str2, newl);

flag = 1;

if (!ptrch)

fputs ("\n", ft);

}

else

fputs ("\n", ft);

}

}

/* copy the contents of the file whose eof is not reached */

if (flag == 1)

{

while (fgets (str2, 79, fs2) != NULL)

{

ptrch = strchr (str2, newl);

fputs (str2, ft);

if (ptrch)

fputs ("\n", ft);

}

}

printf ("\nCopying files completed!!\n");

fclose (fs1);

fclose (fs2);

fclose (ft);

return 0;

}
```

- (d) 编写一个程序，使用以下方法加密/解密文件：

  - (1) 偏移密码：在偏移密码中，源文件中的每个字符都与一个固定值进行偏移，然后写入目标文件。

  例如，如果从源文件读取的字符是 'A'，则通过将 'A' 偏移一个固定值（例如 128）将其转换为新字符，然后将新字符写入目标文件。

  程序：

```c
/* Encrypt / Decrypt a file using offset cipher */

#include <stdio.h>

FILE *fs, *ft;

void code();
void decode();

int main (int argc, char *argv[])
{
if (argc != 4)
{
puts ("Improper usage. Correct usage is:\n");
puts ("CH11GF1 <C/D>\n");
exit (1);
}

fs = fopen (argv[1], "r");
if (fs == NULL)
{
printf ("Cannot open source file\n");
puts (argv[1]);
exit (2);
}

ft = fopen (argv[2], "w");
if (ft == NULL)
{

puts ("Cannot open target file\n");

puts (argv[2]);

fclose (fs);

exit (3);
}

if (*argv[3] == 'c' || *argv[3] == 'C')
code();
else
decode();
fclose (fs);
fclose (ft);
printf ("Mission Accomplished\n");
return 0;
}
void code()
{
int ch;
while ((ch = getc (fs)) != EOF)
{
ch = ch + 128; /* encrypt */
putc (ch, ft);
}
}
void decode()
{
int ch;
while ((ch = getc (fs)) != EOF)
{
ch = ch - 128; /* decrypt */
putc (ch, ft);
}
}
```

  - (2) 替换密码：在此方法中，从源文件读取的每个字符都被一个相应的预定义字符替换，并将该字符写入目标文件。

  例如，如果从源文件读取字符 'A'，并且我们决定每个 'A' 都替换为 '!'，那么每个 'A' 都将被 '!' 替换写入目标文件。同样，每个 'B' 都将被替换为 '5'，以此类推。

  程序：

```c
/* Encrypt / Decrypt a file using substitution cipher */
/* Type the strings in arr1 and arr2 very meticulously */

#include <stdio.h>

#include <stdlib.h>

FILE *fs,*ft;
void code();
void decode();
int main (int argc, char *argv[])
{
if (argc != 4)
{
puts ("Improper usage. Correct usage is:\n");
puts ("CH19Bd2 C/D\n");
exit (1);
}

fs = fopen (argv[1], "r");
if (fs == NULL)
{
puts ("Cannot open source file\n");
exit (2);
}
ft = fopen (argv[2], "w");
if (ft == NULL)
{
puts ("Cannot open target file\n");
fclose (fs);
exit (3);
}
if (*argv[3] == 'c' || *argv[3] == 'C')
code();
else
{
if (*argv[3] == 'd' || *argv[3] == 'D')
decode();
else
{
fclose (fs);
fclose (ft);
puts ("Improper usage\n");
exit (4);
}
}

fclose (fs);
fclose (ft);
return 0;
}
void code()
{
char ch;
int i = 0;
char arr1[97] = "OP{}asdfghjkl';ASDFGHJKL:zxcvbnm,./ ZXCVBNM<>?1234567890-=!@#$%^&*()_+|qwertyuiop[] QWERTYU";
char arr2[97] = "1234567890-=!@#$%^&*()_+|qwertyuiop[]QWERTYUIOP{}asdfghjkl';ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?";
arr2[93] = '\\';
arr1[93] = '\\';
arr2[94] = '"';
arr1[94] = '"';
arr2[95] = '\n';
arr1[95] = '\n';
arr1[96] = '\t';
arr2[96] = '\t';
while ((ch = getc (fs)) != EOF)
{
for (i = 0; i <= 96; i++)
{
if (ch == arr1[i])
break;
}
putc (arr2[i], ft);
}
}
void decode()
{
char ch;
int i = 0;
char arr1[97] = "1234567890-=!@#$%^&*()_+|qwertyuiop[]QWERTYUIOP{}asdfghjkl';ASDFGHJKL:zxcvbnm,./ZXCVBNM<>?";
char arr2[97] = "OP{}asdfghjkl';ASDFGHJKL:zxcvbnm,./ ZXCVBNM<>?1234567890-=!@#$%^&*()_+|qwertyuiop[] QWERTYU";
arr1[93] = '\\';
arr2[94] = '"';
arr1[94] = '"';
arr2[95] = '\n';
arr1[95] = '\n';
arr1[96] = '\t';
arr2[96] = '\t';
while ((ch = getc (fs)) != EOF)
{
for (i = 0; i <= 96; i++)
{
if (ch == arr2[i])
break;
}
putc (arr1[i], ft);
}
}
```

- (e) 在文件 'CUSTOMER.DAT' 中有 10 条记录，结构如下：

```c
struct customer
{
int accno;
char name[30];
float balance;
};
```

在另一个文件 'TRANSACTIONS.DAT' 中有若干条记录，结构如下：

```c
struct trans
{
int accno;
char trans_type;
float amount;
};
```

元素 trans_type 包含 D/W，表示存款或取款金额。编写一个程序来更新 'CUSTOMER.DAT' 文件，即如果 trans_type 是 'D'，则通过将 amount 加到 balance 上来更新 'CUSTOMER.DAT' 中相应 accno 的余额。同样，如果 trans_type 是 'W'，则从余额中减去 amount。但是，在减去 amount 时，要确保金额不会透支，即账户中至少应保留 100 卢比。

程序：

```c
/* To copy a field from a data file to another data file */

#include <stdio.h>

#include <stdlib.h>

struct customer

{

int accno;

char name[30];

float balance;

};

struct trans

{

int accno;

char trans_type;

float amount;

};

int main()
{

struct customer s;

struct trans ss;

FILE *fs, *ft;

int slen = sizeof( struct customer);

fs = fopen( "TRANSACTIONS.DAT", "rb");

if (fs == NULL)

{

puts( "Cannot open file: TRANSACTIONS.DAT\n");

exit( 1);

}

ft = fopen( "CUSTOMER.DAT", "rb+");

if (ft == NULL)

{

puts ("Cannot open file: CUSTOMER.DAT\n");

fclose (fs);

exit (2);

}

while (fread (&ss, sizeof (ss), 1, fs) == 1)

{

fseek (ft, 0, SEEK_SET);

while (fread (&s, slen, 1, ft) == 1)

{

if (s.accno == ss.accno)

{

if (ss.trans_type == 'D')

s.balance += ss.amount;

else

{

if ((ss.trans_type == 'W') && (s.balance - ss.amount > 100))

s.balance -= ss.amount;

else

s.balance = 100;

}

fseek (ft, -slen, SEEK_CUR);

fwrite (&s, slen, 1, ft);

break;

}

}

}

}

fclose (fs);

fclose (ft);

return 0;

}
```

- (f) 一个文件中存在 10 条记录，结构如下：

```c
struct date
{
int d, m, y;
};

struct employee
{
int empcode[6];
char empname[20];
struct date join_date;
float salary;
};
```

编写一个程序来读取这些记录，按 join_date 升序排列，并将它们写入目标文件。

程序：

```c
/* To arrange records in a file in ascending order of joining date */

#include <stdio.h>

#include <stdlib.h>

struct date
{
int d, m, y;
```




};
int isgreater (struct date, struct date);
int main()
{
struct employee
{
int empcode[6];
char empname[20];
struct date join_date;
float salary;
};
struct employee emp[100], s, temp;
int j, k;
FILE *fs, *ft;
int n;
fs = fopen ("EMP.DAT", "rb");
if (fs == NULL)
{
puts ("Cannot open file: EMP.DAT\n");
exit (1);
}
ft = fopen ("ASCEMP.DAT", "wb");
if (ft == NULL)
{
puts ("Cannot open file: ASCEMP.DAT\n");
fclose (fs);
exit (2);
}
n = 0;
while (fread (&s, sizeof(s), 1, fs) == 1)
{
emp[n] = s;
n++;
}
for (j = 0; j < n - 1; j++)
{
for (k = j + 1; k < n; k++)
{
if (isgreater (emp[j].join_date, emp[k].join_date))
{
temp = emp[j];
emp[j] = emp[k];
emp[k] = temp;
}
}
}
for (j = 0; j < n; j++)
fwrite (&emp[j], sizeof (s), 1, ft);
fclose (fs);
fclose (ft);
printf ("Records arranged in ascending order\n");
return 0;
}

int isgreater (struct date d1, struct date d2)
{
if (d1.y > d2.y)
return (1);
else
{
if (d1.y == d2.y)
{
if (d1.m > d2.m)
return (1);
else
{
if ((d1.m == d2.m) && (d1.d >= d2.d))
return (1);
}
}
}
return 0;
}

- (g) 一家医院保存着一个献血者文件，其中每条记录的格式如下：

| 字段 | 列 |
|-------|---------|
| 姓名 | 20 |
| 地址 | 40 |
| 年龄 | 2 |
| 血型 | 1（血型 1、2、3 或 4） |

编写一个程序，读取该文件并打印所有年龄低于 25 岁且血型为 2 的献血者名单。

程序：

```c
/* To Read file in binary mode and display its contents */
#include <stdio.h>
int main()
{
struct donors
{
char name[21];
char address[41];
int age;
char bloodtype;
};
struct donors hospital;
FILE *fp;
fp = fopen ("hospital.dat", "rb");
if (fp == NULL)
{
puts ("Cannot open file\n");
exit (1);
}
while (fread (&hospital, sizeof (hospital), 1, fp) == 1)
{
if (hospital.age < 25 && hospital.bloodtype == '2')
printf ("%s %s %d %c\n", hospital.name, hospital.address, hospital.age, hospital.bloodtype);
}
fclose (fp);
return 0;
}
```

要运行此程序，必须有一个名为“Hospital.dat”的文件。如果没有此类文件，可以使用以下代码创建包含 5 条记录的文件。

```c
#include <stdio.h>

#include <stdlib.h>

int main()
{
struct donors
{
char name[21];
char address[41];
int age;
char bloodtype;
};
struct donors hospital;
int i;
FILE *fp;
fp = fopen ("hospital.dat", "wb");
if (fp == NULL)
{
puts ("Cannot open file\n");
exit (1);
}
for (i = 0; i < 5; i++)
{
printf("\nName:");
scanf("%s", hospital.name);
fflush (stdin);
printf("\nAddress:");
scanf("%s", hospital.address);
fflush (stdin);
printf("\nAge:");
scanf ("%d", &hospital.age);
fflush (stdin);
printf("\nType:");
scanf ("%c", &hospital.bloodtype);
fflush (stdin);
fwrite (&hospital, sizeof (hospital), 1, fp);
}
fcloseall ();
return 0;
}
```

- (h) 给定一个班级学生姓名列表，编写一个程序将姓名存储在磁盘文件中。提供显示列表中第 n 个姓名的功能，其中 n 从键盘读取。

程序：

```c
/* Create a file on disk, retrieve data as required */
#include <stdio.h>
int main()
{
FILE *fp;
char name[21], ch, another = 'y';
int num, n;
fp = fopen ("student.dat", "w+");
if (fp == NULL)
{
puts ("Unable to create file\n");
exit (1);
}
/* Loop for data entry */
while (another == 'y' || another == 'Y')
{
puts ("\nEnter the name of student:");
gets (name);
fputs (name, fp); /* write data to file */
fputs ("\n", fp); /* add newline character at the end of record */
puts ("Do you want to add more names y/n"); fflush (stdin);
another = getch();
}
fseek (fp, 0L, SEEK_SET); /* File pointer reset to start of file */
puts ("\nEnter any number from the list");
scanf ("%d", &num);
n = num;
while (fgets (name, 21, fp) != NULL)
{
num--; /* count downwards to reach the required record */
if (num == 0)
printf("\nName of student no. %d is :%s\n", n, name);
}

if (num > 0)
puts ("No such number exists in the list\n");
fseek (fp, 0L, SEEK_SET); /* reset file pointer */
puts ("\nList of students whose name starts with S");
while (fgets (name, 21, fp) != NULL)
{
if (name[0] == 's' || name[0] == 'S')
printf ("%s", name);
}
fclose (fp);
return 0;
}
```

- (i) 假设主文件包含两个字段：学号和学生姓名。学年末，有一组学生加入班级，另一组学生离开。事务文件包含学号以及添加或删除学生的相应代码。

编写一个程序，创建另一个包含更新后的姓名和学号列表的文件。假设主文件和事务文件均按学号升序排列。更新后的文件也应按学号升序排列。

程序：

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
int msz = sizeof (struct master);
mf = fopen ("master.dat", "r");
if (mf == NULL)
{
puts ("Unable to open master file\n");
exit (1);
}
tf = fopen ("transact.dat", "r");
if (tf == NULL)
{
puts ("Unable to open transaction file\n");
fclose (mf);
exit (2);
}
uf = fopen("updated.dat", "w+");
if (uf == NULL)
{
puts ("Unable to create updated file\n");
fclose (mf);
fclose (tf);
exit (3);
}
while (fread (&add_del, sizeof (struct transaction), 1, tf) == 1)
{
fread (&student, msz, 1, mf);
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
fwrite (&student, msz, 1, uf);
fread (&student, msz, 1, mf);
}
}
}
continue;
}

/* write all records from master file to updated file where roll no of master file < roll no of transaction file */

while (student.rollno < add_del.rollup)
{
fwrite (&student, msz, 1, uf);
fread (&student, msz, 1, mf);
}

/* copy record from transaction file to updated file where code != d (new student has to be added) */

newstudent.rollno = add_del.rollup;
strcpy (newstudent.name, add_del.name1);
fwrite (&newstudent, msz, 1, uf);
fseek (mf, -msz, SEEK_CUR);
} /* end of while loop */

/* write rest of the records from master file to updated file for which there is no matching record in transaction file */

while (fread (&student, msz, 1, mf) == 1)
fwrite (&student, msz, 1, uf);
fclose (mf);
fclose (tf);
fclose (uf);
printf ("Updated file saved\n");
return 0;
}
```

可以使用以下代码创建“master.dat”和“transact.dat”文件。请确保目录设置正确。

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
char name1[20];
};
struct master student, newstudent;
struct transaction add_del;
int i, msz = sizeof(struct master);
mf = fopen("master.dat", "w");
if (mf == NULL)
{
puts ("Unable to open master file\n");
exit(1);
}
for (i = 0; i <= 2; i++)
{
    printf ("\nRollno.");
    scanf ("%d", &student.rollno);
    fflush (stdin);
    printf ("\nName:");
    scanf ("%s", student.name);
    fflush (stdin);
    fwrite (&student, sizeof (student), 1, mf);
}
fcloseall();
tf = fopen ("transact.dat", "w");
if (tf == NULL)
{
    puts ("Unable to open master file\n");
    exit (2);
}
for (i = 0; i <= 1; i++)
{
    printf ("\nCode:");
    scanf ("%c", &add_del.code);
    fflush (stdin);
    printf ("\nRollno.");
    scanf ("%d", &add_del.rollup);
    fflush (stdin);
    printf ("\nName:");
    scanf("%s", add_del.name1);
    fflush (stdin);
    fwrite (&add_del, sizeof (add_del), 1, tf);
}
fcloseall();
return 0;
}
```

- (j) 给定一个文本文件，编写一个程序创建另一个文本文件，删除单词 "a"、"the"、"an"，并将每个单词替换为一个空格。

程序：

```c
/* Create a new text file after replacing "a", "an" & "the" with a blank space from a given text file */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
FILE *ft;
int charcount;
void newstr (char *, char *);
int main()
{
FILE *fs;
char str[80], source[67], target[67];
char *apstr[] = {"a", "the", "an"};
int i;
puts ("Enter source file name:");
gets (source);
```





```c
puts ("Enter target file name.");

gets (target);

fs = fopen (source, "r"); /* read only mode for source file */

if (fs == NULL)
{
puts ("Unable to open source file\n");

exit (1);
}

ft = fopen (target, "w+");

if (ft == NULL)
{
fclose (fs);

puts ("Unable to create target file\n");

exit (2);
}

while (fgets (str, 79, fs) != NULL)
{
newstr (str, apstr[0]);

for (i = 1; i <= 2; i++)
{
fseek (ft, -charcount, SEEK_CUR);

fgets (str, charcount, ft);

fseek (ft, -charcount, SEEK_CUR);

newstr (str, apstr[i]);
}
}
fclose (fs);

fclose (ft);

return 0;
}
```

```c
void newstr (char *p, char *t)
{
int len = strlen (t);
charcount = 0;
while (*p)
{
if ((!strncmp (p, t, len) && ((p - 1) == ' ' && ((p + len) == ' ' || *(p + len) == '\n')) || (!strncmp (p, t, len) &&
(charcount == 0) &&
(*(p + len) == ' ' || *(p + len) == '\n')))
{
fputc (',', ft);
p = p + strlen (t) - 1;
}
else
fputc (*p, ft);
p++;
charcount++;
}
charcount++;
}
```

# 第二十章
## 输入/输出的更多问题

### [A] 回答以下问题：

#### (a) 你将如何使用以下程序
- 将一个文件的内容复制到另一个文件中。
- 创建一个新文件并向其中添加一些文本。
- 显示现有文件的内容。

```c
#include <stdio.h>
int main()
{
char ch, str[10];
while ((ch = getc (stdin)) != -1)
putc (ch, stdout);
return 0;
}
```

答案：

假设上述程序存储在名为 'Sample.c' 的文件中，编译后将生成一个名为 'Sample.exe' 的文件。

要将一个文件的内容复制到另一个文件中：

```
C:>Sample.exe < trial.txt > newtrial.txt
```

要创建一个新文件并向其中添加一些文本：

```
C:>Sample.exe > trial.txt
```

要显示现有文件的内容：

```
C:>Sample.exe < trial.txt
```

#### (b) 判断正误：

- (1) 即使在定义 main() 函数时不带参数，也可以在命令行中发送参数。

答案：错误

- (2) 使用标准文件指针时，无需使用 fopen() 打开文件。

答案：正确

- (3) argv 数组的第 0 个元素始终是可执行文件的名称。

答案：错误

#### (c) 编写一个使用命令行参数的程序，在文件中查找一个单词并将其替换为指定的单词。程序的用法如下所示。

C> change

程序：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
FILE *fs, *ft;

int newstr (char *, char *, char *);
int main (int argc, char *argv[])
{
char str[80];
int newstr (char *s, char *t, char *n);
if (argc != 4)
{
puts ("Improper number of arguments\n");
exit (1);
}

fs = fopen (argv[3], "r");
printf ("%s \n %s \n %s \n %s", argv[0], argv[1], argv[2], argv[3]);
if (fs == NULL)
{
puts ("Unable to open source file\n");
exit(2);
}
ft = fopen ("temp.txt", "w");
if (ft == NULL)
{
puts ("Unable to open target file\n");
fclose (fs);
exit (3);
}
while (fgets (str, 79, fs) != NULL) newstr (str, argv[1], argv[2]);
fclose (fs);
fclose (ft);
remove (argv[3]);
rename ("temp.txt", argv[3]);
return 0;
}

int newstr (char *line, char *search, char *replace)
{
char *p;
int offset;
char pre[80], post[80], final[80];
p = strstr (line, search);
if (p == NULL)
return;
offset = p - line;
strncpy (pre, line, offset);
pre[offset] = '\0';
strcpy (post, p + strlen (search));
strcpy (final, pre);
strcat (final, replace);
strcat (final, post);
fputs (final, ft);
}
```

#### (d) 编写一个可在命令提示符下用作计算实用程序的程序。程序的用法如下所示。

C> calc

其中，n 和 m 是两个整数操作数。switch 可以是算术运算符或比较运算符中的任意一个。如果提供算术运算符，则输出应为运算结果。如果提供比较运算符，则输出应为 True 或 False。

程序：

```c
/* To perform the given arithmetic operation on the two integers */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main (int argc, char *argv[])
{
int i, first, second, result;
/* arithmetic and logical operators */
char *str[] = {"+", "-", "*", "/", "%", "<", ">", "<=", ">=", "==", "!="};
/* check if proper no of arguments are passed */
if (argc != 4)
{
puts ("Improper number of arguments\n");
exit (1);
}
/* check if the entered operator is valid */
for (i = 0; i <= 10; i++)
{
if (strcmp (argv[1], str[i]) == 0)
break;
}
if (i == 11)
{
printf ("\nNot a valid operator\n");
exit (2);
}
first = atoi (argv[2]);
second = atoi (argv[3]);
printf ("\nResult of the operation is:\n");
switch (i)
{
case 0 :
result = first + second;
printf ("%d\n", result);
break;
case 1 :
result = first - second;
printf ("%d\n", result);
break;
case 2 :
result = first * second;
printf ("%d\n", result);
break;
case 3 :
result = first / second;
printf ("%d\n", result);
break;
case 4 :
result = first % second;
printf ("%d\n", result);
break;
case 5 :
result = first < second;
result == 0 ? printf ("False\n") : printf ("True\n");
break;
case 6 :
result = first > second;
result == 0 ? printf ("False\n") : printf ("True\n");
break;
case 7 :
result = first <= second;
result == 0 ? printf ("False\n") : printf ("True\n");
break;
case 8 :
result = first >= second;
result == 0 ? printf("False\n") : printf("True\n");
break;
case 9 :
result = first == second;
result == 0 ? printf("False\n") : printf("True\n");
break;
case 10 :
result = first != second;
result == 0 ? printf("False\n") : printf("True\n");
break;
}
return 0;
}
```

# 第二十一章
## 位运算

### [A] 回答以下问题：

#### (a) 在校际比赛中，不同学院之间会进行板球、篮球、足球、曲棍球、草地网球、乒乓球、台球和国际象棋等多种体育项目。特定学院获胜的项目信息存储在名为 game 的整数变量的位 0、1、2、3、4、5、6、7 和 8 中。获胜项目达到 5 个或更多的学院将获得“全能冠军”奖杯。如果通过键盘输入一个表示上述位模式的数字，请编写一个程序，判断该学院是否获得了“全能冠军”奖杯，并列出该学院获胜的项目名称。

程序：

```c
/* Determine the games won */
#include <stdio.h>
int main()
{
int game;
int cnt, count = 0;
printf ("\nEnter any number:");
scanf ("%d", &game);
/* count the no of games won */
for (cnt = 1; cnt <= 256; cnt *= 2)
{
if ((game & cnt) == cnt) /* bits 0 to 7 */
count++;
}
printf ("Matches won by the college are: %d\n", count);
if (count >= 5)
{
printf ("College won Champion of Champions trophy\n");
printf ("The games won by the college are:\n");
if ((game & 1) == 1) /* bit 0 */
printf ("Cricket\n");
if ((game & 2) == 2) /* bit 1 */
printf ("Basketball\n");
if ((game & 4) == 4) /* bit 2 */
printf ("Football\n");
if ((game & 8) == 8) /* bit 3 */
printf ("Hockey\n");
if ((game & 16) == 16) /* bit 4 */
printf ("Lawn tennis\n");
if ((game & 32) == 32) /* bit 5 */
printf("Table tennis\n");
if ((game & 64) == 64) /* bit 6 */
printf("Carom\n");
if ((game & 128) == 128) /* bit 7 */
printf("Chess\n");
}
return 0;
}
```

#### (b) 动物可能是犬科动物（狗、狼、狐狸等）、猫科动物（猫、猞猁、美洲豹等）、鲸目动物（鲸鱼、独角鲸等）或有袋动物（考拉、袋熊等）。特定动物是否为犬科、猫科、鲸目或有袋动物的信息，分别存储在名为 type 的整数变量的位 0、1、2 和 3 中。变量 type 的位 4 存储了该动物是食肉动物还是食草动物的信息。

对于以下动物，请完成程序以判断该动物是食草动物还是食肉动物。同时判断该动物是犬科、猫科、鲸目还是有袋动物。

```c
struct animal
{
char name[30];
int type;
};
```

```c
struct animal a = {"OCELOT", 18};
```

程序：

```c
/* Determine the type of animal */
#include <stdio.h>

int main()
{
struct animal
```



```c
{
char name[30];
int type;
};
static struct animal a = {"OCELOT", 18};
int ani;
printf("\nAnimal is:");
ani = a.type;
if ((ani & 1) == 1) /* bit 0 */
printf("Canine\n");
if ((ani & 2) == 2) /* bit 1 */
printf("Feline\n");
if ((ani & 4) == 4) /* bit 2 */
printf("Catacean\n");
if ((ani & 8) == 8) /* bit 3 */
printf("Marsupial\n");
printf("Animal is also a");
if ((ani & 16) == 16) /* bit 4 */
printf("Carnivore\n");
else
printf("Herbivore\n");
return 0;
}
```

#### (c) 为了节省磁盘空间，学生信息存储在一个整型变量中。如果第 0 位为 1，则表示一年级学生，第 1 到 3 位分别存储二年级、三年级和四年级学生。第 4 到 7 位存储专业：机械、化学、电子和计算机科学。其余位存储房间号。4 名学生的此类数据存储在以下数组中：

```c
int data[] = {273, 548, 786, 1096};
```

编写一个程序，使用这些数据并显示学生的信息。

程序：

```c
/* Determine the year, branch and room number */

#include <stdio.h>

#define _BV(x) (1 << x)

int main()
{
    int i, num, roomnum;
    unsigned short int data[] = {273, 548, 786, 1096};
    for (i = 0; i < 4; i++)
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

#### (d) 以下程序的输出将是什么：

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

### [B] 回答以下问题：

- (a) 以下二进制数的十六进制等价数是：
  - 01011010
  - 11000011
  - 1010101001110101
  - 1111000001011010

  答案：
  - 5A
  - C3
  - AA75
  - F05A

- (b) 使用位运算复合赋值运算符重写以下表达式：
  - a = a | 3
  - a = a & 0x48
  - b = b ^ 0x22
  - c = c << 2

  答案：
  - a |= 3;
  - a &= 0x48;
  - b ^= 0x22;
  - c <<= 2;

- (c) 考虑一个无符号整数，其中最右侧位编号为 0。编写一个函数 checkbits (x, p, n)，如果从位置 "p" 开始的所有 "n" 位都置为 1，则返回 true。例如，如果数字 x 中的位 4、3 和 2 都是 1，则 checkbits (x, 4, 3) 将返回 true。

  程序：

  ```c
  #include <stdio.h>

  #define _BV(x) (1 << x)

  void showbits (unsigned int);
  int checkbits (unsigned int, int, int);
  int main()
  {
      unsigned int x = 0xF0FF;
      int n, p;
      int flag;
      printf("Value of x =");
      showbits (x);
      printf ("\n");
      printf ("Enter position and number of bits:\n");
      scanf ("%d %d", &p, &n);
      flag = checkbits (x, p, n);
      if (flag == 1)
          printf ("%d bits from pos %d are turned on\n", n, p);
      else
          printf ("%d bits from pos %d are not turned on\n", n, p);
      return 0;
  }
  void showbits (unsigned int n)
  {
      int i;
      unsigned int j, k, andmask;
      for (i = 15; i >= 0; i--)
      {
          j = i;
          k = n & _BV(j);
          k == 0 ? printf("0") : printf("1");
      }
  }

  int checkbits (unsigned int x, int p, int n)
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

- (d) 编写一个程序，将一个 8 位数字扫描到变量中，并检查其第 3、第 6 和第 7 位是否置位。

  程序：

  ```c
  /* Program to check if 3rd, 6th and 7th bit of a number is on */

  #include <stdio.h>
  #define _BV(x) (1 << x)
  void showbits (unsigned char);
  int main()
  {
      unsigned char a;
      unsigned int num;
      printf ("\nEnter a number:");
      scanf ("%hu", &num);
      num = num & 0x00FF;
      a = num;
      showbits (num);
      printf ("\n");
      if ((a & _BV(3)) == _BV(3))
          printf ("Its third bit is on\n");
      else
          printf ("Its third bit is off\n");
      if ((a & _BV(6)) == _BV(6))
          printf ("Its sixth bit is on\n");
      else
          printf ("Its sixth bit is off\n");
      if ((a & _BV(7)) == _BV(7))
          printf ("Its seventh bit is on\n");
      else
          printf ("Its seventh bit is off\n");
      return 0;
  }
  void showbits (unsigned char n)
  {
      int i;
      unsigned char k, andmask;
      for (i = 7; i >= 0; i--)
      {
          andmask = 1 << i;
          k = n & andmask;
          k == 0 ? printf ("0") : printf ("1");
      }
  }
  ```

- (e) 编写一个程序，接收一个无符号 16 位整数，然后使用位运算交换其两个字节的内容。

  程序：

  ```c
  /* Program to exchange the contents of numbers two bytes */
  #include <stdio.h>
  void showbits (unsigned int);
  int main()
  {
      unsigned short int num, leftbyte, rightbyte, newnum;
      printf ("Enter a number");
      scanf ("%hu", &num);
      showbits (num);
      printf ("\n");
      leftbyte = (num & 0xFF00) >> 8;
      rightbyte = num & 0x00FF;
      newnum = (rightbyte << 8) | leftbyte;
      printf ("New number after exchanging bytes");
      showbits (newnum);
      printf ("\n");
      return 0;
  }

  void showbits (unsigned int n)
  {
      int i;
      unsigned int j, k, andmask;
      for (i = 15; i >= 0; i--)
      {
          j = i;
          andmask = 1 << j;
          k = n & andmask;
          k == 0 ? printf ("0") : printf ("1");
      }
  }
  ```

- (f) 编写一个程序，将一个 8 位数字接收到变量中，然后交换其高 4 位与低 4 位。

  程序：

  ```c
  /* Program to exchange the contents of numbers two bytes */

  #include <stdio.h>

  void showbits (unsigned int);

  int main()
  {
      unsigned short int num;
      unsigned char a, leftnibble, rightnibble, newnum;

      printf ("Enter a number.");
      scanf ("%hu", &num);
      a = num & 0x00FF;
      showbits (num);
      printf ("\n");
      leftnibble = (a & 0xF0) >> 4;
      rightnibble = a & 0x0F;
      newnum = (rightnibble << 4) | leftnibble;
      printf ("New number after exchanging nibbles:");
      showbits (newnum);
      printf ("\n");
      return 0;
  }

  void showbits (unsigned char n)
  {
      int i;
      unsigned char j, k, andmask;
      for (i = 7; i >= 0; i--)
      {
          j = i;
          andmask = 1 << j;
          k = n & andmask;
          k == 0 ? printf ("0") : printf ("1");
      }
  }
  ```

- (g) 编写一个程序，将一个 8 位数字接收到变量中，然后将其奇数位设置为 1。

  程序：

  ```c
  #include <stdio.h>

  #define _BV(x) (1 << x)

  void showbits (unsigned char n);

  int main()
  {
      unsigned char a, b, c;
      unsigned int num;
      printf ("Enter a number\n");
      scanf ("%hu", &num);
      num = num & 0x00FF; a = num;
      b = _BV(1) | _BV(3) | _BV(5) | _BV(7);
      a = a | b;
      showbits (a);
      printf ("\n");
  }

  void showbits (unsigned char n)
  {
      int i;
      unsigned char j, k, andmask;
      for (i = 7; i >= 0; i--)
      {
          j = i;
          andmask = 1 << j;
          k = n & andmask;
          k == 0 ? printf ("0") : printf ("1");
      }
  }
  ```

- (h) 编写一个程序，将一个 8 位数字接收到变量中，然后检查其第 3 位和第 5 位是否置位。如果发现这些位置位，则将其清零。

  程序：

  ```c
  #include <stdio.h>

  #define _BV(x) (1 << x)

  void showbits (unsigned char n);

  int main()
  {
      unsigned char a, mask;
      short unsigned int num;
      printf ("Enter a number\n");
      scanf ("%hu", &num);
      num = num & 0x00FF;
      a = num;
      printf ("a =");
      showbits (a);
      printf ("\n");
      mask = _BV(3);
      if ((a & mask) == mask)
      {
          printf ("3rd bit is on... will put it off\n");
          a = a & ~mask;
          printf ("a =");
          showbits (a);
          printf ("\n");
      }
      else
          printf("3rd bit is off\n");
      mask = _BV(5);
      if ((a & mask) == mask)
      {
          printf("5th bit is on... will put it off\n");
          a = a & ~mask;
          printf("a =");
          showbits (a);
          printf ("\n");
      }
      else
          printf("5th bit is off\n");
  }

  void showbits (unsigned char n)
  {
      int i;
      unsigned char j, k, andmask;
      for (i = 7; i >= 0; i--)
      {
          j = i;
          andmask = 1 << j;
          k = n & andmask;
          k == 0 ? printf ("0") : printf ("1");
      }
  }
  ```





}

(i) 编写一个程序，将一个 8 位数字接收到变量中，然后检查其第 3 位和第 5 位是否为 0。如果发现这些位为 0，则将它们置 1。

程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits (unsigned char n);
int main()
{
unsigned char a, mask;
short unsigned int num;
printf ("Enter a number\n");
scanf ("%hu", &num);
num = num & 0x00FF;
a = num;
printf ("a =");
showbits (a);
printf ("\n");
mask = _BV(3);
if ((a & mask) == mask)
printf ("3rd bit is on\n");
else
{
printf ("3rd bit is off... will put it on\n");
a = a | mask;
printf("a=");
showbits(a);
printf("\n");
}
mask = _BV(5);
if ((a & mask) == mask)
printf("5th bit is on\n");
else
{
printf("5th bit is off.... will put it on\n");
a = a | mask;
printf("a=");
showbits(a);
printf("\n");
}
}

void showbits (unsigned char n)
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

(j) 使用本章中的 BV 宏重写 showbits() 函数。

程序：

```c
#define _BV(x) (1 << x)

void showbits (unsigned char n)
{
int i;
unsigned char j, k;
for (i = 7; i >= 0; i--)
{
j = i;
k = n & _BV(j);
k == 0 ? printf ("0") : printf ("1");
}
}
```

# 第二十二章

### 杂项特性

[A] 以下程序的输出将是什么：

```c
(a) #include <stdio.h>

int main()
{
enum status {pass, fail, atkt};
enum status stud1, stud2, stud3;
stud1 = pass;
stud2 = fail;
stud3 = atkt;
printf("%d %d %d\n", stud1, stud2, stud3);
return 0;
}
Output:
0 1 2
```

```c
(b) #include <stdio.h>
int main()
{
printf ("%f\n", (float) ((int) 3.5 / 2));
printf ("%d\n", (int) (((float) 3 / 2) * 3));
return 0;
}
Output:
1.000000
4
```

[B] 指出以下程序中的错误（如有）：

```c
(a) #include <stdio.h>
int main()
{
typedef struct patient
{
char name[20];
int age;
int systolic_bp;
int diastolic_bp;
} ptt;
ptt p1 = {"anil", 23, 110, 220};
printf ("%s %d\n", p1.name, p1.age);
printf ("%d %d\n", p1.systolic_bp, p1.diastolic_bp);
return 0;
}
No Error
```

```c
(b) #include <stdio.h>
void show();
int main()
{
void (*s)();
s = show;
(*s)();
s();
return 0;
}
void show()
{
printf ("don't show off. It won't pay in the long run\n");
}
No Error
```

```c
#include <stdio.h>
void show (int, float);
int main()
{
void (*s)(int, float);

s = show;

(*s)(10, 3.14);

return 0;
}
void show (int i, float f)
{
printf ("%d %f\n", i, f);
}
```

无错误

[C] 尝试以下练习：

(a) 编写一个程序，在包含三个成员——day、month 和 year 的结构体中存储日期信息。使用位字段，day 号应存储在 day 的前 5 位中，month 号存储在 month 的 4 位中，year 存储在 year 的 12 位中。编写一个程序，读取 10 名员工的入职日期，并按年份升序显示它们。

程序：

```c
/* To store joining dates using bit fields */
#include <stdio.h>

int main()
{
struct date
{
unsigned day : 5;
unsigned month : 4;
unsigned year : 12;
};
struct date dt[10], temp;
int i, j, d, m, y;

printf ("Enter joining dates (dd-mm-yyyy) of 10 employees\n");

for (i = 0; i < 10; i++)
{
scanf ("%d %d %d", &d, &m, &y);
if (d < 1 || d > 31 || m < 1 || m > 12)
{
printf ("Invalid date, enter new date\n");
i--;
continue;
}

dt[i].day = d;
dt[i].month = m;
dt[i].year = y;
}

for (i = 0; i < 9; i++)
{
for (j = i + 1; j < 10; j++)
{
if (dt[i].year < dt[j].year)
{
temp = dt[i];
dt[i] = dt[j];
dt[j] = temp;
}
}
}
for (i = 0; i < 10; i++)
printf("%d %d %d\n", dt[i].day, dt[i].month, dt[i].year);
return 0;
}
```

(b) 编写一个程序，读取并存储保单持有人的信息。信息包含性别、持有人是否未成年/成年、保单名称和保单期限等详细信息。使用位字段存储此信息。

程序：

```c
/* To store information about insurance policy holder */
#include <stdio.h>
#include <string.h>
int main()
{
struct policy_holder
{
unsigned gender : 1; // 0-Male, 1-Female
unsigned status : 1; // 0-Minor, 1-Major
char name[20];
unsigned dr : 5;
};
struct policy_holder h;
int g, s, d;
char n[20];
printf("\nEnter gender (0-Male, 1-Female):");
scanf("%d", &g);
printf ("\nEnter status (0-Minor, 1-Major):");
scanf ("%d", &s);
printf ("\nEnter name of the policy holder:");
scanf ("%s", n);
printf ("\nEnter duration (1 to 25 yrs) of the policy:");
scanf ("%d", &d);
h.gender = g;
h.status = s;
strcpy (h.name, n);
h.dr = d;
printf ("Name: %s\n", h.name);
printf ("Gender: %s\n", h.gender == 0 ? "Male" : "Female");
printf ("Status: %s\n", h.status == 0 ? "Minor" : "Major");
printf ("Duration %d\n", h.dr);
return 0;
}
```

# 第二十三章

## 定期测试

### 定期测试 I

### [A] 填空题：[5 分，每题 1 分]

- (1) 表达式 i++ 与 ++i 相同。
- (2) 实型/浮点型/双精度型数值不能使用 switch-case 进行检查。
- (3) C 程序中的每条语句必须以分号 ; 结尾。
- (4) int 数据类型的大小为 4 字节。
- (5) do-while 循环中编写的语句即使条件为假也会至少执行一次。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 语句 for (;;) 是一个有效语句。正确
- (2) 如果所有 if 都失败，if - else if - else 语句中的 else 子句将生效。正确
- (3) ^ 运算符在 C 中用于执行幂运算。错误
- (4) C 只允许 = 运算符左侧有一个变量。正确
- (5) 条件运算符不能嵌套。错误

### [C] 以下程序的输出将是什么：[5 分，每题 1 分]

- (a) 5 5 6
- (b) 65 A
- (c) 2 1
- (d) 21 525
- (e) 0 1

### [D] 指出以下程序中的错误（如有）：[5 分，每题 1 分]

- (a) 应使用 == 而非 =
- (b) 'then'：未声明的标识符
- (c) 语法错误：'.' 前缺少 ';'。
- (d) 无错误。
- (e) 无错误。

### [E] 尝试以下问题：[20 分，每题 5 分]

(1) 编写一个程序，计算以下级数的和：

1! 2! + 2! 3! + 3! 4! + 4! 5! + ...... + 9! 10!

```c
#include <stdio.h>

int main()
{
int i, j;

float prod1, prod2, term, s;

s = 0;

for (i = 1; i <= 10; i++)
{
prod1 = 1;
for (j = 1; j <= i; j++)
prod1 = prod1 * j;
prod2 = prod1 * j;
term = prod1 * prod2;
s = s + term;
}
printf ("sum of series = %f\n", s);
return 0;
}
```

(2) 编写一个程序，根据用户意愿输入数字，最后显示输入的正数、负数和零的个数。

```c
#include <stdio.h>
int main()
{
int neg, pos, zero, n;
char ch = 'y';
pos = neg = zero = 0;
while (ch == 'y' || ch == 'Y')
{
printf ("Enter a number: \n");
scanf ("%d", &n);
if (n > 0)
pos++;
if (n < 0)
neg++;
if (n == 0)
zero++;
printf ("Do you want to continue y/n");
fflush (stdin);
scanf ("%c", &ch);
}
printf ("Positive = %d\n", pos);
printf ("Negative = %d\n", neg);
printf ("Zeros = %d\n", zero);
return 0;
}
```

(3) 编写一个程序，查找通过键盘输入的一组数字的范围。范围是列表中最大数与最小数之差。

```c
#include <stdio.h>

int main()
{
int n, no, flag, small, big;
flag = 0;
printf ("Enter the number of elements in the range:\n");
scanf ("%d", &n);
while (n > 0)
{
printf ("Enter a number:\n");
scanf ("%d", &no);

if (flag == 0)
{
small = big = no;
flag = 1;
}
else
{
if (no > big)
big = no;
if (no < small)
small = no;
}
n--;
}
printf("Range: %d", big - small);
return 0;
}
```

(4) 如果通过键盘输入三个整数，编写一个程序来确定它们是否构成勾股数三元组。

```c
#include <stdio.h>
int main()
{
int i, j, k;
printf ("Enter three integers: \n");
scanf ("%d%d%d", &i, &j, &k);
if ((i * i + j * j == k * k) || (j * j + k * k == i * i) || (k * k + i * i == j * j))
```





```c
printf ("Numbers form Pythagorean triplet \n");
else
printf ("Numbers do not form Pythagorean triplet \n");
return 0;
}
```

# 周期测试 II

## [A] 填空题：[5分，每题1分]

- (1) system() 函数用于清屏。
- (2) 指针是变量，用于存储其他变量的地址。
- (3) & 被称为“取地址”运算符。
- (4) 用于为复杂公式赋予便捷名称的预处理指令称为宏展开。
- (5) 采用引用调用时，应将变量的地址传递给被调用函数。

## [B] 判断正误：[5分，每题1分]

- (1) 一个函数一次可以返回多个值。错误
- (2) 每次调用函数时都会创建一组新的变量。正确
- (3) 所有类型的指针长度均为4字节。正确
- (4) 任何函数都可以变成递归函数。错误
- (5) 正确的构建顺序是：预处理 - 编译 - 汇编 - 链接。正确

## [C] 回答以下问题：[10分，每题2分]

(1) 为什么要将函数地址存储在栈上？
为了在被调用函数执行完毕后，能够返回到函数被调用的同一位置。

(2) 我们如何决定变量应按值传递还是按引用传递？
如果希望传递的变量在被调用函数中不改变其值，则使用按值调用。
如果希望传递的变量在被调用函数中改变其值，则使用按引用调用。

(3) 指针的大小不取决于存储在其中的是谁的地址。请证明。
指针包含地址。任何地址长度均为4字节。因此，无论指针中保存的是谁的地址，指针始终为4字节长。

(4) 结构体中有时会出现空洞？它们为什么存在？如何避免？
在许多操作系统中，如果实体位于4的倍数地址处，则更容易访问。因此在内存中创建结构体变量时，每个结构体元素都被放置在4的倍数地址处。这会导致内存中出现空洞。可以使用 #pragma pack 预处理指令来避免。

(5) 递归调用应始终受到一个 if 的限制。为什么？请用示例说明。
如果递归调用不受 if 限制，函数将陷入无限循环。

```c
void fun()
{
static int count = 0;
count++;
if (count <= 5)
{
printf("%d\n", count);
fun();
}
else
return;
}
```

## [D] 尝试回答以下问题：[20分，每题5分]

(1) 定义一个函数，接收4个整数并返回这些整数的和、积和平均值。

```c
#include <stdio.h>
void calc (int *, int *, float *);
int main()
{
int sum, prod;
float avg;
calc (&sum, &prod, &avg);
printf("%d %d %f\n", sum, prod, avg);
return 0;
}

void calc (int *sum, int *prod, float *avg)
{
int n1, n2, n3, n4;
printf ("\n Enter four numbers ");
scanf ("%d%d%d%d", &n1, &n2, &n3, &n4);
*sum = n1 + n2 + n3 + n4;
*prod = n1 * n2 * n3 * n4;
*avg = *sum / 4.0f;
}
```

(2) 编写一个递归函数，打印从 main() 调用时接收的数字的质因数。

```c
#include <stdio.h>
void factor (int);
int main()
{
int num;
printf ("\nEnter a number");
scanf ("%d", &num);
printf ("\nPrime Factors are:");
factor (num);
return 0;
}

void factor (int n)
{
static int i = 2;
if (i <= n)
{
if (n % i == 0)
{
printf ("%d", i);
n = n / i;
}
else
i++;
factor (n);
}
return;
}
```

(3) 编写用于计算圆面积、圆周长、圆锥体积和球体积的宏。

```c
#include <stdio.h>

#define PI 3.14f

#define ACI(r) (PI * r * r)

#define CCI(r) (2 * PI * r)

#define VCO(r) ((1.0f / 3) * PI * r * r * r)

#define VCYL(r) ((4.0f / 3) * PI * r * r * r)

int main()
{
    float r, aci, cci, vco, vcyl;
    printf ("\n Enter the value of r \n");
    scanf ("%f", &r);
    aci = ACI (r);
    cci = CCI (r);
    printf ("\nArea of circle : %f", aci);
    printf ("\nCircumference of circle : %f", cci);
    vco = VCO (r);
    vcyl = VCYL (r);
    printf ("\n Volume of cone : %f", vco);
    printf ("\n Volume of cylinder : %f", vcyl);
    return 0;
}
```

(4) 编写一个程序，打印所有字符、整数和实数类型的大小。

```c
#include <stdio.h>

int main()
{
    char ch;
    unsigned char dh;
    printf ("character = %d\n", sizeof (ch));
    printf ("unsigned character = %d\n", sizeof (dh));
    short int a;
    short unsigned int b;
    int c;
    long int d;
    long unsigned int e;
    printf("short signed integer = %d\n", sizeof(a));
    printf("short unsigned integer = %d\n", sizeof (b));
    printf("integer = %d\n", sizeof (c));
    printf("long signed integer = %d\n", sizeof (d));
    printf("long unsigned integer = %d\n", sizeof (e));
    float f;
    double g;
    long double h;
    printf("float = %d\n", sizeof (f));
    printf("double = %d\n", sizeof (g));
    printf("long double = %d\n", sizeof (h));
    return 0;
}
```

# 周期测试 III

## [A] 填空题：[5分，每题1分]

- (1) 提及数组名会产生数组的基地址。
- (2) C 允许我们超出数组的上下界。
- (3) 数组的大小是数组中各个元素大小之和。
- (4) 数组元素始终从零开始计数。
- (5) 结构体通常是一组不同类型元素的集合。

## [B] 判断正误：[5分，每题1分]

- (1) 如果数组很大，其元素可能存储在非相邻位置。错误
- (2) 所有字符串都以 '\0' 结尾。正确
- (3) 使用 #pragma pack 可以控制结构体元素在内存中的布局。正确
- (4) 二维数组的元素在内存中以行和列的形式存储。错误
- (5) 三维数组是多个一维数组的集合。错误

## [C] 回答以下问题：[10分，每题2分]

(1) 如果超出数组的边界，可能会发生什么？
在读取时超出数组边界，不会出错。但是，在向数组写入时超出边界，边界之外已存在的某些重要内容可能会被覆盖。有时这甚至会导致程序挂起。如果超出数组边界，编译器不会报错“下标越界”。边界检查始终是程序员的责任。

(2) 什么时候更倾向于使用结构体而非数组来存储相似元素？请用示例说明。
当需要从函数返回一组相似元素时，更倾向于使用结构体而非数组，因为尝试返回数组时只会返回其基地址。
例如，如果我们要返回一个包含实部和虚部（均为浮点数）的复数，将它们放入结构体比放入数组更方便。

(3) 字符串指针数组的局限性是什么？如何克服？
如果我们要通过从键盘读取字符串并将其接收到这个数组中，字符串指针数组就不太方便。可以先使用 malloc() 为字符串分配空间，然后将字符串的地址存储到指针数组中来克服。

(4) 在二维数组 a[4][4] 中，为什么表达式 a 和 *a 都给出基地址？
a 应该给出基地址，因为 a（数组名）充当指向数组第0个元素的指针。二维数组是多个一维数组的集合。因此当我们使用 *a 时，我们指的是第0个一维数组。引用一维数组总是会产生其基地址，因此 *a 也给出基地址。

(5) 如何使用 scanf() 和 gets() 接收多词字符串作为输入？

```c
char str[30];
```

```c
scanf( "%[^\n]s", str);
```

```c
gets( str);
```

## [D] 尝试回答以下问题：[20分，每题5分]

(1) 编写一个函数，接收一维数组、其大小和一个整数作为参数，并返回该整数在数组中出现的次数。





```c
#include <stdio.h>

int countnum (int*, int, int);

int main()
{
int arr[100], size, num, i, count;
printf ("Enter the size of array:\n");
scanf ("%d", &size);
printf ("Enter the elements of an array:\n");
for (i = 0; i < size; i++)
scanf ("%d", &arr[i]);
printf ("Enter the number you want to count:\n");
scanf ("%d", &num);
count = countnum (arr, size, num);
printf ("count = %d", count);
return 0;
}

int countnum (int *a, int sz, int n)
{
int j, cnt = 0;
for (j = 0; j < sz; j++)
{
if (*a == n)
cnt++;
a++;
}
return cnt;
}
```

### (2) 创建一个包含 10 个城市名称的指针数组。编写一个程序，将城市按逆字母顺序排序并打印这个倒序列表。

```c
#include <stdio.h>

#include <string.h>

int main()
{

char *cities[] = {

"Nagpur", "Kanpur", "Delhi",

"Sikandarabad", "Akola", "Ghatanji",

"Jabalpur", "Ziri", "Shegaon", "Bombay"

};

char *t;

int i, j;

for (i = 0; i < 9; i++)
{

for (j = i + 1; j < 10; j++)
{

if (strcmp (cities[i], cities[j]) < 0)
{

t = cities[j];

cities[i] = cities[j];

cities[j] = t;

}

}

}
for (i = 0; i < 10; i++)
    printf ("%s\n", cities[i]);
return 0;
}
```

### (3) 声明一个名为 student 的结构体，包含姓名、年龄和地址。创建并初始化三个结构体变量。定义一个函数，将这些变量传递给该函数。该函数应将名称转换为大写。打印结果结构体变量。

```c
#include <stdio.h>

#include <string.h>

void upper (struct stud*);

struct stud
{
    char name[20];
    int age;
    char addr[40];
};

struct stud s1 = {"akshay", 20, "Ravinagar"};
struct stud s2 = {"shubham", 21, "Civil Lines"};
struct stud s3 = {"nilesh", 22, "Khamla"};

int main()
{
    upper (&s1);
    upper (&s2);
    upper (&s3);

    return 0;
}

void upper (struct stud *s)
{
    printf("Before conversion:\n");
    printf("%s %d %s\n", s->name, s->age, s->addr);
    strupr (s->name);
    printf("After conversion:\n");
    printf("%s %d %s\n", s->name, s->age, s->addr);
}
```

### (4) 编写一个程序，检查并报告 5×5 数组中第 i 行元素之和是否等于第 i 列元素之和。

```c
#include <stdio.h>
int main()
{
    int a[5][5], i, j, sumr = 0, sumc = 0;
    printf("Enter elements of a 5 x 5 array\n");
    for (i = 0; i < 5; i++)
    for (j = 0; j < 5; j++)
    scanf ("%d", &a[i][j]);
    printf("Enter row and column you wish to check\n");
    scanf ("%d", &i);
    for (j = 0; j < 5; j++)
    sumr = sumr + a[i - 1][j];
    for (j = 0; j < 5; j++)
    sumc = sumc + a[j][i - 1];
    if (sumr == sumc)
    printf ("Sums are equal");
    else
    printf ("Sums are not equal");
    return 0;
}
```

# 周期测试 IV

## [A] 填空题：[5 分，每题 1 分]

- (1) 0xAABB | 0xBBAA 的计算结果为 0xBBBB。
- (2) 枚举的值存储为整数。
- (3) 可以使用 typedef 关键字为现有数据类型赋予新名称。
- (4) >> 运算符可用于消除字符的 3 个最低有效位。
- (5) ~ 运算符用于反转字节中的位。

## [B] 判断正误：[5 分，每题 1 分]

- (1) 若要检查字节中某个特定位是开启还是关闭，按位或运算符 | 很有用。错误
- (2) 可以创建结构体的联合。正确
- (3) 回调机制可以使用函数指针实现。正确
- (4) 求值表达式 a ^ 5 会改变 a 的值。错误
- (5) 位运算符可用于 float 和 double。错误

## [C] 回答以下问题：[10 分，每题 2 分]

- (1) <<、>>、& 和 | 位运算符的用途是什么？

<<、>> 运算符可用于将数字中的位向左或向右移位。& 用于检查某位是开启还是关闭，并将特定位设置为 0。| 运算符用于将某位置为 1。

- (2) 定义 _BV 宏。涉及 _BV 宏的以下表达式将由预处理器如何展开？

```c
#define _BV(x) 1 << x
```

int a = _BV(5) 展开为 int a = 1 << 5

int b = ~ _BV(5) 展开为 int b = ~ (1 << 5)

- (3) 以下表达式表示什么含义？

```c
long (*p[3]) (int, float);
```

在此声明中，p 是一个包含三个函数指针的数组，每个指针指向一个接收 int 和 float 并返回 long int 的函数。

- (4) 建议一个合适的 printf()，可用于按以下格式打印杂货项目及其价格：

- 番茄酱：Rs. 225.50
- 丽力肥皂：Rs. 55.45
- 笔芯：Rs. 8.95

```c
printf ( "\n%25s:Rs. %8.2f\n", item, price );
```

- (5) 何时适合使用联合体？联合体变量的大小是多少？如何访问联合体变量的元素？

当我们希望以多种方式访问同一内存位置时，应使用联合体。联合体变量的大小等于联合体中最大元素的大小。联合体变量的元素可以使用 . 和 -> 运算符访问。

## [D] 完成以下问题：[20 分，每题 5 分]

- (1) 编写一个程序，使用位运算符将两个整数相乘。

```c
#include <stdio.h>

int add (int, int);
int main()
{
    int a, b, result;
    printf ("\nEnter the numbers to be multiplied ");
    scanf ("%d%d", &a, &b);
    result = 0;
    while (b != 0)
    {
        if (b & 1)
            result = add (result, a);
        a <<= 1;
        b >>= 1;
    }
    printf ("Result:%d", result);
}

int add (int x, int y)
{
    while (y != 0)
    {
        int carry = x & y;
        x = x ^ y;
        y = carry << 1;
    }
    return x;
}
```

- (2) 编写一个程序，统计给定文本文件中的单词数量。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    char ch; FILE *fp;
    char fname[67];
    int count = 0;
    printf ("Enter File name.");
    gets (fname);
    fp = fopen (fname, "r");
    if (fp == NULL)
    {
        printf ("Unable to open file\n");
        exit (1);
    }
    while ((ch = getc (fp)) != EOF)
    {
        if (ch == ' ')
            count++;
    }
    printf ("No of words = %d", count + 1);
    fclose (fp);
}
```

- (3) 编写一个程序，接收作为命令行参数传递的一组数字并打印它们的平均值。

```c
#include <stdio.h>
#include <stdlib.h>
int main (int argc, char* argv[])
{
    int sum, i, avg;
    sum = 0;
    for (i = 1; i < argc; i++)
        sum = sum + atoi (argv[i]);
    avg = sum / (argc - 1);
    printf ("Average = %d", avg);
    return 0;
}
```

编写一个程序，通过按字节比较两个文件的内容来检查它们是否相同。

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    char ch1,ch2;
    FILE *fp,*fq;
    char fname1[67],fname2[67];
    printf ("Enter File1 name:");
    gets (fname1);
    printf ("Enter File2 name:");
    gets (fname2);
    fp = fopen (fname1, "rb");
    if (fp == NULL)
    {
        printf ("Unable to open file\n");
        exit (1);
    }
    fq = fopen (fname2, "rb");
    if (fq == NULL)
    {
        printf ("Unable to open file2\n");
        exit (1);
    }
    while (1)
    {
        ch1 = getc (fp);
        ch2 = getc (fq);
        if (ch1 == EOF && ch2 == EOF)
        {
            printf ("File contents match");
            break;
        }
        if (ch1 != ch2 || ch1 == EOF && ch2 != EOF || ch1 != EOF && ch2 == EOF)
        {
            printf ("File contents do not match");
            break;
        }
    }
    fclose (fp);
    fclose (fq);
}
```

