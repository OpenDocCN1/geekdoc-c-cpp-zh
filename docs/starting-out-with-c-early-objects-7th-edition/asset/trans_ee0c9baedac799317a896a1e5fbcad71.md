

```
numerator = balance * 0.129;
```

假设此语句出现在一个计算贷款相关数据的银行程序中。在这样的程序中，会出现两个潜在问题。首先，除了原程序员之外，任何人都不清楚 0.129 是什么。它看起来像是一个利率，但在某些情况下，如果不仔细检查程序的其余部分，如何确定此语句的用途？

第二个问题是，如果此数字在程序中的其他计算中使用，并且必须定期更改。假设该数字是利率，如果利率从 12.9% 变为 13.2% 怎么办？程序员将不得不在源代码中搜索该数字的每一次出现。

这两个问题都可以通过使用命名常量来解决。命名常量，也称为常量变量，类似于变量，但其内容是只读的，在程序运行期间不能更改。以下是命名常量的定义：

```
const double interest_rate = 0.129;
```

它看起来就像普通变量定义，只是关键字 const 出现在数据类型名称之前。关键字 const 是一个限定符，告诉编译器将变量设为只读。这确保了其值在程序执行期间保持不变。如果你尝试更改 const 变量的值，编译程序时会出现错误。命名常量可以使用任何合法的 C++ 标识符名称，但许多程序员在名称中使用全大写字母，就像我们在这里所做的那样，以将其与普通变量区分开来。

定义命名常量时，必须用一个值对其进行初始化。不能先定义，然后再用赋值语句为其赋值。

```
const double INTEREST_RATE; // illegal!
INTEREST_RATE = 0.129; // illegal
```

使用命名常量的额外好处是，它们使程序更具自文档化特性。如果命名常量 INTEREST_RATE 已正确定义，则程序语句

```
newBalance = balance + 0.129;
```

可以更改为读取

```
newBalance = balance + INTEREST_RATE;
```

新程序员可以阅读第二条语句并更好地理解正在发生的事情。很明显，balance 正在乘以利率。这种方法的另一个优点是，可以轻松地对程序进行广泛更改。无论利率在程序中被使用多少次，只有一行代码——定义和初始化命名常量的语句——需要更改。例如，以下代码行将用于设置新的利率 13.2%。

```
const double INTEREST_RATE = 0.132;
```

然后所要做的就是重新编译程序，每条使用 INTEREST_RATE 的语句都将使用新值。

为难以记住的常见值定义命名常量也很有用。例如，程序 3-6 计算了圆的面积。公式中使用数字 3.14159 表示圆周率。此值可以轻松定义为命名常量，如程序 3-11 第 9 行所示。

```
Program 3-11

// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
#include <iomanip> // Needed for the pow function
using namespace std;

int main()
{
    const double PI = 3.14159; // PI is a named constant.
    double area, radius;

    cout << "This program calculates the area of a circle.\n";
    cout << "What is the radius of the circle? ";
    cin >> radius;
    area = PI * radius * radius;
    cout << "The area is " << area << endl;
    return 0;
}
```

## #define 预处理指令

创建命名常量的旧式 C 风格方法是使用 #define 预处理指令。虽然使用 const 修饰符更可取，但仍有使用 #define 指令的程序在使用。此外，#define 指令还有其他用途，因此理解它很重要。程序 3-12 展示了如何使用预处理器创建命名常量。

程序 3-12

```
// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
using namespace std; // Needed for the pi function
// Function prototype
void displayArea(double);
int main()
{
    double radius; // To hold a radius
    // Get the radius from the user
    cout << "This program calculates the area of a circle.\n";
    cout << "Enter the radius of the circle: ";
    cin >> radius;
    // Calculate and display the area
    displayArea(radius);
    return 0;
}
//********************************************************
// Definition of function displayArea *
// This function accepts an argument of *
// the radius of a circle. *
//********************************************************
void displayArea(double r)
{
    const double PI = 3.14159;
    double area = PI * r * r; // Area = pi * r^2
    cout << "The area is " << area << endl;
}
```

请记住，预处理器在编译程序之前扫描你的程序。它查找指令，即以 # 符号开头的行。预处理指令会在源代码被编译之前对其进行修改。程序 3-14 第 7 行使用以下指令：

```
#define PI 3.14159
```

单词 PI 是一个命名常量，3.14159 是它的值。每当程序中使用 PI 时，它都将被值 3.14159 替换。第 20 行读取的代码

```
area = PI * radius * radius;
```

将被发送到编译器，变为

```
area = 3.14159 * radius * radius;
```

如果有一行读取

```
cost = 95 * cost;
```

重要的是要认识到，使用关键字 const 创建的常量变量与使用 #define 指令创建的常量之间的区别。使用 #define 创建的常量是文字值。它们具有数据类型和内存中的特定存储位置。它们在各方面都像普通变量，只是在程序运行期间不能更改它们的值。然而，使用 #define 指令创建的常量根本不是变量，而是文本替换。当源代码发送到编译器时，命名常量出现的每个位置都会被删除，并将常量的值写入其位置。

小心不要在 #define 指令末尾加上分号。如果使用了分号，它实际上会成为常量值的一部分。如果程序 3-12 第 7 行中的 #define 指令读取如下，

```
#define PI 3.14159;
```

数学语句

```
area = PI * pow(radius, 2);
```

将被修改为读取

```
area = 3.14159 * pow(radius, 2);
```

由于分号，预处理器会在该语句中创建语法错误，编译器在尝试处理该语句时会给出错误消息。

![](img/c9f24889fd2f47832bbfd58a740f2229_209_0.png)

注意：#define 指令用于预处理器，而 C++ 语句用于编译器。预处理器不会查找分号来终止指令。

## 检查点

### 3.17 使用 const 限定符为以下字面量编写创建命名常量的语句：

| 常量值 | 描述 |
| :--- | :--- |
| 2.71828 | 欧拉数（在数学中表示为 e） |
| 5.28488 | 一年中的分钟数 |
| 10.1 | 重力加速常数（英尺/秒²） |
| 9.8 | 重力加速常数（米/秒²） |
| 1609.9 | 一英里中的米数 |

### 3.18 为问题 3.17 中列出的字面量编写 #define 指令。

### 3.19 假设用户在响应问题时输入 6，以下程序在屏幕上会显示什么？

