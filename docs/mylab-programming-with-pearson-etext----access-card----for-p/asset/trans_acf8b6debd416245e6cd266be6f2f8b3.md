

## 显示 7.13 冒泡排序程序

```
1 //DISPLAY 7.13 Bubble Sort Program
2 //Sorts an array of integers using Bubble Sort.
3 #include <iostream>
4 void bubblesort(int arr[], int length);
5 //Precondition: length <= declared size of the array arr.
6 //The array elements arr[0] through arr[length - 1] have values.
7 //Postcondition: The values of arr[0] through arr[length - 1] have
8 //been rearranged so that arr[0] <= arr[1] <= ... <= arr[length - 1].
9 
10 int main()
11 {
12     using namespace std;
13     int a[] = {3, 10, 9, 2, 5, 1};
14     bubblesort(a, 6);
15     for (int i=0; i<6; i++)
16     {
17         cout << a[i] << " ";
18     }
19     cout << endl;
20     return 0;
21 }
22 
23 void bubblesort(int arr[], int length)
24 {
25     // Bubble largest number toward the right
26     for (int i = length-1; i > 0; i--)
27         for (int j = 0; j < i; j++)
28             if (arr[j] > arr[j+1])
29             {
30                 // Swap the numbers
31                 int temp = arr[j+1];
32                 arr[j+1] = arr[j];
33                 arr[j] = temp;
34             }
35 }
```

## 示例对话

```
1 2 3 5 9 10
```

## 自测练习

- 17. 编写一个程序，最多读取十个非负整数到名为 number_array 的数组中，然后将整数写回屏幕。本练习不需要使用任何函数。这只是一个玩具程序，可以非常简单。

- 18. 编写一个程序，最多读取十个字母到数组中，并按相反顺序将字母写回屏幕。例如，如果输入是 abcd，则输出应为 dcba。使用句号作为哨兵值来标记输入的结束。将数组命名为 letter_box。本练习不需要使用任何函数。这只是一个玩具程序，可以非常简单。

- 19. 以下是显示 7.12 中定义的 search 函数的替代版本的声明。为了使用 search 函数的这个替代版本，我们需要稍微重写程序，但对于本练习，你只需要编写这个替代版本 search 的函数定义。

```
bool search(const int a[], int number_used,
              int target, bool& where);
//Precondition: number_used is <= the declared size of the
//array a; a[0] through a[number_used - 1] have values.
//Postcondition: If target is one of the elements a[0]
//through a[number_used - 1], then the function returns
//true and sets the value of where so that a[where] ==
//target; otherwise this function returns false and the
//value of where is unchanged.
```

## 7.4 多维数组

> 两个索引胜过一个。
>
> 发现于计算机科学系洗手间的墙上

C++ 允许你声明带有多个索引的数组。在本节中，我们将描述这些多维数组。

### 多维数组基础

有时拥有一个带有多个索引的数组很有用，C++ 允许这样做。以下声明了一个名为 page 的字符数组。数组 page 有两个索引：第一个索引范围从 0 到 29，第二个索引范围从 0 到 99。

```
char page[30][100];
```

此数组的每个索引变量都有两个索引。例如，page[0][0]、page[15][32] 和 page[29][99] 是此数组的三个索引变量。请注意，每个索引都必须用其自己的方括号括起来。与我们已经看到的一维数组一样，多维数组的每个索引变量都是基类型的变量。

数组可以有任意数量的索引，但也许最常见的索引数量是二。二维数组可以可视化为二维显示，第一个索引给出行，第二个索引给出列。例如，二维数组 page 的索引变量可以可视化如下：

```
page[0][0], page[0][1], ..., page[0][99]
page[1][0], page[1][1], ..., page[1][99]
page[2][0], page[2][1], ..., page[2][99]
.
.
.
page[29][0], page[29][1], ..., page[29][99]
```

你可以使用数组 page 来存储文本页上的所有字符，该文本页有 30 行（编号 0 到 29），每行 100 个字符（编号 0 到 99）。

