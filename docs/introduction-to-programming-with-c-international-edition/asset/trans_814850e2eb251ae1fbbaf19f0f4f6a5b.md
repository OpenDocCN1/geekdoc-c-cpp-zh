

sin、cos 和 tan 的参数是弧度制的角度。asin、acos 和 atan 的返回值是介于 -π/2 和 π/2 之间的弧度制角度。1 度等于 π/180 弧度，90 度等于 π/2 弧度，30 度等于 π/6 弧度。

假设 PI 是值为 3.14159 的常量。以下是使用这些函数的一些示例：

```
sin(0) returns 0.0
sin(270 * PI / 180) returns -1.0
sin(PI / 6) returns 0.5
sin(PI / 2) returns 1.0
cos(0) returns 1.0
cos(PI / 6) returns 0.866
cos(PI / 2) returns 0
asin(0.5) returns 0.523599 (same as π/6)
acos(0.5) returns 1.0472 (same as π/3)
atan(1.0) returns 0.785398 (same as π/4)
```

## 4.2.2 指数函数

cmath 头文件中有五个与指数相关的函数，如表 4.2 所示。

| 函数 | 描述 |
| --- | --- |
| exp(x) | 返回 e 的 x 次幂 (e^x)。 |
| log(x) | 返回 x 的自然对数 (ln(x) = logₑ(x))。 |
| log10(x) | 返回 x 的以 10 为底的对数 (log₁₀(x))。 |
| pow(a, b) | 返回 a 的 b 次幂 (a^b)。 |
| sqrt(x) | 返回 x 的平方根 (√x)，x >= 0 |

假设 E 是值为 2.71828 的常量。以下是使用这些函数的一些示例：

```
exp(1.0) returns 2.71828
log(E) returns 1.0
log10(10.0) returns 1.0
pow(2.0, 3) returns 8.0
sqrt(4.0) returns 2.0
sqrt(10.5) returns 3.24
```

## 4.2.3 舍入函数

cmath 头文件包含用于获取舍入的函数，如表 4.3 所示。

| 函数 | 描述 |
| --- | --- |
| ceil(x) | 将 x 向上舍入到最接近的整数。该整数作为 double 值返回。 |
| floor(x) | 将 x 向下舍入到最接近的整数。该整数作为 double 值返回。 |

```
For example,
ceil(2.1) returns 3.0
ceil(-2.0) returns -2.0
ceil(-2.1) returns -2.0
floor(2.1) returns 2.0
floor(-2.0) returns -2.0
floor(-2.1) returns -3.0
```

## 4.2.4 min、max 和 abs 函数

min 和 max 函数返回两个数字（int、long、float 或 double）中的最小值和最大值。例如，max(4.4, 5.0) 返回 5.0，min(3, 2) 返回 2。

abs 函数返回数字的绝对值（int、long、float 或 double）。例如，

```
max(2, 3) returns 3
max(2.5, 3.0) returns 3.0
min(2.5, 4.6) returns 2.5
abs(-2) returns 2
abs(-2.1) returns 2.1
```

> 注意
> min、max 和 abs 函数定义在 cstdlib 头文件中。

## 4.2.5 案例研究：计算三角形的角度

你可以使用数学函数解决许多计算问题。例如，给定三角形的三条边，可以使用以下公式计算角度：

```
A = acos((a * a - b * b - c * c) / (-2 * b * c))
B = acos((b * b - a * a - c * c) / (-2 * a * c))
C = acos((c * c - b * b - a * a) / (-2 * a * b))
```

![](img/a3e51f581794c1a71fc8822a36605679_144_0.png)

不要被数学公式吓到。如我们在清单 2.11 ComputeLoan.cpp 中讨论的那样，你不需要知道数学公式是如何推导的，就可以编写计算贷款支付的程序。在此示例中，给定三条边的长度，你可以使用此公式编写程序来计算角度，而不需要知道公式是如何推导的。为了计算边长，我们需要知道三个顶点的坐标并计算点之间的距离。

清单 4.1 是一个程序示例，它提示用户输入三角形三个顶点的 x 和 y 坐标，然后显示三角形的角度。

### 清单 4.1 ComputeAngles.cpp

