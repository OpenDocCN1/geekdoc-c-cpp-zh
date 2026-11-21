

## 编程提示 不要吝惜形式参数

注意显示 7.9 中的函数 fill_array。调用 fill_array 时，已声明的数组大小 MAX_NUMBER_SCORES 作为参数之一传递，如下面显示 7.9 中的函数调用所示：

```
fill_array(score, MAX_NUMBER_SCORES, number_used);
```

你可能会抗议，MAX_NUMBER_SCORES 是一个全局定义的常量，可以在 fill_array 的定义中使用，而无需将其作为参数。你说得对，如果我们只在显示 7.9 的程序中使用 fill_array，而不在其他任何程序中使用，那么可以不将 MAX_NUMBER_SCORES 作为 fill_array 的参数。然而，fill_array 是一个通用的有用函数，你可能希望在多个不同的程序中使用它。我们实际上也在下一小节讨论的显示 7.10 的程序中使用了函数 fill_array。在显示 7.10 的程序中，已声明数组大小的参数是一个不同命名的全局常量。如果我们将全局常量 MAX_NUMBER_SCORES 写入函数 fill_array 的函数体中，我们就无法在显示 7.10 的程序中重用该函数。

## 编程示例 搜索数组

搜索数组中给定值是一项常见的编程任务。例如，数组可能包含特定课程中所有学生的学号。要判断某个特定学生是否已注册，会搜索数组以查看是否包含该学生的学号。显示 7.10 中的程序先填充数组，然后搜索用户指定的值。实际应用程序会复杂得多，但这展示了顺序搜索算法的所有要点。顺序搜索算法是你所能想象到的最直接的搜索算法：程序按从第一个到最后一个的顺序查看数组元素，以查看目标数字是否等于任何数组元素。

在显示 7.10 中，使用函数 search 来搜索数组。搜索数组时，你通常想知道的不仅仅是目标值是否在数组中。如果目标值在数组中，你通常想知道持有该目标值的索引变量的索引，因为索引可能作为关于目标值的其他信息的指南。因此，我们设计了函数 search，以返回一个索引，给出目标值在数组中的位置，前提是目标值确实在数组中。如果目标值不在数组中，search 返回 -1。让我们更详细地看一下函数 search。

函数 search 使用 while 循环逐个检查数组元素，以查看是否有任何元素等于目标值。变量

### 显示 7.10 搜索数组（第 1 部分，共 2 部分）

```
1 //Searches a partially filled array of nonnegative integers.
2 #include <iostream>
3 const int DECLARED_SIZE = 20;
4 void fill_array(int a[], int size, int& number_used);
5 //Precondition: size is the declared size of the array a.
6 //Postcondition: number_used is the number of values stored in a.
7 //a[0] through a[number_used - 1] have been filled with
8 //nonnegative integers read from the keyboard.
9 int search(const int a[], int number_used, int target);
10 //Precondition: number_used is <= the declared size of a.
11 //Also, a[0] through a[number_used - 1] have values.
12 //Returns the first index such that a[index] == target,
13 //provided there is such an index; otherwise, returns -1.
14 int main( )
15 {
16 using namespace std;
17 int arr[DECLARED_SIZE], list_size, target;
18 fill_array(arr, DECLARED_SIZE, list_size);
19 char ans;
20 int result;
21 do
22 {
23 cout << "Enter a number to search for: ";
24 cin >> target;
25 result = search(arr, list_size, target);
26 if (result == -1)
27 cout << target << " is not on the list.\n";
28 else
29 cout << target << " is stored in array position "
30 << result << endl
31 << "(Remember: The first position is 0.)\n";
32 cout << "Search again?(y/n followed by Return): ";
33 cin >> ans;
34 } while (ans != 'n' && (ans != 'N'));
35 cout << "End of program.\n";
36 return 0;
37 }
38 //Uses iostream:
39 void fill_array(int a[], int size, int& number_used)
40 <The rest of the definition of fill_array is given in Display 7.9.>
```

### 显示 7.10 搜索数组（第 2 部分，共 2 部分）

```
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

found 用作标志，记录是否已找到目标元素。如果在数组中找到了目标元素，found 将被设置为 true，从而结束 while 循环。

即使我们只在一个程序中使用 fill_array，将已声明的数组大小作为 fill_array 的参数仍然是个好主意。将数组的已声明大小作为参数显示出来，提醒我们该函数以极其重要的方式需要此信息。

## 编程示例 对数组排序

最常遇到的编程任务之一，也是研究最透彻的任务，无疑是对一组值进行排序，例如，必须按从低到高或从高到低排序的销售数据列表，或者必须按字母顺序排序的单词列表。在本节中，我们描述一个名为 sort 的函数，它对部分填充的数字数组进行排序，使其按从小到大的顺序排列。

过程 sort 有一个数组参数 a。数组将被部分填充，因此有一个名为 number_used 的额外形式参数，用于指示使用了多少个数组位置。因此，函数 sort 的声明和前置条件为

```cpp
void sort(int a[], int number_used);
//Precondition: number_used <= declared size of the array a.
//Array elements a[0] through a[number_used - 1] have values.
```

函数 sort 重新排列数组 a 中的元素，使得在函数调用完成后，元素按以下方式排序：

```
a[0] <= a[1] <= a[2] <= ... <= a[number_used - 1]
```

我们用于排序的算法称为选择排序。它是最容易理解的排序算法之一。

设计算法的一种方法是依赖问题的定义。

在这种情况下，问题是将数组从小到大排序。这意味着重新排列值，使得 a[0] 是最小的，a[1] 是第二小的，依此类推。该定义为选择排序算法提供了一个轮廓：

```
for (int index = 0; index < number_used; index++)
    Place the index-th smallest element in a[index]
```

实现这种通用方法有多种方式。可以使用两个数组并将元素按排序顺序从一个数组复制到另一个数组来开发细节，但一个数组应该既足够又经济。因此，函数 sort 仅使用包含要排序值的那个数组。函数 sort 通过交换值对来重新排列数组 a 中的值。让我们通过一个具体示例，以便你可以看到算法的工作原理。

![](img/5a11fc34633840a56950175c34ea4b9c_447_0.png)

考虑显示 7.11 中所示的数组。算法将把最小值放在 a[0] 中。最小值是 a[3] 中的值。因此，算法交换 a[0] 和 a[3] 的值。然后，算法查找下一个最小元素。现在 a[0] 中的值是最小元素，因此下一个最小元素是剩余元素 a[1]、a[2]、a[3]、...、a[9] 中的最小值。在显示 7.11 的示例中，下一个最小元素在 a[5] 中，因此算法交换 a[1] 和 a[5] 的值。将第二小元素定位的过程在显示 7.11 的第四和第五个数组图中有所展示。然后算法定位第三小元素，依此类推。

