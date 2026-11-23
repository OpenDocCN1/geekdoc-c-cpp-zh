

## DISPLAY 7.9 部分填充的数组（第 1 部分，共 2 部分）

```cpp
//Shows the difference between each of a list of golf scores and their average.
#include <iostream>
const int MAX_SCORES = 10;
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
int main( )
{
    using namespace std;
    int score[MAX_NUM_SCORES], number_used;
    cout << "This program reads golf scores and shows\n"
         << "how much each differs from the average.\n";
    cout << "Enter golf scores:\n";
    fill_array(score, MAX_NUM_SCORES, number_used);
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

## DISPLAY 7.9 部分填充的数组（第 2 部分，共 2 部分）

```cpp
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

此程序读取高尔夫球分数并显示
每个分数与平均值的差异。
输入高尔夫球分数：
最多输入 10 个非负整数。
用负数标记列表的末尾。
69 74 68 -1

3 个分数的平均值 = 70.3333
分数如下：
69 与平均值的差为 -1.33333
74 与平均值的差为 3.66667
68 与平均值的差为 -2.33333

## 编程提示 不要吝惜形式参数

请注意 Display 7.9 中的函数 fill_array。调用 fill_array 时，已声明的数组大小 MAX_NUMBER_SCORES 作为参数之一传递，如 Display 7.9 中的以下函数调用所示：

```
fill_array(score, MAX_NUMBER_SCORES, number_used);
```

你可能会反驳说，MAX_NUMBER_SCORES 是一个全局定义的常量，因此可以在 fill_array 的定义中使用，而无需将其作为参数。你说得对，如果我们只在 Display 7.9 的那个程序中使用 fill_array，那么可以不将 MAX_NUMBER_SCORES 作为参数传递给 fill_array。但是，fill_array 是一个通用的有用函数，你可能希望在多个不同的程序中使用它。我们实际上也在下一小节讨论的 Display 7.10 程序中使用了函数 fill_array。在 Display 7.10 的程序中，已声明数组大小的参数是一个不同命名的全局常量。如果我们将全局常量 MAX_NUMBER_SCORES 写入函数 fill_array 的函数体中，我们就无法在 Display 7.10 的程序中重用该函数了。

## 编程示例 搜索数组

搜索数组中给定值是一项常见的编程任务。例如，数组可能包含特定课程中所有学生的学号。要判断某位特定学生是否已注册，程序会搜索数组以查看其是否包含该学生的学号。Display 7.10 中的程序会先填充数组，然后搜索用户指定的值。实际应用程序会复杂得多，但这展示了顺序搜索算法的所有要点。顺序搜索算法是你所能想象到的最直接的搜索算法：程序按从第一个到最后一个的顺序查看数组元素，以查看目标数字是否等于数组中的任何元素。

在 Display 7.10 中，使用函数 search 来搜索数组。搜索数组时，你通常不仅想知道目标值是否在数组中。如果目标值在数组中，你通常还想知道持有该目标值的索引变量的索引，因为该索引可能作为关于目标值的其他信息的指南。因此，我们设计了函数 search，使其返回一个索引，指示目标值在数组中的位置，前提是目标值确实在数组中。如果目标值不在数组中，search 返回 -1。让我们更详细地看一下函数 search。

函数 search 使用 while 循环逐个检查数组元素，以查看是否有任何元素等于目标值。变量 found 用作标志，记录是否已找到目标元素。如果在数组中找到了目标元素，found 将被设置为 true，从而结束 while 循环。

## DISPLAY 7.10 搜索数组（第 1 部分，共 2 部分）

```cpp
//Searches a partially filled array of nonnegative integers.
#include <iostream>
const int DECLARED_SIZE = 20;
void fill_array(int a[], int size, int& number_used);
//Precondition: size is the declared size of the array a.
//Postcondition: number_used is the number of values stored in a.
//a[0] through a[number_used - 1] have been filled with
//nonnegative integers read from the keyboard.
int search(const int a[], int number_used, int target);
//Precondition: number_used is <= the declared size of a.
//Also, a[0] through a[number_used - 1] have values.
//Returns the first index such that a[index] == target,
//provided there is such an index; otherwise, returns -1.
int main( )
{
    using namespace std;
    int arr[DECLARED_SIZE], list_size, target;
    fill_array(arr, DECLARED_SIZE, list_size);
    char ans;
    int result;
    do
    {
        cout << "Enter a number to search for: ";
        cin >> target;
        result = search(arr, list_size, target);
        if (result == -1)
            cout << target << " is not on the list.\n";
        else
            cout << target << " is stored in array position "
                 << result << endl
                 << "(Remember: The first position is 0.)\n";
        cout << "Search again?(y/n followed by Return): ";
        cin >> ans;
    } while ((ans != 'n') && (ans != 'N'));
    cout << "End of program.\n";
    return 0;
}
//Uses iostream:
void fill_array(int a[], int size, int& number_used)
<The rest of the definition of fill_array is given in Display 7.9.>
```

```cpp
int search(const int a[], int number_used, int target)
{
   int index = 0;
   bool found = false;
   while ((!found) && (index < number_used))
      if (target == a[index])
         found = true;
      else
         index++;
   if (found)
      return index;
   else
      return -1;
}
```

### 示例对话

```
Enter up to 20 nonnegative whole numbers.
Mark the end of the list with a negative number.
10 20 30 40 50 60 70 80 -1
Enter a number to search for: 10
10 is stored in array position 0.
(Remember: The first position is 0.)
Search again?(y/n followed by Return): y
Enter a number to search for: 40
40 is stored in array position 3.
(Remember: The first position is 0.)
Search again?(y/n followed by Return): y
Enter a number to search for: 42
42 is not on the list.
Search again?(y/n followed by Return): n
End of program.
```

即使我们只在一个程序中使用 fill_array，将已声明的数组大小作为参数传递给 fill_array 通常仍然是个好主意。将数组的已声明大小作为参数显示出来，提醒我们该函数以极其重要的方式需要此信息。

