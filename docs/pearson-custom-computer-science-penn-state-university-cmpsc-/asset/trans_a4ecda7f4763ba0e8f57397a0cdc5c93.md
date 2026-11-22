

```cpp
// Read the numbers from the file into the array.
while (count < ARRAY_SIZE && inputFile >> numbers[count])
    count++;
// Close the file.
inputFile.close();
// Display the numbers read:
cout << "The numbers are: ";
for (count = 0; count < ARRAY_SIZE; count++)
    cout << numbers[count] << " ";
cout << endl;
return 0;
}
```

### 程序输出

The numbers are: 101 102 103 104 105 106 107 108 109 110

第 17 行和第 18 行的 while 循环从文件中读取项目，并将它们分配给 numbers 数组的元素。请注意，循环测试两个由 && 运算符连接的布尔表达式：

- 第一个表达式是 count < ARRAY_SIZE。此表达式的目的是防止循环在数组末尾之后写入。如果表达式为 true，则测试第二个布尔表达式。但是，如果此表达式为 false，则循环停止。
- 第二个表达式是 inputFile >> numbers[count]。此表达式从文件中读取一个值，并将其存储在 numbers[count] 数组元素中。如果从文件中成功读取值，则表达式为 true 且循环继续。但是，如果无法从文件中读取值，则表达式为 false 且循环停止。

每次循环迭代时，它在第 18 行递增 count。

## 将数组内容写入文件

将数组内容写入文件也是一件简单的事。使用循环遍历数组的每个元素，将其内容写入文件。程序 4 演示了这一点。

### 程序 4

```cpp
// This program writes the contents of an array to a file.
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    const int ARRAY_SIZE = 10; // Array size
    int numbers[ARRAY_SIZE]; // Array with 10 elements
    int count; // Loop counter variable
    ofstream outputFile; // Output file stream object

    // Store values in the array.
    for (count = 0; count < ARRAY_SIZE; count++)
       numbers[count] = count;

    // Open a file for output.
    outputFile.open("SavedNumbers.txt");

    // Write the array contents to the file.
    for (count = 0; count < ARRAY_SIZE; count++)
       outputFile << numbers[count] << endl;

    // Close the file.
    outputFile.close();

    // That's it!
    cout << "The numbers were saved to the file.\n ";
    return 0;
}
```

### 程序输出

The numbers were saved to the file.

### 文件 SavedNumbers.txt 的内容

- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9

## C++ 中没有边界检查

概念：C++ 不会阻止你覆写数组的边界。

C++ 是一种流行的语言，供需要编写快速、高效代码的软件开发人员使用。为了提高运行时效率，C++ 不提供许多其他语言中常见的防止不安全内存访问的保护措施。例如，C++ 不执行数组边界检查。这意味着你可以编写带有超出特定数组边界的下标的程序。程序 5 演示了此功能。

警告！在编译和运行程序 5 之前请三思。该程序将尝试写入数组外部的内存区域。这是一个无效操作，很可能会导致程序崩溃。

### 程序 5

```cpp
// This program unsafely accesses an area of memory by writing
// values beyond an array's boundary.
// WARNING: If you compile and run this program, it could crash.
#include <iostream>
using namespace std;

int main()
{
	const int SIZE = 3; // Constant for the array size
	int values[SIZE]; // An array of 3 integers
	int count; // Loop counter variable

	// Attempt to store five numbers in the three-element array.
	cout << "I will store 5 numbers in a 3-element array!\n";
	for (count = 0; count < 5; count++)
		values[count] = 100;

	// If the program is still running, display the numbers.
	cout << "If you see this message, it means the program\n";
	cout << "has not crashed! Here are the numbers:\n";
	for (count = 0; count < 5; count++)
		cout << values[count] << endl;
	return 0;
}
```

values 数组有三个整数元素，下标分别为 0、1 和 2。但是，循环将数字 100 存储在元素 0、1、2、3 和 4 中。下标为 3 和 4 的元素不存在，但 C++ 允许程序写入数组边界之外，仿佛这些元素存在一样。图 9 描绘了程序开始执行时数组在内存中的设置方式，以及循环在数组边界之外写入数据时发生的情况。

![](img/ea048bc65e8ee21d98a0fbb890f80641_391_0.png)

