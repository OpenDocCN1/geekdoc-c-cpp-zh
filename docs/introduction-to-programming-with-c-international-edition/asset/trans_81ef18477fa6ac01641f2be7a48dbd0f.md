

## 8.5 以下代码的输出是什么？

```cpp
#include <iostream>
using namespace std;

int main()
{
    int matrix[4][4] =
    {
        {1, 2, 3, 4},
        {4, 5, 6, 7},
        {8, 9, 10, 11},
        {12, 13, 14, 15}};
    int sum = 0;

    for (int i = 0; i < 4; i++)
        cout << matrix[i][1] << " ";

    return 0;
}
```

## 8.4 将二维数组传递给函数

当将二维数组传递给函数时，C++要求在函数参数类型声明中指定列大小。

### 清单 8.1 PassTwoDimensionalArray.cpp

```cpp
1 #include <iostream>
2 using namespace std;
3
4 const int COLUMN_SIZE = 4;
5
6 int sum(const int a[][COLUMN_SIZE], int rowSize)
7 {
8     int total = 0;
9
10    for (int row = 0; row < rowSize; row++)

11    for (int column = 0; column < COLUMN_SIZE; column++)

12        total += a[row][column];
13
14    }

15    return total;
16 }
17
18 int main()
19 {
20     const int ROW_SIZE = 3;
21
22     int m[ROW_SIZE][COLUMN_SIZE];
23
24     cout << "Enter " << ROW_SIZE << " rows and "
25         << COLUMN_SIZE << " columns: " << endl;
26     for (int i = 0; i < ROW_SIZE; i++)
27         for (int j = 0; j < COLUMN_SIZE; j++)
28             cin >> m[i][j];
cout << "\nSum of all elements is " << sum(m, ROW_SIZE) << endl;

return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_339_0.png)

函数 sum（第 6 行）有两个参数。第一个指定具有固定列大小的二维数组。第二个指定二维数组的行大小。

## 8.6 以下哪些函数声明是错误的？

```cpp
int f(int[][] a, int rowSize, int columnSize);
int f(int a[][], int rowSize, int columnSize);
int f(int a[][3], int rowSize);
```

## 8.5 问题：评分选择题测试

*本题要求编写一个对选择题测试进行评分的程序。*

假设有 8 名学生和 10 道题目，答案存储在一个二维数组中。每一行记录一名学生对各题目的答案。例如，以下数组存储了测试。

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 学生 0 | A | B | A | C | C | D | E | E | A | D |
| 学生 1 | D | B | A | B | C | A | E | E | A | D |
| 学生 2 | E | D | D | A | C | B | E | E | A | D |
| 学生 3 | C | B | A | E | D | C | E | E | A | D |
| 学生 4 | A | B | D | C | C | D | E | E | A | D |
| 学生 5 | B | B | E | C | C | D | E | E | A | D |
| 学生 6 | B | B | A | C | C | D | E | E | A | D |
| 学生 7 | E | B | E | C | C | D | E | E | A | D |

标准答案存储在一个一维数组中，如下所示：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 标准答案 | D | B | D | C | C | D | A | E | A | D |

你的程序对测试进行评分并显示结果。程序将每个学生的答案与标准答案进行比较，统计正确答案的数量并显示。清单 8.2 给出了该程序。

### 清单 8.2 GradeExam.cpp

```cpp
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6     const int NUMBER_OF_STUDENTS = 8;
7     const int NUMBER_OF_QUESTIONS = 10;
8
9     // Students' answers to the questions
10    char answers[NUMBER_OF_STUDENTS][NUMBER_OF_QUESTIONS] =
11    {
12        {'A', 'B', 'A', 'C', 'C', 'D', 'E', 'E', 'A', 'D'},
13        {'D', 'B', 'A', 'B', 'C', 'A', 'E', 'E', 'A', 'D'},
14        {'E', 'D', 'D', 'A', 'C', 'B', 'E', 'E', 'A', 'D'},
15        {'C', 'B', 'A', 'E', 'D', 'C', 'E', 'E', 'A', 'D'},
16        {'A', 'B', 'D', 'C', 'C', 'D', 'E', 'E', 'A', 'D'},
17        {'B', 'B', 'E', 'C', 'C', 'D', 'E', 'E', 'A', 'D'},
18        {'B', 'B', 'A', 'C', 'C', 'D', 'E', 'E', 'A', 'D'},
19        {'E', 'B', 'E', 'C', 'C', 'D', 'E', 'E', 'A', 'D'}
20    };
21
22    // Key to the questions
23    char keys[] = {'D', 'B', 'D', 'C', 'C', 'D', 'A', 'E', 'A', 'D'};
24
25    // Grade all answers
26    for (int i = 0; i < NUMBER_OF_STUDENTS; i++)
27    {
28        // Grade one student
29        int correctCount = 0;
30        for (int j = 0; j < NUMBER_OF_QUESTIONS; j++)
31        {
32            if (answers[i][j] == keys[j])
33                correctCount++;
34        }
35
36        cout << "Student " << i << "'s correct count is " <<
37            correctCount << endl;
38    }
39
40    return 0;
41 }
```

![](img/a3e51f581794c1a71fc8822a36605679_340_0.png)

```
Student 0's correct count is 7
Student 1's correct count is 6
Student 2's correct count is 5
Student 3's correct count is 4
Student 4's correct count is 8
Student 5's correct count is 7
Student 6's correct count is 7
Student 7's correct count is 7
```

第 10–20 行的语句声明并初始化一个字符二维数组。
第 23 行的语句声明并初始化一个 char 值数组。
数组 answers 中的每一行存储一个学生的答案，通过将其与数组 keys 中的标准答案进行比较来评分。在对一名学生评分后，立即显示该学生的结果。

## 8.6 问题：查找最近点对

本节介绍一个查找最近点对的几何问题。

给定一组点，最近点对问题是找出彼此最近的两个点。例如，在图 8.2 中，点 (1, 1) 和 (2, 0.5) 彼此最近。解决此问题有多种方法。一种直观的方法是计算所有点对之间的距离并找出距离最小的一对，如清单 8.3 所示。

### 关键点

![](img/a3e51f581794c1a71fc8822a36605679_341_0.png)

配套网站上的最近点对动画

### 清单 8.3 FindNearestPoints.cpp

### 视频笔记
最近点

```cpp
1 #include <iostream>
2 #include <cmath>
3 using namespace std;
4
5 // Compute the distance between two points (x1, y1) and (x2, y2)
6 double getDistance(double x1, double y1, double x2, double y2)
7 {
8     return sqrt((x2 - x1) * (x2 - x1) + (y2 - y1) * (y2 - y1));
9 }
10
11 int main()
12 {
13     const int NUMBER_OF_POINTS = 8;
14
15     // Each row in points represents a point
16     double points[NUMBER_OF_POINTS][2];
17
18     cout << "Enter " << NUMBER_OF_POINTS << " points: ";
19     for (int i = 0; i < NUMBER_OF_POINTS; i++)
20         cin >> points[i][0] >> points[i][1];
21
22     // p1 and p2 are the indices in the points array
23     int p1 = 0, p2 = 1; // Initialize two points
24     double shortestDistance = getDistance(points[p1][0], points[p1][1],
25     points[p2][0], points[p2][1]); // Initialize shortestDistance
// Compute distance for every two points
for (int i = 0; i < NUMBER_OF_POINTS; i++)
{
    for (int j = i + 1; j < NUMBER_OF_POINTS; j++)
    {
        double distance = getDistance(points[i][0], points[i][1],
            points[j][0], points[j][1]); // Find distance
        if (shortestDistance > distance)
        {
            p1 = i; // Update p1
            p2 = j; // Update p2
            shortestDistance = distance; // Update shortestDistance
        }
    }
}
// Display result
cout << "The closest two points are "
    << "(" << points[p1][0] << ", " << points[p1][1] << ") and ("
    << points[p2][0] << ", " << points[p2][1] << ")" << endl;
return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_342_0.png)

