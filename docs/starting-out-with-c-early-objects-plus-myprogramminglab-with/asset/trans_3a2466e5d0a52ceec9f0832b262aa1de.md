

## 程序 8-16

```cpp
// This program demonstrates passing different arrays to a function.
#include <iostream>
using namespace std;

// Declare arrayType to be an alias for an array of ints
typedef int arrayType[];

void showValues(arrayType, int); // Function prototype

int main()
{
   const int SIZE1 = 8;
   const int SIZE2 = 5;
   int set1[] = {5, 10, 15, 20, 25, 30, 35, 40};
   int set2[] = {2, 4, 6, 8, 10};

   cout << "Here are the values stored in array set1: ";
   showValues(set1, SIZE1); // Pass set 1 to showValues
   cout << "Here are the values stored in array set2: ";
   showValues(set2, SIZE2); // Pass set 2 to showValues
   return 0;
}

/**************************************************************
 *                     showValues                             *
 * This function displays the contents of an integer array    *
 * when passed the array's address and its size as arguments. *
 **************************************************************/
void showValues (arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

### 程序输出

数组 set1 中存储的值为：5 10 15 20 25 30 35 40
数组 set2 中存储的值为：2 4 6 8 10

请注意，在第 14 行和第 15 行声明 set1 和 set2 时，未使用大小说明符。我们本可以使用一个，但请回顾，在使用初始化列表时，不需要大小说明符。

另请回顾，来自第 6 章，当引用变量用作参数时，它使函数能够访问原始参数。对引用变量所做的任何更改实际上都是对变量引用的参数执行的。数组参数的工作方式与引用变量非常相似。它们使函数能够直接访问原始数组。对数组参数所做的任何更改实际上都是对用作参数的原始数组进行的。程序 8-17 中的 doubleArray 函数利用此功能将数组中每个元素的内容加倍。

## 程序 8-17

```cpp
// This program uses a function to double the value of
// each element of an array.
#include <iostream>
using namespace std;

// Declare arrayType to be an alias for an array of ints
typedef int arrayType[];

// Function prototypes
void doubleArray(arrayType, int);
void showValues (arrayType, int);

int main()
{
   const int ARRAY_SIZE = 7;
   arrayType set = {1, 2, 3, 4, 5, 6, 7};

   // Display the original values
   cout << "The array values are:\n";
   showValues(set, ARRAY_SIZE);

   // Double the values in the array
   doubleArray(set, ARRAY_SIZE);

   // Display the new values
   cout << "\nAfter calling doubleArray, the values are:\n";
   showValues(set, ARRAY_SIZE);
   cout << endl;
   return 0;
}

/********************************************************************
*                         doubleArray                              *
* This function doubles the value of each element                  *
* in the array whose address is passed to it.                      *
********************************************************************/
void doubleArray(arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      nums[index] *= 2;
}

/********************************************************************
*                         showValues                               *
* This function displays the contents of an int array              *
* when passed the array's address and size as arguments.           *
********************************************************************/
void showValues(arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

## 程序 8-17（续）

```cpp
Program Output
The array values are:
1 2 3 4 5 6 7
After calling doubleArray, the values are:
2 4 6 8 10 12 14
```

请注意，在程序 8-17 的第 16 行，set 数组被定义为 arrayType 类型，而不是 int set[ARRAY_SIZE]，尽管也可以以这两种方式之一定义。与程序 8-16 类似，无需指示数组的大小，因为它在创建时使用初始化列表进行初始化。

另请注意，在第 11 行的 typedef 语句、第 11 行的 showValues 原型以及第 48 行的 showValues 函数头中，都没有 &。请记住，当将数组传递给函数时，不使用 &。

> **注意：** 在 C++ 中，当将常规变量传递给函数且 & 在其名称之前时，这意味着函数正在接收存储变量的内存地址的引用。然而，数组名已经是一个内存地址。也就是说，它不持有值，而是持有数组在内存中所在位置的起始地址。因此，不应将 & 与其一起使用。

## 使用 const 数组参数

有时，你希望函数能够修改作为参数传递给它的数组的内容，但有时你不希望。例如，在程序 8-17 中，我们需要 doubleArray 函数能够更改数组中的值，但不希望 showValues 函数更改它们。你可以通过使用 const 关键字来防止不应该更改传递给它的数组的函数意外对其进行更改。以下是带有 const 数组参数的 showValues 原型和函数头的样子：

```cpp
void showValues(const arrayType, int)
void showValues(const arrayType nums, int size) // Function prototype
// Function header
```

当使用 const 数组参数时，函数调用或函数代码中没有任何内容会更改。仅受影响的是函数原型和头。当数组参数声明为 const 时，函数不允许更改数组的内容。如果函数中的语句尝试修改数组，将在编译时发生错误。作为一种预防措施，在任何不打算修改其数组参数的函数中，始终使用 const 数组参数是个好主意。

## 一些有用的数组函数

第 8.5 节向你介绍了求和数组以及查找数组中最高值和最低值等算法。现在，我们可以编写通用函数来执行这些操作。程序 8-18 是程序 8-10 的修改版，它使用了 sumArray、getHighest 和 getLowest 函数。由于这些函数都不应更改数组，因此它们都使用 const 数组参数。

## 程序 8-18

```cpp
// This program passes an array filled with sales data
// to functions which find and return its total, highest,
// and lowest values. The functions should not change the
// array, so they each use a const array parameter.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
double sumArray(const double[], int);
double getHighest(const double[], int);
double getLowest(const double[], int);

int main()
{
   const int NUM_DAYS = 5; // Number of days
   double sales[NUM_DAYS], // Holds the daily sales amounts
          total,           // Holds the week's total sales
          average,         // Holds the average daily sales
          highest,         // Holds the highest daily sales
          lowest;          // Holds the lowest daily sales

   // Get the sales data
   cout << "Enter the sales for this week.\n";
   for (int day = 0; day < NUM_DAYS; day++)
   {
      cout << "Day " << (day + 1) << ": ";
      cin >> sales[day];
   }

   // Get total sales and compute average sales
   total = sumArray(sales, NUM_DAYS);
   average = total / NUM_DAYS;

   // Get highest and lowest sales amounts
   highest = getHighest(sales, NUM_DAYS);
   lowest = getLowest(sales, NUM_DAYS);

   // Display results
   cout << fixed << showpoint << setprecision(2) << endl;
   cout << "\nThe total sales are $"
        << setw(9) << total << endl;
   cout << "The average sales amount is $"
        << setw(9) << average << endl;
```

