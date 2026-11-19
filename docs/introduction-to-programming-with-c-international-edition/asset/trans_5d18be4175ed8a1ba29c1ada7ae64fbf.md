

```cpp
const int NUMBER_OF_DAYS = 10;
const int NUMBER_OF_HOURS = 24;
double data[NUMBER_OF_DAYS][NUMBER_OF_HOURS][2];
// Read input using input redirection from a file
int day, hour;
double temperature, humidity;
for (int k = 0; k < NUMBER_OF_DAYS * NUMBER_OF_HOURS; k++)
{
    cin >> day >> hour >> temperature >> humidity;
    data[day - 1][hour - 1][0] = temperature;
    data[day - 1][hour - 1][1] = humidity;
}
// Find the average daily temperature and humidity
for (int i = 0; i < NUMBER_OF_DAYS; i++)
{
    double dailyTemperatureTotal = 0, dailyHumidityTotal = 0;
    for (int j = 0; j < NUMBER_OF_HOURS; j++)
    {
        dailyTemperatureTotal += data[i][j][0];
        dailyHumidityTotal += data[i][j][1];
    }
}
// Display result
cout << "Day " << i << " 's average temperature is "
     << dailyTemperatureTotal / NUMBER_OF_HOURS << endl;
cout << "Day " << i << " 's average humidity is "
     << dailyHumidityTotal / NUMBER_OF_HOURS << endl;
}
return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_348_0.png)

可以使用以下命令编译程序：

```
g++ Weather.cpp -o Weather
```

可以使用以下命令运行程序：

```
Weather.exe < Weather.txt
```

在第 8 行声明了一个三维数组 data。第 13–18 行的循环将输入读入数组。你可以从键盘输入数据，但这样做很不方便。为方便起见，我们将数据存储在文件中，并使用输入重定向从文件读取数据。第 24–28 行的循环将一天中每个小时的所有温度加到 dailyTemperatureTotal，将每个小时的所有湿度加到 dailyHumidityTotal。第 31–34 行显示平均每日温度和湿度。

### 8.8.2 问题：猜生日

清单 4.4 GuessBirthday.cpp 提供了一个猜生日的程序。该程序可以通过将五组数字存储在三维数组中，并使用循环提示用户回答来简化，如清单 8.6 所示。

### 清单 8.6 GuessBirthdayUsingArray.cpp

```
1 #include <iostream>
2 #include <cstdlib>
3 using namespace std;
4
5 int main()
6 {
7    int day = 0; // Day to be determined
8    char answer;
9
10   int dates[5][4][4] = {
11      {{ 1, 3, 5, 7},
12       { 9, 11, 13, 15},
13       {17, 19, 21, 23},
14       {25, 27, 29, 31}},
15      {{ 2, 3, 6, 7},
16       {10, 11, 14, 15},
17       {18, 19, 22, 23},
18       {26, 27, 30, 31}},
19      {{ 4, 5, 6, 7},
20       {12, 13, 14, 15},
21       {20, 21, 22, 23},
22       {28, 29, 30, 31}},
23      {{ 8, 9, 10, 11},
24       {12, 13, 14, 15},
25       {24, 25, 26, 27},
26       {28, 29, 30, 31}},
27      {{16, 17, 18, 19},
28       {20, 21, 22, 23},
29       {24, 25, 26, 27},
30       {28, 29, 30, 31}}};
31
32   for (int i = 0; i < 5; i++)
33   {
34      cout << "Is your birthday in Set" << (i + 1) << "?" << endl;
35      for (int j = 0; j < 4; j++)
36      {
37         for (int k = 0; k < 4; k++)
38            cout << setw(3) << dates[i][j][k] << " ";
39         cout << endl;
40      }
41      cout << "\nEnter N/n for No and Y/y for Yes: ";
42      cin >> answer;
43      if (answer == 'Y' || answer == 'y')
44         day += dates[1][0][0];
45   }
46
47   cout << "Your birthday is " << day << endl;
48
49   return 0;
50 }
```

在第 10–30 行创建了一个三维数组 dates。该数组存储五组数字。每组都是一个 4×4 的二维数组。从第 32 行开始的循环显示每组中的数字，并提示用户回答该日期是否在该组中（第 37–38 行）。如果是，则将该组中的第一个数字 (dates[i][0][0]) 添加到变量 day（第 44 行）。

### 8.7 声明并创建一个 4 × 6 × 5 的 int 数组。

## 章节总结

- 1. 二维数组可用于存储表格。
- 2. 可以使用语法 elementType arrayName [ROW_SIZE][COLUMN_SIZE] 创建二维数组。
- 3. 二维数组中的每个元素使用语法 arrayName [rowIndex][columnIndex] 表示。
- 4. 可以使用数组初始化器创建并初始化二维数组，语法为：elementType arrayName[][COLUMN_SIZE] = {{row values}, ..., {row values}}。
- 5. 可以将二维数组传递给函数；但是，C++ 要求在函数声明中指定列大小。
- 6. 可以使用数组的数组来形成多维数组。例如，三维数组声明为数组的数组，语法为 elementType arrayName[size1][size2][size3]。

## 测验

在线完成本章测验，网址：www.cs.armstrong.edu/liang/cpp3e/quiz.html。

## 编程练习

### 第 8.2–8.5 节

- *8.1（按列求和元素）编写一个函数，返回矩阵中指定列的所有元素之和，使用以下函数头：

```
const int SIZE = 4;
double sumColumn(const double m[][SIZE], int rowSize,
int colIndex);
```

编写一个测试程序，读取一个 3×4 矩阵并显示每列的和。以下是示例运行：

![](img/a3e51f581794c1a71fc8822a36605679_350_0.png)

- *8.2（求矩阵主对角线之和）编写一个函数，对 n×n 双精度矩阵中主对角线上的所有 double 值求和，使用以下函数头：

```
const int SIZE = 4;
double sumMajorDiagonal(const double m[][SIZE]);
```

编写一个测试程序，读取一个 4×4 矩阵并显示其主对角线上所有元素之和。以下是示例运行：

按行输入一个 4×4 矩阵：
1 2 3 4 <回车>
5 6 7 8 <回车>
9 10 11 12 <回车>
13 14 15 16 <回车>
主对角线上元素之和为 34

- *8.3（排序并显示学生）重写清单 8.2 GradeExam.cpp，以逆序对学生进行排序，并仅显示答对超过六道题的学生。

- *8.4（计算每个学生的总分）假设所有学生的成绩存储在一个二维数组中。每一行记录一个学生五次测试的成绩。例如，以下数组存储了八名学生的测试成绩。编写一个程序，按总分降序显示学生及其五次测试的总分。

| | T1 | T2 | T3 | T4 | T5 |
|---|---|---|---|---|---|
| 学生 0 | 12 | 14 | 13 | 14 | 15 |
| 学生 1 | 17 | 13 | 14 | 13 | 13 |
| 学生 2 | 13 | 13 | 14 | 13 | 13 |
| 学生 3 | 19 | 13 | 14 | 17 | 13 |
| 学生 4 | 13 | 15 | 14 | 13 | 16 |
| 学生 5 | 13 | 14 | 14 | 16 | 16 |
| 学生 6 | 13 | 17 | 14 | 18 | 13 |
| 学生 7 | 16 | 13 | 15 | 19 | 12 |

- 8.5（代数：添加两个矩阵）编写一个函数，将两个矩阵 a 和 b 相加并将结果保存在 c 中。

![](img/a3e51f581794c1a71fc8822a36605679_351_0.png)

函数头如下

```
const int N = 3;
void addMatrix(const double a[][N],
const double b[][N], double c[][N]);
```

每个元素 cij = aij + bij。编写一个测试程序，提示用户输入两个 3×3 矩阵并显示它们的加法。以下是示例运行：

```
Enter matrix1: 1 2 3 4 5 6 7 8 9
Enter matrix2: 0 2 4 1 4 5 2 1 1 4 3 5 2
The addition of the matrices is
1 2 3   0 2 4   1 4 7
4 5 6 + 1 4 5 2.2 = 5 9 5 8.2
7 8 9   1 1 4 3 5.2 8.1 12.3 14.2
```

- 8.6.（金融应用：计算税款）

使用数组重写清单 3.3 ComputeTax.cpp。对于每种申报状态，都有六种税率。每种税率适用于一定数额的应税收入。例如，对于单身申报者的 $400,000 应税收入，$8,350 按 10% 征税，(33,950-8350) 按 15% 征税，(82,250–33,950) 按 25% 征税，(171,550–82,550) 按 28% 征税，(372,550–82,250) 按 33% 征税，(400,000–372,950) 按 36% 征税。六种税率对所有申报状态都相同，可以用以下数组表示：

```
double rates[] = {0.10, 0.15, 0.25, 0.28, 0.33, 0.36};
```

所有申报状态下每种税率的区间可以用以下二维数组表示：

```
int brackets[4][5] =
{
{8350, 33950, 82250, 171550, 372950}, // Single filer
{16700, 67900, 137050, 208850, 372950}, // Married jointly
// or qualifying
{8350, 33950, 68525, 104425, 186475}, // Married separately
{11950, 45500, 117450, 190200, 372950}, // Head of household
};
```

假设单身申报者的应税收入为 $400,000。税款可以按以下方式计算：

```
tax = brackets[0][0] * rates[0] +
(brackets[0][1] - brackets[0][0]) * rates[1] +
(brackets[0][2] - brackets[0][1]) * rates[2] +
(brackets[0][3] - brackets[0][2]) * rates[3] +
(brackets[0][4] - brackets[0][3]) * rates[4] +
(400000 - brackets[0][4]) * rates[5];
```

- 8.7.（探索矩阵）

编写一个程序，随机将 0 和 1 填入 4×4 方阵中，打印矩阵，并找出全 0 或全 1 的行、列和对角线。以下是该程序的示例运行：

```
0111
0000
0100
1111
All 0's on row 1
All 1's on row 3
No same numbers on a column
No same numbers on the major diagonal
No same numbers on the sub-diagonal
```

