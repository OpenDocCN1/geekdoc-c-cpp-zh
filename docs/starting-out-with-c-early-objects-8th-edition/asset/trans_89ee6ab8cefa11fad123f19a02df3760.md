
为 30 名员工发放工资时，你可能会创建一个包含 30 个元素的数组来存储每个人的工资金额。

但如果你不知道需要多少个变量，该怎么办？例如，假设你想编写一个考试平均分程序，它可以计算任意数量考试的平均分。显然，这个程序会非常通用，但如果你不知道要定义多少个变量，如何在内存中存储各个考试成绩呢？很简单，你允许程序“即时”创建自己的变量。这称为动态内存分配，并且只有通过使用指针才能实现。

动态分配内存意味着程序在运行时请求计算机预留一块足够大的未使用内存，以容纳特定数据类型的变量。假设程序需要创建一个整型变量。它会向计算机发出请求，要求分配足够的字节来存储一个 int。当计算机满足此请求时，它会找到并预留一块足够大的未使用内存来容纳该变量。然后，它将该内存块的起始地址交给程序。程序只能通过地址访问新分配的内存，因此需要指针来使用这些字节。

C++ 程序请求动态分配内存的方式是通过 new 运算符。假设程序有一个指向 int 的指针定义为

```
int *iptr;
```

以下是该指针与 new 运算符一起使用的示例：

```
iptr = new int;
```

该语句请求计算机为新的 int 变量分配足够的内存。new 运算符的操作数是正在创建的变量的数据类型。如图 10-9 所示。语句执行后，iptr 将包含新分配内存的地址。可以通过解引用指针将值存储在此新变量中：

```
*iptr = 25;
```

## 图 10-9

![](img/34e6087a6b084e502c9233c5b61bc3ee_688_0.png)

可以通过简单地使用解引用的指针对新变量执行任何其他操作。以下是一些示例语句：

```
cout << *iptr;    // Display the contents of the new variable.
cin >> *iptr;     // Let the user input a value.
total += *iptr;   // Use the new variable in a computation.
```

尽管这些语句说明了 new 运算符的用法，但动态分配单个变量的用处不大。new 运算符更实际的用途是动态创建数组。以下是如何分配一个包含 100 个元素的整型数组的示例：

```
iptr = new int[100];
```

数组创建后，可以使用下标表示法通过指针访问它。例如，可以使用以下循环将值 1 存储在每个元素中：

```
for (int count = 0; count < 100; count++)
    iptr[count] = 1;
```

![](img/34e6087a6b084e502c9233c5b61bc3ee_689_0.png)

每次调用 new 都会从程序内存的一个称为堆的特殊区域分配存储空间。如果程序发出大量动态内存请求，堆最终将耗尽，对 new 的进一步调用将失败。当这种情况发生时，C++ 运行时系统将抛出 bad_alloc 异常，以通知调用程序请求的内存无法分配。异常是一种机制，用于通知程序正在执行的操作出了严重问题，且操作结果不可信。异常的默认操作是强制执行中的程序终止。

较旧的 C++ 编译器不会抛出 bad_alloc。相反，它们通过从 new 调用中返回地址 0 (NULL) 来指示内存分配失败。为这些编译器编写的内存分配代码应在使用前检查返回的地址，确保其不为 0，如以下代码片段所示：

```
// For older versions of C++
iptr = new int[100];
if (iptr == NULL)
{
    cout << "Memory allocation error.";
    exit(1);
}
// Rest of code to use the allocated array
```

程序在使用完动态分配的内存块后，应释放内存并将其返回到堆中，以便将来使用。这是通过调用 delete 运算符并将其传递给要释放的内存地址来完成的。以下是如何使用 delete 释放 iptr 指向的单个变量的示例：

```
delete iptr;
iptr = 0;
```

如果 iptr 指向动态分配的数组，则必须在 delete 和 iptr 之间放置一对方括号：

```
delete [] iptr;
iptr = 0;
```

## 悬空指针和内存泄漏

如果指针指向的内存位置已被 `delete` 调用释放，则该指针被称为 *悬空*。当你访问悬空指针时，你正在尝试使用已经释放并返回到堆中的内存。事实上，这样的内存可能已经被另一次 `new` 调用重新分配。使用悬空指针可能会导致程序中难以追踪的错误。你可以通过在指针释放后立即将其设置为 0 来避免使用悬空指针，如上述示例所示。

如果在使用完通过 `new` 分配的内存块后，忘记通过 `delete` 释放它，则程序中被认为发生了 *内存泄漏*。泄漏的内存块在程序终止前一直不可用。内存泄漏在循环中发生时尤其严重。在 Web 服务器和其他预计运行数月甚至数年而无需关闭的网络程序中，它们更为严重。随着时间的推移，带有内存泄漏的 Web 服务器将耗尽其运行所在计算机的所有内存，需要将其和计算机都关闭并重新启动。

> 警告！仅将先前用过 `new` 的指针与 `delete` 一起使用。如果将未引用动态分配内存的指针与 `delete` 一起使用，可能会导致意外问题！

程序 10-14 演示了 `new` 和 `delete` 的用法。它要求输入任意天数的销售数据。这些数据存储在动态分配的数组中，然后求总和并计算平均值。

```
Program 10-14

1 // This program totals and averages the sales figures for
2 // any number of days. The figures are stored in a
3 // dynamically allocated array.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10    double *sales,
11           total = 0.0,   // Accumulator
12           average;       // To hold average sales
13 int numDays;          // To hold number of days of sales
14
15 // Get number of days of sales
16 cout << "How many days of sales figures do you wish ";
17 cout << "to process? ";
18 cin >> numDays;
19
20 // Dynamically allocate an array large enough
21 // to hold that many days of sales amounts
22 sales = new double[numDays];   // Allocate memory
23
```

## 程序 10-14（续）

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

## 程序输出（示例输入以粗体显示）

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

第 23 行的语句使用 numDays 中的值作为元素数量，为 double 数组动态分配内存。new 运算符返回所分配内存的起始地址，并将该地址赋给 sales 指针变量。随后，sales 变量在整个程序中用于在数组中存储销售金额并执行必要的计算。在第 48 行，使用 delete 运算符释放所分配的内存。

请注意，在第 49 行，将值 0 赋给 sales 指针。在对指针使用 delete 后，将 0 存储在指针变量中是一种良好的做法。首先，它可以防止代码无意中使用指针访问已释放的内存区域。其次，它
