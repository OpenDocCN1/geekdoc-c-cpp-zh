
使用函数将编程任务划分为子任务的一个优点是，程序变得更易于理解、测试、调试和维护。此外，划分任务允许不同的人负责不同的子任务。在开发非常大的程序（例如编译器或办公管理系统）时，如果要在合理的时间内完成程序，就需要这种团队合作。我们将通过向你展示如何使用他人编写的函数来开始讨论函数。

## 4.2 预定义函数

C++ 自带预定义函数库，你可以在程序中使用这些函数。在向你展示如何定义函数之前，我们将先向你展示如何使用一些已经为你定义好的函数。

### 使用预定义函数

我们将使用 sqrt 函数来说明如何使用预定义函数。sqrt 函数计算一个数的平方根。（一个数的平方根是指，该数乘以自身后得到你最初的那个数。例如，9 的平方根是 3，因为 3^2 等于 9。）函数 sqrt 以一个数（例如 9.0）作为输入，并计算其平方根，在此例中为 3.0。函数开始时使用的值称为它的参数。函数计算出的值称为返回值。有些函数可能有多个参数，但没有函数会有多个返回值。如果你将函数视为类似于一个小程序，那么参数类似于输入，返回值类似于输出。在程序中使用函数的语法很简单。要将名为 the_root 的变量设置为 9.0 的平方根，可以使用以下赋值语句：

```
the_root = sqrt(9.0);
```

表达式 sqrt(9.0) 称为函数调用（或者，如果你想显得专业些，也可以称其为函数调用）。函数调用中的参数可以是常量（例如 9.0）、变量，或更复杂的表达式。函数调用是一个表达式，可以像任何其他表达式一样使用。你可以在任何合法使用函数返回值类型的表达式的地方使用函数调用。例如，sqrt 返回的值类型为 double。因此，以下是合法的（尽管可能有些吝啬）：

```
bonus = sqrt(sales)/10;
```

sales 和 bonus 是通常为 double 类型的变量。函数调用 sqrt(sales) 是一个单独的项，就好像它被括号括起来一样。因此，这个赋值语句等价于

```
bonus = (sqrt(sales))/10;
```

你也可以直接在 cout 语句中使用函数调用，如下所示：

```
cout << "The side of a square with area " << area
     << " is " << sqrt(area);
```

显示 4.1 包含一个使用预定义函数 sqrt 的完整程序。该程序计算用户愿意花费的金额能建造的最大狗屋的尺寸。程序询问用户愿意花费的金额，然后确定该金额能购买多少平方英尺的地板空间。该计算得出狗屋地板面积的平方英尺数。函数 sqrt 得出狗屋地板一边的长度。

请注意，显示 4.1 的程序中还有一个新元素：

```
#include <cmath>
```

### 函数调用

函数调用是一个表达式，由函数名后跟括号括起来的参数组成。如果有多个参数，参数之间用逗号分隔。函数调用是一个表达式，可以像任何其他指定返回值类型的表达式一样使用。

### 语法

```
Function_Name(Argument_List)
```

其中 Argument_List 是逗号分隔的参数列表：

```
Argument_1, Argument_2, ... , Argument_Last
```

### 示例

```
side = sqrt(area);
cout << "2.5 to the power 3.0 is "
     << pow(2.5, 3.0);
```

这一行看起来非常像这一行

```
#include <iostream>
```

实际上，这两行属于同一种东西。如我们在第 2 章中所述，这样的行称为包含指令。尖括号 <> 内的名称是一个称为头文件的文件的名称。库的头文件提供

### 显示 4.1 函数调用

```
//Computes the size of a dog house that can be purchased
//given the user's budget.
#include <iostream>
#include <cmath>
using namespace std;

int main( )
{
    const double COST_PER_SQ_FT = 10.50;
    double budget, area, length_side;
    cout << "Enter the amount budgeted for your dog house $";
    cin >> budget;
    area = budget / COST_PER_SQ_FT;
    length_side = sqrt(area);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "For a price of $" << budget << endl
         << "I can build you a luxurious square dog house\n"
         << "that is " << length_side
         << " feet on each side.\n";
    return 0;
}
```

### 示例对话

Enter the amount budgeted for your dog house: $25.00
For a price of $25.00
I can build you a luxurious square dog house
that is 1.54 feet on each side.

向编译器提供关于库的某些基本信息，#include 指令将此信息传递给编译器。这使链接器能够找到库中函数的目标代码，以便它能正确地将库链接到你的程序。例如，库 iostream 包含 cin 和 cout 的定义，iostream 库的头文件称为 iostream。数学库包含函数 sqrt 以及许多其他数学函数的定义，该库的头文件是 cmath。如果你的程序使用某个库中的预定义函数，那么它必须包含一个指定该库头文件的指令，例如：

```
#include <cmath>
```

请务必遵循示例中所示的语法。不要忘记符号 < 和 >；它们与小于号和大于号是相同的符号。< 和文件名之间不应有空格，文件名和 > 之间也不应有空格。此外，一些编译器要求指令周围 # 号没有空格，因此将 # 放在行首且 # 与 include 之间不加空格始终是安全的。这些 #include 指令通常放在包含程序的文件开头。

如前所述，指令

```
#include <iostream>
```

要求你还使用以下 using 指令：

```
using namespace std;
```

这是因为 iostream 中给出的 cin 和 cout 等名称的定义，将这些名称定义为 std 命名空间的一部分。这对大多数标准库都适用。如果你有针对标准库（例如

```
#include <cmath>
```

）的 #include 指令，那么你可能需要 using 指令：

```
using namespace std;
```

当你有多个 include 指令时，不需要多次使用这个 using 指令。

通常，要使用一个库，你只需在程序文件中放置该库的 #include 指令和 using 指令即可。如果仅使用 #include 指令和 using 指令就能正常工作，那么你无需担心做其他任何事情。但是，在某些系统上的某些库中，你可能需要向编译器提供额外指令，或显式运行链接程序来链接库。早期的 C 和 C++ 编译器不会自动搜索所有库进行链接。细节因系统而异，因此你需要查阅手册或咨询当地专家，以了解确切需要什么。

### #include 可能不够

有些人会告诉你，#include 指令不是由编译器处理，而是由预处理器处理。他们是对的，但这种区别更多是文字游戏，而不是你需要关心的事情。在几乎所有编译器中，预处理器在你编译程序时会自动调用。

显示 4.2 描述了一些预定义函数；附录 4 描述了更多预定义函数。请注意，绝对值函数 abs 和 labs 位于头文件为 cstdlib 的库中，因此任何使用这两个函数之一的程序都必须包含以下指令：

```
#include <cstdlib>
```
