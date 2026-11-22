
数组的大小可以通过将单个元素的大小乘以数组中的元素数量来计算。表 1 显示了各种数组的典型大小。

| 数组定义 | 元素数量 | 每个元素的大小 | 数组的大小 |
|---|---|---|---|
| char letters[25]; | 25 | 1 字节 | 25 字节 |
| short rings[100]; | 100 | 2 字节 | 200 字节 |
| int miles[84]; | 84 | 4 字节 | 336 字节 |
| float temp[12]; | 12 | 4 字节 | 48 字节 |
| double distance[1000]; | 1000 | 8 字节 | 8000 字节 |

## 2 访问数组元素

概念：数组的各个元素被分配唯一的下标。这些下标用于访问元素。

尽管整个数组只有一个名称，但元素可以作为单独的变量来访问和使用。之所以可能，是因为每个元素都被分配一个称为下标的数字。下标用作索引，以定位数组中的特定元素。第一个元素被分配下标 0，第二个元素被分配 1，依此类推。数组 hours 中的六个元素将具有 0 到 5 的下标。如图 4 所示。

![](img/ea048bc65e8ee21d98a0fbb890f80641_382_0.png)

> **注意：** C++ 中的下标编号始终从零开始。数组中最后一个元素的下标比数组中的元素总数少一。这意味着图 4 所示的数组中，元素 hours[6] 不存在。hours[5] 是数组中的最后一个元素。

数组 hours 中的每个元素，通过其下标访问时，可以作为短变量使用。以下是将数字 20 存储在数组第一个元素中的语句示例：

```
hours[0] = 20;
```

> **注意：** 表达式 `hours[0]` 读作“hours 下标零”。你会将这条赋值语句读作“hours 下标零被赋值为二十。”

图 5 显示了语句将 20 赋值给 `hours[0]` 后数组 `hours` 的内容。

### 图 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_383_0.png)

> **注意：** 由于数组的其他元素未赋值，将使用问号来指示这些元素的内容未知。如果数组定义为全局，则其所有元素默认初始化为零。但是，局部数组没有默认初始化值。

以下语句将整数 30 存储在 `hours[3]` 中。

```
hours[3] = 30;
```

图 6 显示了上一条语句执行后数组的内容：

### 图 6

![](img/ea048bc65e8ee21d98a0fbb890f80641_383_1.png)

> **注意：** 理解数组大小说明符和下标之间的区别。数组定义中方括号内的数字是大小说明符。赋值语句或任何处理数组内容的语句中方括号内的数字是下标。

### 输入和输出数组内容

数组元素可以像任何其他变量一样与 `cin` 和 `cout` 对象一起使用。程序 1 显示了数组 `hours` 用于存储和显示用户输入的值。

### 程序 1

```
// This program asks for the number of hours worked
// by six employees. It stores the values in an array.
// #include <iostream>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 6;
   int hours[NUM_EMPLOYEES];

   // Get the hours worked by each employee.
   cout << "Enter the hours worked by "
        << NUM_EMPLOYEES << " employees: ";
   cin >> hours[0];
   cin >> hours[1];
   cin >> hours[2];
   cin >> hours[3];
   cin >> hours[4];
   cin >> hours[5];

   // Display the values in the array.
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

### 程序输出，示例输入以粗体显示

请输入 6 名员工的工作时间：20 12 40 30 30 15 [Enter]
您输入的工作时间为：20 12 40 30 30 15

图 7 显示了数组 hours 的内容，其中包含上面示例输出中用户输入的值。

### 图 7

![](img/ea048bc65e8ee21d98a0fbb890f80641_384_0.png)

尽管数组定义的大小说明符必须是常量或字面量，但下标数字可以存储在变量中。这使得可以使用循环“遍历”整个数组，对每个元素执行相同的操作。例如，查看以下代码：

```
const int ARRAY_SIZE = 5;
int numbers[ARRAY_SIZE];

for (int count = 0; count < ARRAY_SIZE; count++)
    numbers[count] = 99;
