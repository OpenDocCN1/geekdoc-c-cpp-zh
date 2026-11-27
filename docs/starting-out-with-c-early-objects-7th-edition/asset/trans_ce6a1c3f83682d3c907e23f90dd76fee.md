

```cpp
// This program stores employee work hours in an int array.
#include <iostream>
using namespace std;

int main()
{
    const int NUM_EMPLOYEES = 6;
    int hours[NUM_EMPLOYEES]; // holds hours worked for 6 employees

    // Input hours worked by each employee.
    cout << "Enter the hours worked by ";
    cout << NUM_EMPLOYEES << " employees: ";
    cin >> hours[0] >> hours[1] >> hours[2];
    cin >> hours[3] >> hours[4] >> hours[5];

    // Display the contents of the array.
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

程序输出（示例输入以粗体显示）
```
Enter the hours worked by 6 employees: 20 12 40 30 50 15[Enter]
The hours you entered are: 20 12 40 30 50 15
```

### 图 8-7

| hours[0] | hours[1] | hours[2] | hours[3] | hours[4] | hours[5] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 20 | 12 | 40 | 30 | 50 | 15 |

尽管大多数 C++ 编译器要求数组定义的大小说明符必须是常量或字面量，但下标数字可以存储在变量中。这使得可以使用循环来“遍历”整个数组，对每个元素执行相同的操作。例如，可以通过使用两个 for 循环来简化程序 8-1：一个用于将值输入数组，另一个用于显示数组的内容。如程序 8-2 所示。

### 程序 8-2

```
1 # This program stores employee work hours in a list array. It uses
2 # two loops: one to input the hours and another for loop to display them.
3 # Filename: store_hours.py
4 # written by: starting out with python
5 
6 def main():
7 
8     # create a list NUM_EMPLOYEES = 6
9     # hold hours worked for 6 employees
10   hours = [0] * NUM_EMPLOYEES # list array
11 
12    # input the hours worked by each employee.
13    print('Enter the hours worked by', NUM_EMPLOYEES,
14          'employees: ')
15 
16    for index in range(NUM_EMPLOYEES):
17        print('hours', index, end=' ')
18        hours[index] = float(input())
19 
20    # Display the contents of the array
21    print('The hours you entered are:')
22    for index in range(NUM_EMPLOYEES):
23        print(hours[index])
24 
25 # call the main function.
26 if __name__ == '__main__':
27    main()
```

程序输出（示例输入以粗体显示）
```
Enter the hours worked by 6 employees: 10 20 10 40 30 10 [Enter]
The hours you entered are: 10 20 10 40 30 10
```

让我们更仔细地看一下程序 8-2。在第 9 行，hours 数组使用命名常量 NUM_EMPLOYEES 作为大小说明符来定义。这创建了一个包含六个元素的 hours 数组，从 hours[2] 到 hours[3]。在第 16 行和第 17 行，使用 for 循环向每个数组位置输入一个值。请注意，循环控制变量 count 也用作 hours 数组的下标。每次循环迭代时，count 都会有不同的值，因此会访问不同的数组元素。

因为 for 循环将 count 初始化为 0，所以第一次循环迭代时，用户输入的值会被读入 hours[0]。下次循环迭代时，count 等于 1，因此用户输入的值会被读入 hours[1]。此过程持续进行，直到最后一次迭代时 count 等于 5。最终的用户输入值会被读入 hours[5]。循环控制条件的编写方式是，当 count 达到 6 时，循环停止。

程序的第二个 for 循环出现在第 22 行和第 23 行。它的工作方式类似，只不过这个循环使用 count 来显示每个数组元素的值，而不是向每个数组元素读取值。在第 22 行，count 变量被重新初始化为 0，因此第一次循环迭代时，会显示存储在 hours[0] 中的值。下次循环迭代时，count 等于 1，因此会显示存储在 hours[1] 中的值。此过程持续进行，直到最后一次迭代时 count 等于 5，并显示存储在 hours[5] 中的值。

## 将数据从文件读入数组

在许多情况下，您需要从文件读取数据并将其存储在数组中。这个过程很简单，在大多数情况下最好使用循环来完成。循环的每次迭代都会从文件读取一项数据并将其存储在数组元素中。程序 8-3 修改了程序 8-2，以便从文件读取数据。

### 程序 8-3

```cpp
// This program reads employee work hours from a file and stores them
// in an array. It uses one for loop to input the hours and another
// to display them.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    const int MAX_EMPLOYEES = 6; // Max number of employees
    int hours[MAX_EMPLOYEES];    // Holds each employee's hours
    int count;                   // Loop counter
    ifstream inputFile;          // To read data from a file

    // Open the data file.
    inputFile.open("hours.dat");

    // Read the data into the array.
    if (!inputFile)
    {
        cout << "Error opening data file!\n";
        return 0;
    }

    // Input the hours worked by each employee
    for (count = 0; count < MAX_EMPLOYEES; count++)
        inputFile >> hours[count];
    inputFile.close();

    // Display the contents of the array
    cout << "The hours worked by each employee are:\n";
    for (count = 0; count < MAX_EMPLOYEES; count++)
        cout << "Employee " << (count + 1) << ": "
             << hours[count] << endl;
    return 0;
}
```

```
Program Output
The hours worked by each employee are
Employee 1: 10
Employee 2: 12
Employee 3: 16
Employee 4: 18
Employee 5: 20
Employee 6: 14
```

请注意在程序 8-3 中，当我们在第 29 行显示员工数据时，我们打印了 hours[count]，使用如下行：

```
cout << hours[count] << endl;
```

但是，当我们在第 28 行显示同一员工的编号时，我们给 count 加了 1，使用如下行：

```
cost = Employee * costPerHour * numHours;
```

这是因为员工 1 的数据存储在 hours[0] 中，员工 2 的数据存储在 hours[1] 中，以此类推。因为数组下标可以是任何整数表达式，我们也可以这样编写显示输出的循环：

```
// hours = 1; hours = 2; hours = 3; hours = 4;
// cost = Employee * costPerHour * numHours;
// cost = hours[0] * costPerHour * numHours;
// cost = hours[1] * costPerHour * numHours;
```

请注意在所有这些示例中，hours 数组的内容都是一次输入和显示一个元素。以下语句是不正确的：

```
cin >> hours;        // Read hours
cost = costPerHour;   // Compute cost
details = hours;      // Incorrect!
```

只有当数组在字符串中时，才能将整个数组作为单个值来输入或显示。C 字符串在第 2 章和第 12 章中讨论。字符串是贯穿全文使用的对象，将在第 8.5 节中进一步介绍。

## 将数组内容写入文件

将数组内容写入文件也是一件简单的事情。首先，像在第 3 章中学到的那样，打开一个由 ostream 对象指向的输出文件。然后，只需使用循环遍历数组的每个元素，就像我们在程序 8-3 的第 27 行到第 30 行中所做的那样，并将输出定向到文件而不是计算机屏幕。

## C++ 中没有边界检查

从历史上看，C++ 受欢迎的原因之一是它给予程序员处理计算机内存的自由。然而，这意味着其他语言中存在的许多安全措施在 C++ 中不存在，用于防止程序不安全地访问内存，或者在 C++ 中根本不存在。例如，C++ 不执行数组边界检查。这意味着您可能会编写一个程序，意外地允许数组的下标超出其边界，从而导致严重错误。接下来会发生什么取决于您的系统如何管理内存。在许多系统上，这会导致附近的其他变量的内容被覆盖，丢失其正确值。在某些系统上，甚至可能导致计算机崩溃。

程序 8-4 演示了当数组下标越界时在作者计算机上会发生什么。它显示，存储到一个数组位置的数据可能会意外覆盖另一个数组中的数据。在第 10 行，展示了在定义数组时如何用数据初始化数组。此技术将在下一节中进一步讨论。

### 程序 8-4


