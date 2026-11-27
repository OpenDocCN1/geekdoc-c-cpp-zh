

## 程序输出

```
5 10 15 20 25 30 35 40
```

在程序 7-14 中，函数 showValues 在第 12 行出现的以下语句中被调用：

```
showValues(numbers, ARRAY_SIZE);
```

第一个参数是数组的名称。请记住，在 C++ 中，没有方括号和下标的数组名称实际上是数组的起始地址。在此函数调用中，numbers 数组的地址作为第一个参数传递给函数。第二个参数是数组的大小。

在 showValues 函数中，numbers 数组的起始地址被复制到 nums 参数变量中。然后使用 nums 变量来引用 numbers 数组。图 7-14 说明了 numbers 数组和 nums 参数变量之间的关系。当显示 nums[0] 的内容时，实际上显示的是 numbers[0] 的内容。

## 图 7-14

![](img/cb50af9c16179642c9b2f83307a76847_434_0.png)

> 注意：虽然 nums 不是引用变量，但它的工作方式类似于引用变量。

showValues 函数中的 nums 参数变量可以接受任何整数数组的地址，并可用于引用该数组。因此，我们可以通过传递数组名称及其大小作为参数，使用 showValues 函数来显示任何整数数组的内容。程序 7-15 使用该函数来显示两个不同数组的内容。

## 程序 7-15

```
// This program demonstrates the showValues function being
// used to display the contents of two arrays.
#include <iostream>
using namespace std;
```

## 程序 7-15（续）

```
6 void showValues(int [], int); // Function prototype

7
8 int main()
9 {
10    const int SIZE1 = 8; // Size of set1 array
11    const int SIZE2 = 5; // Size of set2 array
12    int set1[SIZE1] = {5, 10, 15, 20, 25, 30, 35, 40};
13    int set2[SIZE2] = {2, 4, 6, 8, 10};
14
15    // Pass set1 to showValues.
16    showValues(set1, SIZE1);
17
18    // Pass set2 to showValues.
19    showValues(set2, SIZE2);
20    return 0;
21 }
22
23 //**************************************************************
24 // Definition of function showValues. *
25 // This function accepts an array of integers and *
26 // the array's size as its arguments. The contents *
27 // of the array are displayed. *
28 //**************************************************************
29

30 void showValues(int nums[], int size)
31 {
32    for (int index = 0; index < size; index++)
33       cout << nums[index] << " ";
34    cout << endl;
35 }
```

## 程序输出

```
5 10 15 20 25 30 35 40
2 4 6 8 10
```

回顾第 6 章，当引用变量用作参数时，它使函数能够访问原始参数。对引用变量所做的任何更改实际上都是对变量引用的参数执行的。数组参数的工作方式与引用变量非常相似。它们使函数能够直接访问原始数组。使用数组参数所做的任何更改实际上都是对用作参数的原始数组进行的。程序 7-16 中的 doubleArray 函数使用此功能来将数组中每个元素的内容加倍。

## 程序 7-16

```
1 // This program uses a function to double the value of
2 // each element of an array.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void doubleArray(int [], int);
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

//////////////////////////////////////////////////////////////
// Definition of function doubleArray *
// This function doubles the value of each element *
// in the array passed into nums. The value passed *
// into size is the number of elements in the array. *
//////////////////////////////////////////////////////////////
void doubleArray(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        nums[index] *= 2;
}

//////////////////////////////////////////////////////////////
// Definition of function showValues. *
// This function accepts an array of integers *
// the array's size as its arguments. The contents *
// of the array are displayed. *
//////////////////////////////////////////////////////////////
void showValues(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

## 程序输出

The array's values are:
1 2 3 4 5 6 7
After calling doubleArray the values are:
2 4 6 8 10 12 14

## 使用 const 数组参数

有时你希望函数能够修改作为参数传递给它的数组的内容，有时则不希望。你可以通过在参数声明中使用 const 关键字，防止函数对数组参数进行更改。以下是先前所示的 showValues 函数的示例，该函数已重写为使用 const 数组参数：

```
void showValues(const int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

当数组参数声明为 const 时，函数不允许更改数组的内容。如果函数中的语句尝试修改数组，将在编译时发生错误。作为预防措施，你应该在任何不打算修改其数组参数的函数中始终使用 const 数组参数。这样，如果你不小心在函数中编写修改数组的代码，函数将无法编译。

## 一些有用的数组函数

第 7.5 节向你介绍了诸如对数组求和以及查找数组中最高值和最低值等算法。现在你已经知道如何将数组作为参数传递给函数，可以编写通用函数来执行这些操作。以下“聚焦”部分展示了一个示例。

## 聚焦：

## 处理数组

LaClaire 博士在她的化学课上每学期举行四次考试。学期末，她在计算平均分之前会去掉每个学生的最低考试成绩。她要求你编写一个程序，读取学生的四次考试成绩作为输入，并计算去掉最低分后的平均分。以下是你开发的伪代码算法：

- 读取学生的四次考试成绩。
- 计算成绩总和。
- 找出最低分。
- 从总和中减去最低分。这得到调整后的总分。
- 将调整后的总分除以 3。这就是平均分。
- 显示平均分。

程序 7-17 显示了该程序，该程序是模块化的。与其一次性展示整个程序，不如先检查主函数，然后再分别检查每个附加函数。以下是程序的第一部分，包括主函数：

## 程序 7-17（主函数）

```
// This program gets a series of test scores and
// calculates the average of the scores with the
// lowest score dropped.
// #include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getTestScores(double[], int);
double getTotal(const double[], int);
double getLowest(const double[], int);

int main()
{
   const int SIZE = 4; // Array size
   double testScores[SIZE], // Array of test scores
      total, // Total of the scores
      lowestScore, // Lowest test score
      average; // Average test score

   // Set up numeric output formatting.
   cout << fixed << showpoint << setprecision(1);

   // Get the test scores from the user.
   getTestScores(testScores, SIZE);

   // Get the total of the test scores.
   total = getTotal(testScores, SIZE);

   // Get the lowest test score.
   lowestScore = getLowest(testScores, SIZE);

   // Subtract the lowest score from the total.
   total -= lowestScore;

   // Calculate the average. Divide by 3 because
   // the lowest test score was dropped.
   average = total / (SIZE - 1);

   // Display the average.
   cout << "The average with the lowest score "
      << "dropped is " << average << ".\n";

   return 0;
}

