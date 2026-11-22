

![](img/ea048bc65e8ee21d98a0fbb890f80641_526_0.png)

虽然上述语句说明了 new 运算符的用法，但动态分配单个变量的用处不大。new 运算符更实际的用途是动态创建数组。下面是一个如何分配包含 100 个元素的整型数组的示例：

```
iptr = new int[100];
```

数组创建后，可以使用下标表示法通过指针访问它。例如，下面的循环可用于在每个元素中存储值 1：

```
for (int count = 0; count < 100; count++)
    ptr[count] = 1;
```

但是，如果没有足够的可用内存来满足请求怎么办？如果程序请求一个足够大的内存块来容纳一个包含 100,000 个元素的浮点数组，而该内存不可用怎么办？当无法动态分配内存时，C++ 会抛出异常并终止程序。抛出异常意味着程序发出信号，表示发生了错误。

当程序使用完动态分配的内存块后，应将其释放以供将来使用。delete 运算符用于释放用 new 分配的内存。下面是一个如何使用 delete 释放由 iptr 指向的单个变量的示例：

```
delete iptr;
```

如果 iptr 指向一个动态分配的数组，则必须在 delete 和 iptr 之间放置 [] 符号：

```
delete [] iptr;
```

未能释放动态分配的内存可能导致程序出现内存泄漏。例如，假设程序中有以下 grabMemory 函数：

```
void grabMemory()
{
    const int SIZE = 100;
    // Allocate space for a 100-element
    // array of integers.
    int *iptr = new int[SIZE];
    // The function ends without deleting the memory!
}
```

请注意，该函数动态分配了一个包含 100 个元素的 int 数组，并将其地址赋给 iptr 指针变量。但随后，函数在未删除内存的情况下结束。函数结束后，iptr 指针变量不再存在。结果，程序没有指向动态分配内存的指针，因此，该内存无法被访问或删除。只要程序运行，它就会一直闲置未用。

警告！仅对先前使用过 new 的指针使用 delete。如果对未引用动态分配内存的指针使用 delete，可能会导致意外问题！

程序 14 演示了 new 和 delete 的用法。它会询问任意天数的销售数据。这些数据存储在动态分配的数组中，然后求总和并计算平均值。

## 程序 14

```
// This program totals and averages the sales figures for any
// number of days. The figures are stored in a dynamically
// allocated array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    double *sales = nullptr, // To dynamically allocate an array
           total = 0.0,      // Accumulator
           average;          // To hold average sales
    int numDays,             // To hold the number of days of sales
        count;               // Counter variable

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
{
    total += sales[count];
}

// Calculate the average sales per day
average = total / numDays;

// Display the results
cout << fixed << showpoint << setprecision(2);
cout << "\n\nTotal Sales: $" << total << endl;
cout << "Average Sales: $" << average << endl;

// Free dynamically allocated memory
delete [] sales;
sales = nullptr; // Make sales a null pointer.

return 0;
}
```

```
**Program Output with Example Input Shown In Bold**
How many days of sales figures do you wish to process? 5 [Enter]
Enter the sales figures below.
Day 1: 898.63 [Enter]
Day 2: 652.32 [Enter]
Day 3: 741.85 [Enter]
Day 4: 852.96 [Enter]
Day 5: 921.37 [Enter]
Total Sales: $4067.13
Average Sales: $813.43
```

第 23 行的语句动态为 double 数组分配内存，使用 numDays 中的值作为元素个数。new 运算符返回内存块的起始地址，并将其赋给 sales 指针变量。随后，sales 变量在整个程序中用于在数组中存储销售金额并执行必要的计算。在第 48 行，使用 delete 运算符释放已分配的内存。

请注意，在第 49 行，将值 nullptr 赋给 sales 指针。在对指针使用 delete 后，将指针变量设置为 nullptr 是一种良好的做法。首先，它可以防止代码无意中使用该指针访问已释放的内存区域。其次，它可以防止在意外再次对该指针调用 delete 时发生错误。delete 运算符在用于空指针时设计为无效果。

## 聚焦软件工程：从函数返回指针

概念：函数可以返回指针，但你必须确保指针引用的项目仍然存在。

与任何其他数据类型一样，函数可以返回指针。例如，下面的函数定位字符串末尾的空终止符（如字符串字面量），并返回指向它的指针。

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

编写返回指针的函数时，应小心避免创建难以捉摸的错误。例如，看看你能否找出以下函数的问题所在。

```
string *getFullName()
{
    string fullName[3];
    cout << "Enter your first name: ";
    getline(cin, fullName[0]);
    cout << "Enter your middle name: ";
    getline(cin, fullName[1]);
    cout << "Enter your last name: ";
    getline(cin, fullName[2]);
    return fullName;
}
```

问题当然在于，该函数返回指向已不存在的数组的指针。因为 fullName 数组是局部定义的，在函数终止时会被销毁。尝试使用该指针会导致错误且不可预测的结果。

你应该仅在以下情况从函数返回指针：

- 指向作为参数传入函数的项目的指针
- 指向动态分配内存块的指针

例如，以下函数是可接受的：

```
string *getFullName(string fullName[])
{
    cout << "Enter your first name: ";
    getline(cin, fullName[0]);
    cout << "Enter your middle name: ";
    getline(cin, fullName[1]);
    cout << "Enter your last name: ";
    getline(cin, fullName[2]);
    return fullName;
}
```

此函数接受一个指向存储用户输入的内存位置的指针。由于该指针引用的内存位置在函数调用前是有效的，因此返回指向同一位置的指针是安全的。以下是另一个可接受的函数：

```
string *getFullName()
{
    string *fullName = new string[3];
    cout << "Enter your first name: ";
    getline(cin, fullName[0]);
    cout << "Enter your middle name: ";
    getline(cin, fullName[1]);
    cout << "Enter your last name: ";
    getline(cin, fullName[2]);
    return fullName;
}
```

此函数使用 new 运算符分配一块内存。该内存将保持分配状态，直到使用 delete 运算符或程序结束，因此返回指向它的指针是安全的。

程序 15 显示了另一个示例。该程序使用名为 getRandomNumbers 的函数来获取指向随机数数组的指针。该函数接受一个整数参数，即数组中随机数的个数。该函数动态分配一个数组，使用系统时钟为随机数生成器播种，用随机值填充数组，然后返回指向该数组的指针。

## 程序 15

```
1 // This program demonstrates a function that returns
2 // a pointer.
3 #include <iostream>
4 #include <cstdlib> // For rand and srand
5 #include <ctime> // For the time function
6 using namespace std;
7
8 // Function prototype
9 int *getRandomNumbers(int);
```

（程序继续）

