

注意：包含地址 0 的指针称为空指针。

if 语句用于判断 iptr 是否指向地址 0。如果是，则说明 new 运算符无法为数组分配足够的内存。在这种情况下，会显示一条错误消息，并且 return 语句会终止函数。

警告！地址 0 被视为不可用地址。大多数计算机在内存的低端区域存储特殊的操作系统数据结构。每当您使用较旧的编译器配合 new 运算符时，都应在使用指针之前始终先检查该指针是否为 NULL 地址。

当程序使用完动态分配的内存块后，应将其释放以供将来使用。delete 运算符用于释放通过 new 分配的内存。以下是使用 delete 释放由 iptr 指向的单个变量的示例：

```
delete iptr;
```

如果 iptr 指向动态分配的数组，则必须在 delete 和 iptr 之间放置 [] 符号：

```
delete [] iptr;
```

警告！仅对先前使用过 new 的指针使用 delete。如果对未引用动态分配内存的指针使用 delete，可能会导致意外问题！

程序 9-14 演示了 new 和 delete 的使用。它会询问任意天数的销售数据。这些数据存储在动态分配的数组中，然后求总和并计算平均值。

学生光盘中的附录 F 讨论了 .NET 中的垃圾回收。

## 程序 9-14

```
// This program totals and averages the sales figures for any
// number of days. The figures are stored in a dynamically
// allocated array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double *sales, // To dynamically allocate an array
          total = 0.0, // Accumulator
          average; // To hold average sales
   int numDays,
       count;    // To hold the number of days of sales
                 // Counter variable
   // Get the number of days of sales.
   cout << "How many days of sales figures do you wish ";
   cout << "to process? ";
   cin >> numDays;
   // Dynamically allocate an array large enough to hold
   // that many days of sales amounts.
   sales = new double[numDays];
   // Get the sales figures for each day.
   cout << "Enter the sales figures below.\n";
   for (count = 0; count < numDays; count++)
   {
       cout << "Day " << (count + 1) << ": ";
       cin >> sales[count];
   }
   // Calculate the total sales
   for (count = 0; count < numDays; count++)
       total += sales[count];
   // Calculate the average sales per day
   average = total / numDays;
   // Display the results
   cout << fixed << showpoint << setprecision(2);
   cout << "\n\nTotal Sales: $" << total << endl;
   cout << "Average Sales: $" << average << endl;
   // Free dynamically allocated memory
   delete [] sales;
   sales = 0;    // Make sales point to null.
   return 0;
}
```

## 带有示例输入的程序输出（示例输入以粗体显示）

您希望处理多少天的销售数据？5 [Enter]
请输入以下销售数据。
第 1 天：898.63 [Enter]
第 2 天：652.32 [Enter]
第 3 天：741.85 [Enter]
第 4 天：852.96 [Enter]
第 5 天：921.37 [Enter]

总销售额：$4067.13
平均销售额：$813.43

第 23 行的语句动态为 double 数组分配内存，并使用 numDays 中的值作为元素个数。new 运算符返回内存块的起始地址，该地址被赋给 sales 指针变量。随后，sales 变量在整个程序中用于在数组中存储销售金额并执行必要的计算。在第 48 行，使用 delete 运算符释放已分配的内存。

请注意，在第 49 行，将值 0 赋给 sales 指针。在对指针使用 delete 后，将 0 存储在指针变量中是一种良好的做法。首先，这可以防止代码意外使用该指针访问已释放的内存区域。其次，如果意外再次对该指针调用 delete，这可以防止发生错误。delete 运算符在用于空指针时设计为无效果。

## 9.9 软件工程聚焦：从函数返回指针

### 概念：函数可以返回指针，但必须确保指针引用的项目仍然存在。

与其他任何数据类型一样，函数可以返回指针。例如，以下函数定位字符串中的空终止符，并返回指向它的指针。

```
char *findNull(char *str)
{
   char *ptr = str;

   while (*ptr != '\0')
      ptr++;

   return ptr;
}
```

函数头中的 char * 返回类型表示该函数返回指向 char 的指针：

```
char *findNull(char *str)
```

然而，在编写返回指针的函数时，应小心避免创建难以捉摸的错误。例如，看看您能否找出以下函数的问题所在。

```
char *getName()
{
   char name[81];
   cout << "Enter your name: ";
   cin.getline(name, 81);
   return name;
}
```

问题当然在于，该函数返回一个指向已不存在的数组的指针。因为 name 是局部定义的，所以在函数终止时会被销毁。尝试使用该指针会导致错误且不可预测的结果。

您只有在以下情况下才应从函数返回指针：

- 指向作为参数传入函数的项目的指针
- 指向动态分配内存块的指针

例如，以下函数是可接受的：

```
char *getName(char *name)
{
    cout << "Enter your name: ";
    cin.getline(name, 81);
    return name;
}
```

此函数接受一个指向存储用户输入的内存位置的指针。由于该指针引用的内存位置在函数调用之前就是有效的，因此返回指向同一位置的指针是安全的。以下是另一个可接受的函数：

```
char *getName()
{
    char *name;
    name = new char[81];
    cout << "Enter your name: ";
    cin.getline(name, 81);
    return name;
}
```

此函数使用 new 运算符分配一块内存。这块内存将保持分配状态，直到使用 delete 运算符或程序结束，因此返回指向它的指针是安全的。

程序 9-15 显示了另一个示例。该程序使用名为 getRandomNumbers 的函数来获取指向随机数数组的指针。该函数接受一个整数参数，即数组中随机数的个数。该函数动态分配一个数组，使用系统时钟为随机数生成器播种，用随机值填充数组，然后返回指向该数组的指针。

## 程序 9-15

```
// This program demonstrates a function that returns
// a pointer.
#include <iostream>
#include <cstdlib> // For rand and srand
#include <ctime> // For the time function
using namespace std;

// Function prototype
int *getRandomNumbers(int);
(program continues)

int main()
{
   int *numbers; // To point to the numbers

   // Get an array of five random numbers.
   numbers = getRandomNumbers(5);

   // Display the numbers.
   for (int count = 0; count < 5; count++)
      cout << numbers[count] << endl;

   // Free the memory.
   delete [] numbers;
   numbers = 0;
   return 0;
}
//*****************************************************************
// The getRandomNumbers function returns a pointer *
// to an array of random integers. The parameter *
// indicates the number of numbers requested. *
//*****************************************************************
int *getRandomNumbers(int num)
{
   int *arr; // Array to hold the numbers

   // Return NULL if num is zero or negative.
   if (num <= 0)
      return NULL;

   // Dynamically allocate the array.
   arr = new int[num];

   // Seed the random number generator by passing
   // the return value of time(0) to srand.
   srand(time(0));

   // Populate the array with random numbers.
   for (int count = 0; count < num; count++)
      arr[count] = rand();

   // Return a pointer to the array.
   return arr;
}
```

## 程序输出

2712
9656
24493
12483
7633

