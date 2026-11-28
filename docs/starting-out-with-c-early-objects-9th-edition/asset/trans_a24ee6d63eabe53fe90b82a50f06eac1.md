

数组的大小可以通过存储单个元素所需的字节数乘以数组中元素的数量来计算。表 8-1 显示了典型系统上各种数组的大小。

### 表 8-1 示例数组大小说明符

| 数组声明 | 元素数量 | 每个元素的大小 | 数组的大小 |
|---|---|---|---|
| char letter[26]; | 26 | 1 字节 | 26 字节 |
| short ring[100]; | 100 | 2 字节 | 200 字节 |
| int mile[84]; | 84 | 4 字节 | 336 字节 |
| float temp[12]; | 12 | 4 字节 | 48 字节 |
| double distance[1000]; | 1000 | 8 字节 | 8,000 字节 |

## 8.2 访问数组元素

概念：数组的各个元素被分配唯一的下标。这些下标用于访问元素。

尽管整个数组只有一个名称，但其元素可以作为单独的变量来访问和使用。之所以可能，是因为每个元素都被分配一个称为下标的数字。下标用作索引，以定位数组中的特定元素。第一个元素被分配下标 0，第二个元素被分配 1，依此类推。前一节中我们定义的 hours 数组的六个元素将具有 0 到 5 的下标。图 8-4 显示了这一点。

### 图 8-4

![](img/b0fd593dc94af7459b788a558d2ae110_543_0.png)

> **注意：** C++ 中的下标编号始终从零开始。数组中最后一个元素的下标比数组中的元素总数少一。这意味着在图 8-4 所示的数组中，元素 hours[6] 不存在。数组中的最后一个元素是 hours[5]。

hours 数组中的每个元素，在通过其下标访问时，可以作为 int 变量使用。以下是将数字 20 存储在数组第一个元素中的语句示例：

```
hours[0] = 20;
```

> **注意：** 表达式 hours[0] 读作“hours 下标零”。你会将这条赋值语句读作“hours 下标零被赋值为二十。”

图 8-5 显示了该语句将 20 赋值给 hours[0] 后 hours 数组的内容。

### 图 8-5

![](img/b0fd593dc94af7459b788a558d2ae110_544_0.png)

> **注意：** 因为数组的其他元素尚未赋值，所以使用问号来指示这些元素的内容未知。如果全局定义了一个保存数值的数组，则其所有元素默认初始化为零。但是，局部数组没有默认初始化值。

以下语句将整数 30 存储在 hours[3] 中。请注意，这是第四个数组元素。

```
hours[3] = 30;
```

### 图 8-6

![](img/b0fd593dc94af7459b788a558d2ae110_544_1.png)

> **注意：** 理解数组大小说明符和下标之间的区别很重要。数组定义中方括号内的数字是大小说明符。它指定数组包含多少个元素。赋值语句或任何处理数组内容的语句中方括号内的数字是下标。它指定正在访问哪个元素。

数组元素可以像其他变量一样通过赋值语句接收值。但是，整个数组不能一次为其所有元素赋值。假设已定义以下两个数组。

```cpp
int doctorA[5]; // Holds the number of patients seen by Dr. A
              // on each of 5 days.
int doctorB[5]; // Holds the number of patients seen by Dr. B
              // on each of 5 days.
```

以下都是合法的赋值语句。

```cpp
doctorA[0] = 31; // doctorA[0] now holds 31.
doctorA[1] = 40; // doctorA[1] now holds 40.
doctorA[2] = doctorA[0]; // doctorA[2] now also holds 31.
doctorB[0] = doctorA[1]; // doctorB[0] now holds 40.
```

但是，以下语句不合法。

```cpp
doctorA = 152;  // Illegal! An array as a whole may not
                // be assigned a value. This must be done
                // one element at a time, using a subscript.
doctorB = doctorA;
```

## 8.3 输入和显示数组数据

数组元素也可以使用 cin 对象读入信息，并使用 cout 对象显示其值，就像普通变量一样，只要一次只处理一个元素。程序 8-1 展示了上一节讨论的 hours 数组，用于存储和显示用户输入的值。

### 程序 8-1