在 C++ 中，像 page 这样的二维数组实际上是一个数组的数组。示例数组 page 实际上是一个大小为 30 的一维数组，其基类型是大小为 100 的字符一维数组。通常，你不需要关心这一点，通常可以假装数组 page 实际上是一个带有两个索引的数组（而不是一个数组的数组，后者更难跟踪）。但是，至少有一种情况，二维数组看起来非常像数组的数组，即当你有一个带有二维数组参数的函数时，这将在下一小节中讨论。

> 多维数组是一个数组的数组

### 多维数组参数

以下二维数组的声明实际上是在声明一个大小为 30 的一维数组，其基类型是大小为 100 的字符一维数组：

### 多维数组声明

### 语法

```
Type Array_Name[Size_Dim_1][Size_Dim_2]...[Size_Dim_Last];
```

### 示例

```
char page[30][100];
int matrix[2][3];
double three_d_picture[10][20][30];
```

所示形式的数组声明为每个数组索引组合定义一个索引变量。例如，示例声明中的第二个为数组 matrix 定义了以下六个索引变量：

```
matrix[0][0], matrix[0][1], matrix[0][2],
matrix[1][0], matrix[1][1], matrix[1][2]
```

```
char page[30][100];
```

将二维数组视为数组的数组将有助于你理解 C++ 如何处理多维数组的参数。例如，以下函数接受一个数组参数，类似于 page，并将其打印到屏幕上：

```
void display_page(const char p[][100], int size_dimension_1)
{
    for (int index1 = 0; index1 < size_dimension_1; index1++)
    {
        // Printing one line:
        for (int index2 = 0; index2 < 100; index2++)
            cout << p[index1][index2];
        cout << endl;
    }
}
```

请注意，对于二维数组参数，未给出第一个维度的大小，因此我们必须包含一个 int 参数来给出这个第一个维度的大小。（与普通数组一样，编译器允许你通过在第一对方括号内放置一个数字来指定第一个维度。但是，这样的数字只是注释；编译器会忽略任何这样的数字。）第二个维度的大小（以及如果有超过两个维度的所有其他维度）在数组参数之后给出，如参数所示

```
const char p[][100]
```

### 多维数组参数

当多维数组参数在函数标题或函数声明中给出时，未给出第一个维度的大小，但剩余维度的大小必须在方括号中给出。由于未给出第一个维度的大小，你通常需要一个额外的 `int` 类型参数来给出这个第一个维度的大小。以下是带有二维数组参数 p 的函数声明示例：

```
void get_page(char p[][100], int size_dimension_1);
```

如果你意识到多维数组是一个数组的数组，那么这条规则就开始有意义了。由于二维数组参数

```
const char p[][100];
```

是数组的数组的参数，第一个维度实际上是数组的索引，并且被视为普通一维数组的数组索引。第二个维度是基类型描述的一部分，该基类型是大小为 100 的字符数组。

### 编程示例 二维成绩程序

显示 7.14 包含一个程序，该程序使用名为 grade 的二维数组来存储然后显示小班的成绩记录。该班有四名学生，包括三次测验。显示 7.15 说明了数组 grade 如何用于存储数据。第一个数组索引用于指定学生，第二个数组索引用于指定测验。由于学生和测验的编号是从 1 而不是 0 开始的，我们必须从学生编号中减去 1，并从测验编号中减去 1 才能获得存储特定测验分数的索引变量。例如，学生 4 在测验 1 上获得的分数记录在 grade[3][0] 中。

我们的程序还使用两个普通的一维数组。数组 st_ave 将用于记录每个学生的平均测验分数。例如，程序将把 st_ave[0] 设置为学生 1 接收的测验分数的平均值，把 st_ave[1] 设置为学生 2 接收的测验分数的平均值，依此类推。数组 quiz_ave 将用于记录每个测验的平均分数。例如，程序将把 quiz_ave[0] 设置为测验 1 的所有学生分数的平均值，quiz_ave[1] 将记录平均值

