
你的程序对测试进行评分并显示结果。程序将每个学生的答案与答案键进行比较，统计正确答案的数量并显示它。清单 8.2 给出了该程序。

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
29        int correctCount = 0; // Count correct answers
30
31        for (int j = 0; j < NUMBER_OF_QUESTIONS; j++)
32        {
33            if (answers[i][j] == keys[j])
34                correctCount++;
35        }
36
37        cout << "Student " << i << "'s correct count is "
38            << correctCount << endl;
39    }
40
41    return 0;
42 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_340_0.png)

| 学生 0 的正确答案数为 7 |
| 学生 1 的正确答案数为 6 |
| 学生 2 的正确答案数为 5 |
| 学生 3 的正确答案数为 4 |
| 学生 4 的正确答案数为 8 |
| 学生 5 的正确答案数为 7 |
| 学生 6 的正确答案数为 7 |
| 学生 7 的正确答案数为 7 |

第 10–20 行的语句声明并初始化一个字符的二维数组。
第 23 行的语句声明并初始化一个 char 值的数组。
数组 answers 中的每一行存储一个学生的答案，通过将其与数组 keys 中的答案键进行比较来进行评分。在对学生进行评分后立即显示该学生的结果。

## 8.6 问题：查找最近点对

本节介绍一个用于查找最近点对的几何问题。

给定一组点，最近点对问题是找出彼此最近的两个点。例如，在图 8.2 中，点 (1, 1) 和 (2, 0.5) 彼此最近。解决此问题有多种方法。一种直观的方法是计算所有点对之间的距离并找出距离最小的一对，如清单 8.3 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_341_0.png)

| | x | y |
|---|---|---|
| 0 | -1 | 3 |
| 1 | -1 | -1 |
| 2 | 1 | 1 |
| 3 | 2 | 0.5 |
| 4 | 2 | -1 |
| 5 | 3 | 3 |
| 6 | 4 | 2 |
| 7 | 4 | -0.5 |

图 8.2 点可以用二维数组表示。

![](img/ee1edca5e149dc7b6a059a942086b278_341_1.png)

### 清单 8.3 FindNearestPoints.cpp

