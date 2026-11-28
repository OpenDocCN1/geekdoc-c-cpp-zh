

数组的工作方式类似于一个变量，可以存储一组值，所有值的类型相同。这些值存储在连续的内存位置中。以下是整数数组的定义：

```
int hours[6];
```

此数组的名称为 hours。括号内的数字是数组的大小说明符。它指示数组可以容纳的元素（或值）的数量。hours 数组可以存储六个元素，每个元素都是一个整数。如图 8-2 所示。

图 8-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_530_0.png)

数组的大小说明符必须是一个值大于零的常量整数表达式。它可以是字面量，如前面的示例所示，也可以是命名常量，如下所示：

```
const int SIZE = 6;
int hours[SIZE];
```

可以定义任何数据类型的数组。以下都是有效的数组定义：

```
float temperature[100]; // Array of 100 floats
char letter[26]; // Array of 26 characters
double size[1200]; // Array of 1200 doubles
string name[10]; // Array of 10 string objects
```

### 数组的内存要求

数组所占用的内存量取决于数组的数据类型和元素的数量。此处定义的 age 数组是一个存储六个 short int 值的数组。

```
short age[6];
```

在典型的 PC 上，short int 占用 2 字节内存，因此 age 数组将占用 12 字节。如图 8-3 所示。

图 8-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_530_1.png)

数组的大小可以通过存储单个元素所需的字节数乘以数组中的元素数量来计算。表 8-1 显示了典型系统上各种数组的大小。

表 8-1 数组大小说明符示例

| 数组声明 | 元素数量 | 每个元素的大小 | 数组的大小 |
| :--- | :--- | :--- | :--- |
| `char letter[26];` | 26 | 1 字节 | 26 字节 |
| `short ring[100];` | 100 | 2 字节 | 200 字节 |
| `int mile[84];` | 84 | 4 字节 | 336 字节 |
| `float temp[12];` | 12 | 4 字节 | 48 字节 |
| `double distance[1000];` | 1000 | 8 字节 | 8,000 字节 |

### 8.2 访问数组元素

**概念：** 数组的各个元素被分配唯一的下标。这些下标用于访问元素。

尽管整个数组只有一个名称，但其元素可以像单独的变量一样被访问和使用。之所以可能，是因为每个元素都被分配一个称为*下标*的数字。下标用作索引，以定位数组中的特定元素。第一个元素被分配下标 0，第二个元素被分配下标 1，依此类推。前一节中定义的 hours 数组的六个元素的下标将为 0 到 5。如图 8-4 所示。

![](img/34e6087a6b084e502c9233c5b61bc3ee_531_0.png)

> **注意：** C++ 中的下标编号始终从零开始。数组中最后一个元素的下标比数组中的元素总数少一。这意味着在图 8-4 所示的数组中，元素 `hours[6]` 不存在。数组中的最后一个元素是 `hours[5]`。

hours 数组中的每个元素，通过其下标访问时，可以作为 `int` 变量使用。以下是将数字 20 存储在数组第一个元素中的语句示例：

```
hours[0] = 20;
```

> **注意：** 表达式 `hours[0]` 读作“hours 下标零”。你会将这条赋值语句读作“hours 下标零被赋值为二十。”

图 8-5 显示了该语句将 20 赋值给 hours[0] 后 hours 数组的内容。

图 8-5

![](img/34e6087a6b084e502c9233c5b61bc3ee_532_0.png)

> 注意：由于数组的其他元素未赋值，因此使用问号表示这些元素的内容未知。如果全局定义了一个存储数值的数组，则其所有元素默认初始化为零。但是，局部数组没有默认初始化值。

以下语句将整数 30 存储在 hours[3] 中。请注意，这是数组的第四个元素。

```
hours[3] = 30;
```

该语句执行后，图 8-6 显示了数组的内容。

图 8-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_532_1.png)