```
#include <iostream>
#include <cmath>

using namespace std;

int main()
{
   // Prompt the user to enter three points
   cout << "Enter three points: ";
   double x1, y1, x2, y2, x3, y3;
   cin >> x1 >> y1 >> x2 >> y2 >> x3 >> y3;

   // Compute three sides
   double a = sqrt((x2 - x3) * (x2 - x3) + (y2 - y3) * (y2 - y3));
   double b = sqrt((x1 - x3) * (x1 - x3) + (y1 - y3) * (y1 - y3));
   double c = sqrt((x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2));

   // Obtain three angles in radians
   double A = acos((a * a - b * b - c * c) / (-2 * b * c));
   double B = acos((b * b - a * a - c * c) / (-2 * a * c));
   double C = acos((c * c - b * b - a * a) / (-2 * a * b));

   // Display the angles in degrees
   const double PI = 3.14159;
   cout << "The three angles are " << A * 180 / PI << " "
        << B * 180 / PI << " " << C * 180 / PI << endl;

   return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_145_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_145_1.png)

程序提示用户输入三个点（第 10 行）。此提示消息不够清晰。你应该给用户明确的指令，说明如何输入这些点，如下所示：

cout << "Enter the coordinates of three points separated "
     << "by spaces like x1 y1 x2 y2 x3 y3: ";

请注意，两点 (x1, y1) 和 (x2, y2) 之间的距离可以使用公式 \(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\) 计算。程序应用此公式计算三条边（第 13–15 行），然后应用该公式计算弧度制的角度（第 18–20 行）。角度以度数显示（第 24–25 行）。请注意，1 弧度等于 180/PI 度。

### 4.1 假设 PI 为 3.14159，E 为 2.71828，计算以下函数调用：

- (a) sqrt(4.0)          (j) floor(-2.5)
- (b) sin(2 * PI)        (k) asin(0.5)
- (c) cos(2 * PI)        (l) acos(0.5)
- (d) pow(2.0, 2)        (m) atan(1.0)
- (e) log(E)             (n) ceil(2.5)
- (f) exp(1.0)           (o) floor(2.5)
- (g) max(2, min(3, 4))  (p) log10(10.0)
- (h) sqrt(125.0)        (q) pow(2.0, 3)
- (i) ceil(-2.5)

![](img/a3e51f581794c1a71fc8822a36605679_145_2.png)

4.2 判断正误？三角函数的参数是弧度制的角度。

4.3 编写一条语句，将 47 度转换为弧度，并将结果赋值给一个变量。

4.4 编写一条语句，将 π / 7 转换为度数，并将结果赋值给一个变量。

## 4.3 字符数据类型和操作

字符数据类型表示一个单字符。

除了处理数值外，你还可以在 C++ 中处理字符。字符数据类型 char 用于表示单个字符。字符字面量用单引号括起来。请考虑以下代码：

```
char letter = 'A';
char numChar = '4';
```

第一条语句将字符 A 赋给 char 变量 letter。第二条语句将数字字符 4 赋给 char 变量 numChar。

> 字符串字面量必须用引号 (" ") 括起来。字符字面量是用单引号 (' ') 括起来的单个字符。因此，"A" 是字符串，'A' 是字符。

### 4.3.1 ASCII 码

计算机内部使用二进制数。字符在计算机中存储为 0 和 1 的序列。将字符映射到其二进制表示称为编码。编码字符有不同的方法。字符的编码方式由编码方案定义。

大多数计算机使用 ASCII（美国信息交换标准代码），这是一种 8 位编码方案，用于表示所有大写和小写字母、数字、标点符号和控制字符。表 4.4 显示了一些常用字符的 ASCII 码。附录 B“ASCII 字符集”给出了 ASCII 字符及其十进制和十六进制代码的完整列表。在大多数系统中，char 类型的大小为 1 字节。

| 字符 | ASCII 码 |
| :--- | :--- |
| '0' 到 '9' | 48 到 57 |
| 'A' 到 'Z' | 65 到 90 |
| 'a' 到 'z' | 97 到 122 |

> 自增和自减运算符也可用于 char 变量，以获取下一个或前一个 ASCII 码字符。例如，以下语句显示字符 b。

```
char ch = 'a';
cout << ++ch;
```

### 4.3.2 从键盘读取字符

从键盘读取字符，请使用

```
cout << "Enter a character: ";
char ch;
cin >> ch; // Read a character
cout << "The character read is " << ch << endl;
```

### 4.3.3 特殊字符的转义序列

假设你想在输出中打印带有引号的消息。你能写这样的语句吗？

```
cout << "He said "Programming is fun"" << endl;
```

不，此语句有编译错误。编译器认为第二个引号字符是字符串的结束，不知道如何处理其余字符。

为解决此问题，C++ 使用一种特殊表示法来表示特殊字符，如表 4.5 所示。这种特殊表示法称为转义序列，由反斜杠 (\) 后跟一个字符或一组数字组成。例如，\n 是制表符的转义序列。转义序列中的符号被整体解释，而不是单独解释。转义序列被视为单个字符。

| 转义序列 | 名称 | ASCII 码 | 转义序列 | 名称 | ASCII 码 |
|---|---|---|---|---|---|
| \b | 退格 | 8 | \r | 回车 | 13 |
| \t | 制表符 | 9 | \\ | 反斜杠 | 92 |
| \n | 换行 | 10 | \" | 双引号 | 34 |
| \f | 换页 | 12 | | |

因此，现在你可以使用以下语句打印带引号的消息：

```
cout << "He said \"Programming is fun\"" << endl;
```

输出为

He said "Programming is fun"

请注意，符号 \ 和 " 共同表示一个字符。

反斜杠 \ 被称为转义字符。它是一个特殊字符。要显示此字符，必须使用转义序列 \\ 。例如，以下代码

```
cout << "\\t is a tab character" << endl;
```

显示

\t is a tab character

注意，字符 ' '、'\t'、'\f'、'\v'、'\r' 和 '\n' 被称为空白字符。

注意，以下两条语句都会显示字符串并将光标移到下一行：
cout << "Welcome to C++\n";
cout << "Welcome to C++" << endl;

但是，使用 endl 可确保在所有平台上立即显示输出。

