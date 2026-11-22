

## 程序 17

```
// This program demonstrates an array being passed to a function.
#include <iostream>
using namespace std;

void showValues(int [], int); // Function prototype

int main()
{
   const int ARRAY_SIZE = 8;
   int numbers[ARRAY_SIZE] = {5, 10, 15, 20, 25, 30, 35, 40};

   showValues(numbers, ARRAY_SIZE);
   return 0;
}

/////////////////////////////////////////////////////////////////
// Definition of function showValue. *
// This function accepts an array of integers and *
// the array's size as its arguments. The contents *
// of the array are displayed. *
/////////////////////////////////////////////////////////////////
void showValues(int nums[], int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

## 程序输出

5 10 15 20 25 30 35 40

在程序 17 中，函数 showValues 在以下语句中被调用，该语句出现在第 12 行：
showValues(numbers, ARRAY_SIZE);

第一个参数是数组的名称。请记住，在 C++ 中，没有方括号和下标的数组名实际上是数组的起始地址。在此函数调用中，numbers 数组的地址作为第一个参数传递给函数。第二个参数是数组的大小。

在 showValues 函数中，numbers 数组的起始地址被复制到 nums 参数变量中。然后使用 nums 变量来引用 numbers 数组。图 14 说明了 numbers 数组和 nums 参数变量之间的关系。当显示 nums[0] 的内容时，实际上显示的是 numbers[0] 的内容。

## 图 14

![](img/ea048bc65e8ee21d98a0fbb890f80641_415_0.png)

> **注意：** 虽然 nums 不是引用变量，但它的工作方式类似于引用变量。

showValues 函数中的 nums 参数变量可以接受任何整数数组的地址，并可用于引用该数组。因此，我们可以通过传递数组名及其大小作为参数，使用 showValues 函数来显示任何整数数组的内容。程序 18 使用该函数来显示两个不同数组的内容。

## 程序 18

```
// This program demonstrates the showValues function being
// used to display the contents of two arrays.
//#include <iostream>
using namespace std;

void showValues(int [], int); // Function prototype

int main()
{
   const int SIZE1 = 8; // Size of set1 array
   const int SIZE2 = 5; // Size of set2 array
   int set1[SIZE1] = {5, 10, 15, 20, 25, 30, 35, 40};
   int set2[SIZE2] = {2, 4, 6, 8, 10};

   // Pass set1 to showValues.
   showValues(set1, SIZE1);

   // Pass set2 to showValues.
   showValues(set2, SIZE2);
   return 0;
}

//******************************************************************
// Definition of function showValues. *
// This function accepts an array of integers and *
// the array's size as its arguments. The contents *
// of the array are displayed. *
//******************************************************************
void showValues(int nums[], int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

## 程序输出

5 10 15 20 25 30 35 40
2 4 6 8 10

当引用变量用作参数时，它使函数能够访问原始参数。对引用变量所做的任何更改实际上都是对变量引用的参数执行的。数组参数的工作方式非常类似于引用变量。它们使函数能够直接访问原始数组。使用数组参数所做的任何更改实际上都是对用作参数的原始数组进行的。程序 19 中的函数 doubleArray 使用此功能来将数组中每个元素的内容加倍。

## 程序 19

```
// This program uses a function to double the value of
// each element of an array.
#include <iostream>
using namespace std;

// Function prototypes
void doubleArray(int [], int);
void showValues(int [], int);

int main()
{
   const int ARRAY_SIZE = 7;
   int set[ARRAY_SIZE] = {1, 2, 3, 4, 5, 6, 7};

   // Display the initial values.
   cout << "The array's values are:\n";
   showValues(set, ARRAY_SIZE);

   // Double the values in the array.
   doubleArray(set, ARRAY_SIZE);

   // Display the resulting values.
   cout << "After calling doubleArray the values are:\n";
   showValues(set, ARRAY_SIZE);

   return 0;
}
29 //**********************************************************************
30 // Definition of function doubleArray. *
31 // This function doubles the value of each element *
32 // in the array passed into nums. The value passed *
33 // into size is the number of elements in the array. *
34 //**********************************************************************
35 void doubleArray(int nums[], int size)
36 {
37 for (int index = 0; index < size; index++)
38 nums[index] *= 2;
39 }
40
41 //**********************************************************************
42 // Definition of function showValues. *
43 // This function accepts an array of integers and *
44 // the array's size as its arguments. The contents *
// of the array are displayed. *
46 //**********************************************************************
47 void showValues(int nums[], int size)
48 {
49 for (int index = 0; index < size; index++)
50 cout << nums[index] << " ";
51 cout << endl;
52 }
```

## 程序输出

数组的值为：
1 2 3 4 5 6 7
调用 doubleArray 后，值为：
2 4 6 8 10 12 14

## 使用 const 数组参数

有时你希望函数能够修改作为参数传递给它的数组的内容，有时则不希望。你可以通过在参数声明中使用 const 关键字来防止函数对数组参数进行更改。以下是之前所示的 showValues 函数的示例，该函数已重写为使用 const 数组参数：

```
void showValues(const int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

当数组参数声明为 const 时，函数不允许更改数组的内容。如果函数中的语句尝试修改数组，将发生错误

## 数组

将在编译时发生。作为预防措施，你应该在任何不打算修改其数组参数的函数中始终使用 const 数组参数。这样，如果你不小心在函数中编写修改数组的代码，函数将无法编译。

## 一些有用的数组函数

第 6 章向你介绍了诸如对数组求和以及查找数组中最高值和最低值等算法。现在你知道如何将数组作为参数传递给函数，你可以编写通用函数来执行这些操作。以下“聚光灯下”部分展示了一个示例。

![](img/ea048bc65e8ee21d98a0fbb890f80641_418_0.png)

## 聚光灯下：

## 处理数组

拉克莱尔博士在她的化学课上每学期给四次考试。学期结束时，她在计算平均分之前会删除每个学生的最低考试分数。她要求你编写一个程序，读取学生的四个考试分数作为输入，并计算去掉最低分后的平均分。以下是你开发的伪代码算法：

- 读取学生的四个考试分数。
- 计算分数的总和。
- 找到最低分。
- 从总和中减去最低分。这给出了调整后的总和。
- 将调整后的总和除以 3。这就是平均分。
- 显示平均分。

程序 20 显示了该程序，该程序是模块化的。与其一次性展示整个程序，不如先检查主函数，然后再分别检查每个附加函数。以下是程序的第一部分，包括主函数：

## 程序 20（主函数）

```cpp
// This program gets a series of test scores and
// calculates the average of the scores with the
// lowest score dropped.
// #include <iostream>
// #include <iomanip>
6 using namespace std;

// Function prototypes
void getTestScores(double[], int);
double getTotal(const double[], int);
double getLowest(const double[], int);
```

