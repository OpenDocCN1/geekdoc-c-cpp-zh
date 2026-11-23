

即 floor(3.1)，结果为 3。事实上，对于任何大于等于 2.5 且小于等于 3.0 的数，该数加上 0.5 将大于 3.0。因此，对任何大于等于 2.5 且小于等于 3.0 的数调用 round 都将返回 3。

因此，round 对 2.0 到 3.0 之间的所有参数都能正确工作。显然，2.0 到 3.0 之间的参数并无特殊之处。类似的论证适用于所有非负数。所以，round 对所有非负参数都能正确工作。

### 测试 scale

显示 7.7 包含函数 scale 的演示程序，但函数 round 和 scale 的测试程序应比这个简单程序更详尽。特别是，它们应允许你多次重新测试被测函数，而不仅仅是一次。我们不会提供完整的测试程序，但你应首先在专门的驱动程序中测试 round（scale 使用它），然后在驱动程序中测试 scale。测试 round 的程序应测试为 0 的参数、向上舍入的参数（如 2.6）以及向下舍入的参数（如 2.3）。测试 scale 的程序应对数组元素测试类似多样的值。

### 函数 graph

生成所需条形图的完整程序如显示 7.8 所示。我们没有逐步讲解函数 graph 的设计，因为它相当直接。

### 显示 7.8 生成图形程序（第 1 部分，共 3 部分）

```
1 //Reads data and displays a bar graph showing productivity for each plant.
2 #include <iostream>
3 #include <cmath>
4 const int NUMBER_OF_PLANTS = 4;
5 void input_data(int a[], int last_plant_number);
6 //Precondition: last_plant_number is the declared size of the array a.
7 //Postcondition: For plant_number = 1 through last_plant_number:
8 //a[plant_number - 1] equals the total production for plant plant_number.
9 void scale(int a[], int size);
10 //Precondition: a[0] through a[size - 1] each has a nonnegative value.
11 //Postcondition: a[i] has been changed to the number of 1000s (rounded to
12 //an integer) that were originally in a[i], for all i such that 0 <= i <= size - 1.
13 void graph(const int asterisk_count[], int last_plant_number);
14 //Precondition: asterisk_count[0] through asterisk_count[last_plant_number - 1]
15 //have nonnegative values.
16 //Postcondition: A bar graph has been displayed saying that plant
17 //number N has produced asterisk_count[N - 1] 1000s of units, for each N such that
18 //1 <= N <= last_plant_number
```

### 显示 7.8 生成图形程序（第 2 部分，共 3 部分）

```
19 void get_total(int& sum);
//Reads nonnegative integers from the keyboard and
//places their total in sum.
20 int round(double number);
//Precondition: number >= 0.
//Returns number rounded to the nearest integer.
21 void print_asterisks(int n);
//Prints n asterisks to the screen.
22 int main( )
23 {
24     using namespace std;
25     int production[NUMBER_OF_PLANTS];
26     cout << "This program displays a graph showing\n"
27         << "production for each plant in the company.\n";
28     input_data(production, NUMBER_OF_PLANTS);
29     scale(production, NUMBER_OF_PLANTS);
30     graph(production, NUMBER_OF_PLANTS);
31     return 0;
32 }
33 //Uses iostream:
34 void input_data(int a[], int last_plant_number)
35 <The rest of the definition of input_data is given in Display 7.6.>
36 //Uses iostream:
37 void get_total(int& sum)
38 <The rest of the definition of get_total is given in Display 7.6.>
39 void scale(int a[], int size)
40 <The rest of the definition of scale is given in Display 7.7.>
41 //Uses cmath:
42 int round(double number)
43 <The rest of the definition of round is given in Display 7.7.>
44 void graph(const int asterisk_count[], int last_plant_number)
45 {
46     using namespace std;
47     cout << "\nUnits produced in thousands of units:\n";
48     for (int plant_number = 1;
49         plant_number <= last_plant_number; plant_number++)
50     {
51         cout << "Plant #" << plant_number << " ";
52         print_asterisks(asterisk_count[plant_number - 1]);
53         cout << endl;
54     }
55 }
```

### 显示 7.8 生成图形程序（第 3 部分，共 3 部分）

```
// Uses iostream:
void print_asterisks(int n)
{
    using namespace std;
    for (int count = 1; count <= n; count++)
        cout << "*\n";
}
```

### 示例对话

```
This program displays a graph showing
production for each plant in the company.
Enter production data for plant number 1.
Enter number of units produced by each department.
Append a negative number to the end of the list.
2000 3000 1000 -1
Total = 6000

Enter production data for plant number 2.
Enter number of units produced by each department.
Append a negative number to the end of the list.
2050 3002 1350 -1
Total = 6352

Enter production data for plant number 3.
Enter number of units produced by each department.
Append a negative number to the end of the list.
5000 4020 500 4348 -1
Total = 13868

Enter production data for plant number 4.
Enter number of units produced by each department.
Append a negative number to the end of the list.
2507 6050 1809 -1
Total = 10366

Units produced in thousands of units: Plant #1 *****
Plant #2 ********
Plant #3 *********************
Plant #4 ***************
```

## 自测练习

13. 编写一个名为 one_more 的函数定义，该函数有一个整数数组的形式参数，并将数组中每个元素的值加一。添加所需的任何其他形式参数。

14. 考虑以下函数定义：

```
void too2(int a[], int how_many)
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

15. 在任何可以改为常量数组参数的数组参数前插入 const：

```
void output(double a[], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: a[0] through a[size - 1] have been
//written out.
```

```
void drop_odd(int a[], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: All odd numbers in a[0] through
//a[size - 1] have been changed to 0.
```

16. 编写一个名为 out_of_order 的函数，其参数为一个 double 数组和一个名为 size 的 int 参数，并返回 int 类型的值。该函数将测试该数组是否无序，即数组违反以下条件：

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

> 我的孩子，不要轻信笼统的印象，而应专注于细节。
>
> 阿瑟·柯南·道尔，《身份案》（福尔摩斯）

本节将讨论部分填充的数组，并简要介绍数组的排序和搜索。本节不包含关于 C++ 语言的新内容，但包含更多关于 C++ 数组参数的练习。

### 部分填充的数组

编写程序时，往往不知道数组需要的确切大小，或者大小可能在每次运行程序时有所不同。处理这种情况的一种常见且简单的方法是，将数组声明为程序可能需要的最大大小。程序随后可以根据需要使用数组中的多少或少量部分。

部分填充的数组需要一些小心。程序必须跟踪数组中使用了多少部分，并且不得引用任何未赋值的索引变量。显示 7.9 中的程序说明了这一点。该程序读取一组高尔夫得分，并显示每个得分与平均分的差异。该程序适用于长度为一个得分、十个得分以及中间任何长度的列表。得分存储在数组 score 中，该数组有十个索引变量，但程序仅使用其需要的部分。变量 number_used 跟踪数组中存储了多少个元素。元素（即得分）存储在位置 score[0] 到 score[number_used - 1]。

细节与 number_used 为数组的声明大小且整个数组都被使用时非常相似。特别是，变量 number_used 通常必须作为任何操作部分填充数组的函数的参数。由于参数 number_used（在正确使用时）通常可以确保函数不会引用非法的数组索引，这有时（但不总是）消除了对提供数组声明大小的参数的需求。例如，函数 show_difference 和 compute_average 使用参数 number_used 来确保仅使用合法的数组索引。然而，函数 fill_array 需要知道数组的最大声明大小，以免数组填充过多。

