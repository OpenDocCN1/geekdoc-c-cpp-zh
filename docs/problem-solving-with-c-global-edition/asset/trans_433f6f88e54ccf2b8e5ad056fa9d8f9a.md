

double a[10] = {1.2, 2.1, 3.3, 2.5, 4.5,
7.9, 5.4, 8.7, 9.9, 1.0};

在这个数组中，a[2] 和 a[3] 是第一对逆序元素，a[3] 是第一个逆序元素，因此函数返回 3。如果数组已排序，函数将返回 -1。

## 7.3 使用数组进行编程

> 切勿轻信笼统印象，我的孩子，而应专注于细节。
>
阿瑟·柯南·道尔，《身份案》（福尔摩斯）

本节讨论部分填充的数组，并简要介绍数组的排序和搜索。本节不包含关于 C++ 语言的新内容，但包含更多关于 C++ 数组参数的练习。

### 部分填充的数组

编写程序时，往往不知道数组需要的确切大小，或者大小可能在每次运行程序时有所不同。处理这种情况的一种常见且简单的方法是，将数组声明为程序可能需要的最大大小。然后程序可以根据需要使用数组中的多少或少量部分。

部分填充的数组需要一些小心。程序必须跟踪数组中已使用的部分，并且不能引用任何未赋值的索引变量。显示 7.9 中的程序说明了这一点。该程序读取一组高尔夫成绩，并显示每个成绩与平均值的差异。该程序适用于短至一个成绩、长至十个成绩以及中间任何长度的列表。成绩存储在数组 score 中，该数组有十个索引变量，但程序仅使用数组中需要的部分。变量 number_used 跟踪数组中存储了多少个元素。元素（即成绩）存储在位置 score[0] 到 score[number_used - 1]。

细节与 number_used 是数组的声明大小且整个数组都被使用时非常相似。特别是，变量 number_used 通常必须作为任何操作部分填充数组的函数的参数。由于参数 number_used（在正确使用时）通常可以确保函数不会引用非法数组索引，这有时（但并非总是）消除了对提供数组声明大小的参数的需求。例如，函数 show_difference 和 compute_average 使用参数 number_used 以确保仅使用合法的数组索引。然而，函数 fill_array 需要知道数组的最大声明大小，以免数组被过度填充。

### 显示 7.9 部分填充的数组（第 1 部分，共 2 部分）

```
//Shows the difference between each of a list of golf scores and their average.
#include <iostream>
const int MAX_NUMBER_SCORES = 10;
void fill_array(int a[], int size, int& number_used);
/*Precondition: size is the declared size of the array a.
//Postcondition: number_used is the number of values stored in a.
//a[0] through a[number_used - 1] have been filled with
//nonnegative integers read from the keyboard.
*/
double compute_average(const int a[], int number_used);
/*Precondition: a[0] through a[number_used - 1] have values; number_used > 0.
//Returns the average of numbers a[0] through a[number_used - 1].
*/
void show_difference(const int a[], int number_used);
/*Precondition: The first number_used indexed variables of a have values.
//Postcondition: Gives screen output showing how much each of the first
//number_used elements of a differs from their average.
*/
int main( )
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

### 显示 7.9 部分填充的数组（第 2 部分，共 2 部分）

```
double compute_average(const int a[], int number_used)
{
    double total = 0;
    for (int index = 0; index < number_used; index++)
        total = total + a[index];
    if (number_used > 0)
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
void show_difference(const int a[], int number_used)
{
    using namespace std;
    double average = compute_average(a, number_used);
    cout << "Average of the " << number_used
        << " scores = " << average << endl
        << "The scores are:\n";
    for (int index = 0; index < number_used; index++)
        cout << a[index] << " differs from average by "
            << (a[index] - average) << endl;
}
```

### 示例对话

该程序读取高尔夫成绩并显示
每个成绩与平均值的差异。
输入高尔夫成绩：
最多输入 10 个非负整数。
用负数标记列表的末尾。
69 74 68 -1
3 个成绩的平均值 = 70.3333
成绩如下：
69 与平均值的差为 -1.33333
74 与平均值的差为 3.66667
68 与平均值的差为 -2.33333

### 编程技巧 不要吝惜形式参数

请注意显示 7.9 中的函数 fill_array。调用 fill_array 时，声明的数组大小 MAX_NUMBER_SCORES 作为参数之一给出，如显示 7.9 中的以下函数调用所示：

```
fill_array(score, MAX_NUMBER_SCORES, number_used);
```

你可能会抗议，MAX_NUMBER_SCORES 是一个全局定义的常量，因此可以在 fill_array 的定义中使用它，而无需将其作为参数。你说得对，如果我们不在显示 7.9 中的程序之外的任何程序中使用 fill_array，我们可以不将 MAX_NUMBER_SCORES 作为参数传递给 fill_array。然而，fill_array 是一个通常有用的函数，你可能希望在几个不同的程序中使用它。我们实际上也在下一小节讨论的显示 7.10 中的程序中使用了函数 fill_array。在显示 7.10 中的程序里，声明数组大小的参数是一个不同命名的全局常量。如果我们将全局常量 MAX_NUMBER_SCORES 写入函数 fill_array 的函数体中，我们就无法在显示 7.10 中的程序中重用该函数。

### 编程示例 搜索数组

常见的编程任务是搜索数组以查找给定值。例如，数组可能包含给定课程中所有学生的学号。要判断某个特定学生是否已注册，会搜索数组以查看它是否包含该学生的号码。显示 7.10 中的程序填充一个数组，然后搜索用户指定的值。实际应用程序会复杂得多，但这展示了顺序搜索算法的所有要点。顺序搜索算法是你能想象到的最直接的搜索算法：程序按从第一个到最后一个的顺序查看数组元素，以查看目标数字是否等于数组中的任何元素。

在显示 7.10 中，使用函数 search 来搜索数组。搜索数组时，你通常想知道的不仅仅是目标值是否在数组中。如果目标值在数组中，你通常想知道持有该目标值的索引变量的索引，因为该索引可能作为关于目标值的其他信息的指南。因此，我们设计了函数 search 以返回一个索引，该索引给出目标值在数组中的位置，前提是目标值实际上在数组中。如果目标值不在数组中，search 返回 -1。让我们更详细地看一下函数 search。

函数 search 使用 while 循环逐个检查数组元素，以查看其中是否有任何一个等于目标值。变量