![](img/ea048bc65e8ee21d98a0fbb890f80641_391_1.png)

虽然 C++ 程序速度快且高效，但缺乏数组边界检查等保护措施通常证明是一件坏事。C++ 程序员很容易犯粗心的错误，允许程序访问本应禁止访问的内存区域。你必须始终确保，每当你给数组元素赋值时，值都写在数组的边界内。

## 注意防止 off-by-one 错误

在使用数组时，常见的一种错误是 off-by-one 错误。这个错误很容易犯，因为数组下标从 0 开始而不是 1。例如，请看以下代码：

```cpp
// This code has an off-by-one error.
const int SIZE = 100;
int numbers[SIZE];
for (int count = 1; count <= SIZE; count++)
   numbers[count] = 0;
```

此代码的意图是创建一个包含 100 个元素的整数数组，并将值 0 存储在每个元素中。但是，此代码存在 off-by-one 错误。循环使用其计数器变量 count 作为 numbers 数组的下标。在循环执行期间，变量 count 取值为 1 到 100，而应取值为 0 到 99。结果，第一个元素（位于下标 0）被跳过。此外，循环在最后一次迭代时尝试使用 100 作为下标。因为 100 是无效下标，程序将在数组边界之外写入数据。

## 检查点

- 1 定义以下数组：
  - A) empNums，一个包含 100 个元素的 int 数组
  - B) payRates，一个包含 25 个元素的 float 数组
  - C) miles，一个包含 14 个元素的 long 数组
  - D) cityName，一个包含 26 个元素的 string 对象数组
  - E) lightYears，一个包含 1,000 个元素的 double 数组

- 2 以下数组定义有什么问题？
  ```cpp
  int readings[-1];
  float measurements[4.5];
  int size;
  string names[size];
  ```

- 3 在包含四个元素的 double 数组中，有效的下标值是什么？

- 4 数组的大小说明符和下标有什么区别？

- 5 什么是“数组边界检查”？C++ 执行它吗？

- 6 以下代码的输出是什么？
  ```cpp
  int values[5], count;
  for (count = 0; count < 5; count++)
  values[count] = count + 1;
  for (count = 0; count < 5; count++)
  cout << values[count] << endl;
  ```

- 7 以下程序骨架包含一个名为 fish 的 20 元素 int 数组。完成后，程序应询问渔夫 1 到 20 各捕获了多少条鱼，并将这些数据存储在数组中。完成该程序。
  ```cpp
  #include <iostream>
  using namespace std;
  int main()
  {
  const int NUM_FISH = 20;
  int fish[NUM_FISH];
  // You must finish this program. It should ask how
  // many fish were caught by fishermen 1-20, and
  // store this data in the array fish.
  return 0;
  }
  ```

## 数组初始化

概念：定义数组时可以对其进行初始化。

与普通变量一样，C++ 允许你在创建数组时初始化其元素。这是一个示例：

```cpp
const int MONTHS = 12;
int days[MONTHS] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
```

## 数组

大括号内并用逗号分隔的一系列值称为 _初始化列表_。这些值按其在列表中出现的顺序存储在数组元素中。（第一个值 31 存储在 days[0]，第二个值 28 存储在 days[1]，以此类推。）图 10 显示了初始化后数组的内容。

### 图 10

| 下标 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | 31 | 28 | 31 | 30 | 31 | 30 | 31 | 31 | 30 | 31 | 30 | 31 |

程序 6 演示了如何初始化数组。

```cpp
// This program displays the number of days in each month.
#include <iostream>
using namespace std;

int main()
{
   const int MONTHS = 12;
   int days[MONTHS] = { 31, 28, 31, 30,
                        31, 30, 31, 31,
                        30, 31, 30, 31};

   for (int count = 0; count < MONTHS; count++)
   {
      cout << "Month " << (count + 1) << " has ";
      cout << days[count] << " days.\n";
   }
   return 0;
}
```

### 程序输出

Month 1 has 31 days.
Month 2 has 28 days.
Month 3 has 31 days.
Month 4 has 30 days.
Month 5 has 31 days.
Month 6 has 30 days.
Month 7 has 31 days.
Month 8 has 31 days.
Month 9 has 30 days.
Month 10 has 31 days.
Month 11 has 30 days.
Month 12 has 31 days.

