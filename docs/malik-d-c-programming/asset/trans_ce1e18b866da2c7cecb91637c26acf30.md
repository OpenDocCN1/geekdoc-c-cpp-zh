

## 示例 3-8

```
//Input Failure program
#include <iostream>
#include <string>
using namespace std;
int main()
{
    string name;
    int age = 0;
    int weight = 0;
    double height = 0.0;
    cout << "Line 5: Enter name, age, weight, and "
         << "height: ";
    cin >> name >> age >> weight >> height;
    cout << endl;
    cout << "Line 8: Name: " << name << endl;
    cout << "Line 9: Age: " << age << endl;
    cout << "Line 10: Weight: " << weight << endl;
    cout << "Line 11: Height: " << height << endl;
    return 0;
}
```

示例运行：在这些示例运行中，用户输入被高亮显示。

### 示例运行 1

第 5 行：输入姓名、年龄、体重和身高：Sam 35 q56 6.2
第 8 行：姓名：Sam
第 9 行：年龄：35
第 10 行：体重：0
第 11 行：身高：0

第 1、2、3 和 4 行的语句声明了变量 name、age、weight 和 height，并初始化了变量 age、weight 和 height。第 5 行的语句提示用户输入一个人的姓名、年龄、体重和身高。第 6 行的语句将这些值分别输入到变量 name、age、weight 和 height 中。

在此示例运行中，第三个输入是 q56，cin 语句尝试将其输入到变量 weight。然而，输入 q56 以字符 'q' 开头，而 weight 是 int 类型的变量，因此 cin 进入失败状态。请注意，变量 weight 和 height 的打印值保持不变，如第 10 行和第 11 行语句的输出所示。

### 示例运行 2

第 5 行：输入姓名、年龄、体重和身高：Sam 35.0 156 6.2

第 8 行：姓名：Sam
第 9 行：年龄：35
第 10 行：体重：0
第 11 行：身高：0

在此示例运行中，将 Sam 输入 name、将 35 输入 age 后，第 6 行 cin 语句的读取在小数点处停止。接下来，cin 语句尝试将小数点输入到 weight，weight 是 int 变量。因此，输入流进入失败状态，weight 和 height 的值保持不变，如第 10 行和第 11 行语句的输出所示。

### clear 函数

当输入流进入失败状态时，系统会忽略使用该流的所有后续输入/输出。你可以使用流函数 clear 将输入流恢复到工作状态。

使用 clear 函数的语法是：

```
istreamVar.clear();
```

这里，istreamVar 是一个输入流变量，例如 cin。

在使用 clear 函数将输入流返回到工作状态后，你仍需要清除输入流中其余的垃圾数据。这可以通过使用 ignore 函数来完成。示例 3-9 说明了这种情况。

## 示例 3-9

```
//Input failure and the clear function

#include <iostream>
#include <string>

using namespace std;

int main()
{
    string name;       //Line 1
    int age = 0;       //Line 2
    int weight = 0;    //Line 3
    double height = 0.0; //Line 4

    cout << "Line 5: Enter name, age, weight, and " << "height: "; //Line 5
    cin >> name >> age >> weight >> height;
    cout << endl;
    //Line 6
    //Line 7
    cout << "Line 8: Name: " << name << endl;
    cout << "Line 9: Age: " << age << endl;
    cout << "Line 10: Weight: " << weight << endl;
    cout << "Line 11: Height: " << height << endl;
    //Line 8
    //Line 9
    //Line 10
    //Line 11
    cin.clear(); //Restore input stream; Line 12
    cin.ignore(200, '\n'); //Clear the buffer; Line 13
    cout << "\nLine 14: Enter name, age, weight, "
    << "and height: "; //Line 14
    cin >> name >> age >> weight >> height; //Line 15
    cout << endl; //Line 16
    cout << "Line 17: Name: " << name << endl; //Line 17
    cout << "Line 18: Age: " << age << endl; //Line 18
    cout << "Line 19: Weight: " << weight << endl; //Line 19
    cout << "Line 20: Height: " << height << endl; //Line 20
    return 0; //Line 21
}
```

### 示例运行

在此示例运行中，用户输入被高亮显示。