```cpp
1 #include <iostream>
2 #include <cmath>
3 using namespace std;
4 
5 // Compute the distance between two points (x1, y1) and (x2, y2)
6 double getDistance(double x1, double y1, double x2, double y2)
7 {
8 return sqrt((x2 - x1) * (x2 - x1) + (y2 - y1) * (y2 - y1));
9 }
10 
11 int main()
12 {
13 const int NUMBER_OF_POINTS = 8;
14 
15 // Each row in points represents a point
16 double points[NUMBER_OF_POINTS][2];
17 
18 cout << "Enter " << NUMBER_OF_POINTS << " points: ";
19 for (int i = 0; i < NUMBER_OF_POINTS; i++)
20 cin >> points[i][0] >> points[i][1];
21 
22 // p1 and p2 are the indices in the points array
23 int p1 = 0, p2 = 1; // Initial two points
24 double shortestDistance = getDistance(points[p1][0], points[p1][1],
25 points[p2][0], points[p2][1]); // Initialize shortestDistance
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
cout << "The closest two points are " <<
    "(" << points[p1][0] << ", " << points[p1][1] << ") and (" <<
    "(" << points[p2][0] << ", " << points[p2][1] << ")" << endl;
return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_342_0.png)

点从控制台读取并存储在名为 **points** 的二维数组中（第 19–20 行）。程序使用变量 **shortestDistance**（第 24 行）存储两个最近点之间的距离，这两个点在 **points** 数组中的索引存储在 **p1** 和 **p2**（第 23 行）中。对于索引为 **i** 的每个点，程序计算 **points[i]** 与所有 **j > i** 的 **points[j]** 之间的距离（第 28–42 行）。每当找到更短的距离时，就会更新变量 **shortestDistance**、**p1** 和 **p2**（第 33–39 行）。两个点 **(x1, y1)** 和 **(x2, y2)** 之间的距离可以使用函数 **getDistance**（第 6–9 行）中的公式计算。程序假设平面上至少有两个点。如果平面上只有一个点或没有点，你可以轻松修改程序来处理这种情况。请注意，可能存在多个距离相同的最近点对。程序找到其中一对。你可以在编程练习 8.10 中修改程序以找到所有最近点对。

**提示**

从键盘输入所有点很麻烦。你可以将输入存储在一个文件中，例如 FindNearestPoints.txt，并使用以下命令编译和运行程序：

```
g++ FindNearestPoints.cpp -o FindNearestPoints.exe
FindNearestPoints.exe < FindNearestPoints.txt
```

## 8.7 问题：数独

问题是检查给定的数独解是否正确。

本书使用各种难度的大量问题来教授编程。我们使用简单、短小且富有启发性的示例来介绍编程和解决问题的技术，并使用有趣且具有挑战性的示例来激励学生。本节介绍了一种每天都在报纸上出现的有趣问题。它是一种数字放置谜题，通常称为数独。这是一个非常具有挑战性的问题。为了使初学者也能理解，本节介绍了数独问题简化版的一个解决方案，即验证解是否正确。如何找到数独问题的解在补充 VLA 中给出。

数独是一个 9×9 网格，分为较小的 3×3 方框（也称为区域或块），如图 8.3a 所示。某些单元格（称为固定单元格）预填了 1 到 9 的数字。目标是用 1 到 9 的数字填充空单元格（也称为自由单元格），使得每一行、每一列和每个 3×3 方框都包含 1 到 9 的数字，如图 8.3b 所示。

| 5 | 3 | | | 7 | | | |
| 6 | | | 1 | 9 | 5 | | |
| | 9 | 8 | | | | 6 | |
| 8 | | | | 6 | | | 3 |
| 4 | | | 8 | | 3 | | 1 |
| 7 | | | | 2 | | | 6 |
| | 6 | | | | | | |
| | | | 4 | 1 | 9 | | 5 |
| | | | | 8 | | | 7 | 9 |

| 5 | 3 | 4 | 6 | 7 | 8 | 9 | 1 | 2 |
| 6 | 7 | 2 | 1 | 9 | 5 | 3 | 4 | 8 |
| 1 | 9 | 8 | 3 | 4 | 2 | 5 | 6 | 7 |
| 8 | 5 | 9 | 7 | 6 | 1 | 4 | 2 | 3 |
| 4 | 2 | 6 | 8 | 5 | 3 | 7 | 9 | 1 |
| 7 | 1 | 3 | 9 | 2 | 4 | 8 | 5 | 6 |
| 9 | 6 | 1 | 5 | 3 | 7 | 2 | 8 | 4 |
| 2 | 8 | 7 | 4 | 1 | 9 | 6 | 3 | 5 |
| 3 | 4 | 5 | 2 | 8 | 6 | 1 | 7 | 9 |

图 8.3 (b) 是图 8.3a 中数独谜题的解。

为方便起见，我们使用值 0 表示自由单元格，如图 8.4a 所示。网格可以自然地用二维数组表示，如图 8.4b 所示。

| 5 | 3 | 0 | 0 | 7 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 1 | 9 | 5 | 0 | 0 | 0 |
| 0 | 9 | 8 | 0 | 0 | 0 | 0 | 6 | 0 |
| 8 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 3 |
| 4 | 0 | 0 | 8 | 0 | 3 | 0 | 0 | 1 |
| 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 |
| 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 4 | 1 | 9 | 0 | 0 | 5 |
| 0 | 0 | 0 | 0 | 8 | 0 | 0 | 7 | 9 |

```cpp
int grid[9][9] = {
{5, 3, 0, 0, 7, 0, 0, 0, 0},
{6, 0, 0, 1, 9, 5, 0, 0, 0},
{0, 9, 8, 0, 0, 0, 0, 6, 0},
{8, 0, 0, 0, 6, 0, 0, 0, 3},
{4, 0, 0, 8, 0, 3, 0, 0, 1},
{7, 0, 0, 0, 2, 0, 0, 0, 6},
{0, 6, 0, 0, 0, 0, 0, 0, 0},
{0, 0, 0, 4, 1, 9, 0, 0, 5},
{0, 0, 0, 0, 8, 0, 0, 7, 9}
};
```

图 8.4 网格可以用二维数组表示。