```

此代码首先定义一个名为 ARRAY_SIZE 的常量 int 并将其初始化为值 5。然后它定义一个名为 numbers 的 int 数组，使用 ARRAY_SIZE 作为大小说明符。结果，numbers 数组将有五个元素。for 循环使用名为 count 的计数器变量。该循环将迭代五次，在循环迭代期间，count 变量将取 0 到 4 的值。

请注意，循环内的语句使用 count 变量作为下标。它将 99 赋值给 numbers[count]。在第一次迭代期间，99 被赋值给 numbers[0]。在下一次迭代期间，99 被赋值给 numbers[1]。此过程持续进行，直到 99 被赋值给数组的所有元素。图 8 说明循环的初始化、测试和更新表达式已编写，以便循环以有效的下标值（0 到 4）开始和结束计数器变量。这确保了循环体中仅使用有效下标。

![](img/ea048bc65e8ee21d98a0fbb890f80641_385_0.png)

程序 1 可以通过使用两个 for 循环来简化：一个用于将值输入数组，另一个用于显示数组的内容。如程序 2 所示。

### 程序 2

```
1 // This program asks for the number of hours worked
2 // by six employees. It stores the values in an array.
3 #include <iostream>
4 using namespace std;
5

int main()
{
   const int NUM_EMPLOYEES = 6; // Number of employees
   int hours[NUM_EMPLOYEES]; // Each employee's hours
   int count; // Loop counter

   // Input the hours worked.
   for (count = 0; count < NUM_EMPLOYEES; count++)
   {
      cout << "Enter the hours worked by employee "
           << (count + 1) << ": ";
      cin >> hours[count];
   }

   // Display the contents of the array.
   cout << "The hours you entered are:";
   for (count = 0; count < NUM_EMPLOYEES; count++)
      cout << " " << hours[count];
   cout << endl;
   return 0;
}
```

### 程序输出，示例输入以粗体显示

请输入员工 1 的工作时间：20 [Enter]
请输入员工 2 的工作时间：12 [Enter]
请输入员工 3 的工作时间：40 [Enter]
请输入员工 4 的工作时间：30 [Enter]
请输入员工 5 的工作时间：30 [Enter]
请输入员工 6 的工作时间：15 [Enter]
您输入的工作时间为：20 12 40 30 30 15

第 13 到 18 行的第一个 for 循环提示用户输入每位员工的工作时间。仔细看看第 15 到 17 行：

```
cout << "Enter the hours worked by employee "
     << (count + 1) << ": ";
cin >> hours[count];
```

请注意，cout 语句使用表达式 count + 1 来显示员工编号，但 cin 语句使用 count 作为数组下标。这是因为员工编号 1 的工作时间存储在 hours[0] 中，员工编号 2 的工作时间存储在 hours[1] 中，依此类推。

第 22 到 23 行的循环也使用 count 变量遍历数组，显示每个元素。

**注意：** 您可以使用任何整数表达式作为数组下标。例如，程序 2 中的第一个循环可以这样写：

```
for (count = 1; count <= NUM_EMPLOYEES; count++)
{
    cout << "Enter the hours worked by employee "
         << count << ": ";
    cin >> hours[count - 1];
}
```

在此代码中，cin 语句使用表达式 count - 1 作为下标。

将数据输入数组通常必须一次一个元素地进行。例如，以下 cin 语句不会将数据输入到 hours 数组中：

```
cin >> hours; // Wrong! This will NOT work.
```

相反，您必须使用多个 cin 语句将数据读入每个数组元素，或使用循环遍历数组，将数据读入其元素。同样，输出数组的内容通常也必须一次一个元素地进行。例如，以下 cout 语句不会显示 hours 数组的内容：

```
cout << hours; // Wrong! This will NOT work.
```

相反，您必须分别输出数组的每个元素。

### 将文件数据读入数组

将文件内容读入数组非常简单：打开文件并使用循环从文件中读取每个项目，将每个项目存储在数组元素中。循环应一直迭代，直到数组填满或到达文件末尾。程序 3 通过打开一个存储有 10 个数字的文件，然后将文件内容读入数组来演示。

### 程序 3

```
// This program reads data from a file into an array.
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    const int ARRAY_SIZE = 10; // Array size
    int numbers[ARRAY_SIZE]; // Array with 10 elements
    int count = 0; // Loop counter variable
    ifstream inputFile; // Input file stream object
    // Open the file.
    inputFile.open("TenNumbers.txt");
```
