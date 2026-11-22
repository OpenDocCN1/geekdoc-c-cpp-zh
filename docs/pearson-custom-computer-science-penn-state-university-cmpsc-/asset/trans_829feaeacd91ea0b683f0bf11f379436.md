

### 程序 20（续）

```cpp
int main()
{
   const int SIZE = 4;     // Array size
   double testScores[SIZE], // Array of test scores
          total,           // Total of the scores
          lowestScore,     // Lowest test score
          average;         // Average test score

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
```

第 15 行至第 19 行定义了以下项目：

- SIZE，一个 int 常量，用作数组大小说明符
- testScores，一个 double 数组，用于保存测试分数
- total，一个 double 变量，将保存测试分数总和
- lowestScore，一个 double 变量，将保存最低测试分数
- average，一个 double 变量，将保存测试分数的平均值

第 25 行调用 getTestScores 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数从用户处获取测试分数并将其存储在数组中。

第 28 行调用 getTotal 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数返回数组中值的总和。该值被赋给 total 变量。

第 31 行调用 getLowest 函数，将 testScores 数组和 SIZE 常量的值作为参数传递。该函数返回数组中的最低值。该值被赋给 lowestScore 变量。

第 34 行从 total 变量中减去最低测试分数。然后，第 38 行通过将 total 除以 SIZE - 1 来计算平均值。（程序除以 SIZE - 1 是因为丢弃了最低测试分数。）第 41 行和第 42 行显示平均值。

接下来是 getTestScores 函数，如下所示：

### 程序 20（getTestScores 函数）

```cpp
//************************************************************
// The getTestScores function accepts an array and its size *
// as arguments. It prompts the user to enter test scores, *
// which are stored in the array. *
//************************************************************

void getTestScores(double scores[], int size)
{
   // Loop counter
   int index;

   // Get each test score.
   for(index = 0; index <= size - 1; index++)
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

此函数的目的是从用户处获取学生的测试分数，并将其存储在作为参数传递到 scores[] 参数的数组中。

接下来是 getTotal 函数，如下所示：

### 程序 20（getTotal 函数）

```cpp
//************************************************************
// The getTotal function accepts a double array *
// and its size as arguments. The sum of the array's *
// elements is returned as a double. *
//************************************************************
```

（程序继续）

```cpp
double getTotal(const double numbers[], int size)
{
   double total = 0; // Accumulator

   // Add each element to total.
   for (int count = 0; count < size; count++)
      total += numbers[count];

   // Return the total.
   return total;
}
```

getTotal 函数有两个参数：

- numbers[] —一个 const double 数组
- size —一个 int，指定传递到 numbers[] 参数的数组的大小

此函数返回作为参数传递到 numbers[] 参数的数组中值的总和。

接下来是 getLowest 函数，如下所示：

### 程序 20（getLowest 函数）

```cpp
//**********************************************************************
// The getLowest function accepts a double array and *
// its size as arguments. The lowest value in the *
// array is returned as a double. *
//**********************************************************************

double getLowest(const double numbers[], int size)
{
   double lowest; // To hold the lowest value

   // Get the first array's first element.
   lowest = numbers[0];

   // Step through the rest of the array. When a
   // value less than lowest is found, assign it
   // to lowest.
   for (int count = 1; count < size; count++)
   {
      if (numbers[count] < lowest)
         lowest = numbers[count];
   }

   // Return the lowest value.
   return lowest;
}
```

## 数组

getLowest 函数有两个参数：

- numbers[]—一个 const double 数组
- size—一个 int，指定传递到 numbers[] 参数的数组的大小

此函数返回作为参数传递到 numbers[] 参数的数组中的最低值。以下是程序输出示例：

### 程序 20

### 程序输出，示例输入以粗体显示

```
Enter test score number 1: 92 [Enter]
Enter test score number 2: 67 [Enter]
Enter test score number 3: 75 [Enter]
Enter test score number 4: 88 [Enter]
The average with the lowest score dropped is 85.0.
```

![](img/ea048bc65e8ee21d98a0fbb890f80641_422_0.png)

### 检查点

- 14 鉴于以下数组定义
  double array1[4] = {1.2, 3.2, 4.2, 5.2};
  double array2[4];
  以下语句能否工作？如果不能，为什么？
  array2 = array1;

- 15 当将数组名传递给函数时，实际传递的是什么？

- 16 当用作函数参数时，数组是按值传递的吗？

- 17 以下程序的输出是什么？（您可能需要查阅附录“ASCII字符集”中的ASCII表。）
  #include <iostream>
  using namespace std;
  // Function prototypes
  void fillArray(char [], int);
  void showArray(const char [], int);
  int main ()
  {
      const int SIZE = 8;
      char prodCode[SIZE] = {'0', '0', '0', '0', '0', '0', '0', '0'};
      fillArray(prodCode, SIZE);
      showArray(prodCode, SIZE);
      return 0;
  }
  // Definition of function fillArray.
  // (Hint: 65 is the ASCII code for ‘A’)

```cpp
void fillArray(char arr[], int size)
{
   char code = 65;
   for (int k = 0; k < size; code++, k++)
      arr[k] = code;
}
```

// Definition of function showArray.

```cpp
void showArray(const char codes[], int size)
{
   for (int k = 0; k < size; k++)
      cout << codes[k];
   cout << endl;
}
```

以下程序骨架（完成后）将要求用户输入10个整数，并将其存储在数组中。您必须编写的函数 avgArray 用于计算并返回输入数字的平均值。

```cpp
#include <iostream>
using namespace std;

// Write your function prototype here

int main()
{
   const int SIZE = 10;
   int userNums[SIZE];

   cout << "Enter 10 numbers: ";
   for (int count = 0; count < SIZE; count++)
   {
      cout << "#" << (count + 1) << " ";
      cin >> userNums[count];
   }

   cout << "The average of those numbers is ";
   cout << avgArray(userNums, SIZE) << endl;

   return 0;
}

// Write the function avgArray here.
```

![](img/ea048bc65e8ee21d98a0fbb890f80641_423_0.png)

## 二维数组

概念：二维数组就像几个相同的数组组合在一起。它用于存储多组数据。

数组对于存储和处理一组数据很有用。然而，有时有必要处理多组数据。例如，在成绩平均程序中，教师可能会将某个学生的所有测试分数记录在一个 double 数组中。如果教师

