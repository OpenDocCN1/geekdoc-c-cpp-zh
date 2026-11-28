

## 悬空指针和内存泄漏

如果指针指向的内存位置已通过调用 delete 释放，则该指针被称为悬空指针。当你访问悬空指针时，实际上是在尝试使用已经释放并返回到堆中的内存。事实上，此类内存可能已被另一次 new 调用重新分配。使用悬空指针可能导致程序中难以追踪的错误。你可以通过在指针释放后立即将其设置为 0 来避免使用悬空指针，如上述示例所示。

如果在程序使用完通过 new 分配的内存块后，忘记通过 delete 释放它，则认为程序中发生了内存泄漏。泄漏的内存块在程序终止前都不可用。内存泄漏在循环中发生时尤其严重。在 Web 服务器及其他预计运行数月甚至数年而无需关闭的网络程序中，内存泄漏更为严重。随着时间的推移，带有内存泄漏的 Web 服务器将耗尽其运行所在计算机的所有内存，这要求服务器和计算机都必须关闭并重新启动。

> 警告！仅对先前通过 new 使用过的指针使用 delete。如果对不引用动态分配内存的指针使用 delete，可能会导致意外问题！

程序 10-14 演示了 new 和 delete 的使用。它会询问任意天数的销售数据。这些数据存储在动态分配的数组中，然后求总和并计算平均值。

### 程序 10-14

```
1 // This program totals and averages the sales figures for
2 // any number of days. The figures are stored in a
3 // dynamically allocated array.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10   double *sales, // To dynamically allocate an array
11         total = 0.0, // Accumulator
12         average; // To hold average sales
13
14   int numDays; // To hold number of days of sales
15
16   // Get number of days of sales
17   cout << "How many days of sales figures do you wish ";
18   cout << "to process? ";
19   cin >> numDays;
20
21   // Dynamically allocate an array large enough
22   // to hold that many days of sales amounts
23   sales = new double[numDays]; // Allocate memory
```

### 程序 10-14（续）

```
// Get the sales figures for each day
cout << "Enter the sales figures below.\n";
for (int count = 0; count < numDays; count++)
{
    cout << "Day " << (count + 1) << ": ";
    cin >> sales[count];
}
// Calculate the total sales
for (int count = 0; count < numDays; count++)
{
    total += sales[count];
}
// Calculate the average sales per day
average = total / numDays;
// Display the results
cout << setprecision(2) << fixed << showpoint;
cout << "\n\nTotal Sales: $" << total << endl;
cout << "Average Sales: $" << average << endl;
// Free dynamically allocated memory
delete [] sales;
sales = 0;
return 0;
}
```

### 程序输出（示例输入以粗体显示）

```
How many days of sales figures do you wish to process? 5[Enter]
Enter the sales figures below.
Day 1: 898.63[Enter]
Day 2: 652.32[Enter]
Day 3: 741.85[Enter]
Day 4: 852.96[Enter]
Day 5: 921.37[Enter]

Total Sales: $4067.13
Average Sales: $813.43
```

第 23 行的语句使用 numDays 中的值作为元素数量，为 double 数组动态分配内存。new 运算符返回所分配内存的起始地址，并将该地址赋给 sales 指针变量。随后，sales 变量在整个程序中用于在数组中存储销售金额并执行必要的计算。在第 48 行，使用 delete 运算符释放已分配的内存。

请注意，在第 49 行，将值 0 赋给 sales 指针。在对指针使用 delete 后，将 0 存储在指针变量中是良好的编程习惯。首先，这可以防止代码意外使用该指针访问已释放的内存区域。其次，如果意外再次对该指针调用 delete，这可以防止发生错误。delete 运算符在对空指针使用时设计为无效。

## 10.10 侧重软件工程：从函数返回指针

**概念：** 函数可以返回指针，但你必须确保指针引用的项目仍然存在。

函数为对象动态分配存储空间、用数据填充对象并返回其地址通常很有用。考虑一个函数，对于给定的正整数 n，返回前 n 个整数平方的序列。例如，如果将值 4 传递给该函数，它将返回一个数组，其元素为 1、4、9 和 16。

调用时，该函数分配给定大小的数组，将数组元素设置为所需值，并返回数组基址。

```
int *squares(int n)
{
   // Allocate an array of size n
   int *sqrarray = new int[n];

   // Fill the array with squares
   for (int k = 0; k < n; k++)
      sqrarray[k] = (k + 1) * (k + 1);

   // Return base address of allocated array
   return sqrarray;
}
```

程序 10-15 显示了另一个示例。该程序包含一个函数，该函数返回指向随机数数组的指针。该函数接受一个整数大小，动态分配给定大小的数组，然后用随机值填充数组。该函数使用系统时钟为随机数生成器播种。请注意，包含随机数的数组仅在 main 函数使用完毕后才被删除。

### 程序 10-15

```
// This program demonstrates a function that returns
// a pointer.
#include <iostream>
#include <cstdlib> // For rand and srand
#include <ctime> // For the time function
using namespace std;

// Function prototype
int *getRandomNumbers(int);
```

### 程序 10-15（续）

```
int main()
{
    int *numbers; // To point to the numbers
    // Get an array of five random numbers
    numbers = getRandomNumbers(5);
    // Display the numbers
    for (int count = 0; count < 5; count++)
        cout << numbers[count] << endl;
    // Free the memory
    delete [] numbers;
    numbers = 0;
    return 0;
}
/**********************************************************************
* The getRandomNumbers function returns a pointer *
* to an array of random integers. The parameter *
* indicates the number of numbers requested. *
**********************************************************************/
int *getRandomNumbers(int size)
{
    int *array; // Array to hold the numbers
    // Return null if size is zero or negative
    if (size <= 0)
        return NULL;
    // Dynamically allocate the array
    array = new int[size];
    // Seed the random number generator by passing
    // the return value of time(0) to srand
    srand(time(0));
    // Populate the array with random numbers
    for (int count = 0; count < size; count++)
        array[count] = rand();
    // Return a pointer to the array
    return array;
}
```

### 程序输出（示例输入以粗体显示）

```
2712
9656
24493
12483
7633
```

函数可以安全地返回指向尚未删除的动态分配存储的指针。相比之下，函数不应返回指向局部变量的指针，因为此类变量的存储空间在返回时会自动释放。考虑以下函数，它返回局部数组的地址：

```
int *errSquares(int n)
{
    // Assume n is less than 100, use local array
    int array[100];

    // Fill the array with squares
    for (int k = 0; k < n; k++)
        array[k] = (k+1) * (k+1);

    // Return base address of local array
    return array;
}
```

诸如

```
int *arr = errSquares(5);
```

的调用将返回指向已释放数组的地址。尝试访问此类数组的元素，如

```
cout << arr[0];
```

将导致引用不存在的存储空间并引起错误。

> 注意：静态局部变量的存储空间在返回时不会释放，因此返回指向此类变量的指针的函数不会触发我们在此讨论的那种错误。然而，此类函数可能导致其他类型的错误，其讨论超出了本书的范围。

## 检查点

10.9 假设 array 是 int 数组，以下哪些程序段会显示“True”，哪些会显示“False”？

- A) if (array < &array[1])
    cout << "True";
else
    cout << "False";

- B) if (array[4] < &array[1])
    cout << "True";
else
    cout << "False";

- C) if (array == array[2])
    cout << "True";
else
    cout << "False";

- D) if (array == &array[0])
    cout << "True";
else
    cout << "False";