点从控制台读取并存储在名为 **points** 的二维数组中（第 19–20 行）。程序使用变量 **shortestDistance**（第 24 行）存储两个最近点之间的距离，这两个点在 **points** 数组中的索引存储在 **p1** 和 **p2**（第 23 行）中。

对于索引 i 处的每个点，程序计算 **points[i]** 与所有 j > i 的 **points[j]** 之间的距离（第 28–42 行）。每当找到更短的距离时，变量 **shortestDistance**、p1 和 p2 都会被更新（第 32–39 行）。

两点 (x1, y1) 和 (x2, y2) 之间的距离可以使用函数 **getDistance**（第 6–9 行）中的公式 \(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\) 来计算。

该程序假设平面上至少有两个点。你可以轻松修改程序以处理平面上只有一个点或没有点的情况。

请注意，可能存在多个具有相同最小距离的最近点对。程序找到其中一对。你可以在编程练习 8.10 中修改程序以找出所有最近点对。

> **提示**
> 从键盘输入所有点很麻烦。你可以将输入存储在一个文件中，例如 FindNearestPoints.txt，并使用以下命令编译和运行程序：
> ```
> g++ FindNearestPoints.cpp -o FindNearestPoints.exe
> FindNearestPoints.exe < FindNearestPoints.txt
> ```

