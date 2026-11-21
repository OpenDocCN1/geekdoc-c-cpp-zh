

## 显示 7.8 生产图表程序（第 3 部分，共 3 部分）

```
//Uses iostream:
void print_asterisks(int n)
{
    using namespace std;
    for (int count = 1; count <= n; count++)
        cout << "*";
}
```

### 示例对话

本程序显示一个图表，展示公司各工厂的生产情况。
请输入1号工厂的生产数据。
请输入各部门生产的单位数量。
在列表末尾追加一个负数。
2000 3000 1000 -1
总计 = 6000
请输入2号工厂的生产数据。
请输入各部门生产的单位数量。
在列表末尾追加一个负数。
2050 3002 1300 -1
总计 = 6352
请输入3号工厂的生产数据。
请输入各部门生产的单位数量。
在列表末尾追加一个负数。
5000 4020 500 4348 -1
总计 = 13868
请输入4号工厂的生产数据。
请输入各部门生产的单位数量。
在列表末尾追加一个负数。
2507 6050 1809 -1
总计 = 10366
生产单位数（以千为单位）：1号工厂 *****
2号工厂 *******
3号工厂 *******************
4号工厂 **************

## 自我测试练习

- 13. 编写一个名为 one_more 的函数定义，该函数具有一个整数数组的形式参数，并将数组中每个元素的值增加一。添加任何其他所需的形式参数。

- 14. 考虑以下函数定义：

```
void too2(int a[ ], int how_many)
{
    for (int index = 0; index < how_many; index++)
    a[index] = 2;
}
```

以下哪些是可接受的函数调用？

- int my_array[29];
- too2(my_array, 29);
- too2(my_array, 10);
- too2(my_array, 55);
- "Hey too2. Please, come over here."
- int your_array[100];
- too2(your_array, 100);
- too2(my_array[3], 29);

- 15. 在以下可更改为常量数组参数的任何数组参数前插入 const：

```
void output(double a[], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: a[0] through a[size - 1] have been
//written out.
```

```
void drop_odd(int a[ ], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: All odd numbers in a[0] through
//a[size - 1] have been changed to 0.
```

- 16. 编写一个名为 out_of_order 的函数，该函数以双精度数组和一个名为 size 的 int 参数为参数，并返回 int 类型的值。该函数将测试该数组是否无序，即数组违反以下条件：

```
a[0] <= a[1] <= a[2] <= ...
```

如果元素未无序，则该函数返回 -1；否则，它将返回数组中第一个无序元素的索引。例如，考虑以下声明

```
double a[10] = {1.2, 2.1, 3.3, 2.5, 4.5,
 7.9, 5.4, 8.7, 9.9, 1.0};
```

在此数组中，a[2] 和 a[3] 是第一对无序元素，a[3] 是第一个无序元素，因此该函数返回 3。如果数组已排序，则该函数将返回 -1。

## 7.3 使用数组进行编程

> 切勿轻信笼统印象，我的孩子，而应专注于细节。

查尔斯·亚瑟·柯南·道尔，《身份案》（福尔摩斯）

本节讨论部分填充的数组，并简要介绍数组的排序和搜索。本节不包含关于 C++ 语言的新内容，但包含更多关于 C++ 数组参数的练习。

### 部分填充的数组

编写程序时，通常不知道数组所需的确切大小，或者大小可能在每次运行程序时有所不同。处理这种情况的一种常见且简单的方法是，将数组声明为程序可能需要的最大大小。然后程序可以自由地使用所需的多少数组。

部分填充的数组需要小心处理。程序必须跟踪使用了数组的多少部分，并且不得引用任何未赋值的索引变量。显示 7.9 中的程序说明了这一点。该程序读取一组高尔夫成绩，并显示每个成绩与平均值的差异。该程序适用于短至一个成绩、长至十个成绩以及中间任何长度的列表。成绩存储在数组 score 中，该数组有十个索引变量，但程序仅使用所需的数组部分。变量 number_used 跟踪数组中存储了多少个元素。元素（即成绩）存储在位置 score[0] 到 score[number_used - 1]。

细节与 number_used 为数组的声明大小且整个数组都被使用时非常相似。特别是，变量 number_used 通常必须作为任何操作部分填充数组的函数的参数。由于参数 number_used（在正确使用时）通常可以确保函数不会引用非法数组索引，因此有时（但不总是）消除了对提供数组声明大小的参数的需求。例如，函数 show_difference 和 compute_average 使用参数 number_used 以确保仅使用合法的数组索引。然而，函数 fill_array 需要知道数组的最大声明大小，以免数组溢出。

## 显示 7.9 部分填充的数组（第 1 部分，共 2 部分）

```
//Shows the difference between each of a list of golf scores and their average.
#include <iostream>
const int MAX_NUMBER_SCORES = 10;
void fill_array(int a[], int size, int& number_used);
//Precondition: size is the declared size of the array a.
//Postcondition: number_used is the number of values stored in a.
//a[0] through a[number_used - 1] have been filled with
//nonnegative integers read from the keyboard.
double compute_average(const int a[], int number_used);
//Precondition: a[0] through a[number_used - 1] have values; number_used > 0.
//Returns the average of numbers a[0] through a[number_used - 1].
void show_difference(const int a[], int number_used);
//Precondition: The first number_used indexed variables of a have values.
//Postcondition: Gives screen output showing how much each of the first
//number_used elements of a differs from their average.
int main()
{
using namespace std;
int score[MAX_NUMBER_SCORES], number_used;
cout << "This program reads golf scores and shows\n"
<< "how much each differs from the average.\n";

cout << "Enter golf scores:\n";
fill_array(score, MAX_NUMBER_SCORES, number_used);
show_difference(score, number_used);
return 0;
}
//Uses iostream:
void fill_array(int a[], int size, int& number_used)
{
using namespace std;
cout << "Enter up to " << size << " nonnegative whole numbers.\n"
<< "Mark the end of the list with a negative number.\n";
int next, index = 0;
cin >> next;
while ((next >= 0) && (index < size))
{
a[index] = next;
index++;
cin >> next;
}
number_used = index;
}
```

## 显示 7.9 部分填充的数组（第 2 部分，共 2 部分）

```
double compute_average(const int a[], int number_used)
{
   double total = 0;
   for (int index = 0; index < number_used; index++)
      total = total + a[index];
   if (number_used == 0)
   {
      return (total/number_used);
   }
   else
   {
      using namespace std;
      cout << "ERROR: number of elements is 0 in compute_average.\n"
           << "compute_average returns 0.\n";
      return 0;
   }
}
```

```
void show_difference(const int a[], int number_used)
{
   using namespace std;
   double average = compute_average(a, number_used);
   cout << "Average of the " << number_used << " scores = " << average << endl
         << "The scores are:\n";
   for (int index = 0; index < number_used; index++)
      cout << a[index] << " differs from average by "
           << (a[index] - average) << endl;
}
```

### 示例对话

本程序读取高尔夫成绩并显示
每个成绩与平均值的差异。
请输入高尔夫成绩：
最多输入 10 个非负整数。
用负数标记列表末尾。
69 74 68 -1
3 个成绩的平均值 = 70.3333
成绩如下：
69 与平均值的差为 -1.33333
74 与平均值的差为 3.66667
68 与平均值的差为 -2.33333

