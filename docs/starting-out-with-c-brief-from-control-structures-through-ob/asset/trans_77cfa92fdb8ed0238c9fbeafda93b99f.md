

## 程序 7-16（续）

```cpp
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
/********************************************************************
* Definition of function doubleArray *
* This function doubles the value of each element *
* in the array passed into nums. The value passed *
* into size is the number of elements in the array. *
********************************************************************/
void doubleArray(int nums[], int size)
{
   for (int index = 0; index < size; index++)
      nums[index] *= 2;
   }
/********************************************************************
* Definition of function showValues. *
* This function accepts an array of integers and *
* the array's size as its arguments. The contents *
* of the array are displayed. *
********************************************************************/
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

WARNING! 与引用变量类似，数组参数需要承担责任。重要的是要意识到，当数组作为参数传递时，函数有能力修改数组中的原始数据。

## 一些有用的数组函数

第 7.5 节向您介绍了求和数组以及查找数组中最高值和最低值等算法。现在您知道如何将数组作为参数传递给函数，可以编写通用函数来执行这些操作。以下“聚光灯下”部分展示了一个示例。

### 聚光灯下：
处理数组

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_432_0.png)

LaClaire 博士在她的化学课上每学期给四次考试。学期末，她在计算平均分之前会删除每个学生的最低考试成绩。她要求您编写一个程序，读取学生的四次考试成绩作为输入，并计算去掉最低分后的平均分。以下是您开发的伪代码算法：

- 读取学生的四次考试成绩。
- 计算成绩总和。
- 找出最低分。
- 从总和中减去最低分。这将得到调整后的总分。
- 用 3 除以调整后的总分。这就是平均分。
- 显示平均分。

程序 7-17 显示了该程序，该程序是模块化的。与其一次性展示整个程序，不如先检查主函数，然后再分别检查每个附加函数。以下是程序的第一部分，包括主函数：

### 程序 7-17（主函数）

```cpp
// This program gets a series of test scores and
// calculates the average of the scores with the
// lowest score dropped.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getTestScores(double[], int);
double getTotal(double[], int);
double getLowest(double[], int);

int main()
{
   const int SIZE = 4; // Array size
   double testScores[SIZE], // Array of test scores
          total, // Total of the scores
          lowestScore, // Lowest test score
          average; // Average test score
```

## 程序 7-17（续）

```cpp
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
```

第 15 至 19 行定义了以下项目：

- SIZE，一个 int 常量，用作数组大小说明符
- testScores，一个 double 数组，用于保存考试成绩
- total，一个 double 变量，将保存考试成绩总和
- lowestScore，一个 double 变量，将保存最低考试成绩
- average，一个 double 变量，将保存考试成绩的平均值

第 25 行调用 getTestScores 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数从用户处获取考试成绩并将其存储在数组中。

第 28 行调用 getTotal 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数返回数组中值的总和。该值被赋给 total 变量。

第 31 行调用 getLowest 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数返回数组中的最低值。该值被赋给 lowestScore 变量。

第 34 行从 total 变量中减去最低考试成绩。然后，第 38 行通过用 SIZE - 1 除 total 来计算平均值。（程序除以 SIZE - 1 是因为丢弃了最低考试成绩。）第 41 和 42 行显示平均值。

getTestScores 函数如下所示：

### 程序 7-17（getTestScores 函数）

```cpp
//**************************************************************
// The getTestScores function accepts an array and its size *
// as arguments. It prompts the user to enter test scores, *
// which are stored in the array. *
//**************************************************************

void getTestScores(double scores[], int size)
{
   // Loop counter
   int index;

   // Get each test score.
   for (index = 0; index <= size - 1; index++)
   {
      cout << "Enter test score number "
           << (index + 1) << ": ";
      cin >> scores[index];
   }
}
```

getTestScores 函数有两个参数：

- scores[]—一个 double 数组
- size—一个 int，指定传递到 scores[] 参数的数组的大小

此函数的目的是从用户处获取学生的考试成绩，并将其存储在作为参数传递到 scores[] 参数的数组中。

getTotal 函数如下所示：

### 程序 7-17（getTotal 函数）

```cpp
//**************************************************************
// The getTotal function accepts a double array *
// and its size as arguments. The sum of the array's *
// elements is returned as a double. *
//**************************************************************

double getTotal(double array[], int size)
{
   double total = 0; // Accumulator

   // Add each element to total.
   for (int count = 0; count < size; count++)
      total += array[count];

   // Return the total.
   return total;
}
```

getTotal 函数有两个参数：

- array[]—一个 double 数组
- size—一个 int，指定传递到 array[] 参数的数组的大小。

此函数返回作为参数传递到 array[] 参数的数组中值的总和。

getLowest 函数如下所示：

### 程序 7-17（getLowest 函数）

```cpp
85 //***************************************************************
86 // The getLowest function accepts a double array and *
87 // its size as arguments. The lowest value in the *
88 // array is returned as a double. *
89 //***************************************************************
90 double getLowest(double array[], int size)
91 {
92 double lowest; // To hold the lowest value
94
95 // Get the first array's first element.
96 lowest = array[0];
97
98 // Step through the rest of the array. When a
99 // value less than lowest is found, assign it
100 // to lowest.
101 for (int count = 1; count < size; count++)
102 {
103 if (array[count] < lowest)
104 lowest = array[count];
105 }
106
107 // Return the lowest value.
108 return lowest;
109 }
```

getLowest 函数有两个参数：

- array[]—一个 double 数组
- size—一个 int，指定传递到 array[] 参数的数组的大小。

此函数返回作为参数传递到 array[] 参数的数组中的最低值。以下是程序输出示例：

### 程序 7-17 显示示例输入的程序（示例输入以粗体显示）

```
Enter test score number 1: 92 [Enter]
Enter test score number 2: 67 [Enter]
Enter test score number 3: 75 [Enter]
Enter test score number 4: 88 [Enter]
The average with the lowest score dropped is 85.0.
```