> 注意：理解数组大小说明符与下标之间的区别非常重要。数组定义中括号内的数字是大小说明符。它指定数组容纳多少个元素。赋值语句或任何操作数组内容的语句中括号内的数字是下标。它指定正在访问哪个元素。

数组元素可以像其他变量一样通过赋值语句接收值。但是，整个数组不能一次为其所有元素赋值。假定已定义以下两个数组。

```
int doctorA[5];    // Holds the number of patients seen by Dr. A
                       // on each of 5 days.
int doctorB[5];    // Holds the number of patients seen by Dr. B
                       // on each of 5 days.
```

以下都是合法的赋值语句。

```
doctorA[0] = 31;    // doctorA[0] now holds 31.
doctorA[1] = 40;    // doctorA[1] now holds 40.
doctorA[2] = doctorA[0]; // doctorA[2] now also holds 31.
doctorB[0] = doctorA[1]; // doctorB[0] now holds 40.
```

但是，以下语句不合法。

```
doctorA = 152;        // Illegal! An array as a whole may not
doctorB = doctorA;    // be assigned a value. This must be done
                      // one element at a time, using a subscript.
```

### 8.3 输入和显示数组内容

数组元素也可以使用 cin 对象读入信息，并使用 cout 对象显示其值，就像普通变量一样，只要一次只处理一个元素即可。程序 8-1 展示了上一节讨论的 hours 数组，用于存储和显示用户输入的值。

程序 8-1

```
// This program stores employee work hours in an int array.
#include <iostream>
using namespace std;

int main()
{
    const int NUM_EMPLOYEES = 6;
    int hours[NUM_EMPLOYEES];   // Holds hours worked for 6 employees

    // Input the hours worked by each employee
    cout << "Enter the hours worked by " << NUM_EMPLOYEES
         << " employees: ";
    cin >> hours[0];
    cin >> hours[1];
    cin >> hours[2];
    cin >> hours[3];
    cin >> hours[4];
    cin >> hours[5];

    // Display the contents of the array
    cout << "The hours you entered are:";
    cout << " " << hours[0];
    cout << " " << hours[1];
    cout << " " << hours[2];
    cout << " " << hours[3];
    cout << " " << hours[4];
    cout << " " << hours[5] << endl;
    return 0;
}
```

程序输出，示例输入以粗体显示

输入 6 名员工的工作时间：**20 12 40 30 30 15**[Enter]
您输入的工作时间为：20 12 40 30 30 15

图 8-7 显示了用户为程序 8-1 输入的示例值的 hours 数组内容。

图 8-7

| hours[0] | hours[1] | hours[2] | hours[3] | hours[4] | hours[5] |
|---|---|---|---|---|---|
| 20 | 12 | 40 | 30 | 30 | 15 |

尽管大多数 C++ 编译器要求数组定义的大小说明符必须是常量或字面量，但下标数字可以存储在变量中。这使得可以使用循环“遍历”整个数组，对每个元素执行相同的操作。例如，可以通过使用两个循环来简化程序 8-1：一个循环用于将值输入数组，另一个循环用于显示数组内容。如程序 8-2 所示。

程序 8-2

```
// This program stores employee work hours in an int array. It uses
// one loop to input the hours and another loop to display them.
#include <iostream>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 6;
   int hours[NUM_EMPLOYEES];   // Holds hours worked for 6 employees
   int count;                  // Loop counter

   // Input the hours worked by each employee
   cout << "Enter the hours worked by " << NUM_EMPLOYEES
        << " employees: ";
   for (count = 0; count < NUM_EMPLOYEES; count++)
      cin >> hours[count];

   // Display the contents of the array
   cout << "The hours you entered are:";
   for (count = 0; count < NUM_EMPLOYEES; count++)
      cout << " " << hours[count];

   cout << endl;
   return 0;
}
```

程序输出，示例输入以粗体显示

输入 6 名员工的工作时间：20 12 40 30 30 15[Enter]
您输入的工作时间为：20 12 40 30 30 15