```
Line 5: Enter name, age, weight, and height: Sam 35 q56 6.2
Line 8: Name: Sam
Line 9: Age: 35
Line 10: Weight: 0
Line 11: Height: 0
Line 14: Enter name, age, weight, and height: Sam 35 156 6.2
Line 17: Name: Sam
Line 18: Age: 35
Line 19: Weight: 156
Line 20: Height: 6.2
```

第 1、2、3 和 4 行的语句声明了变量 name、age、weight 和 height，并初始化了变量 age、weight 和 height。第 5 行的语句提示用户输入一个人的姓名、年龄、体重和身高。第 6 行的语句将这些值分别输入到变量 name、age、weight 和 height 中。

与示例 3-8 类似，当 cin 语句尝试将 q56 输入到 weight 时，它进入失败状态。第 12 行的语句通过使用 clear 函数恢复输入流，第 13 行的语句忽略其余的输入。第 14 行的语句再次提示用户输入一个人的姓名、年龄、体重和身高；第 15 行的语句将这些值分别存储在 name、age、weight 和 height 中。接下来，第 17 行到第 20 行的语句输出 name、age、weight 和 height 的值。

## 输出和格式化输出

除了编写高效的程序之外，生成所需的输出是程序员的最高优先事项之一。第 2 章简要介绍了在标准输出设备上生成输出所涉及的过程。更准确地说，你学习了如何使用插入运算符 << 和操纵符 endl 在标准输出设备上显示结果。

然而，输出远不止于显示结果。有时，浮点数必须以特定方式输出。例如，支票必须打印到两位小数，而科学实验的结果可能要求输出六位、七位，甚至可能是十位小数的浮点数。此外，你可能希望将数字对齐到特定列，或用除空格以外的字符填充字符串和数字之间的空白。例如，在准备目录时，章节标题和页码之间的空格可能需要用点或短划线填充。在本节中，你将学习各种输出函数和操纵符，它们允许你以所需的方式格式化输出。

回顾 cout 与插入运算符 << 连用时的语法是：

```
cout << expression or manipulator << expression or manipulator...;
```

这里，expression 被求值，其值被打印，而 manipulator 用于格式化输出。你迄今为止使用的最简单的操纵符是 endl，它用于将插入点移动到下一行的开头。

其他值得关注的输出操纵符包括 setprecision、fixed、showpoint 和 setw。接下来的几个节将描述这些操纵符。

### setprecision 操纵符

你使用操纵符 setprecision 来控制浮点数的输出。通常，浮点数的默认输出是科学计数法。一些集成开发环境（IDE）可能最多使用六位小数作为浮点数的默认输出。然而，在打印员工的支票时，所需的输出最多为两位小数。要将浮点数输出打印到两位小数，你使用 setprecision 操纵符将精度设置为 2。

setprecision 操纵符的一般语法是：

```
setprecision(n)
```

其中 n 是小数位数。

你将 setprecision 操纵符与 cout 和插入运算符一起使用。例如，语句：

```
cout << setprecision(2);
```

将小数的输出格式化为两位小数，直到类似的后续语句更改精度。请注意，小数位数或精度值作为参数传递给 setprecision。

要使用操纵符 setprecision，程序必须包含头文件 iomanip。因此，需要以下 include 语句：

```
#include <iomanip>
```

### fixed 操纵符

为了进一步控制浮点数的输出，你可以使用其他操纵符。要以固定小数格式输出浮点数，你使用操纵符 fixed。以下语句在标准输出设备上将浮点数的输出设置为固定小数格式：

`cout << fixed;`

在前面的语句执行后，所有浮点数都以固定小数格式显示，直到禁用操纵符 fixed。你可以通过使用流成员函数 unsetf 来禁用操纵符 fixed。例如，要在标准输出设备上禁用操纵符 fixed，你使用以下语句：

```
cout.unsetf(ios::fixed);
```

禁用操纵符 fixed 后，浮点数的输出将恢复到默认设置。操纵符 scientific 用于以科学格式输出浮点数。

> 注意 在某些编译器上，语句 `cout << fixed;` 和 `cout << scientific;` 可能无法工作。在这种情况下，你可以使用 `cout.setf(ios::fixed);` 代替 `cout << fixed;`，并使用 `cout.setf(ios::scientific);` 代替 `cout << scientific;`。

以下示例展示了操纵符 scientific 和 fixed 在不使用操纵符 setprecision 的情况下如何工作。

### 示例 3-10

```
//Example: scientific and fixed
#include <iostream>
using namespace std;