```
1 // This program stores employee work hours in an int array.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 const int NUM_EMPLOYEES = 6;
8 int hours[NUM_EMPLOYEES]; // Holds hours worked for 6 employees
9
10 // Input the hours worked by each employee
11 cout << "Enter the hours worked by " << NUM_EMPLOYEES
12 << " employees: ";
13 cin >> hours[0];
14 cin >> hours[1];
15 cin >> hours[2];
16 cin >> hours[3];
17 cin >> hours[4];
18 cin >> hours[5];
19
20 // Display the contents of the array
21 cout << "The hours you entered are:";
22 cout << " " << hours[0];
23 cout << " " << hours[1];
24 cout << " " << hours[2];
25 cout << " " << hours[3];
26 cout << " " << hours[4];
27 cout << " " << hours[5] << endl;
28
29 return 0;
}
```

### 程序输出，示例输入以粗体显示

输入 6 名员工的工作时间：20 12 40 30 30 15[Enter]
您输入的时间为：20 12 40 30 30 15

图 8-7 显示了 hours 数组的内容，其中包含用户为程序 8-1 输入的示例值。

### 图 8-7

![](img/b0fd593dc94af7459b788a558d2ae110_546_0.png)

尽管大多数 C++ 编译器要求数组定义的大小说明符必须是常量或字面量，但下标数字可以存储在变量中。这使得可以使用循环“遍历”整个数组，对每个元素执行相同的操作。例如，程序 8-1 可以通过使用两个循环来简化：一个用于将值输入数组，另一个用于显示数组的内容。程序 8-2 展示了这一点。

### 程序 8-2

```
// This program stores employee work hours in an int array. It uses
// one loop to input the hours and another loop to display them.
#include <iostream>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 6;
   int hours[NUM_EMPLOYEES]; // Holds hours worked for 6 employees
   int count; // Loop counter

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

### 程序输出，示例输入以粗体显示

输入 6 名员工的工作时间：20 12 40 30 30 15[Enter]
您输入的时间为：20 12 40 30 30 15

让我们更仔细地看看程序 8-2。在第 9 行，hours 数组使用名为常量 NUM_EMPLOYEES 作为大小说明符来定义。这创建了一个包含六个元素的 hours 数组，即 hours[0] 到 hours[5]。在第 16 行和第 17 行，使用 for 循环将值输入到每个数组位置。请注意，count（循环控制变量）也用作 hours 数组的下标。每次循环迭代时，count 都会有不同的值，因此会访问不同的数组元素。

因为 for 循环将 count 初始化为 0，所以第一次循环迭代时，用户输入的值将读入 hours[0]。下次循环迭代时，count 等于 1，因此这次用户输入的值将读入 hours[1]。此过程持续进行，直到最后一次迭代，count 等于 5，最终用户输入的值被读入 hours[5]。for 循环的测试条件编写方式是，当 count 达到 NUM_EMPLOYEES（等于 6）时，循环将停止。

程序的第二个 for 循环出现在第 22 行和第 23 行。它的工作方式类似，只不过这个循环使用 cout 显示每个数组元素的值，而不是使用 cin 将值读入每个数组元素。在第 22 行，count 变量被重新初始化为 0，因此第一次循环迭代时，将显示存储在 hours[0] 中的值。下次循环迭代时，count 等于 1，因此这次将显示存储在 hours[1] 中的值。此过程持续进行，直到最后一次迭代，count 等于 5，并显示存储在 hours[5] 中的值。

## 将数据从文件读入数组

有时您需要从文件读取数据并将其存储在数组中。该过程很简单。只需打开文件。然后使用循环从文件中读取每个项目并将其存储在数组元素中。程序 8-3 修改了程序 8-2 以实现此功能。请注意，程序 8-3 第 23 行的 while 循环条件会导致循环仅在数组尚未填满且尚未到达文件末尾时进行迭代。程序 8-3 使用的 work.dat 文件，就像本章程序使用的所有数据输入文件一样，位于图书配套网站的第 8 章程序文件夹中。

### 程序 8-3

```
1 // This program reads employee work hours from a file
2 // and stores them in an int array. It uses one loop
3 // to input the hours and another to display them.
4 #include <iostream>
5 #include <fstream>
6 using namespace std;
7
8 int main()
9 {
10    const int NUM_EMPLOYEES = 6; // Sets number of employees
11    int hours[NUM_EMPLOYEES]; // Holds each employee's hours
12    int count = 0; // Loop control variable that counts
13             // how many data items have been read in
14    ifstream inputFile; // Input file stream object
15
16    // Open the data file.
17    inputFile.open("work.dat");
```

